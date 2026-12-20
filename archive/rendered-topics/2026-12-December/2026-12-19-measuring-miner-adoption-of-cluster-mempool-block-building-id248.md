# Measuring miner adoption of cluster mempool block building

ismaelsadeeq | 2026-12-19 14:09:52 UTC | #1

Issue #36989 (https://github.com/bitcoin/bitcoin/issues/36989) reports that the linearization Bitcoin Core's mini miner used for fee bumping by the bitcoin core wallet diverges from the cluster mempool linearization. The mini miner still uses ancestor-set linearization.

As noted in the issue (https://github.com/bitcoin/bitcoin/issues/36989#issuecomment-7304425147), before switching the wallet to cluster-aware fee bumping we should check whether miners have actually upgraded to cluster mempool. If most hashrate still builds templates with ancestor-set scoring, miners may not value a cluster the way the wallet does.

I'm planning to run this analysis, but first I'd like to know: has anyone already done it, or something similar?

-------------------------

b10c | 2026-12-20 00:29:05 UTC | #2

I think that's a good idea. I don't know about anyone looking into this. miningpool.observer might be close, but I haven't been checking it actively in a while.

-------------------------

