---
layout: default
title: projects
permalink: /projects/
# hidden for now: set `published: true` and `nav: true` to bring this page back
published: false
nav: false
nav_order: 2
---

<!-- Each box is generated from a file in _projects/ (sorted by `importance`).
     Optional front matter per project: `img: /assets/img/xxx.png` for the figure. -->

<div class="post">
  <header class="post-header">
    <h1 class="post-title">Projects: Towards AI-driven Cancer Therapeutics</h1>
    <p class="post-description"></p>
  </header>

  <article>
    <style>.post-title{font-size:2rem}</style>

    <div class="research-intro">
      <div class="research-header">
        <div class="research-text">
          <p>
            Placeholder overview of my projects. One or two sentences on what they have in common, with <strong>key ideas</strong> in bold.
          </p>
        </div>
        <div class="research-figure">
          <img src="{{ '/assets/img/placeholder.svg' | relative_url }}" alt="Projects overview">
        </div>
      </div>
    </div>

    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% assign ongoing_projects = sorted_projects | where_exp: "p", "p.category != 'previous'" %}
    {% assign previous_projects = sorted_projects | where: "category", "previous" %}
    {% for group in (1..2) %}
    {% if group == 1 %}
      {% assign group_projects = ongoing_projects %}
    {% else %}
      {% assign group_projects = previous_projects %}
      {% if group_projects.size > 0 %}
      <h2 class="projects-group">Previous Projects</h2>
      <div class="research-intro">
        <div class="research-header">
          <div class="research-text">
            <p>
              Placeholder overview of my previous projects. One or two sentences on what they have in common, with <strong>key ideas</strong> in bold.
            </p>
          </div>
        </div>
      </div>
      {% endif %}
    {% endif %}
    {% for project in group_projects %}
    <div class="research-area" id="{{ project.slug }}">
      <h3>{{ project.title }}</h3>
      <div class="research-header">
        <div class="research-figure research-figure--small" style="flex: 0 0 35%; max-width: 35%;">
          <img src="{{ project.img | default: '/assets/img/placeholder.svg' | relative_url }}" alt="{{ project.title }} figure">
        </div>
        <div class="research-text">
          <p><em>{{ project.description }}</em></p>
          {{ project.content }}
        </div>
      </div>
    </div>
    {% endfor %}
    {% endfor %}
  </article>
</div>
