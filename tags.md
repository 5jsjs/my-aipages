---
layout: default
title: 标签
permalink: /tags/
---

<p><a href="{{ '/' | relative_url }}">← 返回首页</a></p>
<h1>按标签浏览文章</h1>

<nav aria-label="文章标签">
  {% for tag in site.tags %}
    {% assign tag_name = tag[0] %}
    <a class="tag" href="#{{ tag_name | slugify }}">{{ tag_name | escape }}</a>
  {% endfor %}
</nav>

{% for tag in site.tags %}
  {% assign tag_name = tag[0] %}
  <section id="{{ tag_name | slugify }}">
    <h2>{{ tag_name | escape }}</h2>
    <ul>
      {% for post in tag[1] %}
        <li>
          <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
          <time>{{ post.date | date: "%Y年%m月%d日" }}</time>
        </li>
      {% endfor %}
    </ul>
  </section>
{% endfor %}
