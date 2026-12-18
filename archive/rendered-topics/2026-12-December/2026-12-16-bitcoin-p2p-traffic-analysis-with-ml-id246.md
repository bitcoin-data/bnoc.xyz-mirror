# Bitcoin P2P traffic analysis with ML

victorandre957 | 2026-12-16 22:30:47 UTC | #1

# Follow-up: identifying encrypted Bitcoin traffic with XGBoost and CNN

In my previous post, I described a passive traffic-analysis experiment using Bitcoin Core on Warnet. I wanted to see whether packet sizes, timing and direction could reveal handshakes, transaction relay and block transfers after BIP324 encrypts the messages.

That first approach used manually defined rules. The handshake detector found the five Bitcoin flows in the sample, but also selected an obfs4-shaped background flow. Transaction-relay detection had mixed results, and block detection was weak. It gave me something to investigate, but the rules only tested patterns I had chosen in advance.

In the discussion, **dutenrapha suggested trying supervised ML on the measurements I was already extracting**, with more labeled data and varied network conditions. I followed that suggestion with XGBoost and a temporal CNN. The task now includes both recognizing Bitcoin connections and distinguishing activity within them.

The complete analysis is here:

[Bitcoin P2P traffic analysis with ML](https://victorandre957.github.io/personal_blog/posts/bip324-traffic-ml-analysis/)

## What goes into the models

The lab runs five Bitcoin Core nodes on regtest, alongside HTTP/HTTPS, private Tor, BitTorrent, synthetic UDP streaming and obfs4-shaped TCP traffic. The latter is a synthetic workload, not a full obfs4 implementation.

The Bitcoin workloads include a miner, new nodes that perform IBD, and nodes that begin with the chain preloaded. This gives us both synchronization traffic and established nodes exchanging transactions and relaying blocks. Requests for historical full blocks also occur later in connections, so full-block examples are not confined to IBD.

The preparation pipeline reads the **mixed PCAP without filtering for Bitcoin ports**, groups packets into bidirectional flows and builds nonempty 250 ms payload windows. Core logs and connection metadata provide the training and evaluation labels. They are excluded from model inputs.

Both models receive 34 measurements:

- Payload bytes and packet counts, including direction and imbalance.
- Burst duration, byte rate and gaps.
- Measurements from neighboring windows within the flow.
- Observed connection age and age bins.
- Opening-exchange sizes and an early-byte entropy summary.
- Whole-flow duration and packet totals.
- TCP versus UDP.

**The model does not receive IP addresses, port values, absolute timestamps, node roles or a flag identifying the connection as Bitcoin.** IPs and ports are used to assemble flows, and timestamps supply relative timing. Raw payload bytes are excluded; the entropy summary is the only input derived from byte contents.

The main comparison is offline: neighboring windows can include later traffic, and whole-flow statistics require a completed capture. I also tested a separate configuration restricted to inputs available as the connection unfolds.

The activity labels are `handshake`, `inv`, `getdata`, `tx`, `block`, `cmpctblock`, unclassified Bitcoin and `other`. A window can contain several messages, or only part of one. Conflicting activity labels are excluded from single-activity scoring, but remain in Bitcoin-versus-background evaluation when the transport is known. Unclassified Bitcoin means a known Bitcoin window without a specific activity assigned; it is not a protocol message type.

Throughout this post, the Bitcoin target is BIP324 traffic.

## Earlier mixed workload: XGBoost and CNN

The earlier comparison used **451,044 training flows and 114,511 test flows**. They contributed 2,415,768 training windows and 602,004 activity-labeled test windows. Complete captures were kept together when splitting the data.

| Detection result | XGBoost | CNN |
| --- | ---: | ---: |
| Bitcoin connections found | 331 / 331 | 331 / 331 |
| Background connections incorrectly called Bitcoin | 2 / 114,180 | 15 / 114,180 |
| Bitcoin windows incorrectly called `other` | 18 / 77,303 | 16 / 77,303 |
| Background windows incorrectly called Bitcoin | 95 / 558,480 | 177 / 558,480 |
| Precision of Bitcoin connection predictions | 99.40% | 95.66% |

Both models found every Bitcoin connection in this test, with a small number of false positives. The window-level binary evaluation includes ambiguous activities, which explains why its denominators differ from the activity-only count above.

The models also distinguished several activities within the connections:

![activity-identification|690x431](upload://mE7cWKCWA4NKQv51JgUdJmiSHpW.svg)


The identification score is F1, combining precision and recall on a 0–1 scale. It is not the percentage of messages identified correctly. Across all classes, the mean score was **0.787 for XGBoost and 0.811 for the CNN**. Overall activity-window accuracy was 98.52% and 98.88%, respectively, although the large background class makes that figure less informative on its own.

`inv`, transactions and blocks were much more recognizable than in the first heuristic experiment, although the datasets differ and this is not a controlled comparison between detectors. The CNN reached 0.933 for `inv` and 0.850 for both `tx` and full blocks.

`getdata` remained difficult: 0.434 for XGBoost and 0.460 for the CNN. Requests use the same inventory-list structure as `inv`, and a short request can share a window with a larger response. Log matching also leaves uncertainty. I have not isolated how much each factor contributes. A request is labeled from its own log event, whether or not a response follows.

## Does seeing the handshake explain the later predictions?

The original inputs include opening measurements that remain available when classifying later activity. Neither model receives a previous handshake prediction, but it could still use those measurements to recognize the connection.

I retrained both after cutting the **first 30 seconds of every flow**, including background flows. I also removed opening measurements, connection-age inputs and original whole-flow totals, then rebuilt the remaining context. This left 22 inputs.

Both versions were evaluated on the same later traffic. This is a smaller subset than the complete test above, so its baseline scores (0.774/0.801) differ from the complete-test scores (0.787/0.811):

| Model and inputs | Bitcoin connections found | Background connections called Bitcoin | Mean activity score |
| --- | ---: | ---: | ---: |
| XGBoost, with opening context | 206 / 207 | 1 / 4,409 | 0.774 |
| XGBoost, without opening/history | 207 / 207 | 2 / 4,409 | 0.742 |
| CNN, with opening context | 207 / 207 | 4 / 4,409 | 0.801 |
| CNN, without opening/history | 207 / 207 | 31 / 4,409 | 0.765 |

Here the mean activity score averages the seven classes present after the cutoff; there are no remaining handshake targets.

**Recognition persisted after removing the opening.** Activity scores fell and false positives increased, especially for the CNN, but later traffic still carried useful information.

This removes more than the handshake alone and excludes flows that ended before the cutoff. It does not establish how every possible handshake change would behave. It does show why I would evaluate ongoing exchanges when investigating traffic hiding, rather than assuming the opening explains everything.

## Which measurements mattered?

I shuffled related input groups while keeping the models fixed and measured the drop in mean activity score over 218,668 windows. These are the mean drops across three shuffles; ± is the standard deviation:

| Shuffled input group | XGBoost score decrease | CNN score decrease |
| --- | ---: | ---: |
| Window sizes and counts | 0.462 ± 0.007 | 0.561 ± 0.003 |
| Whole-flow statistics | 0.318 ± 0.006 | 0.480 ± 0.005 |
| Burst timing | 0.201 ± 0.013 | 0.476 ± 0.006 |
| Neighboring-window measurements | 0.268 ± 0.009 | 0.170 ± 0.009 |
| Opening exchange | 0.134 ± 0.006 | 0.259 ± 0.004 |
| Relative time and age flags | 0.067 ± 0.016 | 0.088 ± 0.005 |
| TCP / UDP | 0.058 ± 0.003 | 0.150 ± 0.002 |

Sizes and counts mattered to both. The CNN depended more heavily on burst timing, while XGBoost relied more on the explicit neighboring-window measurements. Shuffling connection age alone reduced the scores by 0.046 and 0.077: relative time contributed, despite excluding absolute timestamps.

The inputs are correlated, so these drops do not add up and do not directly predict what modifying one property on the wire would achieve. The full post includes the XGBoost SHAP analysis. These explanations, like the opening-removal test, belong to the earlier models.

## What happened when I changed the network delays?

The earlier lab applied delays to Bitcoin nodes without applying the same policy to background applications. That could provide a classification shortcut. I changed the lab so both received independently chosen base egress delays of **5–150 ms**, with jitter, using `tc netem` while the applications ran.

The frozen models produced many more false positives under those conditions. I then retrained **XGBoost only**, mixing the earlier workloads with the new varied-delay traffic. Whole captures were assigned to training, validation or test; validation selected the settings.

The updated model fit 2,354,227 activity-labeled windows from 414,758 flows. The new test contained 8,960 flows, including 29 Bitcoin connections. This is a different test set from the earlier comparison of XGBoost and CNN. Both XGBoost versions below were evaluated on this same held-out varied-delay traffic:

| Result | Earlier XGBoost | Retrained XGBoost |
| --- | ---: | ---: |
| Bitcoin connections found | 29 / 29 | 29 / 29 |
| Background connections called Bitcoin | 737 / 8,931 | 37 / 8,931 |
| Background-connection false-positive rate | 8.25% | 0.41% |
| Precision of Bitcoin connection alerts | 3.79% | 43.94% |
| Bitcoin windows missed | 0 / 13,696 | 1 / 13,696 |
| Background windows called Bitcoin | 16,316 / 144,060 | 576 / 144,060 |
| Mean activity score | 0.319 | 0.630 |

Activity recognition improved too: the updated scores were **0.873 for `inv`, 0.769 for `cmpctblock`, 0.608 for `tx`, 0.612 for `block` and 0.547 for `getdata`**. Handshake classification was weaker, with only 7 of 14 handshake windows identified as that activity, even though all 29 Bitcoin connections were detected.

Training with varied delays reduced false-positive connections by about 95%. The remaining 37 false alerts still matter: alongside 29 correct detections, they give connection-alert precision of 43.94%.

There was also a small loss on the historical test: 329/331 Bitcoin connections found with 4 background false positives, compared with 331/331 and 2 before. Mean activity score changed from 0.787 to 0.781.

The delay experiment changed the results substantially, but after retraining, Bitcoin traffic remained recognizable. **Within these tested conditions, delays alone did not hide the traffic from a model trained on those conditions**, even when identifying the specific message activity remained harder.

## How much traffic is needed before a prediction?

In a separate experiment before the delay update, I refitted both architectures with **23 inputs available at prediction time**. The procedure accumulates a Bitcoin score over windows already observed, using a decision threshold of 0.9.

To compare stages fairly, the table uses the **same 226 Bitcoin and 1,707 background connections in every row**:

| Model | Payload round trips | Precision of Bitcoin predictions | Bitcoin found | Bitcoin missed | Background called Bitcoin |
| --- | ---: | ---: | ---: | ---: | ---: |
| XGBoost | 1 | 95.89% | 210 / 226 | 16 / 226 | 9 / 1,707 |
| XGBoost | 2 | 99.09% | 217 / 226 | 9 / 226 | 2 / 1,707 |
| XGBoost | 3 | 99.55% | 219 / 226 | 7 / 226 | 1 / 1,707 |
| CNN | 1 | 55.61% | 218 / 226 | 8 / 226 | 174 / 1,707 |
| CNN | 2 | 69.77% | 217 / 226 | 9 / 226 | 94 / 1,707 |
| CNN | 3 | 95.63% | 219 / 226 | 7 / 226 | 10 / 1,707 |

A round trip here means payload in one direction followed by payload in the other, ignoring ACK-only packets. It does not match Bitcoin requests to responses. Predictions happen at window boundaries, so the observed prefix can contain more exchanges than the indicated minimum.

This subset contains connections that reached three round trips within 60 seconds. It excludes 11 Bitcoin and 58,340 background connections from the full evaluation pool. Its much higher Bitcoin prevalence affects precision: these figures describe how predictions changed on the same continuing connections, not detection across all traffic. They are snapshots, not a policy that stops after its first positive decision, and have not been repeated on the new delayed workload.

## What this suggests

The main result is that the observable signal extends beyond the handshake. In these workloads, the models recognized Bitcoin connections and several ongoing activities without IP or port values, and recognition persisted after removing the opening and its context.

There is also related work from[cndolo, shared here on bnoc](https://bnoc.xyz/t/follow-up-to-data-request-research-paper-on-passive-network-attack/188), which references the earlier experiment. Their port-randomization analysis uses a Random Forest with 12 trace-level features, excluding timing, to distinguish Bitcoin or Lightning traffic from other encrypted traffic. Here, I also investigate activity within Bitcoin connections, dependence on the observed opening, and sensitivity to network delays. The datasets and evaluation methods differ, so the reported scores should not be compared directly.

**Randomizing listening ports removes the direct shortcut of filtering connections by Bitcoin's default port. It does not, by itself, prevent more advanced traffic analysis.** The size, timing and direction measurements remain available. Changing port metadata left both models' predictions unchanged, as expected from their inputs. That was a separate input check, not a new network capture of the experimental implementation, and is not pooled into the results above.

These results worked well in the simulated environment. Although the lab aims to approximate real network behavior, we do not yet know how the models would perform on real-world traffic.

-------------------------

ViniciusCestarii | 2026-12-17 12:48:11 UTC | #2

Nice results! BIP324 increases the cost for passive eavesdropping but traffic shape still is a strong fingerprint.

Have you considered testing BIP324 decoy packets or padding in the lab, and retraining against them? It would be interesting to see how much bandwidth it takes to meaningfully reduce detection.

-------------------------

m4ycon | 2026-12-18 02:01:51 UTC | #3

Really great work Victor!

Just to confirm from reading your post and talking with a clanker about your experiment implementation, it seems that  -- in terms of the simulation topology -- the observer "sees" everything (way more than  what an ISP would), so your results act as an optimistic bound for the attacker, right? Anyway, those are really great numbers!

I guess that a more realistic scenario would be to get traffic data from an ISP, but it sounds impractical. Do you have any idea on how you could test this in the wild?

-------------------------

