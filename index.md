---
layout: default
title: 首页
---

# 我的AI笔记

这里存放与 AI 对话整理后的教程、经验和思考。

<div class="search-results">
  {% for post in paginator.posts %}
  <div class="result-item">
    <h2 class="result-title">
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </h2>
    <div class="result-url">{{ post.url | absolute_url }}</div>
    <p class="result-snippet">
      {% if post.excerpt %}
        {{ post.excerpt | strip_html | normalize_whitespace | truncate: 140 }}
      {% else %}
        {{ post.content | strip_html | normalize_whitespace | truncate: 140 }}
      {% endif %}
    </p>
    <div class="result-meta">
      {{ post.date | date: "%Y年%m月%d日" }}
      {% if post.tags %}
        ·
        {% for tag in post.tags %}
          {{ tag }}{% unless forloop.last %} · {% endunless %}
        {% endfor %}
      {% endif %}
    </div>
  </div>
  {% endfor %}
</div>

{% if paginator.total_pages > 1 %}
<nav class="pagination" aria-label="分页导航">
  {% if paginator.previous_page %}
    <a href="{{ paginator.previous_page_path | relative_url }}" class="page-link">← 上一页</a>
  {% endif %}

  {% for page in (1..paginator.total_pages) %}
    {% if page == paginator.page %}
      <span class="page-current" aria-current="page">{{ page }}</span>
    {% else %}
      <a href="{% if page == 1 %}{{ '/' | relative_url }}{% else %}{{ site.paginate_path | relative_url | replace: ':num', page }}{% endif %}" class="page-link">{{ page }}</a>
    {% endif %}
  {% endfor %}

  {% if paginator.next_page %}
    <a href="{{ paginator.next_page_path | relative_url }}" class="page-link">下一页 →</a>
  {% endif %}
</nav>
{% endif %}
