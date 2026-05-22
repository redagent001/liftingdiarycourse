# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start dev server (Turbopack, outputs to .next/dev)
npm run build    # Production build (Turbopack by default)
npm run start    # Start production server
npm run lint     # Run ESLint directly (NOT next lint — removed in v16)
```

## Stack

- **Next.js 16.2.6** with App Router (`src/app/`)
- **React 19.2**
- **TypeScript 5**
- **Tailwind CSS v4** (via `@tailwindcss/postcss`)
- Import alias: `@/*` → `src/*`

## Next.js 16 Breaking Changes

This project uses Next.js 16, which has significant breaking changes from v14/v15 training data:

**Async Request APIs** — `cookies()`, `headers()`, `draftMode()`, and `params`/`searchParams` in pages/layouts are now fully async. Always `await` them:
```tsx
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
}
```
Run `npx next typegen` to generate `PageProps`, `LayoutProps`, `RouteContext` helpers.

**`middleware` → `proxy`** — The `middleware.ts` convention is deprecated. Use `proxy.ts` with `export function proxy(request: Request) {}`. Note: `proxy` runs Node.js runtime only (not edge).

**Linting** — `next lint` is removed. Use `eslint` directly. `next build` no longer runs linting. Config must use ESLint flat config (`eslint.config.mjs`).

**`revalidateTag`** — Now requires a second `cacheLife` profile argument: `revalidateTag('posts', 'max')`. For immediate invalidation, use `updateTag` from `next/cache` in Server Actions.

**`cacheLife` / `cacheTag`** — Stable; drop the `unstable_` prefix.

**PPR** — `experimental.ppr` removed; use `cacheComponents: true` in `next.config.ts`.

**Parallel routes** — All `@slot` directories require an explicit `default.js`; builds fail without it.

**`next/image`**:
- `next/legacy/image` is deprecated; use `next/image`
- `images.domains` deprecated; use `images.remotePatterns`
- Local images with query strings require `images.localPatterns.search` config
- Default `minimumCacheTTL` changed to 4 hours; default `qualities` is now `[75]`; `16` removed from default `imageSizes`

**Removed**: AMP support, `serverRuntimeConfig`/`publicRuntimeConfig` (use env vars), `devIndicators.appIsrStatus/buildActivity`, `experimental.dynamicIO` (→ `cacheComponents`).

**Turbopack** is now the default for both `next dev` and `next build`. Dev output goes to `.next/dev`. Turbopack config moves from `experimental.turbopack` to top-level `turbopack` in `next.config.ts`. Sass tilde (`~`) imports are not supported.

For full details: `node_modules/next/dist/docs/01-app/02-guides/upgrading/version-16.md`
