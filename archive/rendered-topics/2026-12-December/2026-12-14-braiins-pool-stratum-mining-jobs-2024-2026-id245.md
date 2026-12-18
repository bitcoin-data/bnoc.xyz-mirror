# Braiins Pool stratum mining jobs (2024-2026)

b10c | 2026-12-15 00:19:01 UTC | #1

I have been recording the mining jobs Braiins Pool sends on its public stratum endpoint since June 2024. Three things stand out:

1. Until 2026-06-30 10:21 UTC, most of Braiins non-empty jobs had the same block template (same previous block, same transactions in the same order) as jobs I received from one of AntPool, Poolin, Ultimus, Binance Pool, BTCcom, SecPool or SigmaPool stratum endpoints. This overlaps with ["AntPool & friends"](https://b10c.me/observations/12-template-similarity/). Eight seconds later the coinbase and the template changed. Since 2026-07-01, Braiins templates match no other pool's. This was reported independently by bboerst ([stratum.work](https://stratum.work)) and deadmanoz ([Merge Mining Monitor](https://mmm.deadmanoz.xyz)) in [mainnet-observer#186](https://github.com/0xB10C/mainnet-observer/issues/186). deadmanoz's on-chain data dates the start of the "AntPool & friends" jobs to November/December 2023.
2. The endpoint has at times sent me other pools Bitcoin jobs: Foundry-tagged jobs from July to October 2024, SpiderPool-tagged jobs from February to June 2025, and from 2026-03-05 a broad mix (Braiins Solo, OCEAN/DATUM, ViaBTC, solo ckpools and others).
3. From 2026-03-05 the endpoint also sent jobs for other chains: Bitcoin Cash, DigiByte, Fractal Bitcoin, Bitcoin SV and several small SHA-256 chains, and in August 2026 jobs on the BIP-110 minority chain. [skot's capture](https://osmu.xyz/t/non-bitcoin-mining-on-braiins-fpps-pool/125) of two Bitaxes still shows jobs for other chains on 2026-12-05.


The data comes from my [stratum-observer](https://github.com/0xB10C/stratum-observer) instance. It connects to pools as a Stratum V1 client and records every `mining.notify` job it receives. For Braiins it connects to `stratum.braiins.com:3333`. The observer does not submit shares. Some pools seem to give out different jobs, when you submit shares. 

I treat two jobs from different mining endpoints as having an identical template, when the previous block hash and all merkle branches are equal, which means the same transactions in the same order. Empty (coinbase-only) jobs are left out.

## Timeline

| Date| Observation |
|---|---|
| 2023-11-22 | @deadmanoz (on-chain): block 817,964 is the earliest Braiins block he confirmed paying `34XC8GbijKCCvppNvhw4Ra8QZdWsg8tC11`; its proceeds were consolidated with an AntPool block reward. |
| 2023-12-12 | @deadmanoz (on-chain): the address is used consistently from here on. Braiins switches to FPPS the same day. |
| 2024-06-01 | Start of my data. Braiins own jobs pay `34XC8GbijKCCvppNvhw4Ra8QZdWsg8tC11`, carry merged-mining commitments, and have the same template as the group of other pools. |
| 2024-07-12 → 2024-10-07 | Foundry-tagged Bitcoin jobs on the Braiins connection, 2% to 11% of the time per month. |
| 2024-10-10 07:40 | Braiins own jobs go from one every 30 s to one every ~7 s. The pools in the 'AntPool and Friends" group and Luxor change within the same ten minutes. |
| 2025-02-05 → 2025-06-12 | SpiderPool-tagged Bitcoin jobs, about 10% of the time in March and April 2025. |
| 2025-07 → 2026-02 | Almost only Braiins own jobs (other jobs ≤ 0.07% of the time per month). |
| 2026-03-05 12:08 | First Braiins endpoint jobs from Parasite Pool and Braiins Solo, followed by OCEAN/DATUM, ViaBTC, solo ckpools, Luxor, F2Pool and others. |
| 2026-03-05 20:19 | First job for another chain (Bitcoin Cash). |
| 2026-03 → 2026-08 | Jobs that are not Braiins own make up 20% to 41% of the time per month. |
| 2026-06-30 10:21:08 → 10:21:16 | Braiins own jobs change: new payout address `1CK6KHY6MHgYvmRQ4PAafKYDrg1ejbH1cE`, no merged-mining commitments, a template of its own. @boerst's collector saw the same change at height 956057. |
| 2026-06-30 18:21 | deadmanoz (on-chain): Braiins block 956102 pays `1CK6K…` again and has no merged-mining commitments. |
| 2026-08-06 14:54 | Version of Braiins own jobs changes from `0x20000004` to `0x20000000`. |
| 2026-08-08 20:47 → 2026-08-24 04:52 | OCEAN/DATUM-tagged jobs on the BIP-110 minority chain. |
| 2026-08-24 14:34 | Last job on my connection that was not Braiins own. My Braiins data stops. |

-------------------------

b10c | 2026-12-14 23:13:43 UTC | #2

From the start of my data until 2026-06-30 10:21:08, Braiins own jobs looked like this:

- payout to the P2SH address `34XC8GbijKCCvppNvhw4Ra8QZdWsg8tC11`
- an AuxPoW merged-mining commitment (`fabe6d6d…`) in the coinbase scriptSig
- an `RSKBLOCK:` OP_RETURN output (the Rootstock merged-mining commitment)
- block version `0x20000000`, coinbase input sequence `0xffffffff`

There are short exceptions: no RSK output from 2024-07 to 2024-09 (and no AuxPoW commitment either on 2024-07-08 till 2024-07-25), and an additional Syscoin OP_RETURN from late 2024-04 2024-07.

Of 4.5M non-empty jobs of this kind, 99.96% had a template identical to a job I received from AntPool, Poolin, Ultimus, Binance Pool, BTCcom, SecPool or SigmaPool. Which single pool matched best changed over time:

![Daily share of Braiins own jobs with a template identical to another pool's job](upload://eD1yywBfxg6YYVLtBrfGJ5F5mVj.png)


Additionally notable from this period:

- In sample windows from 2024, Braiins' RSK commitment was identical to AntPool's and BTCcom's on 23 of 23 previous-block hashes. In a window on 29-30 June 2026 it was identical to AntPool's, Poolin's and Ultimus' on 11 of 14. The AuxPoW commitment was never identical to another pool's.
- On 2024-10-10 at 07:40, Braiins own jobs went from one every 30 seconds to one about every 7 seconds. AntPool, Poolin, Ultimus, BTCcom, Binance Pool, SecPool, SigmaPool and Luxor made the same change between 07:30 and 07:40. Foundry, MARA, F2Pool, OCEAN, CKPool, SpiderPool, DEMAND and ViaBTC did not.
- From June 2024 to March 2026 the Braiins connection also received about 4,500 jobs tagged "Mined by AntPool" that pay AntPool's address, at most 0.4% of the time in any month.

--- 

On 2026-06-30 at 10:21:08.63, I received the last job of the old kind, and at 10:21:16.77 the first job of a new kind. Both build on the same previous block, `0000000000000000000128eb9949752fe5e99fea1d4f153d6bd79a14c9564df0` (job height 956060).

| | until 10:21:08 | from 10:21:16 |
|---|---|---|
| payout address | `34XC8GbijKCCvppNvhw4Ra8QZdWsg8tC11` | `1CK6KHY6MHgYvmRQ4PAafKYDrg1ejbH1cE` |
| coinbase outputs | payout, witness commitment, `RSKBLOCK:` | payout, witness commitment |
| AuxPoW commitment | yes | no |
| block version | `0x20000000` | `0x20000004` (`0x20000000` again from 2026-08-06) |
| coinbase input sequence | `0xffffffff` | `0x00000000` |
| job frequency | ~7 s | 30 s |
| template identical to another pool's | 99.96% | 0.38% of 271,183 non-empty jobs |

@boerst and @deadmanoz posted their own findings in [mainnet-observer#186](https://github.com/0xB10C/mainnet-observer/issues/186) in October 2026. Both work from data collected independently of mine, and both show the same change on 30 June.

@boerst collects stratum jobs over his own connections for [stratum.work](https://stratum.work/providers). In [his comment](https://github.com/0xB10C/mainnet-observer/issues/186#issuecomment-6198389063) he reports that Braiins templates matched "the shared template group" earlier on and became independent abruptly "during height 956057 (~2026-06-30)". He lists these changes in the Braiins job at that point:

- a different coinbase payout address
- AuxPoW commitment removed
- RSK OP_RETURN commitment removed
- version changed from `0x20000000` to `0x20000004`
- coinbase input sequence changed from `0xffffffff` to `0x0`
- the first merkle branch diverged from the group's at the same height, while the rest of the group continued to match each other

The height he mentions is three blocks lower than the job height at which my connection saw the change (956060). I have not looked into that difference. He also notes that his conclusions are "limited to the jobs my own connections receive, which may not represent everything a pool serves".

One difference between our two collectors: The stratum.work AntPool feed is a separate group throughout, sharing only 2-31% of transaction sets with its Braiins feed. In my data AntPool matches Braiins 95-100% from July 2025. I'm not sure why. The two collectors may be connected to different AntPool endpoints or it might be related to me not submitting shares, while stratum-work is.

@deadmanoz runs the [Merge Mining Monitor](https://mmm.deadmanoz.xyz), which reconstructs merged mining from child-chain proofs. [His comment](https://github.com/0xB10C/mainnet-observer/issues/186#issuecomment-6328464944) covers the blocks Braiins mined, including the time before my data starts:

- Before November 2023, the Braiins blocks in his dataset paid `1CK6KHY6MHgYvmRQ4PAafKYDrg1ejbH1cE` and were already merge-mining RSK, with the RSK beneficiary `0x32dfc7a84f24b10a5dded1d8b24f48b96ab77373`.
- Block 817964 (2023-11-22) is the earliest block in which he confirmed a payment to `34XC8GbijKCCvppNvhw4Ra8QZdWsg8tC11`. Its proceeds [went to the same address](https://mempool.space/tx/10755e5f81b3d7141f3b95388325a5fc3a624831952a576011a0bd7fc7a41fb5) as an [AntPool block reward](https://mempool.space/tx/21c00bd338d9a99fbe023cd240b23bef7bcd3f792ff83e533170e6879cc7bdde).
- From 2023-12-12, the day Braiins switched to FPPS, that payout address was used consistently in the blocks he checked. [One transaction](https://mempool.space/tx/c85baa44d3b0a75bebe71563f14942b8505cfb117c1c72fe4b097edc02b04547) combines the reward of Braiins block 820859 with the rewards of five AntPool blocks.
- Between 2023-12-12 and 2026-06-30, 89.1% of 2023 Braiins-labelled blocks in his dataset have RSK records, in every month. All use the beneficiary `0x4e5dabc28e4a0f5e5b19fcb56b28c5a1989352c1`, which is also used with AntPool-tagged blocks. He adds that a shared merge-mining recipient "doesn't necessarily establish who controls it".
- On 2026-06-30, Fractal and RSK records for block 956057 still show that setup. [Block 956102](https://mempool.space/tx/3a1340cf69172d3fc2d41123d0204e1c47dee457893fff074b63a71eefcd6c74), later that day, pays `1CK6K…` again and carries no AuxPoW or RSK commitment.
- After the change, he checked 260 Braiins block rewards up to 2026-10-21. Of the 259 already spent, none went directly to either of the two addresses used in the earlier consolidations with AntPool rewards. He notes this "doesn't rule out connections further downstream".

-------------------------

b10c | 2026-12-14 23:27:03 UTC | #3

At times the Braiins endpoint sent me Bitcoin jobs that were not Braiins own. They have a different coinbase tag and a different payout address, and in most cases a template identical to the one I received directly from the named pool.

![Share of time the Braiins endpoint sent jobs that were not Braiins own|690x349](upload://yqwrrdR5Iwi0Dw5NhKzLBuc0lJc.png)

In 2024 and 2025, I saw two periods with jobs tagged from other pools. 

| Period | Coinbase tag | Share of time, by month | Template identical to my direct connection to that pool |
|---|---|---|---|
| 2024-07-12 → 2024-10-07 | Foundry USA Pool | Jul 6.0%, Aug 10.0%, Sep 11.1%, Oct 2.0% | 90.8% of 28489 jobs |
| 2025-02-05 → 2025-06-12 | SpiderPool | Feb 3.6%, Mar 9.0%, Apr 10.2%, May 2.1% | 99.8% of 28793 non-empty jobs |

There were also two short SpiderPool episodes on 2024-10-22 and 2024-10-30, and a few hours of Binance Pool jobs on 2024-08-23. I mentioned the Foundry and Binance Pool jobs in [an earlier observation](https://b10c.me/observations/12-template-similarity/). From July 2025 to February 2026 there were only a few AntPool jobs.

On 2026-03-05, at 12:08:00, I received the first Parasite Pool job, and one second later the first Braiins Solo job. Over the following days the mix grew to include OCEAN and DATUM users, ViaBTC, Luxor, F2Pool, AntPool and many solo ckpool instances. 

Some properties of these jobs:

- About 75% of the switches from Braiins own jobs to other jobs happen when my observer opens a new connection, so the endpoint appears to decide what to send when a connection is set up. About 20% happen inside a running connection.
- In August 2026, when I also had a direct Braiins Solo connection, almost all `/braiinssolo/` jobs on the Braiins connection had the same template as a job on the Solo connection. 
- The jobs contain third parties payout addresses and worker names.

-------------------------

b10c | 2026-12-15 00:19:16 UTC | #4

On 2026-03-05 at 20:19:45 the Braiins connection sent a job building on `000000000000000000fd7e9ecf60ad82e81e05af5586c049429a570511e49288`. That is Bitcoin Cash block 941034, mined about seven minutes earlier. The job had height 941035, nBits `0x18013f08` and a solo ckpool coinbase tag.

Between that job and late August, I recorded about 34350 jobs that do not build on the Bitcoin main chain:

|Chain | Jobs | First seen|
|--- | --- | ---|
|Bitcoin Cash | 20857 | 2026-03-05|
|unattributed small SHA-256 chains | 5493 | 2026-03-05|
|DigiByte | 2374 | 2026-03-08|
|Fractal Bitcoin | 2199 | 2026-03-08|
|Bitcoin, BIP-110 minority chain | 1975 | 2026-08-08|
|Bitcoin SV | 1203 | 2026-03-07|
|BitcoinII | 134 | 2026-03-13|
|coinbase not parseable | 115 | 2026-03-12|

From 2026-08-08 20:47:36 to 2026-08-24 04:52 my observer received 1975 OCEAN/DATUM-tagged jobs building on BIP-110 blocks at heights 961632 to 961638 that, among the pools I observe, only OCEAN built on. The Bitcoin main chain advanced from 961634 to 963812 in that time. This was also visible in my [BIP-110 soft-fork: mandatory signaling at height 961632 - monitoring livestream](https://www.youtube.com/live/_OE30u25mcA?t=13602). Kristian Csepcsar, Chief Marketing Officer at Braiins, explained in the livestream chat: "it's not Braiins Pool, it's hashrate from Braiins Hashpower marketplace". I disagree with this, because I was connected to Braiins Pool, who were selling my (potential) hashrate on their Braiins Hashpower marketplace. Braiins Pool was giving out BIP-110 jobs, proxies from another pool. That does not mean it's not Braiins Pool who gives me these jobs.

![image|690x416](upload://nTthB50nUvUOf4m8xUWUShvvnVo.jpeg)

This is also discussed in [ESP-Miner#1688](https://github.com/bitaxeorg/ESP-Miner/issues/1688), where adammwest wrote on 2026-06-02: "I get 2.2% non btc blocks (block heights that are not possible < 900000) accross my ~30 bitaxes for over the last month or so all on braiins pool (not solo though)". Additionally, [skot captured](https://osmu.xyz/t/non-bitcoin-mining-on-braiins-fpps-pool/125) two Bitaxes with ordinary FPPS worker credentials on `stratum.braiins.com:3443` for about 21 hours on 4–5 December 2026. 1242 of 6674 jobs (18.6%) were not Bitcoin jobs, and Braiins accepted almost all shares submitted on them. The chains included Bitcoin Cash, eCash, Qbit, DigiByte, BitcoinII, Bitcoin SV and Peercoin.

Braiins is not the only endpoint that has sent me jobs for other chains. SigmaPool did from 2026-02-17, before Braiins, and again in November 2026 with jobs tagged "Buy hashrate @ pow.re". Luxor did from September to November 2024. stratum.work shows the same for its SigmaPool feed (February–March 2026) and its Headframe feed (until 2026-04-22).

-------------------------

b10c | 2026-12-15 00:17:09 UTC | #5

My problem with this was that Braiins seemingly hadn't informed customers about being an AntPool & Friends proxy as well as that their hashrate would be used to mine on e.g. Bitcoin Cash or BIP-110. However, they actually mentioned using the received hashrate for their hashrate marketplace, which might mine on other chains.

In the 2024-04-17 blog post [Hashrate as a commodity](https://braiins.com/blog/hashrate-as-a-commodity-bitcoin-mining-pools) Braiins wrote: "Pools can take some hashrate and get more out of it. Their users won't notice a thing, other than increased mining profits. Pools can sell a percentage of their hashrate over the counter – users give them their hashrate." And: "Everything we've discussed is already a work in progress. Braiins is actively working to deploy various strategies to get the most out of our hashrate." The post does not say which strategies were deployed or when, or that miners' connections receive other pools' or other chains' jobs. 

The [terms and conditions](https://braiins.com/pool/terms-and-conditions-braiins-mining-limited), dated 11 December 2023, say that under FPPS Braiins will "just pay you for the collected solutions", and that "the mining itself may be performed by us or by a third party of our choice". They guarantee payment "regardless of the amount of mined cryptocurrency" under FPPS. The terms also say that the pool "is designed primarily to mine the Bitcoin cryptocurrency" and that if "other cryptocurrencies than Bitcoin are mined with Braiins Pool", the terms apply to them similarly.

In the Braiins Hashpower (2026-01-22) [launch post](https://braiins.com/blog/buy-bitcoin-hashrate-introducing-braiins-hashpower) they say: "Hashrate runs on real mining infrastructure and is routed to the pool or solo endpoint you choose" and "Mining on other SHA-256 coins is supported and actively tested by users." The [Hashpower FAQ](https://academy.braiins.com/braiins-hashpower/faqs/basics) says: "Currently, Braiins Hashpower is a buying platform only. Miners cannot directly list their hashrate for sale on the marketplace." The [pool compatibility page](https://academy.braiins.com/braiins-hashpower/pool-compatibility) says that "a single Braiins Hashpower session aggregates multiple miners" and lists eCash forks, Bitcoin II and BCH2-style forks among possible destinations.


---

At the moment, it seems to me like Braiins is not part of AntPool & Friends anymore, but also has never publicly informed customers that they were. They mention that the Braiins pool hashrate might be used for mining on other chains, such as Bitcoin Cash or BIP-110, but I think that's not widely known among their customers. Many expect to "secure the Bitcoin network" by mining with Braiins Pool, while their hashrate is sold to the highest bidder *securing* a different chain or coin.

-------------------------

b10c | 2026-12-15 03:18:12 UTC | #7

To clarify the overlap between AntPool & Friends and the Hashpower marketplace:

In the AntPool & Friends chart in this [comment](https://bnoc.xyz/t/braiins-pool-stratum-mining-jobs-2024-2026/245/2?u=b10c) I'm looking at the jobs that contain `/slush/`, but their merkle branches match the templates of other pools (green in the chart below). A portion of the Braiins jobs are not counted there, as they don't contain `/slush/`, but contain either some other pool tag (blue), or are not even on the Bitcoin chain (dark orange). After the switch on 2026-06-30, the different template generation is in yellow.

Braiins was both a AntPool & Friends pool AND hashrate market place at the same time. They split the hashrate/stratum connections they received.

![image|690x407](upload://j3hht2FLsfUIU31KA9gtRwQbcbB.png)

-------------------------

