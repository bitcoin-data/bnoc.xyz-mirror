# Tx-Spy: /Metrika-Bitnodes:0.1/ on AWS

b10c | 2026-12-08 23:07:57 UTC | #1

Since 2026-05-07, clients with the user agent `/Metrika-Bitnodes:0.1/` connect to my listening nodes from Amazon EC2 addresses in `us-east-1` and `us-west-2`. This are likely modified instances of the open-source [Bitnodes crawler](https://github.com/ayeowch/bitnodes) with a changed user agent. Each of its three instances points dials every reachable node every 10 minutes and, next to that, keeps one long-lived connection open on which it asks for transaction relay, receives every `inv` and never requests anything.

### Summary

- Every `version` message has protocol version `70016`, no services, `0.0.0.0:0` (or `[::]:0`) as sender address and a fresh random nonce. It uses v1 transport only and sends `sendaddrv2`.
- There are two kinds of connection modes, which match the two processes of Bitnodes (`crawl.py` and `ping.py`):
  - Crawl-mode handshakes with `txrelay=0` and a fixed [`blocks=923118`](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/protocol.py#L182). One per source address every ~600 seconds. They last one to four seconds. About one in twenty sends a `getaddr`, the others close right after the handshake.
  - Listening-mode handshakes with `txrelay=1` and stays connected. It send a `ping` every 10 minutes and answer ours. Nothing else is ever sent. We announce transactions over these connections.
- A node reachable over IPv4 has three connections from them at almost all times, a node reachable over IPv4 and IPv6 has five.
- It comes from three places: two in `us-east-1` and, since 2026-10-16, one in `us-west-2`. The IPv4 addresses are normal EC2 public addresses and change often, some after an hour, some after two weeks. The IPv6 addresses change too, but all of them are in five `/64` subnets.
- I have only seen it on IPv4 and IPv6. On of my nodes that is only reachable over Tor, I2P and CJDNS has never had a `/Metrika-Bitnodes` peer.

### Connection behavior

In crawl-mode:

| Time | Message |
|---|---|
| 0 ms | TCP connection opens |
| ~5 ms | `version` arrives: `/Metrika-Bitnodes:0.1/`, `70016`, services `0`, `blocks=923118`, `txrelay=0` |
| | we answer with `version`, `wtxidrelay`, `sendaddrv2`, `verack` |
| ~1020 ms | `sendaddrv2` and `verack` arrive together |
| up to ~2.7 s later | in 4.7% of the dials: `getaddr`, then a `pong` for our ping |
| ~1.7 s (median) | the peer closes the connection |

The one-second pause before the `verack` is a [`gevent.sleep(1)`](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/protocol.py#L1022) in the handshake code of Bitnodes. Height `923118` is the [hardcoded default](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/protocol.py#L182) in its `protocol.py`. Upstream changed that constant to `923118` on [2025-11-11](https://github.com/ayeowch/bitnodes/commit/9bd5691e97ed7dfefeff45431ea02390996f2820), so this deployment runs code from after that date, and it runs it without the Bitnodes export step that would otherwise keep the advertised height current.

The dial interval per source address and destination is 600 to 620 seconds in 85% of all cases, which is the default [`snapshot_delay = 600`](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/conf/crawl.conf.default#L71). A `getaddr` follows only every 1.7 to 5.2 hours per destination (median 3.5 hours). Bitnodes caches the `addr` response of a node for a random one to six hours ([`addr_ttl`](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/conf/crawl.conf.default#L77), used in [`get_cached_peers`](https://github.com/ayeowch/bitnodes/blob/036dc5cfe9f4ea1975830dcd44de3aa7e6367896/crawl.py#L157-L185)) and skips the `getaddr` while the cache is valid. So most of the dials only check that the node is still there.

On Bitcoin Core nodes with full inbound slots, many of these dials don't survive the one-second pause. On one of my nodes, 282 of 1239 crawl dials on 2026-11-25 were closed with `selected inbound connection for eviction`, and only 667 completed the handshake. The crawler just comes back ten minutes later.

### Listening-mode

Every source address also opens a second connection, usually within a minute of its first crawl dial and sometimes before it. This one has `txrelay=1`, and `blocks` is either `0` or a height my node announced in an earlier crawl dial. It then stays open:

- It sends a `ping` about 70 seconds after connecting and then one every 600 seconds. It answers our pings.
- It receives our `sendcmpct`, `feefilter` and all `inv` messages, and sends no `feefilter` itself, so it gets every transaction announcement.
- It does not ask for transactions with a `getdata`.
- When a session ends, a new one usually follows within about ten minutes.

This is what Bitnodes does by default (`relay = 1` in `ping.conf.default`, described there as "Set to 1 to receive all txs"). Upstream uses these sessions to measure latency and to record which node announced a block first. It's unclear what the `/Metrika-Bitnodes:0.1/` operator stores. With three connections to every reachable node, they can learn when each node first announces each transaction, which is the data needed to estimate where a transaction entered the network.

### Timeline

| Date | What changed |
|---|---|
| 2026-05-07 | First connections, 13:50 to 15:00 UTC, from a single address, `35.174.230.74`. Both connection kinds from the start. |
| 2026-05-08 | Second run from the same address, about ten hours. Nothing on 2026-05-09 and 2026-05-10. |
| 2026-05-11 | Back at around 8:00 UTC and present ever since. A second `us-east-1` address joins at about 15:00. |
| 2026-05-16 | IPv6 starts, from both `us-east-1` instances. |
| 2026-10-16 | Third instance, in `us-west-2`, IPv4 only. |
| 2026-12-02 | The `us-west-2` instance starts using IPv6. |

### Address rotation

Between 2026-10-25 and 2026-12-01 the three instances went through 42 IPv4 addresses.

- When an address disappears, its replacement shows up one to four minutes later, every time. The IPv6 address of the same vantage point changes in the same minute. That might be an EC2 instance being replaced by a new one without a fixed address.
- An address lasts between 20 minutes and 16 days, half of them less than 18 hours. The long-lived ones are usually preceded by a series of short ones: on 2026-11-24 the `us-west-2` vantage point went through six addresses in eight hours before one stayed for a week.
- Several times all vantage points were replaced together: within 15 minutes on 2026-10-26, within 45 minutes on 2026-11-23 and within 5 minutes on 2026-11-24. All of the changes in these five weeks happened Monday to Friday.
- Nothing in the handshake changes across a rotation: same user agent, same height, same message order and timing. Upstream Bitnodes has had no commit since 2026-01-02, so there was no upstream update to pick up either.

So the rotations look like redeployments.

### Addresses

IPv6, all addresses seen so far are in these five subnets:

- `2600:1f18:3aea:7000::/64` (EC2 `us-east-1`, AS14618), since 2026-05-16
- `2600:1f18:6418:9603::/64` (EC2 `us-east-1`, AS14618), 2026-05-16 to 2026-07-22
- `2600:1f18:6418:9600::/64` (EC2 `us-east-1`, AS14618), on four days between 2026-05-30 and 2026-07-08
- `2600:1f18:6418:9607::/64` (EC2 `us-east-1`, AS14618), since 2026-07-23
- `2600:1f13:787:c700::/64` (EC2 `us-west-2`, AS16509), since 2026-12-02

IPv4 addresses in use on 2026-12-08:

- `44.201.114.213` (`us-east-1`), since 2026-11-24
- `54.196.42.51` (`us-east-1`), since 2026-12-03
- `44.255.176.95` (`us-west-2`), since 2026-12-04

I'll add the full list of 50 IPv4 addresses with first and last seen dates is in the network-entities repo. The old ones are regular EC2 addresses and have likely been handed to other AWS customers since, so we can't ban them.

-------------------------

b10c | 2026-12-08 23:31:27 UTC | #2

This is speculation:

The name matches [Metrika](https://www.metrika.co) (Metrika Inc, Boston/Cambridge MA), a company that sells risk monitoring for digital assets to financial institutions.

What speaks for it:

- In an [engineering post from 2026-10-27](https://www.metrika.co/blog/from-block-to-board-an-engineers-guide) they list their data sources, among them "peer-to-peer crawlers that discover nodes and fingerprint the client software they run". The post doesn't say on which networks.
- They publish numbers that need such a crawl, e.g. the share of Ethereum nodes per cloud provider ("just 14% hosted by Amazon") in their [post on the AWS outage of October 2025](https://www.metrika.co/blog/post-mortem-aws-outage-10-2025).
- Their own services (`risk.metrika.co`, `api.metrika.co`) are hosted in EC2 `us-east-1`, where two of the three instances are. That is weak: a large share of everything is hosted there.


What speaks against it, or is missing:

- None of their blog posts or press releases says they monitor the Bitcoin P2P network. The networks they name for their indicators are Ethereum, BNB, Base, Solana and Polygon.
- Their GitHub organization, [Metrika-Inc](https://github.com/Metrika-Inc), has no public Bitnodes fork and no Bitcoin crawler.
- "Metrika" means "metrics" in several languages, so somebody else could have picked the name.
- All addresses are regular EC2 addresses, which say nothing about who rents them.

-------------------------

b10c | 2026-12-08 23:42:31 UTC | #3

Tracked as https://bitcoin-noc.github.io/network-entities/metrika-bitnodes/

-------------------------

turtus | 2027-01-02 00:23:08 UTC | #4

I noticed a new IPv4 address for the entity: 3.90.230.55

-------------------------

