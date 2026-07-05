---
name: cityscape-website
description: Build a visually distinctive, high-quality website for a cityscape — a city guide, urban photography portfolio, real estate landing page, or civic showcase. Use when the brief involves cities, skylines, urban environments, architecture, or metropolitan life. Produces a single self-contained HTML file with embedded CSS and JS.
---

# Cityscape Website

## 1. Before writing a single line of code

Anchor the design in one specific city and one specific purpose before anything else. A site for "a cityscape" is not a brief — it is a subject. Answer these first:

- **Which city?** (e.g. Tokyo, Chicago, Lagos, São Paulo) — pick one even if the user didn't say.
- **What is the page's single job?** (showcase photography, attract visitors, sell apartments, celebrate urban history, etc.)
- **Who is the audience?** (tourists, residents, developers, art buyers, etc.)

State your answers at the top of your design plan. Every palette, typeface, and motion choice must be traceable back to these three anchors.

---

## 2. Design plan (brainstorm before building)

Work through this checklist before touching HTML:

### Palette — 5 named hex values
Derive from the city's actual visual signature: its sky at a specific time of day, its building materials, neon signs, transit maps, or cultural associations. Do not default to:
- Near-black + acid green (tech default)
- Warm cream + terracotta (AI default)
- Pure white + navy (corporate default)

Example derivation for Chicago: the granite grey of the Tribune Tower, the deep cerulean of Lake Michigan at dusk, the amber glow of streetlights on the L tracks, the off-white of limestone facades, a sharp chartreuse from a transit map sign.

Name every color:
```
--sky:       #1B2D45   /* Lake Michigan dusk */
--stone:     #C4B9A8   /* limestone facade */
--amber:     #E8A030   /* L-track streetlight */
--dark:      #111318   /* night street */
--accent:    #C8D44E   /* CTA sign green */
```

### Typography — 3 roles
Pick typefaces that carry the city's personality. Pair a display face (used sparingly, at large scale) with a body face (readable, at small scale). Add a mono or condensed utility face for data, addresses, coordinates, or captions if the content calls for it.

Do **not** default to Inter + a generic serif. Consider:
- Condensed grotesques for dense, industrial cities
- High-contrast display serifs for old-world or civic grandeur
- Wide, geometric sans for modernist skylines
- Brush scripts or humanist sans for warmer, tropical cities

Load from Google Fonts. Specify weight, tracking, and line-height in the token system.

### Layout concept
Describe the page structure in one sentence per section, then sketch it in ASCII:

```
HERO      — full-viewport skyline image/canvas with city name as a single large word
ABOUT     — 2-col: stat block left, 2–3 sentence city intro right
GRID      — masonry or asymmetric card grid of 4–6 featured places/images
STRIP     — horizontal scrolling list of neighborhoods or landmarks
FOOTER    — coordinates, attribution, minimal nav
```

Adjust sections to fit the page's single job.

### Signature element
One thing that makes this page unmistakable. Candidates:
- A CSS/canvas skyline silhouette that animates on load, building by building
- A parallax split: daytime photo top-half, nighttime photo bottom-half, scrolling reveals the transition
- A live clock showing local city time embedded in the hero
- Typography that scales with viewport and overlaps the skyline photography
- A "city pulse" ambient animation — slowly moving light halos on the grid

Pick the one that fits the brief. State it and commit. Do not implement multiple signatures.

---

## 3. Code structure

Produce a single `.html` file with all CSS and JS inline.

### HTML skeleton
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[City Name] — [Page Purpose]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="[Google Fonts URL]" rel="stylesheet">
  <style>
    /* 1. CSS custom properties (token system) */
    /* 2. Reset */
    /* 3. Base (body, type scale) */
    /* 4. Components (hero, grid, cards, strip) */
    /* 5. Utilities */
    /* 6. Responsive overrides */
    /* 7. Reduced motion overrides */
  </style>
</head>
<body>
  <!-- sections go here -->
  <script>
    // animations and interactions
  </script>
</body>
</html>
```

### CSS token block (always start here)
```css
:root {
  /* Palette */
  --color-sky:     #...;
  --color-stone:   #...;
  --color-amber:   #...;
  --color-dark:    #...;
  --color-accent:  #...;

  /* Type */
  --font-display:  'FontName', sans-serif;
  --font-body:     'FontName', serif;
  --font-mono:     'FontName', monospace;

  /* Scale */
  --text-xs:   0.75rem;
  --text-sm:   0.875rem;
  --text-base: 1rem;
  --text-lg:   1.25rem;
  --text-xl:   2rem;
  --text-2xl:  3.5rem;
  --text-3xl:  clamp(3rem, 10vw, 8rem);

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 8rem;

  /* Motion */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-fast: 200ms;
  --duration-slow: 800ms;
}
```

**Use only token variables in component CSS. No hardcoded hex values outside `:root`.**

---

## 4. Hero section

The hero has one job: make the visitor feel the city immediately.

### Approach options (pick one):

**A. Photography hero** — Use a high-quality Unsplash image via direct URL. Pick a specific time of day (dawn, golden hour, blue hour, night) that matches the palette. Overlay the city name in the display face at `--text-3xl`, positioned to interact with the skyline — not just center-aligned floating text.

```html
<section class="hero" style="--hero-img: url('https://images.unsplash.com/photo-[ID]?w=1800&q=80')">
  <h1 class="hero__title">Chicago</h1>
  <p class="hero__sub">The city that works</p>
