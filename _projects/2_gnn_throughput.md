---
layout: page
title: Throughput Prediction for Wireless Networks
description: An exact model, then D-GCN, a fast graph neural network used to optimize the network (ICCCN 2025, WiOpt 2026)
img: assets/img/cards/gnn.svg
importance: 6
category: research
related_publications: true
---

<link rel="stylesheet" href="/assets/css/fd.css">

**The problem.** In Wi-Fi-like networks (p-CSMA), devices share one channel. If a nearby device is sending, I must wait, or we collide. So how much data each device gets (its throughput) depends on the whole network, and we want to predict it for every device.

<div class="fd-fig">
<h5>Why this is hard</h5>
<div class="fd-flow">
<div class="fd-step"><i class="fa-solid fa-hand-pointer"></i><b>My attempt</b><span>how often I try to send</span></div>
<div class="fd-arrow"><i class="fa-solid fa-plus"></i></div>
<div class="fd-step"><i class="fa-solid fa-user-group"></i><b>My neighbors</b><span>how often they <em>really</em> send, which is less than they try, because their own neighbors block them</span></div>
<div class="fd-arrow"><i class="fa-solid fa-plus"></i></div>
<div class="fd-step"><i class="fa-solid fa-diagram-project"></i><b>And so on</b><span>effects travel across the whole network</span></div>
</div>
<div class="fd-cap">There is no closed form, and exact computation gets very expensive as the network grows.</div>
</div>

### Step 1: an exact model (ICCCN 2025)

I derived an exact Markov chain of the whole network, for any topology and a different packet length per device.

<div class="fd-big-row">
<div class="fd-big"><div class="fd-k">Exact model</div><span class="fd-to">0.14%</span><p>from simulation</p></div>
<div class="fd-big"><div class="fd-k">Earlier approximation</div><span class="fd-to">48–62%</span><p>underestimate on a star network</p></div>
<div class="fd-big"><div class="fd-k">The catch</div><span class="fd-to">&gt;1,000 s</span><p>the exact model did not finish at 10 nodes (T = 3); the state space grows exponentially</p></div>
</div>

### Step 2: a fast learned model, D-GCN (WiOpt 2026)

A graph neural network whose design follows the physics of the problem:

<div class="fd-grid">
<div class="fd-card">
<svg class="fd-svg" viewBox="0 0 260 130" role="img" aria-label="Decoupled self and neighbor paths">
<circle cx="24" cy="38" r="15" class="bg accs" stroke-width="2"/><text x="24" y="43" text-anchor="middle" class="t">pᵢ</text>
<rect x="58" y="24" width="96" height="28" rx="6" class="acc"/><text x="106" y="43" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">self path</text>
<circle cx="16" cy="88" r="7" class="mut"/><circle cx="32" cy="100" r="7" class="mut"/><circle cx="16" cy="112" r="7" class="mut"/>
<rect x="58" y="84" width="96" height="28" rx="6" class="mut"/><text x="106" y="103" text-anchor="middle" class="t">neighbor path</text>
<line x1="40" y1="38" x2="56" y2="38" class="muts" stroke-width="2"/><line x1="40" y1="98" x2="56" y2="98" class="muts" stroke-width="2"/>
<line x1="154" y1="38" x2="186" y2="62" class="muts" stroke-width="2"/><line x1="154" y1="98" x2="186" y2="74" class="muts" stroke-width="2"/>
<circle cx="198" cy="68" r="13" class="acc"/><text x="198" y="73" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">+</text>
<line x1="212" y1="68" x2="228" y2="68" class="muts" stroke-width="2"/><text x="244" y="73" text-anchor="middle" class="t">Θᵢ</text>
</svg>
<h4>1. Decoupled paths</h4><p>My own sending rate and the slow-down from my neighbors play different roles, so they go on separate paths.</p></div>

