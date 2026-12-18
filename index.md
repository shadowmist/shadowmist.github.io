---
layout: default
title: Home
---

# Welcome

I'll add content here once I get a chance.

## Recent Posts
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%Y-%m-%d" }})
{% endfor %}