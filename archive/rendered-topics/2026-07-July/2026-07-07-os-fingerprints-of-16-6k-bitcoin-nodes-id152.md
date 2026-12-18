# OS fingerprints of ~16.6k Bitcoin nodes

ViniciusCestarii | 2026-12-07 04:55:10 UTC | #1

I scanned publicly reachable Bitcoin nodes with `nmap -O` and aggregated the detected operating system as Linux, Windows, BSD, macOS, Other/Device, or Unknown.

Latest scan (2026-07-07): 16,662 IPv4/IPv6 targets

* Reachable: 10,625 (63.8%)
* Unreachable: 6,037 (36.2%)

OS classification among reachable hosts (n = 10,625):

* Linux: 6,653 (62.6%)
* Unknown: 2,852 (26.8%)
* Windows: 453 (4.3%)
* Other/Device: 370 (3.5%)
* BSD: 194 (1.8%)
* macOS: 95 (0.9%)
* Other: 6 (0.1%)
* Solaris: 2 (0%)

Repository with the CSVs, scripts, caveats and full methodology. I plan to monthly scan and update this repo with new data:

https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint

-------------------------

b10c | 2026-07-08 11:00:23 UTC | #2

Thanks for posting!

In https://github.com/peer-observer/peer-observer/issues/141#issuecomment-4908665074 , I had a brief look at the Windows IPs. I thought many of these were probably hosted at Azure, but it turns out, many of them are actually on an ISP, not hosted. Here’s a quick and dirty [overview](https://0xb10c.github.io/asmap-web/?ip=1.10.248.178,100.35.228.43,101.188.99.97,101.98.25.223,102.140.79.221,103.228.170.74,103.241.122.39,104.171.249.65,104.184.65.200,104.228.209.40,104.250.170.171,104.55.74.35,104.62.145.108,107.193.245.33,107.217.160.112,107.222.16.143,108.16.14.171,108.167.57.40,108.204.165.42,108.212.90.47,108.217.67.241,108.232.35.212,108.248.107.246,108.249.26.161,108.255.193.173,108.39.125.98,108.48.35.82,108.82.180.34,108.85.158.196,109.160.25.136,109.164.111.129,109.247.135.249,113.119.24.91,113.150.87.158,114.201.207.72,116.64.11.104,118.194.235.42,120.156.213.137,120.88.124.175,121.91.78.2,121.98.205.100,122.199.30.140,129.228.59.214,131.150.177.18,134.22.104.129,135.125.163.82,135.129.154.242,135.135.168.83,135.148.150.198,135.181.111.231,136.243.174.119,136.35.54.224,136.51.20.119,136.59.13.227,136.62.117.115,138.201.132.222,139.68.231.75,140.228.150.188,141.126.228.189,141.149.57.92,141.255.167.250,141.95.85.55,142.56.43.134,144.137.29.181,146.59.15.26,146.71.69.103,146.90.189.86,147.81.53.12,148.251.140.28,151.177.152.134,151.67.100.128,152.243.146.128,152.44.185.166,155.4.82.77,156.146.140.123,157.180.11.159,158.220.83.76,162.197.163.32,162.200.4.171,162.202.246.164,162.204.36.245,162.247.214.205,162.249.228.218,163.123.214.76,164.215.119.118,165.188.179.98,167.248.15.113,167.88.165.17,168.228.80.14,170.203.128.89,171.96.86.230,172.94.109.225,173.208.236.58,173.208.243.38,173.24.200.71,173.241.227.243,173.63.86.43,173.86.227.73,174.100.131.254,174.160.140.219,174.173.199.30,174.20.136.103,174.21.90.70,174.26.6.50,174.76.54.122,176.106.242.172,176.38.46.162,176.76.67.83,176.9.41.164,177.32.50.167,178.140.36.127,178.200.144.108,178.252.118.74,178.39.104.171,179.152.86.9,179.43.161.186,18.162.208.118,180.129.37.31,182.209.238.48,182.52.108.223,184.152.217.8,184.171.208.109,184.58.150.3,184.58.187.79,184.95.13.14,184.96.129.12,185.12.15.13,185.141.60.36,185.152.138.74,185.154.2.3,185.157.161.87,185.24.53.34,185.97.200.21,188.137.233.39,188.237.167.51,188.243.153.116,189.55.5.201,192.164.70.224,192.182.23.82,192.253.229.123,193.104.222.143,193.110.165.111,193.94.43.171,193.95.249.3,194.145.199.26,194.8.238.108,195.140.226.154,195.240.111.6,198.28.177.96,198.48.148.76,198.53.191.83,199.167.149.246,199.230.127.169,2.248.28.126,2.58.66.98,2001:41d0:8:6aa0::1,2001:470:59b4::ff,2001:861:c66:2ca0:9085:2491:7d4f:9e93,2001:861:c66:2ca0:ccbd:c1b8:2e10:7ef,2001:9b1:10d:2e::4:912f,2001:b011:2009:90dd:19ff:bcc2:dc6e:caa3,2001:b011:2009:90dd:7928:d2c3:34af:b394,202.146.222.14,202.150.90.102,203.118.186.226,203.88.121.47,204.111.163.114,204.12.245.4,207.135.130.143,207.216.253.116,209.127.20.106,211.208.192.98,212.16.76.138,212.47.78.147,213.109.236.129,213.136.83.223,213.141.198.207,213.142.182.169,213.221.206.78,213.226.192.122,213.47.64.105,216.213.164.96,216.229.47.84,216.245.184.202,217.155.3.184,217.170.124.170,218.200.42.52,218.31.113.245,220.86.56.164,222.153.177.16,222.154.33.254,23.245.136.142,24.109.211.59,24.113.59.144,24.130.18.203,24.147.222.239,24.16.54.70,24.176.32.127,24.178.124.26,24.187.40.71,24.19.135.184,24.198.156.216,24.202.147.219,24.226.203.186,24.88.204.156,2400:2412:1c2:ed00:8c8:795b:afbb:ad7d,2405:9800:bca0:75d0:b947:eadf:25c5:5fe4,2407:4b00:4c0d:8fd:9e81:c77b:b20a:77f8,2407:4b00:4c0d:8fd:ff:ff:ff:3d,2408:8234:616:3334:3130:8c10:89b3:e1fb,2600:4041:2054:da00::17fe,2600:8801:2f80:ac::173e,2603:900b:e400:1df:ad07:ea3e:9c6e:c60a,27.252.98.12,27.32.87.112,2804:14c:34:219b::4f5,2804:6950:e:5630:2066:b7f2:c9b3:a4d4,2804:c9c:1:354c:f174:6e99:a597:1ffb,2806:2f0:5240:f865:cfb8:b896:a098:e5dc,2a00:23c8:f80e:6d01:8c5e:b515:1925:bd41,2a00:f2a:e08e:41a0:14a6:43ea:798e:a76a,2a01:e0a:154:3380:d800:a6a8:ecb5:7304,2a01:e0a:e86:2960:b98:53b0:21f4:6228,2a01:e0a:f0:13b0:7948:43c7:4333:39d2,2a02:220b:2000:f800:f52d:9a26:d179:b5cb,2a02:220b:2000:f800:fb46:25d3:84c7:20c0,2a06:63c5:8303:7b00:50f9:52e:4265:b3ee,3.16.175.255,3.211.180.220,31.190.223.238,31.21.210.206,31.46.42.22,34.208.54.193,35.129.55.111,35.133.160.185,35.140.123.29,35.82.222.134,35.83.165.92,35.83.182.185,37.114.42.51,37.128.245.86,37.25.47.141,37.34.175.124,37.34.245.49,37.59.47.160,38.179.98.161,38.34.178.137,44.219.125.103,45.23.63.218,45.249.246.224,45.47.36.160,45.93.114.178,46.175.178.3,46.19.141.178,46.227.66.138,46.24.64.60,46.249.191.157,47.141.45.50,47.144.115.243,47.149.41.219,47.160.10.230,47.183.243.207,47.187.92.112,47.45.255.48,49.158.136.43,5.161.219.121,5.183.131.110,5.196.119.233,5.56.9.159,5.8.205.138,5.9.79.112,50.113.73.100,50.125.82.209,50.175.156.202,50.213.123.122,50.5.249.23,51.38.86.114,52.90.226.234,58.168.225.214,58.226.12.148,59.14.15.215,61.245.159.236,61.77.246.20,62.195.252.247,62.210.217.126,62.80.166.146,62.93.65.111,64.118.245.38,64.223.96.231,64.253.104.118,65.30.102.222,66.129.161.70,66.160.128.215,66.52.20.190,67.180.143.80,67.193.65.177,67.225.3.243,67.240.128.50,67.241.49.48,67.85.196.122,68.101.119.121,68.103.253.106,68.129.90.52,68.146.142.211,68.185.183.72,68.203.5.191,68.21.162.120,68.98.61.233,69.206.99.57,69.226.232.231,69.36.52.44,70.113.210.71,70.16.128.65,70.170.9.35,70.70.14.92,70.78.184.60,70.82.138.163,71.10.126.229,71.126.164.150,71.183.185.118,71.204.146.116,71.227.207.165,71.237.44.127,71.247.165.11,71.31.177.1,71.79.109.128,71.85.54.8,72.179.148.45,72.187.175.134,72.206.123.63,72.224.188.0,72.249.87.49,72.255.188.46,72.66.71.155,72.81.139.70,73.154.107.37,73.160.188.10,73.181.132.4,73.186.15.145,73.190.47.58,73.208.251.19,73.213.196.110,73.231.150.185,74.131.226.86,74.214.214.84,74.91.112.145,74.96.150.228,75.132.65.164,75.143.205.69,75.67.138.54,75.84.91.224,76.18.121.164,76.235.98.101,76.28.254.53,76.64.65.183,76.73.142.42,76.86.62.33,76.9.167.215,78.108.96.228,78.153.4.77,78.46.66.29,79.116.71.137,80.102.12.58,80.244.26.192,81.95.140.101,82.116.38.140,82.2.140.5,82.37.80.176,82.66.159.237,82.66.197.211,82.67.99.238,82.68.85.205,82.76.172.101,83.167.79.9,83.217.162.87,83.252.62.212,84.202.197.114,84.38.22.135,84.47.73.41,85.118.207.197,85.191.19.95,85.195.54.157,85.220.32.157,85.255.89.244,85.50.45.74,86.110.220.58,86.128.75.32,86.150.5.215,86.201.225.172,86.238.183.93,86.253.244.62,86.28.104.37,86.52.27.8,86.60.153.66,87.124.183.82,87.196.5.240,87.79.94.221,88.13.249.4,88.134.40.111,88.147.244.250,88.98.214.124,89.139.48.172,89.171.13.82,9.138.0.151,90.184.11.207,90.240.179.255,90.248.155.122,91.127.232.108,91.153.92.32,91.155.85.151,91.157.142.175,91.190.197.20,91.201.255.25,91.204.149.107,91.215.91.254,92.154.24.7,92.189.23.141,92.205.27.36,92.27.11.82,92.27.11.86,92.27.11.87,93.123.135.12,93.125.121.226,93.240.3.172,94.19.128.204,94.198.51.247,94.198.55.181,95.138.220.244,95.141.35.117,95.216.27.32,95.31.188.110,95.79.52.193,95.84.162.152,96.244.212.63,96.245.12.214,96.52.245.135,96.59.17.81,96.81.219.106,97.85.14.255,97.96.51.52,98.121.99.54,98.165.59.5,98.191.193.194,98.193.88.70,98.210.17.106,98.225.38.106,98.230.8.85,99.109.104.206,99.157.243.27,99.17.251.211,99.172.29.2,99.255.159.147&asmap=2026/1780588800_asmap_unfilled.dat).

