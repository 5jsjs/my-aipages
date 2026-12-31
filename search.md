---
layout: default
title: 文章列表
permalink: /search/
---

<style>
  .search-page {
    --search-text: #1a1a1a;
    --search-muted: #666;
    --search-link: #1a0dab;
    --search-url: #006621;
    --search-border: #ebebeb;
    color: var(--search-text);
  }

  .search-page a {
    color: var(--search-link);
  }

  .search-page .back-link {
    margin: 0 0 24px;
  }

  .search-page .result-item {
    margin: 0 0 28px;
  }

  .search-page .result-title {
    font-size: 1.2rem;
    font-weight: 400;
    line-height: 1.35;
    margin: 0 0 4px;
  }

  .search-page .result-url {
    color: var(--search-url);
    font-size: 0.85rem;
    margin-bottom: 4px;
    overflow-wrap: anywhere;
  }

  .search-page .result-snippet {
    color: #4d5156;
    font-size: 0.95rem;
    line-height: 1.5;
    margin: 0 0 6px;
  }

  .search-page .result-meta {
    color: var(--search-muted);
    font-size: 0.82rem;
  }

  .search-page .pagination {
    align-items: center;
    border-top: 1px solid var(--search-border);
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 48px;
    padding-top: 24px;
  }

  .search-page .pagination a,
  .search-page .page-current {
    border-radius: 4px;
    display: inline-block;
    font-size: 0.9rem;
    padding: 6px 12px;
  }

  .search-page .page-current {
    background: #f1f3f4;
    color: var(--search-text);
    font-weight: 600;
  }

  .search-page .pagination a:hover {
    background: #f8f9fa;
  }
</style>

<section class="search-page" aria-labelledby="search-page-title">
  <p class="back-link"><a href="{{ '/' | relative_url }}">← 返回首页</a></p>
  <h1 id="search-page-title">全部文章</h1>
  <div class="search-results">
    {% for post in site.posts %}
    <article class="result-item">
      <h2 class="result-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h2>
      <div class="result-url">{{ post.url | relative_url }}</div>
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
            <a href="{{ '/tags/' | relative_url }}#{{ tag | slugify }}">{{ tag | escape }}</a>{% unless forloop.last %} · {% endunless %}
          {% endfor %}
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </div>
  <nav class="pagination" id="search-pagination" aria-label="文章分页" hidden></nav>
</section>

<script>
  (function () {
    const results = Array.from(document.querySelectorAll(".search-page .result-item"));
    const pagination = document.getElementById("search-pagination");
    const pageSize = 10;
    const pageCount = Math.ceil(results.length / pageSize);

    if (pageCount <= 1) return;

    const requestedPage = Number.parseInt(new URLSearchParams(window.location.search).get("page"), 10);
    const currentPage = Number.isFinite(requestedPage)
      ? Math.min(Math.max(requestedPage, 1), pageCount)
      : 1;

    results.forEach(function (result, index) {
      result.hidden = Math.floor(index / pageSize) + 1 !== currentPage;
    });

    function addPageLink(label, page) {
      const link = document.createElement("a");
      const url = new URL(window.location.href);

      link.textContent = label;
      if (page === 1) {
        url.searchParams.delete("page");
      } else {
        url.searchParams.set("page", page);
      }
      link.href = url.toString();
      pagination.appendChild(link);
    }

    if (currentPage > 1) addPageLink("← 上一页", currentPage - 1);

    for (let page = 1; page <= pageCount; page += 1) {
      if (page === currentPage) {
        const current = document.createElement("span");
        current.className = "page-current";
        current.textContent = page;
        current.setAttribute("aria-current", "page");
        pagination.appendChild(current);
      } else {
        addPageLink(String(page), page);
      }
    }

    if (currentPage < pageCount) addPageLink("下一页 →", currentPage + 1);
    pagination.hidden = false;
  })();
</script>
