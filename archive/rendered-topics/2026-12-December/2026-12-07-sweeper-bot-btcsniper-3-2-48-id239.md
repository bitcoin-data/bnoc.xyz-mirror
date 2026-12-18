# Sweeper bot /BTCSniper:3.2.48/

b10c | 2026-12-07 05:34:26 UTC | #1

Since 2026-12-01, one of my peer-observer nodes has an inbound peer with the user agent `/BTCSniper:3.2.48/`, from `110.185.190.28` (AS4134, CHINANET Backbone). It never requests anything from us. It waits for certain transactions to enter the mempool and then pushes a spend of that transaction to my node within one to two seconds, followed by a fee bump. It looks like a sweeper bot for compromised keys that is racing at least two other bots.

### Summary

- The peer announces `/BTCSniper:3.2.48/`, protocol version `70015`, no services, `blocks=0`, `us=[::]:0` and `txrelay=1`. It uses v1 transport and sends no `wtxidrelay`, `sendaddrv2`, `getaddr`, `inv` or `getdata`. The only messages it ever sends after the handshake are `pong` and `tx`.
- It tires to get an inbound slot. My node saw 4664 connections between Dec 1 and Dec 3, about one per second during a burst, and 4591 of them were closed with `selected inbound connection for eviction`. Once a connection survives, it keeps it for hours and reconnects within seconds when it drops.
- It sends unsolicited `tx` messages that spend an output of a transaction that was broadcast one or two seconds earlier.
- It bids on a fixed schedule: first 1 sat/vB, and two to three seconds later a replacement paying exactly 706 sat. It never bids higher. It then re-sends both transactions every ~1.6 seconds until the next block, even after both have been outbid: 372 `tx` messages on Dec 1 and 970 on Dec 3.
- The same user agent connects from `129.158.218.178` (AS31898, Oracle), `175.152.82.34` (AS4837, CHINA Unicum), `175.152.81.27` and `172.239.170.243`. The first sighting was `/BTCSniper:3.2.47/` from `172.239.170.243` on 2026-11-25. `129.158.218.178:8333` is also a reachable `/Satoshi:28.0.0/` node.

### Timeline

All times are UTC on 2026-12-03 and taken from the `debug.log` of the node

| Time | Event |
|---|---|
| 08:25:53 | Transaction `78e370e6…` is accepted on another node `node2`, about two seconds before any of my other nodes see it. |
| 08:25:54 | `/BTCSniper:3.2.48/` sends `a2d62952…` (192 sat, 189 vB) to `node1`. It is rejected with `bad-txns-inputs-missingorspent` and stored as an orphan. |
| 08:25:55 | First `inv` for the transaction `78e370e6…` arrives on `node1`. |
| 08:25:56 | The transaction `78e370e6…` is accepted and the orphan is accepted with it. |
| 08:25:59 | The peer replaces its own spend with `1f51a37b…` (706 sat, 188 vB). |
| 08:27:01 | A second transaction, `13d7866b…`, is accepted on `node2`. |
| 08:27:03 | The peer sends `47777371…` (110 sat, 110 vB). Again an orphan on `node1`. On seven of my other nodes it is rejected because a higher bid is already in the mempool. |
| 08:27:06 | The peer bumps to `b4db95b8…` (706 sat, 110 vB). |
| 08:27:10 | `b4db95b8…` is replaced by `97d775e2…` (1000 sat, 94 vB) from a different bot. |
| 08:25 – 09:04 | The peer keeps re-sending its transactions every ~1.6 seconds, including on every reconnect. |
| 09:03:57 | Block `978598` arrives. `1f51a37b…` is removed with `reason=conflict`. |

-------------------------

b10c | 2026-12-08 05:12:11 UTC | #2

tracked in [bitcoin-noc.github.io/network-entities/btcsniper/](https://bitcoin-noc.github.io/network-entities/btcsniper/)

-------------------------

