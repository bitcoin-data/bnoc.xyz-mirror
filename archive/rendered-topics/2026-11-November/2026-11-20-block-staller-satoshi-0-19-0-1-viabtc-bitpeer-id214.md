# Block staller /Satoshi:0.19.0.1/ (ViaBTC bitpeer)

stratospher | 2026-12-09 05:50:12 UTC | #1

`3.72.130.203` announces new blocks to peer-observer node `frank` (`blocksonly=1` which means no mempool/compact block) and then never sends them. Node `frank` disconnects this peer but it reconnects back in 60 seconds.

- on 2026-11-10: it was 6/135 blocks which `3.72.130.203` announced first and stalled
- on 2026-11-19: it grew to 95 out of 162 blocks which stalled 

So seeing logs like `Timeout downloading block 976505, disconnecting peer=883` much more frequently now. Depending on how much stalling happened - `frank` can be few blocks behind the tip compared to other nodes.

- on 2026-11-19: 62% of the time `frank` was at chain tip, 24% of the time was 1 block behind, 11% of the time was 2 blocks behind and 4% of the time was 3-4 blocks behind.

The clients version message says `/Satoshi:0.19.0.1/`, protocol 70015, blocks=0, us=0.0.0.0:0, txrelay=0, AS16509 (Amazon)

-------------------------

b10c | 2026-11-21 16:27:28 UTC | #2

This are ViaBTC's `bitpeer` connections. I have some notes I still want to write up for this, but it's the same peers in https://b10c.me/blog/012-viabtc-spv-vulnerability-disclosure/. These also caused us to notice this https://bitcoincore.org/en/2024/11/05/cb-stall-hindering-propagation/.

Last time I checked they were announcing the `WITNESS` service flag, so we'd ask for witness `getdata`, but they don't handle witness `getdata` at all. They only handle type `2`, which is `MSG_BLOCK` and not `MSG_WITNESS_BLOCK` we'd expect them to send.

https://github.com/bitcoin/bitcoin/blob/442b152c8b012e03720de9004d8f1ae422fa4d17/src/protocol.h#L500-L505

https://github.com/viabtc/viabtc_mining_server/blob/4891c9ccbadc773919cbb3a53beca1b610fb6543/bitpeer/bp_peer.c#L609-L611

There's a similar problem with them mentioned in https://b10c.me/observations/10-viabtc-blocks-without-witness-data/.

-------------------------

b10c | 2026-11-21 16:31:09 UTC | #3

These might be a good candidate to track in [https://github.com/bitcoin-noc/network-entities](https://github.com/bitcoin-noc/network-entities) until they improve their client. I've told them about this more than 2 years ago.

-------------------------

b10c | 2026-12-07 05:19:20 UTC | #4

On 2026-12-03, at around 16:30 UTC, 82 of my peer-observer node ´frank´'s ~150 inbound peers disconnected within about one second. They closed the connection to frank because its tip had been stale for more than 22 minutes (this is normal Bitcoin Core behavior). The stall started with the `/Satoshi:0.19.0.1/` peer from this thread and was extended by a second, unrelated peer that also didn't deliver the block.

### Summary

- frank runs `blocksonly=1`, so it receives no compact blocks and requests each new block in full from the first peer that announces the header.
- `3.72.130.203` was the first to announce the header for 62 of 132 blocks on Dec 3. 73 blocks that day took more than 30 s from header to tip, most of them the full 10-minute block download timeout.
- A single stall is 10 minutes. On 2026-12-03, the retry choose a second peer for block 978641 that didn't deliver the block either, so frank was stuck at 978640 for more than 25 min while my other nodes had advanced by three blocks.
- Bitcoin Core evicts an outbound peer whose chain has less work than its own tip: after 20 minutes it sends a `getheaders`, and 2 minutes later it disconnects. frank's inbound peers are other nodes' outbound connections, so they all hit that limit at the same time.

### Timeline

All times UTC, 2026-12-03, from frank's `debug.log`.

| Time | Event |
|---|---|
| 15:47:40 | `3.72.130.203` connects (inbound, `/Satoshi:0.19.0.1/`, `blocks=0`). |
| 16:07:30 | Block 978641 is mined (header timestamp). frank's tip is 978640. |
| 16:07:52 | frank sees the 978641 header first from `3.72.130.203` and sends it a `getdata`. Dozens of other peers announce the same header within the next 350 ms, including an outbound peer 1 ms later. |
| 16:17:52 | `Timeout downloading block`. frank disconnects `3.72.130.203` and re-requests 978641 from an inbound Bitcoin Core 32.1.0 peer on a Tor exit. That peer sends nothing at all from here on. |
| 16:22:28 | `3.72.130.203` has reconnected and is first to announce 978642. frank requests it from that peer. It stalls as well. |
| 16:27:40 | 978643 is announced by an outbound peer and delivered within a second. frank can't connect it; the tip is still 978640. |
| 16:27:53 | 82 inbound peers send frank a `getheaders`, 20 minutes after 978641. |
| 16:29:54 | The same 82 peers close their connections. Inbound drops from ~150 to ~70. |
| 16:32:52 | Timeout on the Tor-exit peer after 15 minutes. frank requests 978641 from a third peer. |
| 16:32:59 | 978641 arrives after 7 seconds. |
| 16:33:02 | Timeout on `3.72.130.203` for 978642. Another peer delivers it at 16:33:09. |
| 16:33:12 | Tip reaches 978643. |
| 18:00 | `getpeerinfo` snapshot: 74 inbound peers (148 at 12:00). |
| Dec 4 00:00 | `getpeerinfo` snapshot: 102 inbound peers. |


Both peers behaved slightly different during the stall:

| | `/Satoshi:0.19.0.1/` | Tor-exit peer |
|---|---|---|
| Answered pings after the `getdata` | yes, all 5 | no |
| Sent other messages | `getaddr` every 2 minutes | nothing |
| Timeout | 10 min | 15 min |

So the first one ignores the `getdata` but is otherwise responsive, which fits the explanation above that bitpeer doesn't handle `MSG_WITNESS_BLOCK`. The second looks like a dead connection.

The fix for [CVE-2024-52922](https://bitcoincore.org/en/2024/11/05/cb-stall-hindering-propagation/) ([#27626](https://github.com/bitcoin/bitcoin/pull/27626)) lets a block be in flight from up to 3 peers, one of which has to be outbound. But the extra requests are only triggered by an unsolicited `cmpctblock` from a high-bandwidth peer. A blocks-only node never gets those, so it is still limited to one peer and a 10-minute timeout per block.


Bitcoin Core should probably also request from more peers after a short delay. If a block at the tip has been in flight for 10s to 30s, send a `getdata` to another peer that announced the header. Keep the same slot rules as #27626 (max 3, at least one outbound) and leave the first request open. Healthy peers should send us the block in less than 10s, so this would rarely cause a redundant download. Here it would have fetched 978641 about 30 s after the header instead of 25 minutes.

-------------------------

mzumsande | 2026-12-07 11:02:03 UTC | #5

I think that this old PR of me would also fix the -blocksonly case: 

https://github.com/bitcoin/bitcoin/pull/29664

However, the tradeoff of adding more blocks to download in parallel is that low-bandwidth nodes might not be able to sync anymore with the change. For some more discussion on that, see https://github.com/bitcoin/bitcoin/issues/33687

-------------------------

b10c | 2026-12-08 05:11:20 UTC | #6

Tracking in [bitcoin-noc.github.io/network-entities/viabtc-bitpeer/](https://bitcoin-noc.github.io/network-entities/viabtc-bitpeer/)

-------------------------

