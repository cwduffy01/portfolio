<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Portfolio website — project context

Personal portfolio for Carson Duffy ("carbs"): installation art, interactive/immersive tech, kinetic art, creative software, performance, product design, 3D design, and work combining software/hardware with 3D modeling and personal manufacturing (3D print, CNC, laser, etc.).

The site itself should eventually feel like a creative project — distinctive, modern, immersive — while staying understandable on web and mobile. Currently: a content-first site with a distinctive retro/pixel type system, deployed on Vercel.

Owner background: embedded systems / computer engineering. Strong with hardware and systems thinking, newer to web frontend. When explaining web concepts, bridging to that background helps (build pipelines ≈ toolchains, components ≈ modules).

## Stack

- **Next.js 16** (App Router) with **React 19** and the **React Compiler** enabled (`reactCompiler: true` in `next.config.ts`) — don't hand-write `useMemo`/`useCallback` for perf.
- **TypeScript**, **Tailwind CSS 4** (CSS-first config in `app/globals.css`, no `tailwind.config`).
- **MDX** case studies via `next-mdx-remote/rsc` + `gray-matter`. Content lives in the repo.
- `react-icons` for icons. Hosting: Vercel.
- No backend, database, or CMS unless the user changes scope.

## Commands

- `npm run dev` — dev server on http://localhost:3000
- `npm run build` — production build (also type-checks)
- `npm run lint` — ESLint

There is no test suite. Verify changes with `npm run lint` and `npm run build`, and look at the page in the dev server for UI work.

## Routes

- `/` — landing page (currently `ConstructionMessage`)
- `/about`, `/contact` — static pages
- `/portfolio` — project grid (`ProjectGrid` / `ProjectCard`)
- `/portfolio/[slug]` — case study rendered from MDX (statically generated via `generateStaticParams`)

Shared chrome: `components/Nav.tsx` (client component, mobile menu) and `components/Footer.tsx`, mounted in `app/layout.tsx`.

## Content pipeline

- Projects are `content/projects/<slug>.mdx`. **Files prefixed with `_` are drafts** and are excluded from the site (`getProjectSlugs` in `lib/projects.ts`). Rename to publish.
- Frontmatter: `title`, `slug`, `date` (**`MM.DD.YY`**, parsed by `toTimestamp`; projects sort newest first), `tags` (string array), `summary`. `ProjectFrontmatter` also declares `cover` and `featured`, but they're currently unused.
- Media goes in `public/images/projects/<slug>/`. Card covers are found **by convention**, not frontmatter: `cover-portrait.jpg` and `cover-landscape.jpg` in that folder.
- `lib/projects.ts` preprocesses MDX body before render: consecutive image-only blocks are auto-wrapped — 2–4 images become `<MediaRow>`, 5+ become a scrolling `<Gallery>`. Images accept captions via markdown title: `![alt](src "caption")`. An explicit `<Gallery>…</Gallery>` can contain markdown images.
- MDX elements are styled in `components/mdx.tsx`; custom media components (`MediaImg`, `MediaRow`, `Gallery`, `Instagram`, `YouTube`) are in `components/MdxMedia.tsx`. Videos (`.MOV`/`.mp4`) are also served from `public/`.

## Styling

- Theme tokens are CSS variables in `app/globals.css` (`background`, `foreground`, `surface`, `accent`), with light and dark (`prefers-color-scheme`) values. Use the Tailwind colors `bg-background`, `text-foreground`, `bg-surface`, `text-accent` rather than hard-coded colors.
- Fonts (loaded in `app/layout.tsx`, exposed as Tailwind families): `font-web-title` (Kumar One), `font-web-subtitle` (Kumar One Outline), `font-header` (VT323), `font-body` (JetBrains Mono).
- Mobile and desktop both matter; the nav collapses at the `md` breakpoint.

## Design direction

Aesthetic north stars — for taste and ambition, not to copy: acronym.lol, olafureliasson.net, borisacket.nl, esdevlin.com/work.

Possible future directions (expand into a spec before starting any of them): stronger typography/media treatment and light motion (e.g. Framer Motion); scroll-driven storytelling (e.g. GSAP ScrollTrigger); selective WebGL/interactive moments (e.g. React Three Fiber) reflecting the maker's practice. Keep any of it accessible and mobile-sensible, and avoid decoration for its own sake.

## Working conventions

- Keep changes focused and match the surrounding code style (the codebase uses 4-space indentation in `lib/` and most components; follow the file you're editing).
- Resist premature abstraction and overbuilt design systems.
- For new Next.js/React APIs, check `node_modules/next/dist/docs/` first (see the warning above).
- Writing code directly is fine; no need to hold back to a teaching mode. Briefly explain non-obvious web-platform concepts when they come up.
- Don't commit or push unless asked.
