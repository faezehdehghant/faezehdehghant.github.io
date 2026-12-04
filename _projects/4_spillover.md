---
layout: page
title: SpilloverNet
description: Whom to treat when people influence each other and respond differently — a GNN for spillover effects
img: assets/img/cards/spillover.svg
importance: 7
category: research
related_publications: true
---

<link rel="stylesheet" href="/assets/css/fd.css">

**The problem.** We have a limited budget of treatments: vaccines, ads, tutoring, job training. Whom should we treat? Treating one person also helps their contacts (spillover). But people respond differently, and a **strong responder helps their neighbors more** than a weak one.

<div class="fd-grid">
<div class="fd-card">
<svg class="fd-svg" viewBox="0 0 260 120" role="img" aria-label="Treating a strong responder gives a large spillover">
<circle cx="50" cy="60" r="24" class="acc"/><text x="50" y="65" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">j</text>
<line x1="76" y1="60" x2="170" y2="60" class="accs" stroke-width="8"/><polygon points="166,48 186,60 166,72" class="acc"/>
<circle cx="210" cy="60" r="20" class="bg muts" stroke-width="2"/><text x="210" y="65" text-anchor="middle" class="t">i</text>
<text x="50" y="104" text-anchor="middle" class="tl">treated, strong</text><text x="130" y="44" text-anchor="middle" class="tl">large spillover</text>
</svg>
<h4>Treat j (strong responder)</h4><p>i gets a lot of indirect benefit.</p></div>
<div class="fd-card">
<svg class="fd-svg" viewBox="0 0 260 120" role="img" aria-label="Treating a weak responder gives a small spillover">
<circle cx="50" cy="60" r="14" class="acc"/><text x="50" y="65" text-anchor="middle" class="t" style="fill:var(--global-bg-color)">k</text>
<line x1="66" y1="60" x2="176" y2="60" class="accs" stroke-width="2"/><polygon points="174,54 186,60 174,66" class="acc"/>
<circle cx="210" cy="60" r="20" class="bg muts" stroke-width="2"/><text x="210" y="65" text-anchor="middle" class="t">i</text>
<text x="50" y="104" text-anchor="middle" class="tl">treated, weak</text><text x="130" y="44" text-anchor="middle" class="tl">small spillover</text>
</svg>
<h4>Treat k (weak responder)</h4><p>Same connection to i, much less benefit.</p></div>
</div>

Personal traits explain only part of how strongly someone responds. So a model that sees only traits and who was treated **cannot tell j from k**. Under the paper's assumptions, we prove that any such model has an error floor it cannot go below.

**Our approach.**

<div class="fd-fig">
<div class="fd-flow">
<div class="fd-step"><i class="fa-solid fa-flask"></i><b>1. Measure</b><span>a short pilot records how strongly each person responds, before spillover arrives</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step fd-hl"><i class="fa-solid fa-diagram-project"></i><b>2. Predict</b><span>SpilloverNet weighs each neighbor by their measured response</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step"><i class="fa-solid fa-bullseye"></i><b>3. Allocate</b><span>treat the people with the largest predicted benefit, within the budget</span></div>
</div>
</div>

SpilloverNet uses the same design lessons as my [D-GCN](/projects/2_gnn_throughput/): a separate path for a person's own state, a learned weight per neighbor, and a sum instead of a plain average.

**Results.**

<div class="fd-fig">
<h5>Which GNN predicts spillover best? Flickr social graph, generated outcomes (error, lower is better)</h5>
<div class="fd-bar fd-ours"><span>SpilloverNet (ours)</span><div class="fd-track"><div class="fd-fill" style="width:23.2%"></div><span class="fd-val">7.73%</span></div></div>
<div class="fd-bar"><span>GraphSAGE</span><div class="fd-track"><div class="fd-fill" style="width:32.6%"></div><span class="fd-val">10.84%</span></div></div>
<div class="fd-bar"><span>NetDeconf</span><div class="fd-track"><div class="fd-fill" style="width:59.1%"></div><span class="fd-val">19.68%</span></div></div>
<div class="fd-bar"><span>NetEst</span><div class="fd-track"><div class="fd-fill" style="width:60.1%"></div><span class="fd-val">20.00%</span></div></div>
<div class="fd-bar"><span>GATv2</span><div class="fd-track"><div class="fd-fill" style="width:85%"></div><span class="fd-val">28.3%</span></div></div>
</div>

<div class="fd-big-row">
<div class="fd-big"><div class="fd-k">Prediction</div><span class="fd-from">45.05%</span><span class="fd-to">19.01%</span><p>spillover prediction error, from "response hidden" to "measured in a pilot". A traits-only model barely helps (44.80%).</p></div>
<div class="fd-big"><div class="fd-k">Allocation</div><span class="fd-from">46.6%</span><span class="fd-to">32.9%</span><p>regret of the treatment plan, from "degree only" to "measured in a pilot". Traits only: 46.5%.</p></div>
</div>
<div class="fd-cap">500 synthetic networks of 100 people, treating the top 10%, hardest case (response noise σ = 1.5).</div>

**Preprint:** [arXiv:2608.29882](https://arxiv.org/abs/2608.29882)