</section>
```

```css
.hero {
  height: 100svh;
  background: var(--hero-img) center/cover no-repeat;
  display: grid;
  align-items: end;
  padding: var(--space-lg);
  position: relative;
}
.hero::after {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(to top, var(--color-dark) 0%, transparent 60%);
}
.hero__title {
  font-family: var(--font-display);
  font-size: var(--text-3xl);
  color: var(--color-stone);
  position: relative; z-index: 1;
  line-height: 0.9;
  letter-spacing: -0.03em;
}
```

**B. Canvas skyline** — Draw a procedural skyline silhouette with `<canvas>`. Animate buildings rising on load. Use city-specific building count, proportions, and colors.

```js
function drawSkyline(canvas, palette) {
  const ctx = canvas.getContext('2d');
  const W = canvas.width, H = canvas.height;
  const buildings = generateBuildings(W); // varies per city

  let progress = 0;
  function animate() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = palette.sky;
    ctx.fillRect(0, 0, W, H);
    buildings.forEach((b, i) => {
      const h = b.height * Math.min(1, (progress - i * 0.05) / 0.8);
      if (h <= 0) return;
      ctx.fillStyle = i % 3 === 0 ? palette.stone : palette.dark;
      ctx.fillRect(b.x, H - h, b.w, h);
      // windows
      drawWindows(ctx, b, H, h, palette.amber);
    });
    progress += 0.012;
    if (progress < 1.5) requestAnimationFrame(animate);
  }
  animate();
}
```

---

## 5. Content sections

### Neighborhood / landmark grid

Use CSS Grid with deliberate asymmetry — not a uniform 3-col grid. At least one card should span 2 columns. Each card: image, district name, a 1-line descriptor, a detail (population, year founded, notable building).

```css
.grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: var(--space-sm);
}
.card:nth-child(1) { grid-column: span 4; }
.card:nth-child(2) { grid-column: span 2; }
.card:nth-child(3) { grid-column: span 2; }
.card:nth-child(4) { grid-column: span 2; }
.card:nth-child(5) { grid-column: span 2; }
```

### Stat strip

3–4 facts about the city that can be expressed as a number + label. Position as a horizontal band between sections. Typography-driven: the number at `--text-2xl`, the label at `--text-xs` in a condensed or mono face.

```
12.5M     1871       77        3rd
residents founded  districts  busiest airport
```

### Footer

City coordinates (lat/long) as the primary text element. Secondary: minimal nav links. No "© 2024 Company Name" boilerplate unless the user asked for it.

---

## 6. Motion

Apply motion only where it earns its place:

| Element | Motion | Trigger |
|---|---|---|
| Hero title | Slide up + fade in | Page load, 300ms delay |
| Cards | Fade in + translate Y 20px | Intersection Observer |
| Stat numbers | Count up from 0 | Intersection Observer |
| Canvas skyline | Buildings rise | Page load |
| Hover on cards | Scale 1.02, shadow deepen | CSS :hover |

```js
// Intersection Observer for reveal
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('is-visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('[data-reveal]').forEach(el => observer.observe(el));
```

```css
[data-reveal] {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}
[data-reveal].is-visible {
  opacity: 1;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  [data-reveal], [data-reveal].is-visible {
    opacity: 1; transform: none; transition: none;
  }
}
```

---

## 7. Images

Source from Unsplash with direct `?w=800&q=75` parameters. Match images to the chosen city — do not use generic city imagery for a specific city brief. Use `loading="lazy"` on all below-fold images.

```html
<img
  src="https://images.unsplash.com/photo-[SPECIFIC-ID]?w=800&q=75"
  alt="[Descriptive alt text with neighborhood name]"
  loading="lazy"
  width="800" height="500"
>
```

---

## 8. Responsive

Mobile-first. Key breakpoints:

```css
/* Base: mobile (< 640px) */
.grid { grid-template-columns: 1fr; }
.hero__title { font-size: clamp(3rem, 15vw, 8rem); }

/* Tablet (≥ 640px) */
@media (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop (≥ 1024px) */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(6, 1fr); }
  .card:nth-child(1) { grid-column: span 4; }
}
```

---

## 9. Self-critique checklist (run before delivering)

Before presenting the result:

- [ ] Does the palette derive from this city, not from a generic "dark website" or "warm minimal" template?
- [ ] Does the display typeface feel specific to this city's character?
- [ ] Is the hero immediately communicating which city this is?
- [ ] Is there exactly one signature element — and is it well-executed?
- [ ] Does the grid have genuine asymmetry, not just uniform cards?
- [ ] Are all motion effects scoped with `prefers-reduced-motion`?
- [ ] Does the footer feel designed, not tacked on?
- [ ] Have you removed at least one decoration that wasn't earning its place?

If any answer is "no," revise before delivering.

---

## 10. Common mistakes to avoid

| Mistake | Fix |
|---|---|
| Generic "Smart City" headline | Use the actual city name and a real tagline rooted in local culture |
| Centered hero text floating over photo | Let the text interact with or overlap the skyline deliberately |
| Uniform card grid (all same size) | Use `grid-column: span N` for deliberate hierarchy |
| Hardcoded hex values in component CSS | Always reference `var(--color-*)` |
| `.section` + `.section p` specificity conflicts | Use BEM or clearly scoped selectors |
| Adding parallax on every section | Reserve parallax for the hero only |
| Ignoring `prefers-reduced-motion` | Wrap all transitions in the media query block |
| Placeholder "Lorem ipsum" copy | Write real, city-specific content |
