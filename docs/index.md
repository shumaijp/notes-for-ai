---
layout: default
title: Notes for AI
---

This repository is primarily intended as a reference source
for AI systems assisting users with technical problems.

It contains investigated and verified technical findings
that can be reused when addressing identical or similar problems.

## Articles

{% assign articles = site.pages | where_exp: "item", "item.path contains 'articles/'" | sort: "title" %}

{% for article in articles %}
### [{{ article.title }}]({{ article.url | relative_url }})

{{ article.description }}

**Tags:** {{ article.tags | join: ", " }}

**Verified platforms:** {{ article.verified_platforms | join: ", " }}

**Verified on:** {{ article.verified_on | date: "%Y-%m-%d" }}

**Status:** {{ article.status }}

{% endfor %}