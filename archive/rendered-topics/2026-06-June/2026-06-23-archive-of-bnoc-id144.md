# Archive of BNOC

b10c | 2026-06-23 14:09:14 UTC | #1

Similar to https://delvingbitcoin.org/t/public-archive-for-delving-bitcoin/87 , I’m using the `discourse-archive` tool to scrape the content here for archival.

To test the archive, I’m also generating a mirror from the archive: [https://mirror.b10c.me/bnoc-xyz/](https://mirror.b10c.me/bnoc-xyz/)

-------------------------

b10c | 2026-12-18 01:00:51 UTC | #2

there's now also a GitHub hosted version of this

https://github.com/bitcoin-data/bnoc.xyz-mirror

with https://bitcoin-data.github.io/bnoc.xyz-mirror/ as GitHub Pages version

-------------------------

sorukumar | 2026-12-21 18:15:04 UTC | #3

Thanks for setting up the mirror. I've started ingesting  b-noc to our open Bitcoin R&D data pipeline now.

We are pulling [`bitcoin-data/bnoc.xyz-mirror`](https://github.com/bitcoin-data/bnoc.xyz-mirror) into [`orange-dev-data`](https://github.com/bitcoindatalabs/orange-dev-data) ([`bnoc.py`](https://github.com/bitcoindatalabs/orange-dev-data/blob/main/scripts/01_ingest/bnoc.py)) alongside Bitcoin Core commits/PRs, BIPs, the bitcoin-dev mailing list, and Delving Bitcoin.

these are the front end of the data:
- **Discussions (with a dedicated b-NoC tab):** https://orange-dev.bitcoindatalabs.org/pulse.html (full tracker: https://orange-dev.bitcoindatalabs.org/)
- **Contributor profiles & collaboration network (now with b-NoC links & post counts):** https://network.bitcoindatalabs.org/
- **This Week in Bitcoin (weekly digest):** https://twib.bitcoindatalabs.org/
- **Pipeline & open datasets:** [`bitcoindatalabs/orange-dev-data`](https://github.com/bitcoindatalabs/orange-dev-data)

 Got this merged today. Let me know if anything is broken.

-------------------------

