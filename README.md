# carbs — portfolio

Personal portfolio site for Carson Duffy: installation art, kinetic and interactive work, creative software, and hardware/3D-modeling projects. Built with Next.js (App Router), TypeScript, Tailwind CSS 4, and MDX case studies.

## Getting started

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # production build + type check
npm run lint
```

## Structure

```
app/                  routes: /, /about, /contact, /portfolio, /portfolio/[slug]
components/           Nav, Footer, ProjectGrid/Card, MDX element + media components
content/projects/     MDX case studies (files starting with _ are drafts)
lib/projects.ts       loads/sorts MDX, auto-groups consecutive images into rows/galleries
public/images/projects/<slug>/   project media
```

## Adding a project

1. Create `content/projects/<slug>.mdx` with frontmatter:

   ```mdx
   ---
   title: "Project Title"
   slug: "project-title"
   date: 07.19.25        # MM.DD.YY
   tags: ["laser cutting", "kinetic art"]
   summary: "One-line description"
   ---
   ```

2. Put media in `public/images/projects/<slug>/`, including `cover-portrait.jpg` and `cover-landscape.jpg` for the portfolio card.
3. Reference images with `![alt](/images/projects/<slug>/file.jpg "optional caption")`. Consecutive images are grouped automatically (2–4 side by side, 5+ as a scrolling gallery). `<Instagram url="…" />` and `<YouTube … />` embeds are available.
4. Prefix the filename with `_` to keep it as an unpublished draft.

## Deployment

Hosted on [Vercel](https://vercel.com).

## Working with AI tools

Project context and conventions for coding agents live in [`AGENTS.md`](AGENTS.md) (imported by `CLAUDE.md`).
