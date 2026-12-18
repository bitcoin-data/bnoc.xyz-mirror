# Tx-Spy: Brno University of Technology (147.229.8.240, anton1.fit.vutbr.cz, AS197451)

b10c | 2026-12-09 05:19:43 UTC | #1

Brno University of Technology (`147.229.8.240`, `anton1.fit.vutbr.cz`, AS197451) holds long-lived inbound connections to reachable nodes, usually two per node, and has done so for multiple years. They use the `/bitcoinj:0.16.5/Bitcoin Wallet:10.26/` user agent, but it don't behave like one. The peer just stays connected, listens to our transaction announcements, and sends `getaddr` every 10 minutes. It's likely a passive monitor collecting transaction and address announcements, and possibly the collector behind netsearch.cz's COINØMON, a product for law enforcement from a university spin-off.

### Summary

- Addresses:
  - `147.229.8.240`
  - `2001:67c:1220:808:0:3110:93e5:8f0` and `2001:67c:1220:808:0:3120:93e5:8f0` (the last 32 bits are `147.229.8.240` in hex)
  - earlier it used `2001:67c:1220:808:d5:a28:cc2:27c5` and `2001:67c:1220:808:f6:d81b:74a:ae60`, and from January to August 2026 changing addresses in `2001:67c:1220:808::/64`
  - the same client also connects to onion nodes over Tor, with shorter connections
- It seems to be two instances on one host, each making one connection to every listening address it knows. So a node usually sees two connections from `147.229.8.240`, and a node reachable over IPv6 up to two more, one from each IPv6 address. Sometimes only one of the two instances is connected for a while.
- Version message: `/bitcoinj:0.16.2/Bitcoin Wallet:10.26/`, protocol 70017, no service flags, `txrelay=1`, `us=[::]:0`, v1 transport, random nonce. `blocks` is the current tip, although it never asks for headers.
- On 2026-10-22, they changed their user agent from `..Bitcoin Wallet:9.26/` to `..Bitcoin Wallet:10.26/` and protocol version 70016 to 70017. Both user agents are real releases of the app with the matching bitcoinj version, but bitcoinj 0.16 announces protocol 70013 and has no periodic `getaddr`.
- After the handshake it only sends:
  - `getaddr` every 600 s
  - `ping` every 120 s
  - `pong` in reply to pings
- Core ignores all but the first `getaddr` (`Ignoring repeated "getaddr"`).
- Because it sets the relay flag, a node announces every transaction to it. It never requests a transaction.
- The connections are long-lived. It doesn't disconnect on its own; connections stay open for weeks and end when the client restarts. If a node drops it, it's back within minutes. On nodes with full inbound slots it gets evicted and keeps retrying.
- It finds new nodes quickly, within minutes of a node becoming reachable.


A typical connection:

| Time | Event |
|---|---|
| 0 s | `version`, then `sendaddrv2`, `verack` |
| +1 s | `getaddr`, `ping` |
| +2 min | `ping` |
| … | `ping` every 120 s |
| +10 min | `getaddr` |
| … | `getaddr` every 600 s |

-------------------------

b10c | 2026-12-08 21:10:56 UTC | #2

This is a likely candidate for the operator: namely netsearch.cz and COINØMON

