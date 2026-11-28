---
layout: page
title: Projects
permalink: /projects/
description: Selected academic projects.
nav: true
nav_order: 2
horizontal: false
---

<style>
body .post,
body .post *,
body .projects,
body .projects *,
body .post-header,
body .post-header *,
body .post-title,
body .post-description,
body .navbar-brand,
body .nav-link,
body footer,
body footer * {
  font-family: "Times New Roman", Times, serif !important;
}

body .post {
  font-size: 18px !important;
}

body .post-description {
  font-size: 18px !important;
  font-weight: 400 !important;
}

body .projects {
  font-size: 18px !important;
}

body .projects .col {
  margin-bottom: 1.5rem;
}

body .projects a {
  color: inherit !important;
}
</style>

<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}

  <div class="row row-cols-1">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
