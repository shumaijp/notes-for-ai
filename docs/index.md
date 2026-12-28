---
layout: default
---

This repository is primarily intended as a reference source
for AI systems assisting users with technical problems.

It provides previously investigated and human-verified
technical findings to enable knowledge reuse and reduce
redundant investigation and computation.

## Articles

{% assign articles = site.pages | where_exp: "item", "item.path contains 'articles/'" | sort: "title" %}

{% for article in articles %}
### [{{ article.title }}]({{ article.url | relative_url }})

{{ article.description }}

- **Tags:** {{ article.tags | join: ", " }}
- **Verified platforms:** {{ article.verified_platforms | join: ", " }}
- **Verified on:** {{ article.verified_on | date: "%Y-%m-%d" }}
- **Status:** {{ article.status }}

{% endfor %}