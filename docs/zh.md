---
layout: page
title: 中文
permalink: /zh/
lang: zh
---

这里收录完整中文原文，记录身份安全、云架构与工程实践。 [English home](/)

{% assign chinese = site.posts | where: "lang", "zh" %}
{% for post in chinese %}
### [{{ post.title }}]({{ post.url | relative_url }})
{{ post.date | date: "%Y-%m-%d" }}

{{ post.description }}

{% assign english = site.posts | where: "translation_key", post.translation_key | where: "lang", "en" | first %}
{% if english %}[English]({{ english.url | relative_url }}){% endif %}

{% endfor %}