Feel free to continue posting the monthly updates here too.

-------------------------

b10c | 2026-07-08 11:10:12 UTC | #3

I had a look at my peer-observer node IPs in this data:

- Most of them are correctly identified as `Linux`
- Two of them are marked as `Unknown`. I think these have a stricter firewall on the hoster side
- One of them is marked as `Other/Device`, but it also sits behind a stricter firewall


If someone is running a node on Windows, it would be interesting to look it up in the CSV and report if it's correctly identified.

-------------------------

b10c | 2026-10-09 14:00:36 UTC | #4

I had another look at https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/. Happy to see that you've been updating it!

For Linux, the numbers seem relatively stable, with a slight increase (which might be variance). About 7800-7900 IPv4 and IPv6 Linux nodes. I wonder how many of these are listening on both IPv4 and IPv6 and are counted here twice. Maybe @danielabrozzoni can help with data from https://delvingbitcoin.org/t/fingerprinting-nodes-via-addr-requests/1786.  

![image|690x356](upload://Ht3ipkxJf7Ffe2JUqsWvFz3crr.png)

Similar for Windows. Somewhere around 500 nodes responded on IPv4 and IPv6.

![image|690x351](upload://9Je8teXlwyt7rPcQ1JJKQ6HnKmI.png)

Unknown, Other/Device, and Other have been rising. 

![image|690x357](upload://tncy9NnUGMnyhLnKvHmMsT2lVOs.png)

Around 100 nodes are running on MacOS:

![image|690x362](upload://btoTWQvUTd4GxhFQquUQTTvcj6s.png)


Somewhere around 150-200 nodes on BSD:

![image|690x355](upload://1aAuUX7qQjmFsERqC9dR4Q2ZzA6.png)

And around 100 are identified as Android:

![image|690x354](upload://iwZAGHeT0kjS7ngXeAoR4rwtvJj.png)

A single one is identified as Solaris.

-------------------------

danielabrozzoni | 2026-11-30 10:32:33 UTC | #5

Nice work Vinicius! I double checked in your scan results and my Linux test node is correctly identified :smile:

I am currently working on gathering some data on nodes running on multiple networks using getaddr fingerprinting, and your work very useful for me.

[quote="b10c, post:4, topic:152"]
Maybe @danielabrozzoni can help with data from https://delvingbitcoin.org/t/fingerprinting-nodes-via-addr-requests/1786 .
[/quote]


I will post here once I have data on this! (Thanks for the tag, I would have missed this otherwise :smile:)

The thing about getaddr fingerprinting is that sometimes you're sure two nodes are the same, sometimes you're sure two nodes are not the same, and often you're undecided! So having this scans can help me gather some more information and create more accurate statistics. At the same time, in the cases I'm sure two nodes are the same, I can double check that your scan also correctly identifies them as having the same OS.

Thanks for publishing your results as csv, it is very useful to me not to have to run the scan by myself, but simply pull from your github.

-------------------------

ViniciusCestarii | 2026-12-01 18:52:29 UTC | #6

Thanks b10c and Daniela!

[quote="b10c, post:4, topic:152"]
I had another look at https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/ . Happy to see that you’ve been updating it!

[/quote]

I have setup a cron job that every first day of each month runs the scanner and pushes data to the repo and I have been checking each scan so I plan to keep this running for a long time!

[quote="danielabrozzoni, post:5, topic:152"]
The thing about getaddr fingerprinting is that sometimes you’re sure two nodes are the same, sometimes you’re sure two nodes are not the same, and often you’re undecided! So having this scans can help me gather some more information and create more accurate statistics. At the same time, in the cases I’m sure two nodes are the same, I can double check that your scan also correctly identifies them as having the same OS.

[/quote]

Pretty interesting use case Daniela! I am now also publishing enrich-scans that also contains AS and user_agent for an IP, which could also be useful to determine if two nodes are the same or not.

I want to note that nmap scans IPv6 differently from IPv4 and is more [conservative](https://nmap.org/book/osdetect-guess.html#osdetect-guess-ipv6) yielding more uknown os results. I plan to document this and maybe build a custom nmap that is less conservative for IPv6 and tries to yield best effort guesses anyway while keeping the filter of less 70% accuracy guesses.

The data are kinda unstable between scans because I have been learning a lot and fixing some points. I always document changes on [CHANGELOG.md](https://github.com/ViniciusCestarii/bitcoin-node-os-fingerprint/blob/master/CHANGELOG.md).

I also made a new interface for visualizing OS guesses by AS: https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/as-map.html?scan=scan-2026-12-01 and OS guesses by https://viniciuscestarii.github.io/bitcoin-node-os-fingerprint/versions.html?scan=scan-2026-12-01. I plan to analyse it and cook a new bnoc post with results.

-------------------------