- [netsearch.cz](https://www.netsearch.cz/products/coinomon/) sells COINØMON, "a comprehensive cryptocurrency analytics tool designed for law enforcement agencies and fintech/regtech companies", with "network intelligence, such as IP geolocation and peer activity". The page says their products "originated from our cooperation with research institutions".
- One of its co-founders is an assistant professor at the same faculty and gave an [ISS World webinar in October 2022](https://www.issworldtraining.com/ISS_WEBINARS/2022SeptBrno.htm), "Challenges in Geolocating Cryptocurrency Transactions for Law Enforcement Investigators", with the topics "Transaction geolocation - how to bind committed cryptocurrency transaction with IP address" and "How to monitor cryptocurrency peers and their activities at the network layer". The speaker bio there calls Netsearch "a university spin-off company".
- The faculty's [NES@FIT research group](https://www.fit.vut.cz/research/group/nes@fit/.en) lists Netsearch as a cooperation partner and currently offers the thesis topic "Use of Network Intelligence for deanonymization of cryptocurrency users".


netsearch.cz and the university are closely tied:

- According to the Czech company register, netsearch s.r.o. (founded 2015) has three main shareholders, who are all assistant professors at the faculty's Department of Information Systems. One of them supervised and another reviewed the two monitoring theses below.
- The faculty lists netsearch as a [partner](https://www.fit.vut.cz/cooperation/partner-detail/2503/.en), "mainly interested in password recovery, blockchain analysis and computer traffic forensics", with customers that "include government institutions, law enforcement agencies and fintech companies".
- The same page lists four contract-research agreements between the faculty and netsearch for 2025 and 2026 (titles in Czech, translations by an LLM). They are about the "preparation, validation and verification" of [data related to the operation/traffic of cryptocurrency networks](https://www.fit.vut.cz/research/project/c37200/.en) and, for 2026, of [data of peers of cryptocurrency networks](https://www.fit.vut.cz/research/project/c38403/.en). The pages give titles only.
- The [public contracts register](https://smlouvy.gov.cz/vyhledavani?party_idnum=04572840) shows a lease between the university and netsearch for an office and a laboratory, and a licence agreement for a utility model.
- Both are partners in the EU project [COW](https://www.thecowproject.eu/) (Internal Security Fund - Police, 2025 to 2027), coordinated by the university, together with several European police agencies. The university's part "involves analysis of cryptocurrency-related network traffic".
- The [ISS World Europe 2027 agenda](https://www.issworldtraining.com/iss_europe/) has a session by three researchers of the university on "monitoring of cryptocurrency networks and their peers with the help of network intelligence" and "geolocating cryptocurrency transaction with IP address or originator".



The same group supervised three theses (in Czech, translations by an LLM):

- [Cryptocurrency Node Monitoring](http://hdl.handle.net/11012/191685) (bachelor's thesis, 2020, [faculty record](https://www.fit.vut.cz/study/thesis/23067/.en)). Monitors nodes in the Bitcoin P2P network and estimates the network size, using "the Bitcoin Core client without any modification". The supervisor's assessment says the system "is run as a prototype on two school servers" and that "the plan is to provide its data to the relevant security forces". It also says the outputs are counted on for "follow-up research (regarding monitoring and forensic analysis of the Bitcoin network)".
- [Peer Analysis in the Cryptocurrency Networks](http://hdl.handle.net/11012/249142) (master's thesis, 2021, [faculty record](https://www.fit.vut.cz/study/thesis/23557/.en), [full text](https://www.fit.vut.cz/study/thesis-file/23557/23557.pdf), Czech), also presented as [BiNMon - Bitcoin Network Monitor](https://excel.fit.vutbr.cz/submissions/2021/052/52.pdf) (Czech). An unmodified Bitcoin Core that "connects to all reachable nodes on the network". It ran for more than two months. It is configured with `maxconnections=100000` and `feefilter=0`, captures its own traffic with tcpdump, and stores for every transaction the first 100 nodes that announced it, with timestamps. The conclusion says the platform "can also be used in the fight against illegal activity that takes place through the Bitcoin cryptocurrency". The supervisor's assessment says parts of the work "were presented to security forces, who showed sincere interest in selected outputs", and that "with regard to protection against disclosure of certain principles" publication of the thesis was postponed by the maximum possible period, three years. It calls the results "extremely valuable for anyone who deals with correlations of activities in the blockchain and in the network". The reviewer notes the application collects "metadata about clients and transactions being carried out" and can be connected to "other systems dealing with transaction analysis".
- [Deanonymization Heuristics for Cryptocurrencies](https://www.fit.vut.cz/study/thesis/21564/.en) (master's thesis, 2019). Blockchain-level clustering, not the P2P network.

The two monitoring theses are built on unmodified Bitcoin Core, so neither is this client, which announces a bitcoinj user agent. But they show that the group has been connecting to all reachable nodes since at least 2020, that recording which nodes announce a transaction first was part of it, and that security forces were the intended recipient of the data.

-------------------------

b10c | 2026-12-08 23:43:06 UTC | #3

Tracked as https://bitcoin-noc.github.io/network-entities/brno-university/

-------------------------

