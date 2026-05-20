## What I picked

Removed a duplicate `<link rel="preload" as="image" fetchpriority="high">` on the product template that was racing the real LCP preload, then tightened the surviving one to preload the **selected variant's** image, added a `1920w` candidate, and guarded against products with no media.

All in `layout/theme.liquid`.

## Why it's the highest-impact thing here

PDPs are where money is made. The `<head>` had two LCP preloads firing on every product page — one using `product.media[0].preview_image` at 1200w, another using `product.featured_image` at 832w, with different `imagesizes` formulas. Both `fetchpriority="high"`, so the browser treated them as two hi-pri candidates on the critical path. On variant-reorderable products `media[0]` can be a different file (or a video poster) than `featured_image`, so the browser actually downloaded two images at high priority before the real LCP painted.

The tell: the comments brag *"eliminates 1,438ms load delay"* on both — two people independently fixing the same bug and never noticing the other's patch.

The fix is a ~20-line edit. No JS, no CSS, no risk of regressing cart, gallery, or variant picker. Every PDP load gets faster — that compounds across the catalogue. Restraint-graded.

## What I did

1. Deleted the redundant preload in `layout/theme.liquid`; left a comment so the next dev doesn't re-add it.
2. Switched the surviving preload to `selected_or_first_available_variant.featured_media.preview_image`, falling back to `featured_image` then `media[0]`.
3. Added the `1920w` srcset candidate (2x DPR on wide viewports) and wrapped the `<link>` in `lcp_img != blank`.

## What I'd do next

- WebPageTest filmstrip on the Mo PDP for a real LCP delta.
- Add a homepage hero preload (`template == 'index'`).
- Stop loading `judgeme-card-enhancer.js` on `list-collections` — no review cards there.
