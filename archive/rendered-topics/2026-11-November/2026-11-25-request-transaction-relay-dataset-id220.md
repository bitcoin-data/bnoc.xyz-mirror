# Request: Transaction relay dataset

seed-cat | 2026-11-25 19:20:30 UTC | #1

Wondering if anyone has historical transaction relay data?  I would like to compare different relay policies, e.g. increasing the sat/byte to RBF.  Ideally I would have:

* When a transaction was first seen in the mempool
* Txid alone is okay, but would be good to have raw transaction data in case the tx did not confirm

Ideal time period would cover recent years.

-------------------------

b10c | 2026-11-25 19:12:35 UTC | #2

Can you specify a bit more what you are looking for? Are you looking for timestamps when a node received a transaction? Do you need the full transaction, or are txids enough? Are you interested in per-node data (and if so why?) or is "at this timestamp some node in the network saw a transaction first" enough? What would an ideal dataset look like for you and what would you use it for? This usually helps the people with data to know if their data might be a good fit.

Feel free to update the OP with this.

-------------------------

b10c | 2026-12-01 00:13:55 UTC | #3

I recently met with a few other researchers and came to the realization that we have a bunch of transaction arrival timestamps in various forms that sit on a disk somewhere, but aren't published for research yet. There is motivation to make these available to the public in either one or multiple datasets.

The timestamps I have are from two sources:

1. subscribing to what a Bitcoin Core node told me roughly between 2021 and 2024 via the real-time ZMQ interface
2. from running Bitcoin Core nodes with detailed debug logging as part of my https://public.peer.observer network monitoring since early 2024

I'm happy to make both of these publicly available for use in research. I'm happy to put it on my list for sometime soon! Probably starting with no. 2.

In the meanwhile, here are some other datasets that have transaction arrival timestamps:

- https://bitcoin-data.github.io/datasets/mempool-transaction-interarrival/
- https://bitcoin-data.github.io/datasets/mempool-transaction-auditing/
- https://bitcoin-data.github.io/datasets/inv-timing-traces/

-------------------------

