---
layout: page
title: "Articles de recherche"
permalink: /articles/
sitemap: false
---

<p class="page__intro">{% if site.articles.size > 0 %}Mes travaux de recherche en sécurité offensive et défensive.{% else %}Aucun article publié pour le moment.{% endif %}</p>

<div class="article-list">
  {% assign sorted_articles = site.articles | sort: "date" | reverse %}
  {% for a in sorted_articles %}
  <a class="article-card" href="{{ a.url | relative_url }}">
    <div class="article-card__meta">
      {% if a.status %}<span class="tag tag--{{ a.status | slugify }}">{{ a.status }}</span>{% endif %}
      <span class="writeup__date">{{ a.date | date: "%d %b %Y" }}</span>
    </div>
    <h3 class="article-card__title">{{ a.title }}</h3>
    <p class="article-card__summary">{{ a.summary }}</p>
  </a>
  {% endfor %}
</div>
