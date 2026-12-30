---
title: "Photo Gallery"
permalink: /photography/
author_profile: false
---

A selection of my recent photography work.

{% assign photos = site.static_files | where_exp: "item", "item.path contains 'assets/_photo_gallery'" %}

<figure class="gallery layout--half">
  {% for photo in photos %}
    {% if photo.extname == '.jpg' or photo.extname == '.jpeg' or photo.extname == '.png' or photo.extname == '.JPG' or photo.extname == '.JPEG' or photo.extname == '.PNG' %}
      <a href="{{ photo.path | relative_url }}">
        <img src="{{ photo.path | relative_url }}" alt="Photo" loading="lazy" decoding="async">
      </a>
    {% endif %}
  {% endfor %}
</figure>

<style>
.gallery.layout--half {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  margin-top: 1.5rem;
}

.gallery img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  border-radius: 6px;
  display: block;
}

@media (max-width: 600px) {
  .gallery.layout--half {
    grid-template-columns: 1fr;
  }
}
</style>