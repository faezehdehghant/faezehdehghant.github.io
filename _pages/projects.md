---
layout: page
title: projects
permalink: /projects/
description: Selected research and industry projects.
nav: true
nav_order: 3
display_categories: [research, industry]
horizontal: false
---

<!-- pages/projects.md -->
<link rel="stylesheet" href="/assets/css/fd.css">

Most of my work shares one idea: in a network, **each node's outcome depends on its own action and on what its neighbors do**. I model this interference, then use the model to choose better actions.

<div class="fd-fig">
<h5>One idea, three kinds of networks</h5>
<div class="fd-scroll"><div class="fd-matrix">
<div class="fd-rh"></div>
<div class="fd-ch"><i class="fa-solid fa-wifi"></i> Wireless devices</div>
<div class="fd-ch"><i class="fa-solid fa-users"></i> People</div>
<div class="fd-ch"><i class="fa-solid fa-tower-cell"></i> 5G cells</div>
<div class="fd-rh">Action<small>what we choose</small></div>
<div>How often each device tries to send</div>
<div>Who gets a treatment, with a limited budget</div>
<div>How each cell shares its spectrum between services</div>
<div class="fd-rh">Interference<small>how neighbors affect me</small></div>
<div class="fd-int">If a nearby device sends, I must wait or we collide</div>
<div class="fd-int">If my contacts are vaccinated, I am protected too</div>
<div class="fd-int">If a nearby cell uses my frequencies, my signal gets worse</div>
<div class="fd-rh">Goal<small>what we maximize</small></div>
<div>Total or fair throughput</div>
<div>Total benefit, including spillovers</div>
<div>Throughput, while critical services stay reliable</div>
</div></div>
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
