---
title: "Projects"
layout: single
permalink: /projects/
author_profile: false
classes: wide
---

A collection of personal software, hardware, and engineering projects.

<div class="entries-grid">
  {% for project in site.projects %}
    <div class="list__item">
      <article class="archive__item" itemscope itemtype="https://schema.org/CreativeWork">
        {% if project.header.teaser %}
          <div class="archive__item-teaser">
            <a href="{{ project.url | relative_url }}">
              <img src="{{ project.header.teaser | relative_url }}" alt="{{ project.title }}">
            </a>
          </div>
        {% endif %}
        <h2 class="archive__item-title no_toc" itemprop="headline">
          <a href="{{ project.url | relative_url }}" rel="permalink">{{ project.title }}</a>
        </h2>
        {% if project.excerpt %}
          <p class="archive__item-excerpt" itemprop="description">{{ project.excerpt | strip_html }}</p>
        {% endif %}
      </article>
    </div>
  {% endfor %}
</div>