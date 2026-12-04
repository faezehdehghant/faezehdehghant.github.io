---
layout: page
title: projects
permalink: /projects/
description: Research on making AI models safer, faster and more useful in real systems.
nav: true
nav_order: 3
display_categories: [research, industry]
horizontal: false
---

<!-- pages/projects.md -->
<link rel="stylesheet" href="/assets/css/fd.css">

I work on three questions: **Can we trust what vision–language models decide?** **Can LLMs write code that runs in real systems?** **Can learned models make networks faster to analyze and control?** Each project below has the problem, the method, and the main results with figures.

<div class="fd-chips" style="margin:0.5rem 0 1.5rem">
<span class="fd-chip"><i class="fa-solid fa-shield-halved"></i>VLM safety &amp; efficiency</span>
<span class="fd-chip"><i class="fa-solid fa-robot"></i>LLMs that write code</span>
<span class="fd-chip"><i class="fa-solid fa-diagram-project"></i>Graph learning for networks</span>
<span class="fd-chip"><i class="fa-solid fa-tower-cell"></i>Deployed on real 5G hardware</span>
</div>

<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
