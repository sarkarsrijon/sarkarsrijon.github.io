---
layout: page
permalink: /writing/
title: writing
description:
nav: true
nav_order: 9
---

<style>
.writings-year {
  margin-top: 2rem;
  margin-bottom: .5rem;
  font-size: 1.4rem;
  font-weight: 600;
}
.writings-year:first-of-type { margin-top: 1rem; }
.writings-list {
  list-style: none;
  padding-left: 0;
  margin: 0;
}
.writings-list li {
  padding: .35rem 0;
  border-bottom: 1px solid var(--global-divider-color, #e0e0e0);
}
.writings-list li:last-child { border-bottom: none; }
.writings-list a {
  color: var(--global-theme-color);
  text-decoration: none;
}
.writings-list a:hover {
  color: var(--global-hover-color, var(--global-theme-color));
  text-decoration: underline;
}
</style>

{% assign thesis_posts = site.posts | where_exp: "post", "post.tags contains 'investing-thesis'" %}
{% assign posts_by_year = thesis_posts | group_by_exp: "post", "post.date | date: '%Y'" %}

{% for year in posts_by_year %}
<h2 class="writings-year">{{ year.name }}</h2>
<ul class="writings-list">
  {% for post in year.items %}
  <li>
    {% if post.redirect %}
    <a href="{{ post.redirect }}" target="_blank" rel="noopener">{{ post.title }}</a>
    {% else %}
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% endif %}
  </li>
  {% endfor %}
</ul>
{% endfor %}
