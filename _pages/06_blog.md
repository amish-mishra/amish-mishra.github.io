---
layout: page
title: Blog
description: Articles about mathematics, data science, topological data analysis, and education by Amish Mishra.
permalink: /blog/
nav_order: 5
---

{% if site.posts.size > 0 %}
<ul>
  {% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%B %-d, %Y" }}</time>
    {% if post.description %}<p>{{ post.description | escape }}</p>{% endif %}
  </li>
  {% endfor %}
</ul>
{% else %}
<p>Articles are coming soon.</p>
{% endif %}
