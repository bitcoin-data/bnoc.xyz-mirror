# BIP324-decryptor and a wireshark plugin for bitcoinv2

Razor | 2026-12-07 04:49:09 UTC | #1

Over the past few months I've been working on an interceptor that monitors a bitcoin node and stores the decrypted BIP-324 packets. This is part of a bigger project in which I'm [analyzing the traffic shape of BIP-324](https://github.com/RazorBest/bip324-traffic-analysis) using real-world traffic data.

The tool: https://github.com/RazorBest/bip324-decryptor

It's independent of the node implementation and it uses [libnetfilter_queue](https://www.netfilter.org/projects/libnetfilter_queue/index.html)\[1\] to do a MitM (similar to how firewalls do Deep Packet Inspection for HTTPS). It can be run on the same Linux machine as the node.

**Disclaimer**: this is still an experimental project, and bugs may be present. The decryptor might sometimes block the connections to or from the node. Also, don't use it on a wallet node, since all transaction broadcasts are recorded in the [pcap](https://pcapng.com/) files.

I've uploaded some of the captured packets on https://data.bnoc.xyz/. The README.md under `bip324_decryptor_captures` also describes some technical details of the decryptor.

I've also made a wireshark plugin to make it easier to view the decrypted contents: https://github.com/RazorBest/bitcoinv2-wireshark-dissector-plugin

This is how the decrypted messages would look in wireshark if you use the plugin:

![decrypted_example|570x500](upload://q9Lmo7P9ZX73SVPawcEduIYsbTk.png)

The plugin currently supports already decrypted packets. Help is welcome with implementing the decryption layer directly in wireshark: https://github.com/RazorBest/bitcoinv2-wireshark-dissector-plugin/issues/4 . Mac users need to compile from source.

\[1\] The Rust implementation actually uses [nfq-rs](https://github.com/nbdd0121/nfq-rs)

-------------------------

b10c | 2026-12-04 16:59:57 UTC | #2

Nice, thanks for posting!

Without having read to much into it, my understanding is that you can decrypt the traffic because you MITM on the same host as the node. The way to detect being MITM'd it is by comparing the two session IDs (shown by `getpeerinfo`)?

-------------------------

Razor | 2026-12-04 17:09:52 UTC | #3

Hi! For a successful MitM, it's not necessary to be on the same host as the node. However, it's necessary to be on the same route used by the connection. I havent tried this, but you could probably simulate this by having a Linux machine act as a router, and use iptables to redirect the packets to the decryptor, while other machines use the router.

The answer to the second question is yes. You can verify the ids of the two peers off-channel. The main purpose of the project is not do a MitM. It's just the means used to decrypt packets.

However, from my experience with it, I arrived to the conclusion that is very hard to do a MitM that is correct and doesn't give itself away.

-------------------------

