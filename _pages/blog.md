---
layout: default
permalink: /blog/
title: Blog
description: News from the ACT ecosystem.
nav: true
nav_order: 4
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 10
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post blog-index">
  <header class="post-header">
    <h1 class="post-title">Blog</h1>
    <p class="post-lede">{{ page.description }}</p>
  </header>

  <ul class="blog-list">
    {% for post in paginator.posts %}
      {% assign read_time = post.content | strip_html | number_of_words | divided_by: 180 | plus: 1 %}
      <li>
        <p class="post-kicker">{{ post.date | date: '%B %-d, %Y' }} &middot; {{ read_time }} min read</p>
        <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
        <p>{{ post.description }}</p>
      </li>
    {% endfor %}
  </ul>

  {% include pagination.liquid %}
</div>
