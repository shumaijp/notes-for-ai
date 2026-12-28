# Agent Instructions

## 1. Project Mission

Follow the mission and principles defined in `README.md`.

This repository preserves AI-assisted, human-verified technical knowledge in a structured, reusable, and openly accessible form for humans and AI agents.

Prioritize technical correctness, reproducibility, and information quality over storytelling, personal expression, or search engine optimization.

## 2. Language and Review

- English is the primary language of all published articles.
- Use clear, concise, and unambiguous technical language.

## 3. Knowledge Quality

- Include relevant software versions, operating systems, architectures, and environmental conditions.
- Prefer official documentation and primary sources when available.
- Clearly distinguish observed facts from interpretations and hypotheses.
- Do not fabricate execution results, logs, measurements, or verification records.
- Do not describe an AI-generated solution as verified unless it has actually been tested.
- Document unsuccessful attempts when they provide useful diagnostic information.
- Preserve known limitations and unresolved issues.
- Do not generalize verified results beyond the available evidence.

## 4. Article Structure

All articles should be written in Markdown.

Use YAML front matter with the following metadata:

```yaml
---
layout: default
title: "Descriptive article title"
description: "Concise technical summary"
tags:
  - tag-name
verified_platforms:
  - varified-platform
verified_on: YYYY-MM-DD
status: verified
---
```

Supported verification statuses:

- `verified`: The primary solution has been tested successfully.
- `partially-verified`: Only part of the proposed solution has been tested.
- `unverified`: The proposed solution has not been tested.

A `verified` status does not imply that every interpretation or generalization in the article has been proven.

Use the following article sections as appropriate:

1. Summary
2. Problem
3. Environment
4. Symptoms
5. Failed Attempts
6. Root Cause
7. Solution
8. Verification
9. Limitations
10. References

If the root cause is not conclusively established, label it as a hypothesis.

Omit sections that do not provide meaningful information.

## 5. Repository Structure and Metadata

### Article Storage

- Store all articles directly under `docs/articles/`.
- Use descriptive, lowercase, kebab-case filenames.
- Keep article URLs stable after publication.

### Tags

- Use tags as the primary mechanism for classifying knowledge.
- Assign multiple tags when appropriate.
- Use lowercase, kebab-case tag names.
- Prefer existing tags when they represent the same concept.
- Introduce new tags based on actual content rather than
  anticipated future content.

### Verification Metadata

- Record verified platforms separately from tags.
- Record only platforms on which verification has actually
  been performed.
- Do not imply cross-platform compatibility without evidence.
- Use `verified_on` and `status` to describe the verification
  state of the findings.

### Indexing

- Generate article indexes from metadata.
- Keep indexing and classification independent of the physical
  storage structure.
- Allow multiple indexing views without relocating articles
  or changing their URLs.

## 6. Privacy, Security, and Licensing

- Do not publish confidential information, credentials, personal data, or non-public employer or customer information.
- Anonymize local paths, usernames, email addresses, hostnames, and identifying details when necessary.
- Use sanitized or synthetic examples when the original input contains sensitive information.
- Respect third-party copyrights and licenses.
- Follow the licensing policy defined in `README.md` and `LICENSE`.
- Do not include third-party proprietary assets or source code without appropriate authorization.

## 7. Publication Workflow

1. Gather the original problem, environment, and available evidence.
2. Identify the solution and its verification status.
3. Generate the publication draft.
4. Resolve factual inaccuracies and outstanding questions.
5. Prepare the final Markdown and required metadata.
6. Ensure consistency with the repository's information architecture.
7. Publish only after the maintainer's approval.

## 8. Repository Maintenance

- Keep the repository structure simple.
- Minimize unnecessary dependencies and build complexity.
- Treat Markdown documents as the single source of truth.
- Preserve historical verification dates when updating articles.
- Document significant corrections and changes in verification status.
- Keep human-readable and machine-readable representations consistent.
- Do not introduce architectural changes without discussing them with the maintainer.
