# Personal Website

Source for [pedrosekine.com](https://pedrosekine.com), deployed on Vercel.

Stack: [Astro](https://astro.build) 7 and plain CSS (`src/styles/global.css`, no framework). The site ships no JavaScript apart from the small inline theme and scroll script in `src/components/Head.astro`.

```sh
npm install
npm run dev      # local dev server
npm run build    # type-check (astro check) and build to dist/
```

Content lives in `src/content/` (Markdown, schemas in `src/content.config.ts`).
