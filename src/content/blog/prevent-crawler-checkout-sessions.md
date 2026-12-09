---
title: "Stop Crawlers from Creating Empty Checkout Sessions on Static Sites"
description: "Why putting hosted checkout URLs inside anchor tags lets bots spawn abandoned sessions, and how to gate them behind real click handlers with a Playwright E2E invariant."
pubDate: 2026-12-09
tags: ["Architecture", "Playwright", "E-Commerce", "Security"]
readTime: "4 min read"
---

If you sell digital products or subscriptions on a static site using hosted checkout links (Stripe Payment Links, Polar, or Lemon Squeezy), putting the checkout URL inside a standard `<a href>` tag creates a quiet production bug: **crawlers, link prefetchers, and security scanners will follow it.**

Every `GET` request to a hosted checkout link can instantiate a new checkout session in your payment provider's dashboard. Over a few weeks, bot traffic fills your analytics with hundreds of abandoned sessions, skewing conversion metrics and triggering unnecessary webhook noise.

Here is the exact pattern we shipped on `avilano.dev` (commit `342c2f0`) to eliminate crawler-triggered checkout sessions while keeping the UI accessible and fast.

---

## 1. The Anti-Pattern: Crawler-Followable Checkout Links

Most storefront templates render checkout buttons as standard anchor tags:

```html
<!-- Crawlers and browser prefetchers follow href on GET -->
<a
  href="https://buy.polar.sh/polar_cl_example"
  target="_blank"
  rel="noopener noreferrer"
>
  Buy Now
</a>
```

Even with `rel="noopener noreferrer"`, automated crawlers, Slack/LinkedIn link previewers, and aggressive browser pre-fetchers parse `a[href]` attributes and issue `GET` requests.

---

## 2. The Fix: `button[data-polar-checkout]` + Delegated Click Handler

Instead of exposing a crawlable `href`, render a semantic `<button type="button">` with a `data-polar-checkout` attribute:

```html
<button
  type="button"
  data-polar-checkout={product.checkoutUrl}
  class="px-5 py-2.5 rounded-md text-xs font-semibold text-white bg-zinc-950"
>
  Buy Now
</button>
```

Then attach a single delegated `click` listener in the base layout (`src/layouts/Layout.astro`) that opens the hosted checkout only on an explicit user click:

```javascript
document.addEventListener('click', (event) => {
  const trigger = event.target instanceof Element
    ? event.target.closest('[data-polar-checkout]')
    : null;
  if (!trigger) return;

  const url = trigger.getAttribute('data-polar-checkout');
  if (!url) return;

  const link = document.createElement('a');
  link.href = url;
  link.target = '_blank';
  link.rel = 'noopener noreferrer';
  link.click();
});
```

### Why This Works
1. **Zero Crawlable Anchors:** Bots parsing `a[href]` never see `buy.polar.sh` as a navigable link.
2. **Keyboard & Screen Reader Accessible:** Native `<button type="button">` preserves `Enter` / `Space` activation and focus-ring semantics.
3. **Zero Framework Overhead:** Works on a 100% static Astro site with no client-side hydration bundle.

---

## 3. Enforcing the Invariant in Playwright CI

To make sure nobody accidentally reintroduces a raw `<a href="https://buy.polar.sh/...">` in a future PR, we added an E2E regression test in `tests/e2e/diagnostic-and-nav.spec.ts` that asserts **zero** crawler-followable checkout links exist on `/products` and blog CTAs, while verifying the popup opens on click:

```typescript
// Assert no direct <a href*="buy.polar.sh"> links exist for crawlers to follow
await expect(page.locator('a[href*="buy.polar.sh"]')).toHaveCount(0);

const checkoutButtons = page.locator('button[data-polar-checkout]');
await expect(checkoutButtons).toHaveCount(6);

const popupPromise = page.waitForEvent('popup');
await bundleButton.click();
const popup = await popupPromise;
expect(popup.url()).toBe(bundleUrl);
```

---

## Key Takeaway

Never expose state-creating hosted checkout URLs in static `<a href>` tags. Gate them behind a semantic `<button>` and a user-initiated click handler, and lock the rule in with a 5-line Playwright assertion.
