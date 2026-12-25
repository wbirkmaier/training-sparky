TL;DR: I run local AI coding agents on one DGX Spark in a home lab, through a relay on my workstation. No inference port is open on any network. Normally one model is resident. This post covers what I built, what I measured, and the limits.

I pinned a production default after fresh-engine measurements, not a demo: NVFP4 weights with MTP3 speculative decoding. I fixed a compaction stall that came from a 32K context cap on the server, raising it to 64K. And I made two of my three agent teams proposal-only by permission configuration. Their workers cannot edit files. A human or the execution-capable team acts on their proposals.

I ran six two-module tasks twice per configuration, for example building a small CLI tool and its test file. The heterogeneous builder and reviewer pair was better at first pass. The local team was faster end to end. Small sample, so I am reporting it as a sample, not a ranking.

I published the sanitized configs, benchmark methodology, recorded results, and decision records as training-sparky. The next experiments, including a 100-run handoff gate, are in the roadmap.

#LocalAI #DGXSpark
