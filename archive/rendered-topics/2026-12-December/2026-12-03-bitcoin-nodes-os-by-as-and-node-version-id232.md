# Bitcoin nodes OS by AS and node version

ViniciusCestarii | 2026-12-03 14:32:23 UTC | #1

Every month I scan the publicly reachable IPv4 and IPv6 Bitcoin nodes with nmap and group its OS guesses into classes. The scans are now enriched with each node's autonomous system (AS) and user agent, so the results can be broken down by network and by node version and this gives some good news about the scans.

The data is published [here](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint/tree/master/data) and [I have made a website](https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/) for visualizing the scan results including a search by IP so you can help to verify if the scanner is scanning properly.

Considering the 2026-12-01 scan and only IPv4 nodes, 5,504 nodes were reachable where 5,188 were identified (94.3%) and 316 were classified as Unknown (5.7%). Unknown means nmap reported no usable match (filtered probes are one possible cause). I will only consider the IPv4 nodes here because most IPv6 results (75%) are Unknown. See this for one [possible reason](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint/blob/master/docs/limitations.md#ipv6-has-far-more-unknowns).

![image|690x307](upload://tWVlElQq3sXmTaHu6phzDjrUHbb.png)

![image|690x427](upload://lG9oPFPzlc6iQkFfkMHeedOovF7.png)

Hosting services are all 90%+ Linux (ignoring unknowns).

ISPs are more mixed showing higher percentage for Windows and macOS.

This is a good sign that shows that the scanner doesn't just guess Linux 90% of the time everywhere.

33% nodes in Amazon AS16509 were classified as Unknown. My guess is that some of nmap's probes are filtered becuse nmap OS detection is spammy, so AWS may have noticed and dropped some of them and EC2 security groups are also restrictive by default. I haven't tested either.

![image|690x445](upload://zAyp2klmEQVINykrCef9o7SwtoA.png)

FutureBit Apollo was a good surprise. These are miner boxes that ship with Ubuntu, so they should run Linux, and 98% were classified as Linux, which is a good sign. Nearly all of them are on ISP networks.

![image|690x298](upload://5HiUvhuk4AgIU3OcZSi6NGawgaH.png)

BSD is 3.6% of the IPv4 nodes, and the five networks (with at least 25 nodes) where it is most common are all ISPs. Vodafone GmbH stands out with 40% (25 of 63), and another 17% Unknown. On large hosting networks BSD is rare: 1% at Hetzner and Contabo, and none at OVH, DigitalOcean or Amazon AS16509.

My guess is that some routers or BSD-based firewalls answer some of the probes instead of the machine running the node.

![image|690x273](upload://c1MLu3rOZV7kwMfNvVsMaq2ZxJU.png)

Android is 1.5% of the IPv4 nodes (81), and 39 of those are on just four hosting networks: Vultr (14 of 35, 40%), Oracle (7 of 36, 19%), OVH (7 of 202, 3%) and Hetzner (11 of 434, 3%).

Nobody is likely running that many Android devices in those hosting providers. My guess is that these are Linux servers that nmap misread as Android, since Android uses the Linux kernel. I haven't confirmed this and I don't know why Vultr and Oracle stand out, though both groups are small.

![image|690x298](upload://11H9Ve8JUVuv8X10iEhVeqBAfmN.png)

Other/Device is 2.4% of the IPv4 nodes. The clearest outliers are two hosting networks: TeraSwitch (9 of 14) and Limestone Networks (5 of 5). The 9 TeraSwitch nodes share the same user agent (Core 31.2.0) and nmap accuracy, so my guess is that they are one operator's similar machines, or that something in front of them is answering or filtering probes.

## Conclusion

Breaking the results down by AS and version was a useful check on the scanner. Apollo nodes came out as Linux 98% of the time and nodes in large hosting networks are over 90% Linux (ignoring Unknowns),and ISPs show more Windows and macOS, so it isn't just guessing Linux everywhere.

It also showed where the guesses are less reliable: BSD at Vodafone GmbH, Android at Vultr and Oracle, Other/Device at TeraSwitch, and Unknown at Amazon.

These are still best-effort guesses. The [data](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint/blob/master/data/scan-2026-12-01.csv), [code](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint) and [limitations](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint/blob/master/docs/limitations.md) are public.

If you run a node on IPv4 or IPv6, I'd love to hear whether the scanner got it right. You can search for your IP [here](https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/). There's no need to share your IP just say whether it was right.

I'd also love to hear other possible explanations for the results shown here.

-------------------------

m4ycon | 2026-12-03 22:38:11 UTC | #2

[quote="ViniciusCestarii, post:1, topic:232"]
If you run a node on IPv4 or IPv6, I’d love to hear whether the scanner got it right. You can search for your IP [here](https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/). There’s no need to share your IP just say whether it was right.

[/quote]

You got mine right! Both hosting service and OS. In IPv4, the "Accuracy" decreased since your initial scans, I wonder why... (but always +90%). But in IPv6, since some months ago mine became `Unknown`, I suppose you did some changes to your scanner guesses (?).

(I ommited some infos to avoid doxxing myself, but feel free to message me about it)

-------------------------

b10c | 2026-12-04 02:45:18 UTC | #3

[quote="ViniciusCestarii, post:1, topic:232"]
Nobody is likely running that many Android devices in those hosting providers. My guess is that these are Linux servers that nmap misread as Android, since Android uses the Linux kernel. I haven’t confirmed this and I don’t know why Vultr and Oracle stand out, though both groups are small.
[/quote]

They both offer cheap ARM64 servers. Maybe that leaks into the scan?
- https://www.vultr.com/products/vx1-compute/ 
- https://www.oracle.com/cloud/compute/arm/

Hetzner does too.

---

I checked my 15 nodes and you correctly classify all of them but two. They are both classified as Unknown.

-------------------------

