# TYICDI hiring task — duplicate LCP preload fix

> **Loom (3 min, face + screen):** _PASTE LOOM URL HERE BEFORE SUBMITTING_

## The one thing I fixed

Removed a duplicate `<link rel="preload" as="image" fetchpriority="high">` in `layout/theme.liquid` that was firing on every product page **alongside** the canonical PDP LCP preload. Two different sources, two different `imagesizes`, both marked `fetchpriority="high"` — the browser treated them as two distinct hi-pri candidates and downloaded both on the critical path before the real LCP painted.

While I was in there I also:
- Switched the surviving preload to use the **selected variant's** featured image (so deep links like `?variant=123` preload the image that actually paints as LCP, not the product-level fallback).
- Added a `1920w` candidate to `imagesrcset` for high-DPR / wide viewports (the deleted block had it; the surviving one didn't).
- Wrapped the `<link>` in a `lcp_img != blank` guard so products with no media don't emit a preload pointing at undefined.

Full write-up in [`NOTE.md`](./NOTE.md). Before/after in [`before.png`](./before.png) / [`after.png`](./after.png).

## The diff in one screen

```diff
- {%- if request.path contains '/products/' and product.media.size > 0 -%}
-   <link rel="preload" as="image"
-     href="{{ product.media[0].preview_image | image_url: width: 1200 }}"
-     imagesrcset="... 352w, 832w, 1200w, 1920w"
-     imagesizes="(min-width: 750px) calc(100vw - 25rem), 100vw"
-     fetchpriority="high">
- {%- endif -%}

  ...

- {%- if template.name == 'product' and product and product.featured_image -%}
-   {%- liquid
-     assign lcp_img = product.featured_image
-     assign lcp_alt = lcp_img.alt | default: product.title | escape
-   -%}
-   <link rel="preload" as="image"
-     href="{{ lcp_img | image_url: width: 832 }}"
-     imagesrcset="... 240w, 352w, 832w, 1200w"
-     imagesizes="(min-width: 95rem) 65rem, ..."
-     fetchpriority="high">
- {%- endif -%}

+ {%- if template.name == 'product' and product -%}
+   {%- liquid
+     assign lcp_img = product.selected_or_first_available_variant.featured_media.preview_image
+     if lcp_img == blank
+       assign lcp_img = product.featured_image
+     endif
+     if lcp_img == blank and product.media.size > 0
+       assign lcp_img = product.media[0].preview_image
+     endif
+   -%}
+   {%- if lcp_img != blank -%}
+     <link rel="preload" as="image"
+       href="{{ lcp_img | image_url: width: 832 }}"
+       imagesrcset="... 240w, 352w, 832w, 1200w, 1920w"
+       imagesizes="(min-width: 95rem) 65rem, ..."
+       fetchpriority="high">
+   {%- endif -%}
+ {%- endif -%}
```

## Why this and not the bundle builder

I explored five candidates (bundle builder rebuild, cart-drawer qty=0, mobile nav focus trap, variant picker OOS state, this perf fix). The brief asks for **judgment under restraint** — *"a 1-line config change that fixes a real bug beats a 500-line redesign"*. This was the most surgical, most measurable, hardest-to-spot bug, and the one a lead Shopify dev would catch instantly when they opened the rendered `<head>` in DevTools. Rebuilding the bundle builder in 2h is feasible but loud; fixing 20 lines that quietly slow every PDP is the move.

---

Loom: https://www.loom.com/share/be76b8744dde410ba37d3e52b52a63c4

_Original challenge README from `dintyo/xinzuo-theme-snapshot` is preserved in [`README.upstream.md`](./README.upstream.md) for setup steps._
