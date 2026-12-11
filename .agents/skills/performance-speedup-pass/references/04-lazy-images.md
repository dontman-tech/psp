# Step 4 — Lazy-Load Every Image Below the Fold

Defer offscreen media until it is near the viewport, keep the above-the-fold hero eager, and reserve space so nothing shifts. Lazy loading the LCP image is a regression, not an optimization.

## Classify first

- Above the fold / LCP: hero, banner, first product image, logo. Keep eager and prioritized.
- Below the fold: everything reached by scrolling. Defer.
- In a virtualized list: only render items near the viewport; images load as items mount.
- Hidden/off-canvas (tabs, carousels, modals): load when revealed, not on first paint.

## Web — native

```html
<!-- Below the fold -->
<img src="card.jpg" width="640" height="360" loading="lazy" decoding="async" alt="">

<!-- Above the fold / LCP: eager + high priority -->
<img src="hero.jpg" width="1200" height="600" fetchpriority="high" decoding="async" alt="">
```
- `loading="lazy"` defers until near the viewport (browser-native, no JS).
- `decoding="async"` keeps decode off the main thread.
- Always set intrinsic `width`/`height` (or CSS `aspect-ratio`) to prevent layout shift.
- Use `srcset`/`sizes` so the browser picks a right-sized source.

## Web — Next.js

```tsx
import Image from "next/image";

// Hero: priority disables lazy and raises fetch priority
<Image src="/hero.jpg" alt="" width={1200} height={600} priority sizes="100vw" />

// Below the fold: lazy by default
<Image src="/card.jpg" alt="" width={640} height={360} sizes="(max-width: 768px) 100vw, 33vw" />
```
- `next/image` lazy-loads by default; only add `priority` to the LCP image.
- Provide `sizes` for responsive images; use `placeholder="blur"` + `blurDataURL` for a stable placeholder.
- Remote hosts must be allowed in `images.remotePatterns`.

## Web — Nuxt / SvelteKit / Angular

```vue
<!-- Nuxt (@nuxt/image) -->
<NuxtImg src="/card.jpg" width="640" height="360" loading="lazy" />
```
```svelte
<!-- SvelteKit (@sveltejs/enhanced-img) emits width/height; add native lazy -->
<img src={card} alt="" loading="lazy" decoding="async" width="640" height="360" />
```
```html
<!-- Angular NgOptimizedImage: priority on the hero only -->
<img ngSrc="hero.jpg" width="1200" height="600" priority alt="">
<img ngSrc="card.jpg" width="640" height="360" alt="">
```
- Prefer the framework image component when installed; it handles sizing and formats.

## Web — custom components / IntersectionObserver fallback

Use when the framework has no image primitive or the media is a background/video:
```ts
const io = new IntersectionObserver((entries) => {
  for (const e of entries) {
    if (e.isIntersecting) {
      const el = e.target as HTMLImageElement;
      el.src = el.dataset.src!;
      io.unobserve(el);
    }
  }
}, { rootMargin: "200px" }); // start a little early
document.querySelectorAll("img[data-src]").forEach((el) => io.observe(el));
```
- Set `rootMargin` so loading starts before the image is visible.
- Keep a sized placeholder in the same box to avoid shift.

## React Native / Expo

```tsx
import { Image } from "expo-image";

// List item image: no priority, placeholder + explicit size
<Image
  source={{ uri: item.thumb }}
  style={{ width: 120, height: 120 }}
  contentFit="cover"
  placeholder={blurhash}
  cachePolicy="memory-disk"
  recyclingKey={item.id}
/>
```
```tsx
// Virtualize long lists so offscreen rows (and their images) do not mount
<FlatList
  data={items}
  keyExtractor={(i) => i.id}
  initialNumToRender={8}
  maxToRenderPerBatch={8}
  windowSize={5}
  removeClippedSubviews
  getItemLayout={(_, i) => ({ length: 120, offset: 120 * i, index: i })}
  renderItem={({ item }) => (
    <Image source={{ uri: item.thumb }} style={{ width: 120, height: 120 }} />
  )}
/>
```
- `expo-image`: `priority` only for hero images; use `placeholder` and `recyclingKey` for lists.
- `FlatList` virtualization props control how much renders; `FlashList` is an option if already installed.
- Provide explicit dimensions or `aspectRatio` to avoid reflow.

## Prevent layout shift

- Intrinsic `width`/`height`, CSS `aspect-ratio`, or a fixed-size container.
- `fill` (Next.js) inside a positioned parent with a known size.
- Skeleton/blur placeholder that occupies the final box.
- Do not inject banners/ads above content without reserved space.

## Verify

- DevTools Network: below-the-fold images are not requested until scrolled near.
- The hero/LCP image loads eagerly (no `loading="lazy"`, has priority).
- Lighthouse: CLS stays low/unchanged and LCP does not regress.
- Slow-network/throttled run: placeholders appear, then images, with no jump.
- In lists: only a window of rows mounts; scrolling loads more smoothly.

## Pitfalls

- Lazy-loading the LCP/hero image — hurts LCP.
- Missing dimensions — causes CLS, which can outweigh the lazy-loading win.
- Native `loading="lazy"` inside a custom scroll container may not trigger as expected; use an observer.
- Images in carousels/tabs that are technically offscreen still eager-load.
- `display:none` images may never load with native lazy; trigger on reveal.
- Decoding large images synchronously on the main thread.
- Hydration mismatches when lazy state differs between server and client.
