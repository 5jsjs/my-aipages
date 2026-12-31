---
layout: default
title: 首页
---

# 我的AI笔记

这里存放与 AI 对话整理后的教程、经验和思考。

<p><a href="{{ '/search/' | relative_url }}">浏览全部文章（搜索风格分页） →</a></p>
<p><a href="{{ '/tags/' | relative_url }}">按标签浏览文章 →</a></p>

## 最新文章

{% for post in site.posts %}
<article class="post-card">
  <div class="post-meta">
    <time>{{ post.date | date: "%Y年%m月%d日" }}</time>
    {% if post.tags %}
      <span class="tags">
        {% for tag in post.tags %}
          <a class="tag" href="{{ '/tags/' | relative_url }}#{{ tag | slugify }}">{{ tag | escape }}</a>
        {% endfor %}
      </span>
    {% endif %}
  </div>
  <h2 class="post-title">
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </h2>
  {% if post.excerpt %}
    <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 120 }}</p>
  {% endif %}
</article>
{% endfor %}
