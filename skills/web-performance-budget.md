# Web performance budget — [shared | detailed | free] [B-K]

- When to read: before launch and on every heavy feature.

## Rules

1. Set budgets for bundle size, LCP, CLS, and INP; measure on a mid-range phone profile, not only desktop.
2. Split code by route, lazy-load below-the-fold media, and serve sized modern image formats.
3. Fonts subset and preloaded only when critical; third-party scripts audited and deferred.
4. Performance regressions in CI block release the same way failing tests do.

## Forbidden

- Shipping unmeasured heavy bundles, layout-shifting ads or images, or desktop-only performance claims.

## Verify before done

- [ ] Budget report exists with phone-profile numbers inside the agreed limits.

- Source note: Inspired by TheGoat395/Agent-Skills QA and performance collections (MIT); original text.
