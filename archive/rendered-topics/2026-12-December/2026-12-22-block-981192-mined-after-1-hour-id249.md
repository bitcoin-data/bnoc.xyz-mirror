# Block 981192 mined after 1 hour

stratospher | 2026-12-22 18:59:43 UTC | #1

[Block 981192](https://mempool.space/block/0000000000000000000154261d0450d23b593dc9a604678efc428fe779a3d939)  was mined ~1 hour after previous block today (22 December 2026).

| height | timestamp (UTC) | pool | interval according to header timestamps|
|---|---|---|---|
| [981191](https://mempool.space/block/000000000000000000004946de1c9ca114f1caa4925e2068808932097a6b35dd) | 15:57:04 | AntPool| 3 seconds :open_mouth:|
| [981192](https://mempool.space/block/0000000000000000000154261d0450d23b593dc9a604678efc428fe779a3d939) | 16:59:16 | SpiderPool | 62.2 min |

Reminded me about https://bnoc.xyz/t/waves-of-unreachable-addresses-being-gossiped/61/3. Might be interesting to collect more blocks mined after 1 hour and check if anything else happens in the network during this period.

-------------------------

b10c | 2026-12-22 21:44:09 UTC | #2

I had misunderstood you when you initially told me about this, sorry for the confusion. I understood it as: the timestamp of this block was off by one hour from arrival time, which would have been more interesting.

We can actually calculate how often we expect to see no block being found more than 1h. With a mean block interval of `a = 10 min`, the time `T` to the next block is exponentially distributed. For `t = 60 min`:

```
x = t / a = 60 min / 10 min = 6
e^(−x) = e^(−6) ≈ 0.00247 ≈ 0.25%
P(T ≤ t) = 1 − e^(−x) = 1 − 0.00247 = 0.9975 (99.75%)
P(T > t) = e^(−x) = 0.00247 ≈ 0.25%
```

In words: the next block arrives within 60 minutes 99.75% of the time. About 1 in 400 blocks take longer than 1h to find.

(I do have a draft post about this I should publish at some point).

-------------------------

sorukumar | 2026-12-22 23:58:40 UTC | #3

Low-probability events always break our intuition. I fell for the same thing a couple of months back with [this](https://bnoc.xyz/t/consecutive-block-patterns-dont-match-what-hashrate-predicts/105)

Makes me think we data folks should keep a running list of these rare cases so we don't get tripped up as often 

here is the chart i got on this. Data, 2009-26.

![image|690x388, 100%](upload://bqr7sLv2ZTPYdZFlJXp6rJq5zkb.png)

-------------------------

