---
layout: page
title: LLM-Assisted Image Captioning
description: Captions in five Indigenous languages where the VLM never writes a word in the target language (AmericasNLP 2026)
img: assets/img/cards/captioning.svg
importance: 4
category: research
related_publications: true
---

<link rel="stylesheet" href="/assets/css/fd.css">

_Joint work of Loyola Marymount University and USC, published at the AmericasNLP 2026 workshop (ACL). I am a co-author._

**The problem.** The AmericasNLP 2026 shared task asks for captions of cultural images in five Indigenous languages of the Americas: **Bribri, Guaraní, Yucatec Maya, Orizaba Nahuatl and Wixárika**. Each language has only 50 example captions and no parallel training data. A normal vision–language model can still write fluent-looking text in these languages, but it is mostly guessing, and nobody can tell which parts are real.

**Our idea.** Take that guessing away. The VLM is **not allowed to write any target-language word**. It only fills in a structured form, and a small program written for each language turns the form into a correct sentence.

<div class="fd-fig">
<h5>How a caption is made</h5>
<div class="fd-flow">
<div class="fd-step"><i class="fa-solid fa-robot"></i><b>1. Agent writes a grammar</b><span>once per language, a coding agent reads 30 examples and public references and writes a small Python grammar package with a closed vocabulary</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step fd-hl"><i class="fa-solid fa-image"></i><b>2. VLM fills a schema</b><span>the VLM sees the image and the grammar's schema, and outputs a structured sentence under constrained decoding: it can only pick allowed words</span></div>
<div class="fd-arrow"><i class="fa-solid fa-chevron-right"></i></div>
<div class="fd-step"><i class="fa-solid fa-code"></i><b>3. Python renders</b><span>a deterministic renderer turns the structure into the caption, grammatical by construction</span></div>
</div>
<div class="fd-cap">No fine-tuning, no parallel data, one VLM call per image. Every word can be traced back to the grammar and its cited source.</div>
</div>

### Results on the official test set

Systems are first ranked by an automatic metric (ChrF++), and the top five per language go to **human evaluation by speakers**.

<div class="fd-big-row">
<div class="fd-big"><div class="fd-k">Bribri</div><span class="fd-to">🥇 1st</span><p>in human evaluation (rating 2.895), although only 5th of 7 on ChrF++</p></div>
<div class="fd-big"><div class="fd-k">Orizaba Nahuatl</div><span class="fd-to">🥇 1st</span><p>in human evaluation (rating 3.465, the highest of our languages); 2nd of 7 on ChrF++</p></div>
<div class="fd-big"><div class="fd-k">Yucatec Maya</div><span class="fd-to">1st ChrF++</span><p>first of 6 on ChrF++ (23.41) and 3rd in human evaluation</p></div>
</div>
<div class="fd-cap">For Guaraní and Wixárika the system did not reach the human-evaluation round (7th of 8 on ChrF++): there, the closed vocabulary was too small.</div>

**Why the gap between the metric and people?** ChrF++ rewards character overlap with one reference caption, so fluent but broken text can still score well. Our captions are short and simple, but grammatical, and speakers preferred them.

<div class="fd-fig">
<h5>Development set: mean ChrF++ over the four languages the organizer baseline covers (higher is better)</h5>
<div class="fd-bar fd-ours"><span>Schema-constrained, one step (ours)</span><div class="fd-track"><div class="fd-fill" style="width:83.9%"></div><span class="fd-val">17.72</span></div></div>
<div class="fd-bar"><span>Direct 3-shot prompting</span><div class="fd-track"><div class="fd-fill" style="width:79.9%"></div><span class="fd-val">16.88</span></div></div>
<div class="fd-bar"><span>Two-step pipeline (best)</span><div class="fd-track"><div class="fd-fill" style="width:70.9%"></div><span class="fd-val">14.97</span></div></div>
<div class="fd-bar"><span>Organizer baseline</span><div class="fd-track"><div class="fd-fill" style="width:68.3%"></div><span class="fd-val">14.42</span></div></div>
</div>

**Limits.** A closed grammar cannot say what it does not contain, and the agent-written grammars were not reviewed by native speakers. Real use needs validation with speakers and community partners.

**Paper:** [Schema-Constrained Image Captioning for Five Low-Resource Indigenous Languages (ACL Anthology)](https://aclanthology.org/2026.americasnlp-6.24/) · **Code:** [github.com/kubishi/americasnlp-2026-shared-task](https://github.com/kubishi/americasnlp-2026-shared-task)
