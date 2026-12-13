---
title: My box-sizing reset skipped the pseudo-element
date: 2026-11-29
summary: '`* { box-sizing: border-box; }` does not reach `::before` or `::after`. A toggle knob with a 2px border was 4px larger than its 20px design, so it hung 2px below the track and 2px past the right edge.'
topics: [JavaScript]
---

A toggle in the game's settings menu sat too low and overlapped the track. The knob is a pseudo-element:

```css
.toggle .track::after {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 20px;
  height: 20px;
  border: 2px solid var(--ink);
  border-radius: 50%;
}
```

And the page had a normal reset at the top:

```css
* { box-sizing: border-box; }
```

The universal selector does not match `::before` or `::after`, so the knob kept `content-box`. Its border added 4px to both dimensions: 24px of knob inside a 20px design. The track's inner height is 24px, so the knob filled it and the `top: 2px` offset pushed it 2px below the bottom. When the toggle was on, `translateX(20px)` put it 2px past the right edge as well.

The fix is one line, and it fixes every pseudo-element on the page:

```css
*, *::before, *::after { box-sizing: border-box; }
```

After that the knob was 20px on all sides with a 2px gap to the track, on and off. I measured it in Chrome and in WebKit before and after, because a 2px difference is easy to see and hard to trust.

A reset that uses `*` says "every element" and means "every element except the two you cannot see".

Published in Bolts vs Blobs, a browser game I built.
