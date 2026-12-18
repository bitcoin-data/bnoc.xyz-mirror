# Waves of (unreachable) addresses being gossiped

b10c | 2026-12-17 23:43:15 UTC | #1

I recently re-observed something I previously looked into in 2023. Every couple of hours, at seemingly random intervals and times, my peers (i.e. the whole network) starts sending a spike in addresses. When I looked into it in 2023, these were mostly "bad" (i.e. i couldn't connect to them). 

I re-observed this when looking at the rate of addresses my Bitcoin Core nodes announces to the peer-observer custom measurement client ([p2p-extractor](https://github.com/peer-observer/peer-observer/tree/master/extractors/p2p)). All of my nodes, which aren't connected to each other, spiked in addresses gossiped to the p2p-extractor (which is connected via a `-addnode` manual outbound connection).

The screenshot below shows two spikes I observed in the last 12 hours across all of my nodes. I haven't checked if these are still mostly "bad" addresses.
  
![image|690x245](upload://1JkQJwisnSz4PMJreheCuKwbpID.png)

I wonder what or who is causing these.

-------------------------

b10c | 2025-11-26 17:06:31 UTC | #2

These are two plots from March 2023 I did back then. On the y-axis is peer_id (higher id/newer connections are further up). On the x-axis is time. Red indicates a "bad" address (I can't connect to it) and green indicates a "good" address which I can connect to and do a version handshake.

![image|662x500](upload://rKSwDVPwfn7HSrQ919oxGLPwf9.jpeg)


![image|662x500](upload://7MRGra60SIROzlRsDDqTL1TkEdC.jpeg)
 

Both of these show that:
- all of our peers send us more addresses at (there's less white space to see)
- most of the addresses are "bad" (there's more red dots to see)
- during the spike, we get inbound connections at a higher rate and they are mostly short-lived and send us a few bad addresses (the red dots without any other addresses afterwards)


I've yet to check if the recent spikes still show the same behavior. I do have a fair bit of historical data on this though.

-------------------------

b10c | 2026-12-17 22:03:47 UTC | #3

I finally looked into this properly. The waves are a side effect of Bitcoin Core's stale-tip handling.

When a node hasn't seen a new block for 30 minutes, it considers its tip potentially stale and opens an extra outbound connection. Every node on the network does this at roughly the same time. Each new connection sends a self-announcement, and since nodes listen by default, nodes behind NAT or a firewall announce an unreachable address. There are more unreachable nodes than reachable nodes on the network. The result is a network-wide wave of mostly unreachable addresses after every long block interval. The extra-peer logic was added in [`ac7b37cd2b`](https://github.com/bitcoin/bitcoin/commit/ac7b37cd2b) ("Connect to an extra outbound peer if our tip is stale") and first shipped in v0.16.0, so the waves have probably been around since 2018:

- [`TipMayBeStale()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L1432-L1440) is true once the last tip update is older than `nPowTargetSpacing * 3`, which is 30 minutes, and no block is in flight.
- [`CheckForStaleTipAndEvictPeers()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L5680-L5700) runs every 45 seconds (`EXTRA_PEER_CHECK_INTERVAL`), but only tests for a stale tip every 10 minutes (`STALE_CHECK_INTERVAL`). If the tip is stale it logs "Potential stale tip detected, will try using extra outbound peer" and calls `SetTryNewOutboundPeer(true)`.
- [`ThreadOpenConnections()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net.cpp#L2786-L2804) then opens one additional full-relay outbound connection.
- At one of the next 45-second runs, [`EvictExtraOutboundPeers()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L5615-L5677) disconnects the outbound peer that least recently announced a block, provided it has been connected for more than 30 seconds. That is usually the new peer. It then calls `SetTryNewOutboundPeer(false)`, so there is no further extra peer until the next stale check 10 minutes later. So it is one short-lived extra connection per node about every 10 minutes while the tip stays stale.
- In [`MaybeSendAddr()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L5740-L5778), `m_next_local_addr_send` starts at zero, so a listening node sends its own address to every new address-relay peer right away.
- The receiving node [relays](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L6035-L6038) an address if its timestamp is less than 10 minutes old and the message has 10 or fewer addresses. [`RelayAddress()`](https://github.com/bitcoin/bitcoin/blob/4303f3b7f0775cdbbe77faddf142e1e44fa590ca/src/net_processing.cpp#L2517-L2541) forwards it to 2 peers, and picks the same peers for a given address for 24 hours.

My understanding is (but I have not verified this using network data/simulations) that a regular re-announcement goes to an existing peer, which forwards it to the same two peers as last time, and along a path of nodes that have already seen it. An announcement to a freshly chosen extra peer enters the network at a new place and travels along a different path. 


However, since reachable nodes announce their address to the network a lot more often than unreachable nodes[^1], their addresses are more likely to be already in a `m_addr_known` filters, which stops them from being relayed. 

https://github.com/bitcoin/bitcoin/blob/90895b370b047d7419a57ff192d76c65520173f3/src/net_processing.cpp#L345-L354

[^1]: Reachable nodes have a lot more address relaying peers than unreachable nodes. We self-announce to each peer once in 24h. Reachable nodes usually have about 100 (8 outbound full-relay and up to 94 inbound full-relay peers) while unreachable nodes have usually only 8 outbound full-relay peers. Additionally, reachable nodes self-announce to each new inbound connection they receive. Some of them might be addr-self-announcement [blackholes](https://github.com/bitcoin/bitcoin/pull/21528) (e.g. spies, monitoring, or crawlers), while others might be real outbound connections from other peers that will act as different entry points for address relay. Unreachable nodes don't receive inbound connections and thus don't have the opportunity to self-announce.

-------------------------

b10c | 2026-12-17 22:04:23 UTC | #4

### On 2025-11-26

Using the [block-arrival-times dataset](https://github.com/bitcoin-data/block-arrival-times), some of my node debug-logs, and some address relay recordings I had from 2025-11-26 (the day I posted https://bnoc.xyz/t/waves-of-bad-addresses-being-gossiped/61?u=b10c), we can clearly see the waves on that day. The two spikes in my screenshot are the ones at 10:00 and 13:00 UTC.

![Addresses gossiped per node per minute on 2025-11-26, with block intervals over 30 min shaded](upload://nHBOL3zwJ24ubrArHHoY1TEMco5.png)

| last block (UTC) | next block | interval | wave | wave duration |
|---|---|---|---|---|
| 01:19 | 01:58 | 39.7 min | 01:53 - 02:09 | 16 min |
| 02:29 | 02:57 | 28.3 min | - |  - |
| 09:25 | 10:04 | 38.5 min | 10:01 - 10:14 | 13 min |
| 12:20 | 13:09 | 49.5 min | 12:55 - 13:20 | 25 min |
| 17:33 | 18:06 | 33.0 min | 18:09 - 18:16 | 7 min |
| 18:54 | 19:25 | 30.9 min | 19:31 - 19:35 | 4 min |
| 22:46 | 23:16 | 30.2 min |  -  |  -  |

-------------------------

b10c | 2026-12-17 23:31:21 UTC | #5

### Over the last few years 

Grouping the addresses gossiped every minute by the time since the last block over the last few years:

![Address gossip rate by minutes since the last block](upload://jOliaFh5OSTKX7S7bPRSBTkbZKS.png)


When looking at the rate of address gossip relative to a 3-hour median, between the block being found and 30 minutes after it, there's mostly no change. The stale-tip detection timer runs every 10 minutes (`STALE_CHECK_INTERVAL`) based on node startup time. The detection are spread out over minute 30 until minute 40 after the block was found (since we only check every 10 minutes). After about 35 min, we can see an increase in addresses being gossiped. Address messages are sent on a 30-second average timer per peer, so the announcements need a few minutes to spread.


![Address rate around the block that ends a long interval](upload://lF6zi6FEBfRaOqJAdfnks6XuuTT.png)

The wave continues for 10 minutes after the next block and then stops. This is likely related to the 10-minute limit on the timestamp of relayed addresses.

-------------------------

b10c | 2026-12-17 23:36:39 UTC | #6


![Connection success to addresses during the wave](upload://a8xb6tOcjgNOGMXBN9N9mmPz0i8.png)

When doing connectivity checks of the addresses announced during the wave, most of them are unreachable. Addresses that accept a connection stay near 20 per minute. The addresses are spread over thousands of /16s, carry normal and current service flags.

![Block intervals of 30 minutes or more per day, by year|690x334](upload://mL1OCBP6reT3lNfRAIhs13x5eWv.png)


### How often does this happen?

With a mean block interval of `a = 10 min`, the time `T` to the next block is exponentially distributed. For `t = 30 min`:

```
x = t / a = 30 min / 10 min = 3
e^(−x) = e^(−3) ≈ 0.04979
P(T ≤ t) = 1 − e^(−x) = 1 − 0.04979 = 0.9502 (95.0%)
P(T > t) = e^(−x) = 0.04979 (4.98%)
```

In words: the next block arrives within 30 minutes 95.0% of the time. It takes longer about 1 time in 20 (4.98%).

With about 144 blocks per day, that gives `144 × e^(−3) ≈ 7.2` block intervals longer than 30 minutes per day.

![Block intervals of 30 minutes or more per day](upload://mL1OCBP6reT3lNfRAIhs13x5eWv.png)

-------------------------

b10c | 2026-12-17 23:37:33 UTC | #7

I've also seen about 200 smaller waves without a long block interval. They are shorter and weaker (median 5 minutes at 2x, compared to 11 minutes at 2.7x). Some of them recur around 03:00 UTC every night between late February and mid-June 2025. This remains an open question.

-------------------------

