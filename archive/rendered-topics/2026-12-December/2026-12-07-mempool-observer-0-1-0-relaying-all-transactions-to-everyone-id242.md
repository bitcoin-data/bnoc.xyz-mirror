# /mempool-observer:0.1.0/ relaying all transactions to everyone

b10c | 2026-12-08 00:00:27 UTC | #1

Since 2026-10-29, a client with the user agent `/mempool-observer:0.1.0/` has been connecting from `89.222.180.199` (AS50668, Dialog-K LLC, RU) to every one of my nodes that accepts inbound IPv4 connections. It opens thousands of connections a day across them. Almost all of them end within seconds: either my node evicts them, or the client stops responding and the connection times out. About one in a thousand survives, and on those it relays transactions in both directions and is often among the first peers to announce a transaction. It looks like a mempool monitor that tries to hold one connection to every reachable node and mostly fails to keep it.

### Summary

- It announces protocol version `70016`, services `NETWORK|BLOOM|WITNESS`, `blocks=0`, `txrelay=1`, and `us=` set to the address it dialled. v1 transport only.
-  It never sends `wtxidrelay`, `sendaddrv2`, `sendcmpct`, `feefilter`, `getheaders`, `headers` or `addr`, and never requests a block.
- After `verack` it sends a `getaddr` which are then followed by `inv`s.
- I sampled about 70k connections to my nodes. About 23% never sent a `version` and most are dropped by the 60-second handshake timeout. Many are evicted.
- Most connections that aren't evicted die. The client stops sending after a few seconds, sends no FIN or RST, and the connection ends with a TCP timeout about 1000 seconds later. About 7.8k connections ended this way, and on two nodes that weren't evicting it was 98.6% and 98.9%. The client reconnects without waiting for the timeout.
- Every `inv` it sends carries exactly one transaction with txid (not wtxid) in the inv. It announced 94% to 99% of the transactions my nodes accepted in those windows.
- It requests a few percent of the transactions my nodes announce, always with `MSG_TX` and never `MSG_WITNESS_TX`, although it signals `NODE_WITNESS`.
- It serves transactions when asked: 11218 `tx` and 206 `notfound` for 11549 requests on one connection. However, only 0.8% to 2.2% of the transactions it served were accepted, against 24% to 89% for Bitcoin Core inbound peers on the same nodes. The rejections include `txn-same-nonwitness-data-in-mempool` and witness script failures such as an empty witness. It looks like it serves transactions without their witness.
- It doesn't validate what it relays. Besides non-final and non-standard transactions, on 2026-12-05 it served one node transaction that failed with `mandatory-script-verify-flag-failed`. The node marked it as misbehaving, disconnected it and dropped its next 55 connection attempts that day as discouraged.
- It doesn't apply my `feefilter`: on one connection 6.3% of the transactions it served were rejected with `min relay fee not met`. 
- It does honor `txrelay=0`: on a 6.1-day connection to a blocks-only node it sent no `inv` at all, only `ping` and `pong`.
- In 17% to 27% of accepted transactions, it was the first one to tell us about them.
-  It doesn't seem to delay announcements the way Bitcoin Core does, which accounts for part of this.
- On a node where I log the `version` nonce, the nonce is the same on every connection to a given address for four weeks, and different for another address.
- Source ports are 32768 to 60998 and all even on the sampled days.

A typical connection that times out, 2026-11-08 UTC.

| Time | Event |
|---|---|
| 08:19:41.052 | TCP connection opens. `version` arrives. |
| 08:19:41.212 | `verack` arrives. |
| 08:19:41.373 | `getaddr` arrives. |
| 08:19:41.542 | `pong` arrives, 330 ms after my `ping`. |
| 08:19:41.619 | First `inv`. |
| 08:19:47.076 | 18th `inv`. Nothing arrives after this. |
| 08:21:41.213 | My `ping`. Not answered. |
| 08:35:50.955 | Connection ends on my side with a TCP timeout.

-------------------------

b10c | 2026-12-08 00:12:45 UTC | #2

A few points:

- the `/mempool-observer:0.1.0/` user agent is unrelated to my https://github.com/0xb10c/memo project
- It feels to me that by connecting to everybody, mass-announcing, and mass-relaying transactions to everybody, this client is overloaded on it's bandwidth and can't keep up with all TCP connections. That's why many time out.
- Something like this might help against transaction announcement spies like [LinkingLion](https://bnoc.xyz/t/linkinglion-an-entity-linking-bitcoin-transactions-to-ips/12). New transactions might spread out through the network faster. The KIT DSN dashboard for this is sadly mostly broken for the last month.

-------------------------

b10c | 2026-12-08 05:09:56 UTC | #3

Tracked on [bitcoin-noc.github.io/network-entities/mempool-observer/](https://bitcoin-noc.github.io/network-entities/mempool-observer/)

-------------------------

matthias | 2026-12-08 09:14:51 UTC | #4

[quote="b10c, post:2, topic:242"]
* The KIT DSN dashboard for this is sadly mostly broken for the last month.

[/quote]

I'm working on it. Hope to have it fixed by the end of the week.

-------------------------

