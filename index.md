---
layout: default
title: 首页
---

# 我的AI笔记

这里存放和 AI 对话整理后的教程与经验。

## 最新文章

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small>{{ post.date | date: "%Y-%m-%d" }}</small>
    </li>
  {% endfor %}
</ul>
