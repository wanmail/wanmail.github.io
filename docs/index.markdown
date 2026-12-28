---
layout: page
title: Security Engineering Notes
---

Practical perspectives on cloud security, network architecture, identity, and infrastructure engineering.

[Browse all articles](/archive/) · [中文文章](/zh/)

## Latest English articles

{% assign english = site.posts | where: "lang", "en" %}
{% for post in english %}
### [{{ post.title }}]({{ post.url | relative_url }})
{{ post.date | date: "%b %d, %Y" }}

{{ post.description }}

{% assign original = site.posts | where: "translation_key", post.translation_key | where: "lang", "zh" | first %}
{% if original %}[中文原文]({{ original.url | relative_url }}){% endif %}

{% endfor %}
