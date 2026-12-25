# From Infrastructure as Code to Management as Code: Building AI Engineering Teams on an NVIDIA DGX Spark

TL;DR: I run local AI coding agents on one DGX Spark in a home lab, through a relay on my workstation. This article describes what I built, what I measured, and what I am still unsure about: pinning model settings, proving them with measurements, deciding which agents may edit files and which may only propose, and writing down what I decided.

I started this because I wanted a coding agent that could run without sending my code to a cloud service. I have one ARM64 machine with a GB10 chip and 128 GiB of unified memory. That is enough to serve a large mixture-of-experts model locally, and not enough to be careless about how I use it. Unified memory is shared between CPU and GPU work. It is not spare capacity. Every decision below follows from that constraint.

## The shape of the system

The workstation runs my coding agent and a small loopback relay. The relay authenticates with a token held in memory, calls one fixed helper over SSH, and the helper loads the model if it is not already running before streaming the reply. No inference port is open on any network. Normally one model is resident at a time. Switching models is automatic and slow on first use, sometimes several minutes.

I serve the models with vLLM behind an OpenAI-compatible API. My production default is a Qwen-family mixture-of-experts model using NVIDIA NVFP4 weights, MTP3 speculative decoding, a 4 GiB FP8 KV cache, 32,768 context, and four sequences. I chose that after fresh-engine measurements, not after a demo. In a head-to-head run on a 4,127-token input, FP8 decoded slightly faster per stream, 76.83 tokens per second against 72.47, but NVFP4 used far less memory, 50.43 GiB available against 36.80 GiB, and won on four-client aggregate throughput. FP8 passed one more coding task on a 12-case sample. I still chose NVFP4, because headroom on unified memory mattered more to me than one extra pass in a small sample. The 100 tokens per second single-stream objective is still open, and warm repeated-prefix numbers do not prove it.

I also run a second model, Glimmer, with NVFP4 weights and a DFlash2 assistant, and a third model that is served but not a default. I keep a separate record of every experiment, including the ones that lost. TensorRT-LLM served the checkpoint but lost the raw-completion comparison to vLLM. SGLang ran as a smoke test only. I recorded both instead of quietly dropping them.

## The 32K context cap

Glimmer stalled during compaction. The server accepted a 32K context and truncated what it received, so compaction could not complete. I fixed it server-side, 64K context with a 16 GiB KV cache, and set my client ceiling to 48K context plus 8K output. Compaction completes now.

Two other models share the same structural 32K cap. I have left them unchanged by decision, not by oversight, and I wrote that down. When an agent stalls, check the context path before blaming the model. That sentence saved me more time than any tuning I did.

## Agents that may act, and agents that may only propose

I run three supervisor teams. One, built on Glimmer, has workers that can edit files and run commands on the workstation. The other two are proposal-only: the Spark0 team is built on the Qwen model, and the Hybrid team is built on Glimmer with locally generated synthetic plans. Their workers are denied every tool by permission configuration. They produce proposals. A human or the execution-capable team acts on them.

This is a trust decision, not a performance feature. A cheaper team that edits files is a security boundary change. I made the boundary explicit in configuration, reviewed like code. The hybrid team has no cloud transport at all. I have a proposed design for approved cloud handoffs, with the exact payload reviewed before anything is sent. Nothing has been sent.

## What the delivery pilots actually showed

I ran six two-module Python tasks, twice per configuration, with a batch clock that includes model switching, repairs, review, and returning to the default engine. The Qwen model building and Glimmer reviewing accepted 10 of 12. Glimmer building and a fresh Glimmer reviewing accepted 11 of 12. Glimmer with a synthetic plan accepted 12 of 12. All 33 accepted drafts passed a second offline audit in a disposable container.

That is a small sample. I am reporting it as a sample, not as a ranking with authority. On this sample, the heterogeneous pair was better at first pass, and the local team was faster end to end. Single versus multi-agent remains a hypothesis I intend to test properly. Generated code runs only in a disposable, networkless container: fixed image, read-only filesystem, no network, unprivileged user, tight memory and process limits. Testing a draft should not require trusting it.

## Management as code

What I would take to a team is the habit of treating agent permissions, model settings, review requirements, and acceptance gates as configuration that gets reviewed, versioned, and explained in decision records. I write an ADR for each real decision: the context, the alternatives, the choice, and what follows from it. I label everything as verified, not fully validated, experimental, proposed, or abandoned, because "we tried it" and "it works" are different claims.

I have published a portfolio repo, training-sparky, with the sanitized configuration examples, the benchmark methodology, the recorded results, and the decision records. It also contains the experiments I still want to run: closing a 100-run handoff gate, fixing the same context cap on the other two models, measuring single versus multi-agent properly, and a proposed local area network inference API that is not built yet. OpsOEK, an operations knowledge application, appears only as a proposed idea in that roadmap. It is not implemented, and I do not want to imply otherwise.

Local inference will not replace engineering teams. It changes what a small team can do privately, and it forces the questions a larger team would have to answer anyway: who may act, who verifies, what is measured, and what happens when the agent stalls. I would rather answer those questions on one machine in my lab, with the evidence in public, than discover them in production.
