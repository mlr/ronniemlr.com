---
title: Sass read my minus sign as a second value
date: 2026-12-07
summary: 'Swapping LibSass for Dart Sass changed one rule from 646px to `650px -4px`. Without a space before the minus, `-4px` is a value, not a subtraction, and the generated CSS is still valid.'
topics: [JavaScript, Ruby and Rails]
---

I replaced `sass-rails` with `dartsass-sprockets` and Font Awesome 4.7 with Font Awesome Free 7. The gems installed cleanly, the build passed, and the pages rendered. One rule had quietly stopped meaning what it said.

I compared the compiled CSS from both versions rule by rule, which is the only reason I found it. One modal width changed:

```css
/* before */
width: 646px;
/* after */
width: 650px -4px;
```

The source looked like this:

```scss
width: 700px - 50px -4px;
```

LibSass read the whole thing as subtraction: 700 minus 50 minus 4. Dart Sass reads `-4px` as its own value, because there is no space before the minus. The declaration became a list of two values, `650px` and `-4px`, which the browser does not accept as a width. The CSS stayed syntactically valid, so nothing in the build complained.

The fix is a space:

```scss
width: 700px - 50px - 4px;
```

Font Awesome 7 had a similar quiet change. Every icon now has a default width of 1.25em, where 4.7 sized each glyph by its own advance. Icons in tables moved by a few pixels even though all 35 names were still valid. `--fa-width: auto` on the icon base restored the old spacing.

Both changes passed the test suite. A Sass upgrade is not done when it compiles. Diff the output, and look at a screenshot, because a value that stops working does not always become an error.
