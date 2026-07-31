---
title: "Internal threat hunting program (ATHF)"
status: "In progress"
tech: "Nebulock ATHF · Markdown · Detection engineering"
summary: >-
  Standing up an internal threat hunting process for a SOC using
  Nebulock's Agentic Threat Hunting Framework (ATHF).
order: 1
---

## The problem

Most threat hunting programs lose context the moment a hunt ends —
notes scattered across Slack and tickets, queries written once and
forgotten, lessons that live only in one analyst's head. As we grow
our SOC capability, I wanted a way to make hunts repeatable,
searchable, and useful to whoever picks them up next.

## Why ATHF

ATHF gives hunts a consistent structure using the **LOCK pattern** —
a loop every hunt follows, readable by both analysts and AI tooling:

<div class="lock-step">
  <p class="label">Learn</p>
  <p>Gather context from threat intelligence, alerts, or anomalies.</p>
</div>

<div class="lock-step">
  <p class="label">Observe</p>
  <p>Form a hypothesis about what an adversary might be doing.</p>
</div>

<div class="lock-step">
  <p class="label">Check</p>
  <p>Test the hypothesis using bounded queries or scripts.</p>
</div>

<div class="lock-step">
  <p class="label">Keep</p>
  <p>Record findings and lessons learned so future hunts can reuse them.</p>
</div>

## Where this stands

This is early-stage — I'm currently working through adopting ATHF's
structure alongside our existing hunting approach and documenting our
environment so hunts stay consistent as the program matures. I'll be
updating this page as hunts get logged and the process solidifies.

<!-- Replace this section with real progress notes as the program grows. -->
