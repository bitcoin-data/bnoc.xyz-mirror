# Monitoring and data for a post-quantum signature soft-fork in 2027

b10c | 2026-12-07 04:42:43 UTC | #1

What tooling, monitoring, data, and data collection should we have for helping and monitoring the efforts outlined in https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166? If and when there's a soft-fork, what should be covered there?

-------------------------

b10c | 2026-12-07 04:48:18 UTC | #2

random thoughts:

- Once a PQ signature soft-fork activates, we depending on the level of panic and urgency then, we might see many people move their coins. This will, probably, create a fee-market again and might cause more people to RBF their transactions. This might be a good point in time to test fee-estimators (cc @ismaelsadeeq) and to have some RBF data-collection or monitoring set up.
- It might be interesting to cover the activation of the soft-fork in a live stream again. This probably needs some special tooling.
- ...

-------------------------

m4ycon | 2026-12-08 02:31:15 UTC | #3

Nothing that isn't already covered by monitoring tools, but some metrics/ideas worth highlighting:

* Depending on how things are implemented, maybe the idea of using a **private** mempool to migrate coins becomes popular -- as revealing the public key in a public mempool could be dangerous.
  * And if it happens, our node's mempool wouldn't know about transactions that are confirmed that way. This would increase the rate at which nodes use `getblocktxn` in compact block relay to request for **missing** transactions.
  * This can be monitored through peer-observer's log-extractor ([here](https://github.com/peer-observer/peer-observer/pull/420)), although you can simply enable `debug=cmpctblock` on your node and get equivalent data.
* I guess that even on a "peaceful" PQ signature first activation, mempool would likely become full and evict a lot of txs.
  * Since Bitcoin Core v31, when that happens, mempool evicts the chunk with the worst feerate (relates to [cluster mempool](https://delvingbitcoin.org/t/introduction-to-cluster-linearization/1032)); and before that, it evicted the tx with the lowest descendant score (the higher of its own feerate and its feerate together with all its descendants), along with all its descendants. Both raise the minimum feerate to enter the mempool, which decays over time once blocks arrive.
  * It could be interesting to see metrics around that: mempool size; eviction reasons; cluster mempool is being useful in that situation; and for confirmed txs that we requested, if they were on our mempool at some point.
  * For most part of it, we have them in peer-observer, others could be seen in debug logs (e.g. `mempool`, `mempoolrej`). And around clusters, there's [Cluster Mempool Observer](https://github.com/m4ycon/cluster-mempool-observer) that I'm working on -- it persists in a SQL database every mempool's "movement" (including clusters), I'll probably keep it running/developing until then. That way we can have a history of what happened in mempool over time.

-------------------------

