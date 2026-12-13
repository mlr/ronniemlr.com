---
title: A full-page screenshot never scrolls
date: 2026-11-14
summary: 'A 1280×6441 capture came back with empty boxes where images should be. A full-page screenshot grows the viewport but does not scroll it, so images with `loading="lazy"` below the fold never start loading.'
topics: [JavaScript]
---

I take full-page screenshots after most front-end changes. One of a help page came back with empty boxes: image frames with the right size and no picture in them. The page looked fine in the browser, and the images had loaded there.

The capture was 1280×6441, and the screenshot tool produced it by growing the viewport, not by scrolling. `loading="lazy"` defers an image until it comes near the viewport, and the browser's check runs on scroll or on layout. Growing the viewport in one step gives the page no scroll, so the images far below the fold never entered the lazy-load window.

The fix was to load them first and then capture:

```js
document.querySelectorAll('img[loading=lazy]').forEach(i => i.loading = 'eager');
```

After a short wait, assert that every image is actually there before taking the shot:

```js
Array.from(document.images)
  .filter(i => !i.complete || i.naturalWidth === 0)
  .map(i => i.src)
```

That list has to be empty. `complete` alone is not enough: a broken image can be complete with no width. Re-running the capture gave the full page with every image.

The same check applies to anything a visual test depends on: prove the pixels are there before you trust the shot.
