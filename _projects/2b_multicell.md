---
layout: page
title: Multi-Cell O-RAN Slicing (ongoing)
description: Sharing 5G resources across neighboring cells that interfere with each other, using graph neural networks
img: assets/img/cards/multicell.svg
importance: 3
category: research
---

<link rel="stylesheet" href="/assets/css/fd.css">

_Ongoing Ph.D. research at USC._

**The problem.** A 5G network serves different services at the same time: **URLLC** (ultra-reliable, low-latency, for example robots on a factory floor) and **eMBB** (high data rate, for example phones and laptops). Each cell decides how much spectrum to give each service and where to put it. But neighboring cells interfere over the air: if a nearby cell uses the same frequencies, my signal gets worse. And cells cannot coordinate quickly with each other.

<div class="fd-fig">
<h5>The idea</h5>
<div class="fd-flow">
<div class="fd-step"><i class="fa-solid fa-diagram-project"></i><b>1. Map the interference</b><span>build a directed interference graph per slice: which cell hurts which, and how much</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step fd-hl"><i class="fa-solid fa-brain"></i><b>2. Predict</b><span>a graph neural network (gated message passing over interfering cells) predicts each slice's reliability and remaining capacity</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step"><i class="fa-solid fa-sliders"></i><b>3. Decide</b><span>slicing controllers size and place URLLC and eMBB resources in every cell, without fast coordination</span></div>
</div>
</div>

This builds on my [LLM-evolved O-RAN controllers](/projects/1_oran_llm/) for a single cell, and on the graph-model design from my [throughput prediction](/projects/2_gnn_throughput/) and [SpilloverNet](/projects/4_spillover/) work.
