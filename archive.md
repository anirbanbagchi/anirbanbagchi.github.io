---
layout: default
title: Archive
permalink: /archive/
---

<h1 class="page-heading">Archive</h1>

{% if site.posts.size == 0 %}
<p class="empty-state">No posts yet.</p>
{% else %}
{% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in postsByYear %}
<div class="archive-year">
  <h2 class="archive-year-heading">{{ year.name }}</h2>
  <ul class="archive-post-list">
    {% for post in year.items %}
      <li class="archive-post-item">
        <span class="archive-post-date">{{ post.date | date: "%b %-d" }}</span>
        <a href="{{ post.url }}">{{ post.title }}</a>
        {% for cat in post.categories %}
          <a href="/tags#{{ cat | slugify }}" class="badge">{{ cat }}</a>
        {% endfor %}
      </li>
    {% endfor %}
  </ul>
</div>
{% endfor %}
{% endif %}
