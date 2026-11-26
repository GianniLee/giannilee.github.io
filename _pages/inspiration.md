---
layout: page
title: personal
permalink: /personal/
description:
nav: true
nav_order: 2
---

<!-- Entries come from _data/inspiration.yml -->

{% for item in site.data.inspiration %}
{% assign photos = item.images %}
{% if item.youtube %}
  {% capture yt_thumb %}https://img.youtube.com/vi/{{ item.youtube }}/hqdefault.jpg{% endcapture %}
  {% assign photos = yt_thumb | split: "|" %}
  {% capture href %}https://www.youtube.com/watch?v={{ item.youtube }}{% endcapture %}
{% else %}
  {% unless photos %}{% assign photos = item.image | split: "|" %}{% endunless %}
  {% assign href = item.link %}
{% endif %}
<div class="inspiration-item">
  <div class="inspiration-thumbs{% if photos.size > 1 %} inspiration-thumbs--pair{% endif %}">
    {% for photo in photos %}
    <div class="inspiration-thumb">
      {% if href %}<a href="{{ href }}" target="_blank" rel="noopener">{% endif %}
      <img src="{{ photo | relative_url }}" alt="{{ item.title }}" loading="lazy">
      {% if href %}</a>{% endif %}
    </div>
    {% endfor %}
  </div>
  <div class="inspiration-text">
    {% if item.label %}<div class="inspiration-label">{{ item.label }}</div>{% endif %}
    <h3>{% if href %}<a href="{{ href }}" target="_blank" rel="noopener">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</h3>
    {% if item.date %}<div class="inspiration-date">{{ item.date }}</div>{% endif %}
    <p>{{ item.description }}</p>
  </div>
</div>
{% endfor %}
