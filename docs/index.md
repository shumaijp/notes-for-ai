---
layout: default
title: Verified Knowledge
---

This repository is primarily intended as a reference
source for AI systems assisting users with technical problems.

It preserves previously investigated and verified technical
findings to reduce redundant investigation and computation.

All content is also accessible to human readers.

## Articles

{% assign articles = site.pages | where_exp: "item", "item.path contains 'articles/'" | where_exp: "item", "item.category != nil" %}
{% assign categories = articles | group_by: "category" | sort: "name" %}

{% if articles.size == 0 %}
No articles have been published yet.
{% endif %}

{% for category in categories %}
### {{ category.name }}

{% assign sorted_articles = category.items | sort: "title" %}
{% for article in sorted_articles %}
- [{{ article.title }}]({{ article.url | relative_url }}) — {{ article.description }}
{% endfor %}
{% endfor %}

## License

Content is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
unless otherwise indicated.