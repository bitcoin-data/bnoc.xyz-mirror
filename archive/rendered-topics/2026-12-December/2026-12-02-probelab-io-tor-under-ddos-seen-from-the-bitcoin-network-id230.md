# ProbeLab.io: Tor under DDoS, seen from the Bitcoin Network

matthias | 2026-12-02 16:23:40 UTC | #1

Just found this article and thought it could be interesting to link it here:

> As of the 17th of October the ProbeLab team [collects metrics about the Bitcoin network](https://probelab.io/bitcoin/). The metrics comprise general [topology information](https://probelab.io/bitcoin/topology/) (e.g., where [nodes reside geographically](https://probelab.io/bitcoin/charts/peers-by-city-map/)) but also specific data about nodes like their [sync state](https://probelab.io/bitcoin/charts/btc-sync-state-avg/?chart_type=bar) and [feature adoption](https://probelab.io/bitcoin/charts/btc-features-avg/?chart_type=bar).
>
> On the 29th of October, Bitcoin nodes reachable as Tor onion services dropped by a third in our network data. Tor's own metrics show a large spike in relay clients over the same days which is apparently considered a [DDoS attack on the Tor network](https://forum.torproject.org/t/security-release-0-4-9-17/22454). Nodes on IPv4, IPv6 and I2P did not change.

https://probelab.io/blog/tor-under-ddos-seen-from-the-bitcoin-network/

-------------------------

stratospher | 2026-12-02 19:21:07 UTC | #2

nice! was meaning to post about this as well.

on peer.observer's tor/i2p only node - we saw ~7.5k onion addresses (about 45% of the Tor addresses in circulation) stop being advertised in the address gossip stream on 28 October, around 18:00 UTC.

Tor network [stopped accepting](https://github.com/Start9Labs/advisories/issues/247) Tor 0.4.8 and older that day, so I think that's why the nodes disappeared. The deprecation appears to have been temporarily [rolled back](https://forum.torproject.org/t/security-release-0-4-9-16/22372) on 4 November, and some of these nodes have reappeared since.

https://blog.torproject.org/sunsetting-tor-048/

-------------------------

