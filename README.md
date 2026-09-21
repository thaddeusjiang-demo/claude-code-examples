# show-how-to-use-claude-code

A minimal Next.js App Router example with TypeScript and Tailwind CSS.
The SVG assets come from the official
[create-next-app template](https://github.com/vercel/next.js/tree/v15.5.25/packages/create-next-app/templates/app-tw/ts/public).

Use a supported Node.js LTS release (validated with Node.js 24) and npm:

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Edit `src/app/page.tsx` to change the landing page.

Before submitting changes:

```sh
npm run lint
npm run typecheck
npm run build
```

Run `npm start` to serve the production build. The build downloads Inter and
JetBrains Mono through `next/font/google`, so it needs access to Google Fonts.

The lockfile makes installations reproducible. Next.js 15.5.25 includes the
[August 2026 security fixes](https://nextjs.org/blog/august-2026-security-release);
keep it and its matching ESLint configuration updated together.
The PostCSS override applies the current patched 8.x release to Next.js's
transitive copy as well as the application build.
