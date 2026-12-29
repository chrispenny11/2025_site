---
title: "Projects"
layout: single
permalink: /projects/
author_profile: false
classes: wide
---

A collection of personal projects.

<div class="entries-grid">
  {% for project in site.projects %}
    {% include archive-single.html type="grid" post=project %}
  {% endfor %}
</div>