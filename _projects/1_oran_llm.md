---
layout: page
title: LLM-Evolved O-RAN Controllers
description: An LLM writes readable Python controllers for 5G network slicing, deployed on the live NSF POWDER testbed
img: assets/img/cards/oran.svg
importance: 2
category: research
related_publications: true
---

<link rel="stylesheet" href="/assets/css/fd.css">

**The problem.** A 5G base station shares its radio resources between "slices", for example a guaranteed slice with a throughput target and a best-effort slice. When the channel changes, the split must change too. Deep reinforcement learning can learn this, but its rules are hidden inside a neural network. **Can we keep the adaptivity and still read the rules?**

**Our approach.** An LLM writes the controller as a short Python program. Evolutionary search keeps improving it, offline. Then the best program runs on the network as it is.

<div class="fd-fig">
<h5>How a controller is made</h5>
<div class="fd-flow">
<div class="fd-step"><i class="fa-solid fa-robot"></i><b>1. LLM writes</b><span>a Python controller, or edits a good one</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step"><i class="fa-solid fa-flask"></i><b>2. Simulator scores</b><span>calibrated to the real POWDER testbed</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step"><i class="fa-solid fa-dna"></i><b>3. Keep the best</b><span>and mutate again</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step fd-hl"><i class="fa-solid fa-tower-cell"></i><b>4. Deploy unchanged</b><span>as an xApp on real 5G hardware, with no LLM in the loop</span></div>
</div>
<div class="fd-cap">Steps 1–3 happen offline. Only the selected Python program runs on the network.</div>
</div>

**On real hardware.** During a sustained channel fade, the guaranteed slice could not reach its target anymore. The evolved controller noticed this and gave those resources to the best-effort slice.

<div class="fd-fig">
<h5>Best-effort throughput during a deep fade, NSF POWDER 5G testbed (Mbps)</h5>
<div class="fd-bar"><span>Best static split</span><div class="fd-track"><div class="fd-fill" style="width:57%"></div><span class="fd-val">158.2</span></div></div>
<div class="fd-bar fd-ours"><span>LLM-evolved (ours)</span><div class="fd-track"><div class="fd-fill" style="width:82.5%"></div><span class="fd-val">228.6 (+44.5%)</span></div></div>
<div class="fd-bar"><span>PPO (deep RL)</span><div class="fd-track"><div class="fd-fill" style="width:85%"></div><span class="fd-val">235.6</span></div></div>
<div class="fd-cap">PPO is a little higher, but its policy is a neural network. Ours is a short program that engineers can read and edit.</div>
</div>

**Why readable code matters.** Because the controller is source code, a person can read it, find a mistake and fix it.

<div class="fd-big-row">
<div class="fd-big"><div class="fd-k">One-line fix</div><span class="fd-from">79.9%</span><span class="fd-to">2.2%</span><p>SLA misses after correcting one line of a controller (one calibration experiment)</p></div>
<div class="fd-big"><div class="fd-k">Search beats prompting</div><span class="fd-from">16.3%</span><span class="fd-to">51.0%</span><p>mean normalized gain on held-out traces: prompting alone vs. evolution from a starting program</p></div>
</div>

<div class="fd-fig">
<h5>Mean normalized gain on held-out traces (four-slice simulation, same proposal budget)</h5>
<div class="fd-bar"><span>Prompting alone</span><div class="fd-track"><div class="fd-fill" style="width:27%"></div><span class="fd-val">16.3%</span></div></div>
<div class="fd-bar"><span>Evolution from scratch</span><div class="fd-track"><div class="fd-fill" style="width:53.5%"></div><span class="fd-val">32.1%</span></div></div>
<div class="fd-bar fd-ours"><span>Evolution from a starting program</span><div class="fd-track"><div class="fd-fill" style="width:85%"></div><span class="fd-val">51.0%</span></div></div>
</div>

**Next (ongoing).** [Many cells that share the same frequencies](/projects/2b_multicell/), using a graph model of inter-cell interference built on the same ideas as my GNN work.

This work is part of my project in the 2026 NSF CyberPowder Fellows Program, _AI-Driven Resource Optimization for Open RAN Wireless Infrastructure_.

**Paper:** _Evolving Inspectable O-RAN Slicing xApps with LLMs_ (submitted to IEEE ICC 2027). Preprint: [arXiv:2609.27337](https://arxiv.org/abs/2609.27337)
