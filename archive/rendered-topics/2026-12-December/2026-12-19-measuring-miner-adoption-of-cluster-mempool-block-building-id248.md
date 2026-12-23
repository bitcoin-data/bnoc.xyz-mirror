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

ismaelsadeeq | 2026-12-22 14:08:40 UTC | #5


Thanks @b10c, @sorukumar and @m4ycon. I ran the analysis over every mainnet block from 2026-04-01 to 2026-12-22 (blocks 943,130 to 981,151). Full write-up: [reports/cluster-mempool-adoption.md](https://github.com/ismaelsadeeq/cluster-mempool-adoption/blob/master/reports/cluster-mempool-adoption.md). The scan code, both models and their tests are in [scan/](https://github.com/ismaelsadeeq/cluster-mempool-adoption/tree/master/scan).

About 61% of recent blocks are most likely using cluster mempool for block building.

| Window | Blocks | Cluster mempool share |
|---|---|---|
| Last 1,008 blocks (980,143 to 981,151) | 1,008 | 61.5% (±3.0 pp) |
| Current difficulty period (979,776 to 981,151) | 1,371 | 61.6% (±2.6 pp) |
| Last 2,016 blocks (979,128 to 981,151) | 2,016 | 60.7% (±2.1 pp) |

![adoption|690x402](upload://9AgH0Y8kqftrqFswiBLkhvZBISv.gif)

The share per difficulty period since April, ending with the current one. The ± is the 95% interval from mining luck alone. Within one difficulty period every block needs the same expected work, so block share estimates hashrate share.

In the last 2,016 blocks, every conclusive block from Foundry USA (501), F2Pool (279) and SpiderPool (199) is ordered like cluster mempool, and none from AntPool (424), Luxor (108), SECPOOL (84) or Braiins Pool (36). ViaBTC (149 of 186), MARA Pool (54 of 112; 90.6% since Dec 18) and OCEAN (29 of 57) are mixed.

![pools|690x402](upload://c33P8YaES07cXCFHbvuuzWLD9fy.gif)

Each pool's share of those blocks, and how many of its conclusive blocks are ordered like cluster mempool.

### Method

Same idea as @sorukumar's, applied to every transaction pair rather than to selected clusters. It rests on two heuristics.

**Scores.** The two builders score a transaction with unconfirmed parents differently: by its ancestor-set score, or by its chunk feerate.

![two_scores|690x402](upload://eUABKWhcQ3FKB4Z77r4ifFTVp7z.gif)

One cluster from block 980,003 (your example): 1.423 sat/vB as an ancestor set, 2.120 sat/vB as a chunk.

**Positioning.** Where a block puts that cluster shows which score its builder used.

![placement|690x402](upload://psfE32dQnorz5fAcwsef5xF21iu.gif)

Two blocks three apart. Foundry put the cluster in 980,003 between standalone transactions at 2.1239 and 2.1191, at its chunk feerate. AntPool put a cluster in 980,000 between 3.2877 and 3.2834, at its ancestor-set score of 3.2837 (its chunk feerate is 4.0082).
The neighbours are only an illustration; the scan compares whole orders:

1. For each block, recompute both builders' full orders from the block's own transactions, fees and sigops: `node::GetChunks` for cluster mempool, and v30.0's `addPackageTxs` + `SortForBlock` for the ancestor-set builder. Both models match the real `BlockAssembler` of v30.0, v31.0 and v32.1 on 555 of 555 test cases, and two live master `getblocktemplate` results exactly.
2. Take every pair of transactions the two orders put the other way round. The mined order decides each pair, so each pair is a vote. The median block has ~235,000 such pairs; blocks with fewer than 100 are labelled inconclusive (52 of 37,895).
3. Remove transactions out of place under both orders and stop their clusters from voting.

The labels are heuristic: the scores come from models of each builder, and a label says a block is *ordered like* one builder, not which software the miner ran.

### Transactions out of place under both builders

7,971 of 37,895 blocks (21.0%) have at least one transaction out of place under both builders; 44,322 such transactions in all (0.026%). Some recent ones:

| Block | Pool | Mined at | Both models put it at | Feerate |
|---|---|---|---|---|
| 981,145 | F2Pool | 1 | 3,781 (last) | 0.000 sat/vB |
| 981,103 | AntPool | 3 | 2,889 (last) | 0.497 sat/vB |
| 981,105 | AntPool | 34 | 3,523 (last) | 1.000 sat/vB |
| 981,132 | Foundry USA | 116 | 2,668 | 3.150 sat/vB |

In 981,132 both models put that parent's child right after it, at 2,669, but it was mined at 1,031, far from either model. When one member of a cluster is out of place, the scan stops the whole cluster from voting, not just that transaction. The examples come from both cluster mempool and ancestor-set pools.

### Comparison with @sorukumar's numbers

Over the same range (978,256 to 980,866), I get 59.3% (±1.9 pp) of 2,601 conclusive blocks, against your ~59 to 60% on 1,013 decisive blocks. Your example, block 980,003, is the one in my write-up too (1.4232 vs 2.1198, between 2.1239 and 2.1191).

| Pool | Blocks | Chunk / Anc (mine) | Chunk % (mine) | Chunk % (yours) |
|---|---|---|---|---|
| Foundry USA | 614 | 614 / 0 | 100% | 100% |
| AntPool | 565 | 0 / 561 | 0% | 0% |
| F2Pool | 392 | 391 / 0 | 100% | 100% |
| SpiderPool | 240 | 238 / 0 | 100% | 100% |
| ViaBTC | 238 | 194 / 44 | 81.5% | 81% |
| MARA Pool | 160 | 48 / 112 | 30.0% | 25% |
| Luxor | 137 | 0 / 137 | 0% | 0% |
| SECPOOL | 107 | 0 / 107 | 0% | 0% |
| OCEAN | 80 | 43 / 37 | 53.8% | 59% |
| Braiins Pool | 39 | 0 / 39 | 0% | 0% |

Pool block counts match except ViaBTC (238 vs 247). I have 15 Unknown blocks in this window (none tagged ViaBTC; 3 have UUID tags and a few carry tags not in pools-v2.json), so the 9-block difference is likely pool attribution.

![monthly|690x402](upload://vK3iG7NpVDKODUx4b8aDJk09x5Y.gif)

Each pool's share month by month since the release: MARA's change shows here, and so do ViaBTC and OCEAN staying mixed.

### How often the builders differ

For #36989 itself: 72.7% of blocks with a cluster (27,566 of 37,895) contain at least one cluster whose chunk feerate beats its ancestor-set score, and 97.0% of those 199,476 clusters have an unrelated transaction with a feerate between the two scores. The mean gap is 0.562 sat/vB.

-------------------------

