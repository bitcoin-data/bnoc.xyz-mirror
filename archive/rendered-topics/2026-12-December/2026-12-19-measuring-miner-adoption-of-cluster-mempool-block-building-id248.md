# Measuring miner adoption of cluster mempool block building

ismaelsadeeq | 2026-12-19 14:09:52 UTC | #1

Issue #36989 (https://github.com/bitcoin/bitcoin/issues/36989) reports that the linearization Bitcoin Core's mini miner used for fee bumping by the bitcoin core wallet diverges from the cluster mempool linearization. The mini miner still uses ancestor-set linearization.

As noted in the issue (https://github.com/bitcoin/bitcoin/issues/36989#issuecomment-7304425147), before switching the wallet to cluster-aware fee bumping we should check whether miners have actually upgraded to cluster mempool. If most hashrate still builds templates with ancestor-set scoring, miners may not value a cluster the way the wallet does.

I'm planning to run this analysis, but first I'd like to know: has anyone already done it, or something similar?

-------------------------

b10c | 2026-12-20 00:29:05 UTC | #2

I think that's a good idea. I don't know about anyone looking into this. miningpool.observer might be close, but I haven't been checking it actively in a while.

-------------------------

sorukumar | 2026-12-21 17:34:51 UTC | #3

I'm building an automated set up for bitcoin metrics, and here is what i see. 

Chain-side ordering ballpark only (my node recording mempool data isn't on v31+ yet, so no mempool-vs-block check).

Method:

* Grab 3-14 tx clusters with multiple children in confirmed blocks where the top chunk feerate beats the best ancestor-set feerate by >15% and >=0.5 sat/vB.
* Check standalone tx feerates right before and after: v31+ places the cluster at the chunk feerate, <v31 drops it down to the ancestor-set feerate.
* Sanity check: Mar 2026 (`940,000-942,993`, pre-v31) = 0/1,287 pure chunk blocks (5 mixed). Example: block [980,003](https://mempool.space/block/00000000000000000001bbfe2b63879213de693f0b2c15a4bfa3adcbf8f497cf) (txs 2751-2754, parent [`41e397a1...`](https://mempool.space/tx/41e397a1979e37b8ea7844bf127f3d0319b02bf5816375cd1251cd1a9c639767)), best ancestor-set 1.423 vs 4-tx chunk 2.120 sat/vB, sits directly between 2.124 and 2.119 sat/vB standalone txs.

Blocks `978,256-980,866` (Dec 1-20 UTC; 2,611 blocks, 1,013 checked, 0 mixed): \~59-60% hashrate chunk-ordered vs \~40-41% ancestor-set (was \~33% in Oct before Foundry rolled out early Nov).

|Pool|Blocks|Decisive (Chunk / Anc)|Chunk %|
|---|---|---|---|
|Foundry USA|614|249 / 0|100%|
|AntPool|565|0 / 201|0%|
|F2Pool|392|163 / 0|100%|
|ViaBTC|247|76 / 18|81%|
|SpiderPool|240|85 / 0|100%|
|MARA Pool|160|17 / 50|25%|
|Luxor|137|0 / 56|0%|
|SECPOOL|107|0 / 43|0%|
|OCEAN|80|16 / 11|59%|
|Braiins Pool|39|0 / 17|0%|

Other 30 blocks: smaller pools/unknown (labels: [`mining-pools-data`](https://github.com/bitcoindatalabs/mining-pools-data), 99.6% attributed). For comparison, \~51-54% of public listening nodes announce Core 31.x/32.x (KIT / bitnod.es, Dec 19, excluding large hosting fleets).

Will wait for your detailed analysis to see how my numbers hold up.

-------------------------

m4ycon | 2026-12-22 00:12:28 UTC | #4

It doesn't answer this question exactly, but maybe it could help: I've been working on [Cluster Mempool Observer](https://github.com/m4ycon/cluster-mempool-observer) (CMO) as part of [0xB10C/project-ideas#15](https://github.com/0xB10C/project-ideas/issues/15), it acts like a "mempool recorder", so every movement related to transactions going in/out mempool is persisted at a SQL database -- including a snapshot of every cluster and its chunks. I wasn't getting a good correctness rate over time (an exact match between my database and the node's mempool), until last week. I calculate this correctness comparing [getmempoolfeeratediagram](https://github.com/bitcoin/bitcoin/blob/v31.0/src/rpc/mempool.cpp#L609) response to my database's chunks, as a proof that the data is correct. After some upgrades it got really good, it is 100% most of the time!

I don't know if you're planning to use past data or start collecting from now on. If from now on, I think CMO is a great ally to get this data and verify if miners are using cluster mempool. Also, I'd be happy to share data from my [running app](https://cluster-mempool-observer.m4ycon.com/) -- the more precise data is since 2026-12-18.

-------------------------

