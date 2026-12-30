---
title: "Projects"
layout: single
permalink: /projects/
author_profile: false
classes: wide
---

A collection of personal software, hardware, and engineering projects.

Foo. Bar.

{% assign sorted_projects = site.projects | sort: "order" %}

<div class="projects-grid-container">
  {% for project in sorted_projects %}
    {% assign teaser_img = project.header.teaser | default: project.teaser %}
    <div class="project-card">
      {% if teaser_img %}
        <div class="project-card-image">
          <a href="{{ project.url | relative_url }}">
            <img src="{{ teaser_img | relative_url }}" alt="{{ project.title }}">
          </a>
        </div>
      {% endif %}
      <div class="project-card-content">
        <h2 class="project-card-title">
          <a href="{{ project.url | relative_url }}">{{ project.title }}</a>
        </h2>
        {% if project.excerpt %}
          <p class="project-card-excerpt">{{ project.excerpt | strip_html }}</p>
        {% endif %}
      </div>
    </div>
  {% endfor %}
</div>

<style>
.projects-grid-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  max-width: 1200px;
  margin: 2rem auto;
}

.project-card {
  display: flex;
  flex-direction: column;
  background: var(--background-color, #fff);
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  overflow: hidden;
}

.project-card-image img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  display: block;
}

.project-card-content {
  padding: 1.25rem;
}

.project-card-title {
  margin: 0 0 0.5rem 0;
  font-size: 1.25rem;
}

.project-card-excerpt {
  font-size: 0.95rem;
  margin: 0;
  opacity: 0.85;
}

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