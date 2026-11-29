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
  body .post-description,
body .card-text {
  font-family: "Times New Roman", Times, serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
}
  .project-card-image {
  width: 100%;
  height: auto;
  display: block;
}

.project-card-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem 1.2rem;
  margin-top: 1.2rem;
}

.project-card-link {
  color: var(--global-text-color, currentColor) !important;
  text-decoration: underline !important;
  text-decoration-color: currentColor !important;
  text-underline-offset: 3px;
  font-family: "Times New Roman", Times, serif !important;
  font-size: 16px;
}

.project-card-link:hover {
  color: var(--global-text-color, currentColor) !important;
  opacity: 0.7;
}

.project-title-link {
  color: inherit !important;
  text-decoration: none !important;
}

  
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

<script>
document.title = "Yazhen Li | Projects";
</script>
