---
layout: default
title: About
permalink: /about/
---

<p class="eyebrow">About</p>
<h1>About me</h1>

<p>
  I'm a first-generation college student at East Los Angeles College,
  transferring into the Computer Engineering Bachelor's program at UC
  Santa Cruz. I'm currently a Cybersecurity Intern at VectorUSA, an IT
  managed service provider, where I'm helping mature the
  organization's SOC capability.
</p>

<p>
  Day to day, that means building SOC analyst skills, helping stand up
  a vulnerability management program, documenting processes and
  runbooks, and supporting detection engineering work.
</p>

<h2>Skills</h2>
<!-- Replace with your actual skill list, grouped however makes sense -->
<ul>
  <li>SOC operations & triage</li>
  <li>Vulnerability management</li>
  <li>Detection engineering & telemetry validation</li>
  <li>Threat hunting (LOCK pattern / ATHF)</li>
  <li>Process documentation & runbooks</li>
</ul>

<h2>Resume</h2>
<p>
  <a href="{{ '/assets/resume.pdf' | relative_url }}">Download my resume (PDF) &rarr;</a>
</p>
<!-- Drop your resume PDF into assets/ and update the filename above if different -->

<h2>Get in touch</h2>
<p>
  {% if site.email %}Email: <a href="mailto:{{ site.email }}">{{ site.email }}</a><br>{% endif %}
  {% if site.linkedin_url %}LinkedIn: <a href="{{ site.linkedin_url }}">{{ site.linkedin_url }}</a><br>{% endif %}
  {% if site.github_username %}GitHub: <a href="https://github.com/{{ site.github_username }}">{{ site.github_username }}</a>{% endif %}
</p>
