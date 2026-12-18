# Overview of P2P message deserialization failures in Bitcoin Core

b10c | 2026-11-23 20:32:53 UTC | #1

I was recently asked how common deserialization failures of received P2P messages on Bitcoin Core nodes are. I looked through my [debug-logs](https://bnoc.xyz/t/offer-detailed-bitcoin-core-node-debug-logs-2024/36) for this. I will post them as comments here to make it easier to link to one specific observation.

-------------------------

b10c | 2026-11-24 04:44:24 UTC | #2

## empty `addrv2` messages

These were by far the most commonly observed ones. I first saw them in early February 2024 when I started keeping logs and they ended in 2025-03-13. They are logged similar to:

```
[ProcessMessage] [net] received: addrv2 (0 bytes) peer=XYZ
[ProcessMessages] [net] ProcessMessages(addrv2, 0 bytes): Exception 'DataStream::read(): end of data: iostream error' (NSt8ios_base7failureB5cxx11E) caught
```

Normally, the addrv2 message is an array of address elements. It should include a count of addresses followed by the addresses. Here it does not contain a count and no addresses.

These were primarily from a client with the user agent `/nodes.mom.market:0.2/` (also seen as `/nodes.mom.market.io:0.2/`) from `94.237.44.67` and `2a04:3544:1000:1510:b08f:6fff:fe1b:3007`. I saw these on all of my nodes. nodes.mom.market seems to have been doing some sort of network monitoring and listed node-counts on their website. See https://web.archive.org/web/20240805133530/https://nodes.mom.market/.

(edit: an earlier version of this post claimed that these likely came from bitnodes-io software, which was incorrect. I removed it).

---

Followup question that came to mind: Is there someone that sent a valid addrv2 message with a count of zero elements? I think these would not fail deserialization.

-------------------------

b10c | 2026-11-23 23:39:31 UTC | #3

## empty `addr` messages

I saw about 85k of these on 2024-12-02 and 2024-12-03 from a client with the user agent `semikek` from `46.250.250.117` and `2400:d320:2227:8537::1`. 


```
[net] received: addr (0 bytes) peer=842
[net] ProcessMessages(addr, 0 bytes): Exception 'DataStream::read(): end of data: iostream error' (NSt8ios_base7failureB5cxx11E) caught
```


Their behavior is as follows:

* It connects inbound over v1 with protocol 70016, the correct current height, and transaction relay on.
* It sends `sendaddrv2`, announcing `addrv2` support, but then only sends legacy `addr` messages
* Every received 1-address `addr` (31 bytes) is immediately followed by an empty `addr` message (this looks like it splits a list with one element into two chunks and sends an empty chunk)
* It answers our `ping` with the nonce byte-reversed. Bitcoin Core never gets a valid pong, so it drops the peer after the 20-minute ping timeout

I don't know which addresses it announced to us on these two days.

We've previously seen a [client](https://github.com/Charterino/bitlens-rs) with the user-agent `semikek` in https://bnoc.xyz/t/two-block-reorg-at-height-941880/97/26 - however the [first commit ](https://github.com/Charterino/bitlens-rs/commit/a85a47dfcde839eb215d426c96d3967c25858613)in that repository is from June 2025 (about seven months after the observation).

-------------------------

b10c | 2026-11-24 00:15:10 UTC | #4

### Non-canonical CompactSize `tx`

From 2026-10-03 04:36 to 2026-10-05 14:25 UTC, 11 of my nodes received about 4.8 million `tx` messages, all exactly 83 bytes, from a single IP: `178.220.163.###` (AS8400, an ISP in Serbia) with the user agent `/Satoshi:28.0.0/`. All of them failed deserialization.

```
[net] received: tx (83 bytes) peer=XYZ
[net] ProcessMessages(tx, 83 bytes): Exception 'non-canonical ReadCompactSize(): iostream error' (NSt8ios_base7failureB5cxx11E) caught
```

A CompactSize must use the shortest possible encoding. For example, a length of 1 has to be `01`, not `fd0100`. Otherwise `ReadCompactSize()` throws:
https://github.com/bitcoin/bitcoin/blob/dbe9eacd17ae1cc24581081613123a40b44a9f31/src/serialize.h#L326-L333

The peer made 83 inbound v1 connections to my nodes. On one of them, it first completed a normal handshake, announced a transaction, and sent a valid 234-byte `tx`. About a minute later it started sending the 83-byte messages. That connection stayed open for 46 hours and delivered about 2 million of them (around 12 per second).

Which field was malformed is unknown, as the raw transaction was not logged. It could be any CompactSize in a transaction: the input or output count, a `scriptSig` or `scriptPubKey` length, or a witness item count or length.

This doesn't look like the first time. Since November 2024, I've seen smaller amounts of malformed `tx` messages (mostly truncated) with the user agents `/Satoshi:28.0.0/` and `/Satoshi/` from `93.86.147.###` (same AS, 2024-11) and `178.220.97.###` (same AS, 2025-08). On 2026-10-18, `178.220.163.###` came back with about 21.7k 129-byte `tx` messages that failed with `DataStream::read(): end of data` and `ReadCompactSize(): size too large`.

-------------------------

edilmedeiros | 2026-11-24 16:14:36 UTC | #5

What a coincidence, last week I did a deep dive week session with the team and we mostly followed `ProcessMessage` processing paths (handshake, address relay and something on transaction processing). One thing that I put on my todo list was to check if the exception treatment on `ProcessMessages` was reporting useful/enough information; seems so, but maybe could be improved? I also wonder how many failures on deserialization of message headers (magic, command, length, checksum) we get.

-------------------------

b10c | 2026-11-24 18:34:55 UTC | #6

## `blocktxn` messages from `/Satoshi:0.20.1/`

Between at least 2024-02-10 and 2024-11-08, I saw about 550 `blocktxn` messages that failed deserialization, at most 11 per day. There were three different exceptions:

* `DataStream::read(): end of data` (about 280x)
* `Superfluous witness record` (about 170x)
* `Unknown transaction optional data` (about 100x)

```
[net] received: blocktxn (301 bytes) peer=XYZ
[net] ProcessMessages(blocktxn, 301 bytes): Exception 'DataStream::read(): end of data: iostream error' (NSt8ios_base7failureB5cxx11E) caught
```

Normally, a `blocktxn` message is the response to a `getblocktxn` request during compact block reconstruction ([BIP152](https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki)). These were not. The interaction with this client was:

1. We announce a new block header to the client
2. The client requests the compact block with a `getdata`
3. The `cmpctblock` is sent to the client
4. The client answers with a `blocktxn` message, which fails deserialization

A client that is missing transactions from a compact block should answer with a `getblocktxn`, not with a `blocktxn`. My guess is that these peers send their `getblocktxn` request with the wrong message type. A `getblocktxn` contains the block hash and a list of differentially encoded transaction indexes. If that list is parsed as transactions, an index difference of zero is read as the segwit marker and the following byte as the segwit flag. This would explain the `Superfluous witness record` and `Unknown transaction optional data` exceptions:

https://github.com/bitcoin/bitcoin/blob/f0de87f040621468b956f01f526a43a010310501/src/primitives/transaction.h#L223-L237

The sender for these messages was a client with the user agent `/Satoshi:0.20.1/` and protocol version 70015. These were mostly inbound connections (but some we also picked as outbounds) from many different IPs (93 different IPs for the 134 messages), and most IPs only sent a single failing message. The clients are hosted at cloud providers: mostly DigitalOcean, with some Hetzner and Google Cloud.

I wonder who is able to spin up a custom (and broken) client on close to 100 IPs. My suspection is a mining pool..?

This stopped after 2024-11-08.

-------------------------

b10c | 2026-11-30 20:14:49 UTC | #7

## `tx` with `Superfluous witness record`

I saw 151 `tx` messages failing with `Superfluous witness record`:

```
[net] received: tx (44 bytes) peer=XYZ
[net] ProcessMessages(tx, 44 bytes): Exception 'Superfluous witness record' (NSt8ios_base7failureB5cxx11E) caught
```

This exception is thrown when a transaction uses the segwit serialization from [BIP 144](https://github.com/bitcoin/bips/blob/master/bip-0144.mediawiki) (marker `00` and flag `01`), but all of its witnesses are empty:
https://github.com/bitcoin/bitcoin/blob/v32.1/src/primitives/transaction.h#L223-L232

They fall into two groups. About 120 small ones (43 to 75 bytes), and about 30 normal-sized ones (203 to 1539 bytes), 27 of them on 2026-02-28.

### small transactions from `/BitcoinKit:0.1.0/` wallets

All small ones came from peers with the user agent `/BitcoinKit:0.1.0/` and protocol version 70014, over inbound connections from different IPs. These are SPV wallets: right after the handshake, they send a `filterload` (a BIP 37 bloom filter) and a `mempool` request to my bloom filter node.

The wallet announces its own unconfirmed transactions with an `inv`. We request them with a `getdata`, and the wallet answers with a 43 or 44-byte `tx`. On one connection, the wallet announced 22 transactions and repeated the announcements every few minutes. We requested all 22, and the four answers we got were all 44 bytes. On another connection, one transaction was announced, requested and answered with 43 bytes, twice.

A transaction with at least one input is 54 bytes or more, so these can't contain any inputs. All the sizes fit a transaction with zero inputs. With zero inputs, there are no witnesses to write, so the message has the marker and flag but no witness data.

The user agent and protocol version match the Android library [horizontalsystems/bitcoin-kit-android](https://github.com/horizontalsystems/bitcoin-kit-android). Its transaction serializer writes the marker and flag based on a segwit flag on the transaction, and then one witness per input, without checking whether there are any inputs:
https://github.com/horizontalsystems/bitcoin-kit-android/blob/1f581d134fb2d317cc0cc94d7ddaa6a523f55ed1/bitcoincore/src/main/kotlin/io/horizontalsystems/bitcoincore/serializers/TransactionSerializer.kt#L56-L81

I don't know why the inputs are missing, or whether the problem is in the library or in a wallet built on it. Either way, these wallets keep announcing transactions without inputs that won't get accepted, relayed, or mined.

### Normal-sized transactions from `/Dain:0.1.0/`

Nearly all normal-sized ones came from one peer with the user agent `/Dain:0.1.0/`. On 2026-02-28, this peer sent us about 37700 unsolicited `tx` messages. 27 of them failed with `Superfluous witness record` while the rest parsed fine.

-------------------------

b10c | 2026-11-30 21:43:38 UTC | #8

## Rare one-offs

A few smaller groups, each from one or a few peers. The senders listed are the ones I could attribute:

- Truncated `version` messages (about 330). There's no user agent for these, as the `version` message itself failed. Most came from four IPs. The two most active sent 78-byte and 104-byte messages (the second also a few that failed with `ReadCompactSize(): size too large`). Another 12 failed with `DataStream::ignore(): end of data` (61 and 62 bytes), from two IPs.
- 5-byte `sendcmpct` messages (about 180, nearly all on 2025-04-28) from `/Satoshi:20.0.0/` from an IP from Paraguay. A valid `sendcmpct` is 9 bytes (a bool and an 8-byte version). A few more 5-byte ones came from `/Satoshi:0.17.0/` and `/Satoshi:0.15.2/` from a VPN IP.
- Truncated `inv` messages (52). 14 were 36 bytes from `/Satoshi:29.0.0/` from an Chinese IP. Others were 33 bytes from a VPN IP, all with an empty user agent. An `inv` with one entry is 37 bytes.
- Empty `ping` messages (15), from a VPN IP (the same /24 as two of the `inv` senders above), a Chinese IP (with the user agent `.4`) and a few others. A `ping` without a nonce was valid before [BIP 31](https://github.com/bitcoin/bips/blob/master/bip-0031.mediawiki), but these peers announced a newer protocol version.
- Truncated `getdata` messages (40, mostly 45 bytes, 2025-08 to 2026-02) from the user agent `semikek` on two Russian IPs. This is the same user agent that sent the [empty `addr` messages](https://bnoc.xyz/t/overview-of-p2p-message-deserialization-failures-in-bitcoin-core/216/3), but from different IPs.
- `block` messages (34 on 2026-10-13) from `/Satoshi:0.19.0.1/` on AWS (AS16509). These are ViaBTC's `bitpeer` connections, the same peers as in [Block staller: /Satoshi:0.19.0.1/](https://bnoc.xyz/t/block-staller-satoshi-0-19-0-1/214). Most were truncated: 285, 131, 100 and 81 bytes, where 81 bytes is just an 80-byte header and a transaction count. We never requested them: the same truncated block arrived unsolicited at nearly all my nodes within the same second. About a second later, the same peer sent a `headers` message, which was rejected with `header with invalid proof of work`, and the peer was disconnected. Five more were between 1.4 and 1.7 MB and failed with `ReadCompactSize(): size too large`.
- Two truncated `block` messages (461 bytes) on 2026-05-12, one of them from `/Satoshi:27.0.0/`. These are probably unrelated to the ViaBTC ones.
- 33-byte `headers` messages (9, on 2026-10-09) from `/btcwire:0.5.0/` from a Chinese IP.
- An empty `feefilter` message (1, 2025-10-14) from `/Btclib/` from a Brazilian IP.
- An 18 MB `getdata` (12 times, 2024-03-09/10) from `/Satoshi:0.14.2/` on a US residential IP, announcing height 0. The size is exactly a 5-byte count plus 509,000 inventory entries of 36 bytes each. Each time, the peer had first sent a `getheaders` that matched nothing on our chain, not even the genesis block (`getheaders -1 to end`).
- A 6.75 MB `version` (6 times on 2026-01-10, all within a few minutes) from a VPN IP, right after connecting. The size field reads `00 00 67 00`: a 103-byte `version` with the length two bytes too late in the header.

-------------------------

b10c | 2026-11-30 21:48:30 UTC | #9

## Peers from other networks (wrong network magic)

Every P2P message starts with four magic bytes that identify the network. I saw about 243,000 inbound connections where the peer opened with a `version` message for a different network. These are logged as a v2 transport error, as the receiving side first has to figure out if the peer speaks v1 or v2:

```
[net] V2 transport error: V1 peer with wrong MessageStart 0b110907
```

https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L1132-L1146

The connection is closed right away. The most common magics were:

| magic | network | count | when | senders |
|---|---|---|---|---|
| `0b110907` | Bitcoin testnet3 | about 228,800 | a few per day, but about 207,000 on 2026-08-21 to 2026-08-23 | burst: nearly all from one IP |
| `0a03cf40` | Bitcoin signet | about 2,900 | mostly 2026-03-28 to 2026-03-31 | one IP |
| `bd6b0cbf` | Dash, but byte-reversed | about 2,900 | 2025-03-13 to 2025-03-15 | one IP (A) |
| `c0c0c0c0` | Dogecoin | about 2,000 | 2025-03-19 and 2025-03-20 | IP A |
| `a3b1c5d7` | ? | about 1,300 | 2026-01-15 to 2026-02-05 | one IP |
| `1c163f28` | Bitcoin testnet4 | about 1,250 | mostly 2026-11-07 | one IP |
| `42494921` (`BIB!`) | ? | about 800 | 2025-06 and 2025-10 | one IP |
| `fbc0b6db` | Litecoin | about 700 | mostly 2026-09 | one IP |
| `fcc1b7dc` | Dogecoin testnet | about 600 | 2025-03-05 to 2025-03-08 | one IP |
| `f10b2533` | ? | about 600 | 2026-05 to 2026-07 | one IP |
| `6427e924` | Zcash, but byte-reversed | about 500 | 2025-03-15 | IP A |
| `e3e1f3e8` | Bitcoin Cash and forks | about 300 | spread over the whole period | IP A and others |

There is a long tail of about 30 more magics with only a few connections each. This includes regtest (`fabfb5da`), `13371337`, and mainnet with the bytes reversed (`d9b4bef9`).

Two things stand out:

* Nearly all of them are short bursts from a single IP. I assume most are misconfigured nodes or crawlers that picked up mainnet addresses, and not peers that ended up on the wrong network by accident.
* One IP (A in the table) tried Dash, Zcash, Dogecoin and Bitcoin Cash magics within one week in March 2025. The Dash and Zcash magics were byte-reversed (on the wire they are `bf0c6bbd` and `24e92764`), the others were not. This looks like a multi-coin crawler with an endianness bug for some of its networks.

-------------------------

b10c | 2026-11-30 21:51:16 UTC | #10

## Other protocols on port 8333

Some connections don't speak the Bitcoin P2P protocol at all. On a v1 connection, the first four bytes received are compared to the network magic. If they don't match, they are logged and the connection is closed:

```
[net] Header error: Wrong MessageStart 47455420 received, peer=XYZ
```

https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L763-L766

I saw about 9000 of these where the "magic" is the start of some other protocol:

| bytes | as text | protocol | count |
|---|---|---|---|
| `50524920` | `PRI ` | HTTP/2 connection preface (`PRI * HTTP/2.0`) | about 4000 |
| `47455420` | `GET ` | HTTP request | about 1300 |
| `16030100`, `16030000`, `16030102`, `16030101` | | TLS ClientHello | about 1000 |
| `4d474c4e` | `MGLN` | a scanner banner | about 400 |
| `0300002f`, `0300002c` | | RDP connection request | about 360 |
| `48545450` | `HTTP` | HTTP response | about 170 |
| `434f4e4e` | `CONN` | HTTP `CONNECT` (proxy check) | about 90 |
| `4f505449` | `OPTI` | HTTP `OPTIONS` | about 55 |
| `7b226964` | `{"id` | JSON-RPC request | about 55 |

These came from many different IPs. For example, the HTTP/2 prefaces I looked at in detail came from 480 different IPs, with no IP sending more than five. I assume this is the usual internet-wide scanning that every open port sees.

The `HTTP` ones are different: these are responses, and they were mostly received on outbound connections. So some addresses that are gossiped as Bitcoin nodes on port 8333 are HTTP servers.

-------------------------

b10c | 2026-11-30 22:04:33 UTC | #11

## `headers` larger than 4 MB from 2010-2012 clients

I saw about 1100 v1 header errors for `headers` messages that were larger than the 4 MB message size limit:

```
[net] Header error: Size too large (headers, 20926679 bytes), peer=XYZ
```

They were spread evenly over the whole period, at a few dozen per month. The sizes ranged from 4.0 MB to 30.6 MB. 219 of these came from very old clients, from 106 different IPs. All of them were inbound connections. They announced protocol versions 32002 to 60000, which is Bitcoin v0.3.20 to v0.6.0, released between 2010 and early 2012. Most of them didn't send a user agent. The only one that did was `/Satoshi:0.6.0.6/`.

The size of the message matches the start height in their `version` message. For example, a peer at height 258354 sent 20926679 bytes, which is 258354 × 81 bytes per header plus a 5-byte CompactSize count. This is how `getheaders` worked before Bitcoin v0.6.1. The response was capped at `2000 + locator.GetDistanceBack()` headers, not at 2000:
https://github.com/bitcoin/bitcoin/blob/v0.3.24/src/main.cpp#L2069-L2101

When we ask one of these clients for headers, our block locator steps back exponentially from our tip. For a client that is a few hundred thousand blocks behind, the first locator entry it knows is the genesis block. `GetDistanceBack()` then returns roughly the length of our chain, so the limit doesn't apply, and the client sends everything it has. Anything above about 49400 headers is more than 4 MB. Bitcoin Core rejects this in the message header, before reading the payload, and disconnects.

The cap was changed to a hard 2000 in [bitcoin/bitcoin#951](https://github.com/bitcoin/bitcoin/pull/951) ("Limit getheaders to a hard 2000"), which was released in v0.6.1.

Many of these clients are stuck at the same heights, which match the ones Jameson Lopp ran into when [syncing old versions](https://blog.lopp.net/running-bitcoin-core-v0-7-and-earlier/):

* 258354 (38 times from 23 IPs, v0.3.21 to v0.4.0). Block 258355 is 901 kB, and it looks like it was the first block of about 900 kB. Before this height, almost all blocks were at the default 250 kB soft limit. Clients before v0.8 fail to process it because they run out of BerkeleyDB locks (`Db::put: Cannot allocate memory`).
* 124275 (v0.3.24 and v0.4.3). Lopp's v0.3 stopped here with `VerifySignature failed` for block 124276.
* 91217 (21 times, all v0.4.3). I don't know why this height.

My guess is that most of these are people who started an old Bitcoin client, maybe to try how far it will sync. With a client that old, the only peers that answer them are modern nodes, and those disconnect them after the first `getheaders`.

-------------------------

b10c | 2026-11-30 22:40:50 UTC | #12

## A `tx` spammer with a broken v1 byte stream

Between 2026-09-15 and 2026-09-19, one IP from Tokyo, caused about 110 of the 577 v1 `Wrong checksum` errors, plus about the same number of `Wrong MessageStart` errors, and a few `Size too large`:

```
[net] Header error: Wrong checksum (tx, 94 bytes), expected 96a30381 was 0b2ff001, peer=XYZ
[net] Header error: Wrong MessageStart 7c6ac721 received, peer=XYZ
[net] Header error: Size too large (tx, 3652501241 bytes), peer=XYZ
```

The peer connects as `/Satoshi:31.0.0/` (protocol 70016) and announces a start height about 5000 blocks above the actual chain tip. It also announces our address as `0.0.0.0:8333`. It reconnects every 20 to 25 minutes. Most connections just sit there after the handshake until we disconnect them for not answering our pings (ping timeout after 20 minutes).

Some connections are different. In one I looked at in detail, the peer sent about 2170 unsolicited `tx` messages over 17 minutes, without announcing them first with an `inv`. 1722 of these were 94 bytes, the rest 221 to 277 bytes. Many were rejected because their inputs were missing (`bad-txns-inputs-missingorspent`), so they ended up as orphans. A few conflicted with transactions in our mempool (`insufficient fee, rejecting replacement`), so at least some spend real mainnet outputs. The connection ended with a p2p message header claiming a 7.9 MB `tx`.

After a while, the byte stream from this peer breaks:

* a `Wrong checksum` on a message whose type and size look normal, but whose payload doesn't match the checksum
* followed by a `Wrong MessageStart` with what looks like payload bytes where the next header should start (`00000000`, `ffffff02`, `f9beb4f9`, ...)
* or a `tx` header with a nonsense size. The most common one, 3652501241 bytes, is `f9beb4d9` as bytes: the mainnet magic of the next message where the size of this one should be. The header of the previous message was cut off after the message type.
* on the same days, a few headers with the message type `txtx` or `ttx`, for example `Wrong checksum (txtx, 0 bytes), expected 5df6e0e2 was 00000801`

A wrong checksum doesn't end the connection in Bitcoin Core: the message is dropped and the next header is read. But once the stream is out of sync, the next "header" starts somewhere in the middle of other data, and the wrong magic or the size closes the connection.

The doubled message types (`txtx`) suggest that the client sometimes writes parts of two messages to the socket interleaved, for example from two threads without a lock. In the days I looked at in detail, this IP only shows up between 2026-09-15 and 2026-09-19.

-------------------------

b10c | 2026-11-30 22:46:47 UTC | #13

## Messages with a zero checksum

285 of the 577 v1 `Wrong checksum` errors are for a checksum of `00000000`. Nearly all of them came from two kinds of peers.

### Empty `addr` messages from fake listening nodes on Linode

```
[net] Header error: Wrong checksum (addr, 0 bytes), expected 5df6e0e2 was 00000000, peer=XYZ
```

216 times between 2024-11-27 and 2026-09-03: 211 empty `addr` messages (0 bytes) and 5 with one address (31 bytes), all with a zero checksum. The correct checksum for an empty payload is `5df6e0e2`.

All the ones I attributed (38) were on connections we made to port 8333 of Linode (Akamai Connected Cloud, AS63949) IPs in `139.162.x`, `139.177.x`, `172.104.x`, `172.105.x` and `172.232-236.x`. Several of them were feeler connections. Every one of these peers announced `/Satoshi:27.0.0/` and a start height that doesn't move: all peers on a given day announced the same height, and it changed only every few weeks or months. Examples are 872431 (2024-11), 885654 (2025-03), 897369 (2025-05), 903850 (2025-10 and 2025-11, when the actual tip was about 18000 blocks higher), and 0 in 2026.

They answer our `getaddr` with an `addr` message that has no checksum. The `version` message before it had a correct checksum, so this isn't a client that never computes checksums. It looks like the `addr` reply is built separately, without one. Bitcoin Core drops the message and continues.

This looks like a set of listening nodes that pretend to be Bitcoin Core v27.0, maybe to collect connections. 

### `version` messages from scanners

```
[net] Header error: Wrong checksum (version, 86 bytes), expected 98b97cdf was 00000000, peer=XYZ
```

63 `version` messages with a zero checksum, mostly 86 bytes (35), 99 bytes (19) and 85 bytes (8). An 86-byte `version` is one with an empty user agent and the relay flag. The senders connect to us, send the `version` and close the connection about one second later. Since Bitcoin Core drops the `version`, no handshake happens.

These came in bursts from single IPs from "Cyber Internet Services Pakistan" (2025-06), two VPN IPs (2026-02), and a Hong Kong Alibaba Cloud IP (2026-03, also seen sending testnet4 magic). These look like scanners that only check whether something answers on port 8333.

-------------------------

b10c | 2026-11-30 22:52:49 UTC | #14

## Mangled message types

27 v1 header errors are `Invalid message type`. Bitcoin Core requires the 12-byte message type to be printable ASCII, padded with zero bytes. The log shows the type with non-printable characters removed:
https://github.com/bitcoin/bitcoin/blob/v32.1/src/protocol.cpp#L26-L43

They came from two different problems.

### Garbage in the padding

```
[net] Header error: Invalid message type (verackS, 0 bytes), peer=XYZ
[net] Header error: Invalid message type (getaddr, 0 bytes), peer=XYZ
```

Between 2025-12 and 2026-09, peers announcing `/Satoshi:29.1.0/`, a start height of 0 and no transaction relay sent `verack` and `getaddr` messages with bytes after the name: `verackS`, `veracks`, `verack_`, `verack-`, `getaddrs`. The connection pattern was always the same: `version`, then `verack` and `getaddr` right after, then disconnect within 20 seconds.

This looks like a crawler that copies the message type into a 12-byte buffer without zeroing the rest. The IPs are residential, in different countries (US, Mexico, Argentina, Netherlands). It might be a tool that multiple people run or someone that uses residential IPs to proxy their connections.

### Corrupted bytes

```
[net] Header error: Invalid message type (wtdrelay, 0 bytes), peer=XYZ
[net] Header error: Invalid message type (seaddrv2, 0 bytes), peer=XYZ
[net] Header error: Invalid message type (heOers, 1 bytes), peer=XYZ
[net] Header error: Invalid message type (pit, 8 bytes), peer=XYZ
```

These are `wtxidrelay`, `sendaddrv2`, `headers` and `ping`, with one or two bytes changed to something non-printable. The sizes are right for those messages.

Six of these came from one peer, `/Satoshi:24.0.1/` on a residential US IP, between 2024-03 and 2024-05. The rest of its messages parsed fine. The same peer also sent a `getdata` with a wrong checksum, so its payloads were corrupted too, not just the headers. A few other mangled types from different peers in 2024 look the same (`xidrelay`, `Zxidrelay`, `ndcmpct`, `secmpct`, `advv2`, `seheaders`, `getdta`).

-------------------------

b10c | 2026-11-30 23:15:11 UTC | #15

## What does Bitcoin Core do with these?

Looking at Bitcoin Core v32.1, there are three different outcomes, depending on where parsing fails.

### When do we only log it?

When the payload of a message fails deserialization. The exception is caught and logged as `ProcessMessages(<type>, <n> bytes): Exception '...' caught`. There's no disconnect and no misbehavior penalty:
https://github.com/bitcoin/bitcoin/blob/v32.1/src/net_processing.cpp#L5492-L5496

This covers all the payload failures in this thread: the empty `addrv2` and `addr` messages, the non-canonical CompactSize `tx` flood, the `blocktxn` and `tx` with `Superfluous witness record`, the truncated `block` messages, and so on. A peer can keep sending these for as long as it likes. The connection that delivered about 2 million non-canonical CompactSize `tx` messages over 46 hours is an example.

Two things to note:

* If the `version` message fails deserialization, the handshake never completes, and the peer is disconnected later with `version handshake timeout`.
* The one message that handles this differently is the new `feature` message. It catches a failed deserialization itself and disconnects the peer (`invalid feature payload`):

https://github.com/bitcoin/bitcoin/blob/v32.1/src/net_processing.cpp#L4238-L4252

### When do we drop the message, but keep the peer?

When the message arrives as a complete message, but it has a wrong checksum or an invalid message type. On v1, these are `Header error: Wrong checksum` and `Header error: Invalid message type`. On v2, it's `V2 transport error: invalid message type`. The message is dropped before it's processed, and the next message is read as normal:
https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L831-L841
https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L686-L691

We might just not be aware of a message that someone else implemented.

### When do we disconnect?

When we can't tell where the next message starts, or the peer isn't speaking our protocol. `receiving message bytes failed` is logged, and the connection is closed:

https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L2232-L2238

* v1: `Header error: Unable to deserialize`, `Wrong MessageStart` and `Size too large` (larger than 4 MB)

https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp#L754-L775
* v2: `V1 peer with wrong MessageStart`, `missing garbage terminator`, `packet too large` and `packet decryption failure`

So on v2, any changed byte fails the packet authentication and ends the connection, while on v1 the same corruption only drops one message. A wrong checksum on v1 only ends the connection indirectly: once the byte stream is out of sync, the next header has a wrong magic or size.

Messages that deserialize fine can still get a peer disconnected through the misbehavior logic in the message handler, for example a header with invalid proof of work.

-------------------------

b10c | 2026-11-30 23:35:31 UTC | #16

There was some offline discussion on:

Should Bitcoin Core disconnect peers more aggressively upon receiving something it can't process? Such a peer is either broken or malicious. 

On one hand, it would be nice (to start) to disconnect peers that we think are broken. This allows them to test e.g. against Bitcoin Core, or us to test newer versions of Bitcoin Core against older versions (in functional tests). Your wallet is not able to send transaction on regtest because the peer's keep dropping it's connection? -> Probably something broke. Your PR does not pass CI anymore because there's a lot of disconnects? -> Probably something broke. Over the last years we've seen many hand-crafted and vibecoded clients that are broken in some way. If people rely on them, it would be nice to make sure someone notices if something is broken. 

On the other hand, now starting to disconnect broken peers more agressivly would also cut them off. They might only be partly broken, like the BitcoinKit wallets, and might otherwise work just fine. This position is similar to https://linuxreviews.org/WE_DO_NOT_BREAK_USERSPACE. We don't want to break something that previously worked, might not get updates anymore, or otherwise can't be easily fixed. Someone might rely on it being broken.

In contrast, moving forward, we might want to more aggressively disconnect from  broken or misbehavior peers. One recent example of this is in https://github.com/bitcoin/bitcoin/pull/35221 about disconnecting on invalid use of the `feature` message:

https://github.com/bitcoin/bitcoin/pull/35221#discussion_r3325092110  

> I think it's a good practice to outright forbid (by disconnecting) well-defined invalid behavior. We aren't easily able to retroactively start disconnecting things for condoned but ignored in the past for fear of breaking other software, but this isn't a concern when introducing a new feature, especially one that can be described through a BIP.

-------------------------

b10c | 2026-12-01 00:00:24 UTC | #17

[quote="edilmedeiros, post:5, topic:216, full:true"]
One thing that I put on my todo list was to check if the exception treatment on `ProcessMessages` was reporting useful/enough information; seems so, but maybe could be improved?
[/quote]

I think there a few useful examples in this thread to figure out what could be better:

- The `ProcessMessages(<type>, <n> bytes): Exception '...' caught` line doesn't include the peer id. To find the sender, I had to match it to the `received: <type> (<n> bytes) peer=XYZ` line logged just before it.
- The same goes for `V2 transport error: V1 peer with wrong MessageStart`. The other transport errors include a `peer=`.
- The exception also doesn't say which field failed. For the non-canonical CompactSize `tx` messages, for example, we can't tell which of the CompactSizes in the transaction was wrong.

Adding the peer ids is probably a small change. The deserialization might be a bit more work? I haven't checked in detail.

-------------------------

edilmedeiros | 2026-12-01 15:55:06 UTC | #18

[quote="b10c, post:16, topic:216"]
On the other hand, now starting to disconnect broken peers more agressivly would also cut them off. They might only be partly broken, like the BitcoinKit wallets, and might otherwise work just fine. This position is similar to https://linuxreviews.org/WE_DO_NOT_BREAK_USERSPACE . We don’t want to break something that previously worked, might not get updates anymore, or otherwise can’t be easily fixed. Someone might rely on it being broken.
[/quote]

Instead of disconnecting straight on, we might think of negatively scoring a peer when it sends us a broken message and disconnecting when the score becomes too negative. Of course, that complicates peer management and it's not clear to me even how can we compare different approaches other than deploy and see what happens.

AFAICT, not breaking userspace is more of a philosophical or moral thing than a measurable thing. One can always argue that we are not breaking anything, we are protecting our software from already broken systems.

PS: while writing those words, just thought that the scoring idea might not be that bad. `CNode` already counts sent and received bytes from individual peers (`nSendBytes` and `nRecvBytes`). Maybe we can use add another counter (say `nErrorBytes`) for how many bytes were in messages in error and deciding to mark the disconnect flag if the ratio `nErrorBytes/nRecvBytes` becomes too large. Those are all manipulations on `CNode` which is used by both `CConnMan` and `PeerMan`.

-------------------------

sipa | 2026-12-01 19:38:58 UTC | #19

[quote="edilmedeiros, post:18, topic:216"]
Instead of disconnecting straight on, we might think of negatively scoring a peer when it sends us a broken message and disconnecting when the score becomes too negative. Of course, that complicates peer management and it’s not clear to me even how can we compare different approaches other than deploy and see what happens.

[/quote]

That is what Bitcoin Core did for many years, but dropped in 2024 (see [#29575](https://github.com/bitcoin/bitcoin/pull/29575)). I don't think there was a good reason for it; it sets unclear expectations, without much benefit.

[quote="edilmedeiros, post:18, topic:216"]
AFAICT, not breaking userspace is more of a philosophical or moral thing than a measurable thing. One can always argue that we are not breaking anything, we are protecting our software from already broken systems.
[/quote]

We write software for an adversarial world. If there is behavior with actual harm to us, there is no question about the need to disconnect and/or discourage. But that's not the case for messages that fail to deserialize: wasting bandwidth is trivial by any attacker, in a way that is totally indistinguishable from honest behavior (just run IBD-like download of all blocks, disconnect, and start over). So there is no reasonable argument that can be made that messages that fail to deserialize are harmful (unless that deserialization is particularly slow perhaps, but even then there are far worse attacks).

I asked @b10c to look into this, because I'd like for us to be able to take a principled stance and treat deserialization failure as a disconnectable offense. That was partially inspired by [#36906](https://github.com/bitcoin/bitcoin/pull/36906), which will now treat certain invalid transactions as deserialization-invalid rather than protocol-invalid, and thus result in ignoring the message rather than disconnecting. That seems like a weird direction, but it's a logical consequence of how the code works now. It's completely possible to deal with this differently, and say that these newly-treated-as-deserialization-error errors are different from other ones and still trigger disconnection, but that's more code. It would be much cleaner to treat all deserialization failures the same.

However, I don't think that weighs up against the "don't break userspace" philosophy: undeserializable messages are objectively not harmful to us, compared to the demands imposed on us by other (even honest) peers, so there is no reason to suddenly treat them all as disconnectable offenses.

-------------------------

edilmedeiros | 2026-12-02 23:57:05 UTC | #20

[quote="sipa, post:19, topic:216"]
I’d like for us to be able to take a principled stance and treat deserialization failure as a disconnectable offense.

[/quote]

Not opposing, I feel that deserialization errors are an indication of faulty or misbehaving peers, which are probably best to disconnect, but doesn't that contradict what you just said before, that messages that fail to deserialize are not inherently harmful?

[quote="sipa, post:19, topic:216"]
treat certain invalid transactions as deserialization-invalid rather than protocol-invalid, and thus result in ignoring the message rather than disconnecting. That seems like a weird direction, but it’s a logical consequence of how the code works now.

[/quote]

Thus it makes sense to be more aggressive with disconnecting. I have to think about this a bit more, such a change touches on what someone would define as consensus (serialization being a syntactic aspect of it).

Took a look at the PR, planning to help reviewing there, but it reminds me of the discussions of address relay others are engaging. If the node disconnects a peer because of a serialization exception, would probably be good to somehow consider that in the `IsTerrible` logic to also increase the chances of evicting it from the address manager, in a followup. Reading the reports in this thread makes me feel that deserialization errors are somewhat strongly related to crawlers and other clients that don't serve blocks and transactions as much (still want to test this thesis).

-------------------------

ajtowns | 2026-12-06 23:11:01 UTC | #21

[quote="sipa, post:19, topic:216"]
However, I don’t think that weighs up against the “don’t break userspace” philosophy: undeserializable messages are objectively not harmful to us, compared to the demands imposed on us by other (even honest) peers, so there is no reason to suddenly treat them all as disconnectable offenses.
[/quote]

What are the benefits of disconnecting? IMO the main one is that people writing/running broken software get a clearer signal that there's a problem (disconnects are more visible than "my tx didn't actually go anywhere after I sent it?"). Is it better for broken software to not work at all (disconnect leads to not seeing any blocks or txs, rather than just your txs failing to relay, eg), or to work partially? Probably depends -- at development time, better to always fail completely; if it's distributed to users, maybe better for it to work 90% or 50% of the time, rather than 0%?

Could consider a debug-level option `-disconnect-on-bad-msg` or so and encourage people to use that when testing their clients, but leave it defaulted to off. Otherwise, disconnecting as soon as something goes wrong on new features, while leaving old ones as tolerant as they've always been seems a reasonable compromise approach?

-------------------------

b10c | 2026-12-07 03:29:55 UTC | #22

[quote="ajtowns, post:21, topic:216"]
Could consider a debug-level option `-disconnect-on-bad-msg` or so and encourage people to use that when testing their clients, but leave it defaulted to off.
[/quote]

Probably good to have it on by default on regtest to trigger in our functional tests and others running their software in CI against regtest nodes. I think @pinheadmz has a project where he does this for some downstream software.

-------------------------

