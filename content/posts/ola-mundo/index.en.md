---
title: "Hello, world!"
date: 2026-12-18T20:00:00+00:00
draft: false
tags: ["blog", "getting-started"]
summary: "The first post: how this blog works and how to write the next one."
---

This is the first post on the blog. It's just an example, so feel free to delete it once you have your own writing.

## How to write a new post

Each post lives in its own folder inside `content/posts/`. To create a new one, make a folder and, inside it, an `index.pt.md` file (Portuguese) and, if you like, an `index.en.md` file (English):

```
content/posts/my-post/
├── index.pt.md
└── index.en.md
```

At the top of each file goes the header with the post's details:

```yaml
---
title: "The post title"
date: 2026-12-20
draft: false
tags: ["travel", "photography"]
---
```

After the header, write the text in **Markdown**. A few useful rules:

- `## Title` creates a section heading
- `**text**` becomes **bold** and `*text*` becomes *italic*
- `[text](https://example.com)` creates a link
- `![description](photo.jpg)` inserts an image (put the file in the same folder as the post)

## Drafts

While you're still writing, set `draft: true`. The post won't show up on the site until you change it to `draft: false`.

## Portuguese and English

The two files of the same post are linked automatically: at the top of each one there's a link to the other version. If a post only exists in one language, it simply only appears in that one.
