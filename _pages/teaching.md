---
layout: page
permalink: /teaching/
title: teaching
description: Courses I currently teach at Gaziantep University.
nav: true
nav_order: 6
---

<!-- pages/teaching.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.courses| where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.courses | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>

<div class="past-courses">
  <h2>Previously taught</h2>
  <p>At Iskenderun Technical University (2020&ndash;2023):</p>
  <ul>
    <li><strong>Graduate:</strong> 3D Imaging, Computer Graphics, Deep Generative Models, Optimization Algorithms, Cryptography Techniques, Semantic Web Programming</li>
    <li><strong>Undergraduate:</strong> Formal Languages and Automata, Fundamentals of Computer Graphics, Human&ndash;Computer Interaction, Introduction to Software Engineering, Game Programming, Design and Animation</li>
  </ul>
</div>
