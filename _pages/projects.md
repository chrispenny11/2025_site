---
title: "Projects"
layout: single
permalink: /projects/
author_profile: false
classes: wide
---

A collection of personal software, hardware, and engineering projects.

{% assign sorted_projects = site.projects | sort: 'order' %}

<div class="projects-grid-container">
  {% for project in sorted_projects %}
    {% include archive-single.html type="grid" post=project %}
  {% endfor %}
</div>

<style>
.projects-grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2.5rem;
  max-width: 1100px;
  margin: 2rem auto;
}

/* Enlarge project thumbnails */
.projects-grid-container .archive__item-teaser {
  max-height: 260px;
  overflow: hidden;
  border-radius: 8px;
}

.projects-grid-container .archive__item-teaser img {
  width: 100%;
  height: 260px;
  object-fit: cover;
}

/* Responsive adjustments for mobile/tablets */
@media (max-width: 900px) {
  .projects-grid-container {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .projects-grid-container {
    grid-template-columns: 1fr;
  }
}
</style>