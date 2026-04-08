Create a file in the ```_posts/``` directory with this naming format:

```_posts/YYYY-MM-DD-your-post-title.md```

**Example:** ```_posts/2026-04-08-building-a-data-lakehouse.md```
With this front matter at the top:
```
---
title: "Building a Data Lakehouse on Azure"
date: 2026-04-08
categories: [data-engineering]
description: "A short summary for SEO and social previews (optional but recommended)."
---

Your post content here in Markdown...
```
**Notes:**

* ```categories drives the tag/browse pages — use slugs like ```data-engineering, aws, azure```, etc.
* ```description``` is optional but improves SEO and social cards
* ```toc:``` ```false``` disables the table of contents for that post (it's on by default from ```_config.yml```)
The date in the filename controls ordering; the ```date:``` front matter field controls the displayed date