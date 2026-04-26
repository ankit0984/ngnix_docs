# Nginx Learning Docs

This folder is a Mintlify documentation project for studying Nginx on Windows. The original notes from `nginx-blog.md` and `nginx-guide.md` have been merged into focused lesson pages under `nginx/`.

## Edit the docs

- Start with `index.mdx` for the learning path.
- Add or update lesson pages in `nginx/`.
- Keep each page focused on one topic so the sidebar stays easy to scan.

Every page should include frontmatter:

```mdx
---
title: "Page title"
description: "Short page summary."
---
```

## Preview locally

Run the Mintlify preview from this folder:

```powershell
npm run dev
```

Mintlify normally serves the docs at `http://localhost:3000`. If that port is busy, it may choose the next available port.

## Validate before publishing

```powershell
npm run validate
npm run links
```

These commands check the docs configuration and internal links.

## Add new study notes

For a new Nginx topic, create a new `.mdx` file inside `nginx/`, then add that page path to `docs.json` under the `Nginx on Windows` navigation group.
