---
title: Half of each Puma worker was in swap
date: 2026-12-06
summary: 'The app felt slow, and the queries looked guilty. The server had 913 MB of RAM and three Puma workers at about 280 MB each, with 583 MB of swap in use and each worker waiting on disk for half its memory.'
topics: [Ruby and Rails, AWS]
---

"The app has felt slow lately, can you figure out why." The first place I looked was the database: a request log with 196 requests over one second since November 18, and the dashboard taking 7 to 16 seconds at its worst. The pages that were slow were the ones with the most rows. It looked like N+1 queries.

Then I timed pages from outside. A page used in the last minute answered in 5 to 50 ms. After five minutes with no traffic, the first visits took 200 to 900 ms again, and the same query was fast on the second visit. A cold query cache does that, but so does memory that has been paged out, and the second answer does not need the disk.

The server answered it in one look:

```
Mem:   913   601   60   2   384   312
Swap: 1023   583  440
```

Three Puma workers at about 280 MB each do not fit in 913 MB of RAM. The kernel had moved 125 to 140 MB of each worker into swap, about half of every process. Ruby garbage collection takes 5 to 30 ms normally. On that box a single request spent 700 to 1,100 ms in GC, because the collector was walking memory that was on disk.

I fixed the memory instead of the queries:

- one Puma worker instead of three in the Ansible role
- preload clients, line items and payments on the pages that read them
- remove the New Relic agent, which held a second copy of the app's memory
- fingerprinted assets cached for a year in nginx, log level back to info

The query work was still worth doing. The clients page went from 140 queries to 9, and the invoices page from 104 to 10, with byte-identical HTML. But that change alone would not have fixed a server that answers in 900 ms with an empty query cache.

A day later, with one worker and preloading, swap was 85 MB instead of 583 MB, and Puma itself had 0 MB in swap instead of 611 MB. The request log went from 196 requests over one second to none, p50 from 29 ms to 9 ms, p90 from 526 ms to 52 ms, and GC time per request from 5.8 ms to 0.3 ms.

Memory pressure looks like a slow application. Check `free -m` and `swapon --show` before you open the query log.
