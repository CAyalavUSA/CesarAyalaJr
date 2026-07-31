---
layout: default
title: Projects
permalink: /projects/
---

<p class="eyebrow">Projects</p>
<h1>What I'm building</h1>
<p class="lede">
  Work I'm currently doing as part of maturing SOC capability at
  VectorUSA, plus anything I build on the side.
</p>

<ul class="project-list">
  {% assign sorted = site.projects | sort: 'order' %}
  {% for project in sorted %}
    <li>
      <a class="project-card" href="{{ project.url | relative_url }}">
        <p class="eyebrow">{{ project.status }}</p>
        <h3>{{ project.title }}</h3>
        <p>{{ project.summary }}</p>
      </a>
    </li>
  {% endfor %}
</ul>