<div class="fd-card">
<svg class="fd-svg" viewBox="0 0 260 130" role="img" aria-label="Sum not average: one neighbor versus four neighbors">
<line x1="28" y1="65" x2="66" y2="65" class="muts" stroke-width="2"/>
<circle cx="24" cy="65" r="9" class="mut"/><circle cx="76" cy="65" r="16" class="acc"/><text x="76" y="70" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">A</text>
<line x1="150" y1="28" x2="183" y2="56" class="muts" stroke-width="2"/><line x1="238" y1="28" x2="205" y2="56" class="muts" stroke-width="2"/>
<line x1="150" y1="102" x2="183" y2="74" class="muts" stroke-width="2"/><line x1="238" y1="102" x2="205" y2="74" class="muts" stroke-width="2"/>
<circle cx="146" cy="24" r="9" class="mut"/><circle cx="242" cy="24" r="9" class="mut"/><circle cx="146" cy="106" r="9" class="mut"/><circle cx="242" cy="106" r="9" class="mut"/>
<circle cx="194" cy="65" r="16" class="acc"/><text x="194" y="70" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">B</text>
<text x="50" y="104" text-anchor="middle" class="tl">1 busy neighbor</text><text x="194" y="126" text-anchor="middle" class="tl">4 busy neighbors</text>
</svg>
<h4>2. Sum, not average</h4><p>Four busy neighbors hurt more than one. An average would treat A and B the same; a sum does not.</p></div>

<div class="fd-card">
<svg class="fd-svg" viewBox="0 0 260 130" role="img" aria-label="Per-neighbor gate: an active neighbor has a large gate, a silenced neighbor a small one">
<circle cx="28" cy="65" r="14" class="bg accs" stroke-width="2"/><text x="28" y="70" text-anchor="middle" class="t">u₁</text>
<line x1="43" y1="65" x2="106" y2="65" class="accs" stroke-width="6"/><polygon points="104,56 120,65 104,74" class="acc"/>
<circle cx="136" cy="65" r="16" class="acc"/><text x="136" y="70" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">C</text>
<line x1="197" y1="65" x2="158" y2="65" class="muts" stroke-width="2" stroke-dasharray="5 4"/>
<circle cx="211" cy="65" r="14" class="bg muts" stroke-width="2"/><text x="211" y="70" text-anchor="middle" class="t">u₂</text>
<line x1="222" y1="55" x2="244" y2="28" class="muts" stroke-width="2"/><line x1="225" y1="65" x2="248" y2="65" class="muts" stroke-width="2"/><line x1="222" y1="75" x2="244" y2="102" class="muts" stroke-width="2"/>
<circle cx="247" cy="24" r="7" class="mut"/><circle cx="252" cy="65" r="7" class="mut"/><circle cx="247" cy="106" r="7" class="mut"/>
<text x="76" y="50" text-anchor="middle" class="tl">large gate</text><text x="180" y="50" text-anchor="middle" class="tl">small</text>
</svg>
<h4>3. A learned gate per neighbor</h4><p>u₂'s own neighbors keep it quiet, so it blocks C less. The gates show how the model weights each neighbor.</p></div>
</div>

<div class="fd-fig">
<h5>Prediction error (NMAE, lower is better)</h5>
<div class="fd-bar fd-ours"><span>D-GCN (ours)</span><div class="fd-track"><div class="fd-fill" style="width:4.4%"></div><span class="fd-val">3.3%</span></div></div>
<div class="fd-bar"><span>GINE</span><div class="fd-track"><div class="fd-fill" style="width:6.3%"></div><span class="fd-val">4.7%</span></div></div>
<div class="fd-bar"><span>GIN</span><div class="fd-track"><div class="fd-fill" style="width:28.5%"></div><span class="fd-val">21.4%</span></div></div>
<div class="fd-bar"><span>Standard GCN</span><div class="fd-track"><div class="fd-fill" style="width:85%"></div><span class="fd-val">63.9%</span></div></div>
</div>

### Step 3: use it to optimize the network

D-GCN is differentiable, so we can tune how often every device sends by gradient ascent, instead of calling the slow exact model hundreds of times.

<div class="fd-big-row">
<div class="fd-big"><div class="fd-k">Speed</div><span class="fd-to">~0.7 ms</span><p>per prediction, flat from 5 to 10 nodes; 195,770× faster than the exact model at 9 nodes (T = 3)</p></div>
<div class="fd-big"><div class="fd-k">Optimization</div><span class="fd-to">13,621×</span><p>faster than optimizing with the exact model (0.352 s vs. 4,799.2 s, 10 nodes, T = 2)</p></div>
<div class="fd-big"><div class="fd-k">Quality</div><span class="fd-to">0.21–0.28%</span><p>below the exact optimizer's result</p></div>
</div>

**Code:** [ANRGUSC/predictCSMA](https://github.com/ANRGUSC/predictCSMA)
