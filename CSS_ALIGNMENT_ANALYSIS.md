# Complete CSS Alignment Analysis — Top to Bottom

> **Stack:** Tailwind CSS v4 + custom CSS in `global.css`
> **Breakpoints:** Mobile (`<768px`) → Tablet (`768px–1023px`) → Desktop (`≥1024px`)
> **Max content width:** `max-w-7xl` = `1280px` (used in most sections)

---

## 0. Global Foundation

### `global.css` — Base Reset
| Rule | Effect |
|------|--------|
| `* { margin:0; padding:0; box-sizing:border-box }` | Every element starts with zero margin/padding, border-box sizing |
| `html { scroll-behavior: smooth }` | Smooth scroll for anchor links |
| `body { overflow-x: hidden }` | **No horizontal scroll ever** — content must stay within viewport |
| `body` font | `Inter` (body), `Cormorant Garamond` (h1–h3) |

### `Layout.astro` — HTML Shell
```
<html>
  <body>            ← no classes, no constraints
    <slot />        ← all page content injected here
  </body>
</html>
```
- **Body has NO max-width, NO padding, NO margin.** Full viewport width.
- All width control happens inside individual components.

---

## 1. NAVIGATION — `<Navigation.astro>`

### Structure
```
<nav>  ← fixed top, full width
  <div>  ← max-w-7xl container
    <a> logo     ← LEFT
    <ul> menu    ← RIGHT (desktop) / HIDDEN (mobile)
    <button>     ← RIGHT (mobile hamburger) / HIDDEN (desktop)
  </div>
  <div.mobile-menu>  ← fixed fullscreen overlay (mobile only)
</nav>
```

### Alignment Breakdown

| Element | Mobile (<768px) | Tablet (≥768px) | Desktop (≥1024px) |
|---------|-----------------|-----------------|-------------------|
| `<nav>` | `fixed top-0 left-0 right-0 z-50` — pinned to top, full width | Same | Same |
| Nav container `<div>` | `max-w-7xl mx-auto px-6 py-6 flex items-center justify-between` | `px-8` | `px-12` |
| Logo `<a>` | **Left aligned** (flex start) | Same | Same |
| Logo `<img>` | `h-16 w-auto` (64px tall) | `md:h-20` (80px tall) | Same |
| Desktop menu `<ul>` | `hidden` | `flex items-center gap-8` — **right aligned** | Same |
| Menu items | N/A | `nav-link` — uppercase, 0.875rem, white, spaced 32px apart | Same |
| Hamburger `<button>` | `md:hidden` — **visible, right side** | `hidden` | Hidden |
| Mobile menu overlay | `fixed inset-0 z-100` — full screen, centered content | Only shows when `.open` class added | Same |
| Mobile menu items | `flex-col items-center gap-8` — **centered vertically & horizontally** | Same | Same |
| Mobile menu close btn | `absolute top-6 right-6` — **top-right corner** | Same | Same |
| Nav background on scroll | After 100px scroll: `bg-black/80 backdrop-blur-sm` | Same | Same |

### Z-Index Stack
- Nav: `z-50`
- Mobile menu: `z-100` (above nav)
- Logo & hamburger inside nav: `z-50`

---

## 2. HERO SECTION — `<HeroSection.astro>`

### Structure
```
<ParallaxSection>  ← full viewport, background image
  <div>  ← flex column, centered
    <div> social icons  ← centered row
    <div> scroll indicator  ← absolute bottom center
  </div>
</ParallaxSection>
```

### Alignment Breakdown

| Element | Mobile | Tablet | Desktop |
|---------|--------|--------|---------|
| `<section>` (parallax) | `min-height: 100vh`, `position: relative`, `overflow: hidden` | Same | Same |
| Background image | `position: absolute; inset: -20% 0` — extends 20% above/below for parallax room | Same | Same |
| Overlay | `gradient-dark-bottom` — transparent→black(70%) from top to bottom | Same | Same |
| Content wrapper | `flex flex-col justify-center items-center min-h-screen text-white px-6` — **everything centered** | Same | Same |
| Social icons row | `flex items-center gap-6` — **centered horizontally** | Same | Same |
| Each social icon | `40×40px` circle, `inline-flex items-center justify-center` | Same | Same |
| Scroll indicator | `absolute bottom-12 left-1/2 -translate-x-1/2` — **dead center bottom**, `animate-bounce` | Same | Same |
| `.fade-in` animation | Starts `opacity:0 translateY(30px)` → on scroll: `opacity:1 translateY(0)` | Same | Same |

### Key Positioning Notes
- **No `max-w-7xl` container** — hero is edge-to-edge
- Content is **vertically and horizontally centered** in viewport
- Social icons sit at **top of centered content block**
- Scroll arrow is at **absolute bottom** of section

---

## 3. ABOUT SECTION — `<AboutSection.astro>`

### Structure
```
<ParallaxSection>  ← background image
  <div>  ← max-w-7xl container
    <div.grid>  ← 2-column grid
      <div> image column  ← LEFT
      <div> text column   ← RIGHT
    </div>
  </div>
</ParallaxSection>
```

### Alignment Breakdown

| Element | Mobile (<768px) | Tablet (≥768px) | Desktop (≥1024px) |
|---------|-----------------|-----------------|-------------------|
| Container `<div>` | `max-w-7xl mx-auto px-6 py-24` — **centered, 24px side padding** | `px-8 py-32` | `px-12 py-32` |
| Grid `<div>` | `grid grid-cols-1 gap-12 items-center` — **single column, stacked** | `md:grid-cols-2` — **2 columns** | Same |
| Image column | **Full width, top** | **Left column** (col 1) | Same |
| Image wrapper | `relative` | Same | Same |
| Image `<img>` | `w-full h-auto rounded-lg shadow-2xl` — **fills column width** | Same | Same |
| Decorative border | `absolute -bottom-4 -right-4 w-full h-full border-2 border-accent/30 rounded-lg -z-10` — offset accent border behind image | Same | Same |
| Text column | **Full width, below image** | **Right column** (col 2) | Same |
| Heading `<h2>` | `section-heading text-dark mb-8` — **left aligned**, `clamp(2rem, 5vw, 3.5rem)` | Same | Same |
| Text paragraphs | `space-y-6 text-lg leading-relaxed text-gray-700` — **left aligned** | Same | Same |
| `.fade-in-left` on image | Animates from `translateX(-50px)` → `translateX(0)` | Same | Same |
| `.fade-in-right` on text | Animates from `translateX(50px)` → `translateX(0)` | Same | Same |

### Key Positioning Notes
- Image and text are **vertically centered** (`items-center` on grid)
- On mobile: image stacks **above** text
- The decorative border is offset 16px down-right from the image

---

## 4. DISCOGRAPHY SECTION — `<DiscographySection.astro>`

### Structure
```
<ParallaxSection>
  <div>  ← max-w-7xl container
    <div> heading  ← CENTERED
    <div.relative>  ← carousel wrapper
      <button> left arrow  ← absolute left
      <div.carousel-wrapper>  ← scrollable
        <div.carousel-container>  ← flex row
          <div.carousel-item> × 6  ← album cards
        </div>
      </div>
      <button> right arrow  ← absolute right
    </div>
  </div>
</ParallaxSection>
```

### Alignment Breakdown

| Element | Mobile (<768px) | Tablet (≥768px) | Desktop (≥1024px) |
|---------|-----------------|-----------------|-------------------|
| Container | `max-w-7xl mx-auto px-6 py-24` | `px-8 py-32` | `px-12 py-32` |
| Heading block | `text-center text-white mb-16` — **centered** | Same | Same |
| Heading `<h2>` | `section-heading` — centered, `clamp(2rem, 5vw, 3.5rem)` | Same | Same |
| Subtitle `<p>` | `max-w-2xl mx-auto` — centered, max 672px | Same | Same |
| Carousel wrapper | `relative` — contains arrows + scrollable area | Same | Same |
| Carousel scroll area | `overflow-x-auto` — **horizontal scroll**, no scrollbar | Same | Same |
| Carousel flex row | `flex gap-24px padding: 32px 32px` — horizontal, `scroll-snap-type: x mandatory`, **32px padding on both sides for balanced centering** | Same | Same |
| Album card | `w-48 flex-shrink-0` (192px wide) | `md:w-56` (224px wide) | Same |
| Album image | `w-full aspect-square object-cover rounded-lg` — square crop | Same | Same |
| Hover overlay | `absolute inset-0` gradient from bottom, `opacity:0` → `1` on hover | Same | Same |
| Hover text | `absolute bottom-0 left-0 right-0 p-4` — bottom of card | Same | Same |
| Left arrow | `absolute left:-8px top-1/2 -translate-y-1/2` — slightly outside wrapper edge (CSS controlled) | `left:-16px` | `left:-24px` |
| Right arrow | `absolute right:-8px top-1/2 -translate-y-1/2` | `right:-16px` | `right:-24px` |
| Arrow size | `w-10 h-10` (40px) | `md:w-12 md:h-12` (48px) | Same |
| Arrow visibility | **HIDDEN** on mobile (`display:none` at ≤768px) | **Visible** | Same |

### Key Positioning Notes
- Carousel items have **32px horizontal padding** on both sides — items don't start flush-left, giving a balanced centered appearance
- Arrows are positioned via CSS media queries (not Tailwind) at the edges of the carousel wrapper, slightly outside
- On desktop, arrows move further out (`-24px`) matching the wider section padding
- Carousel items scroll horizontally within the padded container
- Cards lift on hover: `translateY(-8px)`

---

## 5. CONCERTS SECTION — `<ConcertsSection.astro>`

### Structure — Identical pattern to Discography
```
<ParallaxSection>
  <div>  ← max-w-7xl container
    <div> heading  ← CENTERED
    <div.relative>
      <button> left arrow
      <div.carousel-wrapper>
        <div.carousel-container>
          <div.carousel-item> × 7  ← concert cards (wider than albums)
        </div>
      </div>
      <button> right arrow
    </div>
  </div>
</ParallaxSection>
```

### Alignment Breakdown

| Element | Mobile (<768px) | Tablet (≥768px) | Desktop (≥1024px) |
|---------|-----------------|-----------------|-------------------|
| Container | `max-w-7xl mx-auto px-6 py-24` | `px-8 py-32` | `px-12 py-32` |
| Heading | `text-center text-white mb-16` — **centered** | Same | Same |
| Concert card | `w-60 flex-shrink-0` (240px wide) | `md:w-72` (288px wide) | Same |
| Concert image | `w-full aspect-video object-cover` — **16:9 ratio** | Same | Same |
| Arrows | Same positioning as Discography (CSS-controlled, slightly outside wrapper edges) | Same | Same |
| Arrow scroll amount | 300px per click (vs 240px for albums) | Same | Same |

### Key Difference from Discography
- Cards are **wider** (240px vs 192px mobile, 288px vs 224px desktop)
- Images are **landscape** (aspect-video) vs **square** (aspect-square)
- Same arrow positioning system and container padding (32px both sides)

---

## 6. COLLAGE SECTION — `<CollageSection.astro>`

### Structure
```
<ParallaxSection>  ← background image, no content
  <div>  ← empty centered container
</ParallaxSection>
```

### Alignment Breakdown

| Element | Mobile | Tablet | Desktop |
|---------|--------|--------|---------|
| `<section>` | `min-height: 60vh` | Same | Same |
| Background | `/images/zaira-collage.jpg`, parallax speed 0.6 | Same | Same |
| Overlay | `gradient-black-bottom` — transparent→black | Same | Same |
| Content `<div>` | `flex items-center justify-center min-h-[60vh]` — **centered but empty** | Same | Same |

### Key Notes
- **Purely visual section** — no text content
- Acts as a visual break between concerts and contact
- Shorter than other sections: `60vh` vs `100vh`

---

## 7. CONTACT SECTION — `<ContactSection.astro>`

### Structure
```
<section>  ← bg-black, NOT a parallax section
  <div>  ← max-w-7xl container
    <div> logo  ← CENTERED
    <div.grid>  ← 2-column grid
      <div> form column  ← LEFT
      <div> social/platforms  ← RIGHT
    </div>
  </div>
</section>
```

### Alignment Breakdown

| Element | Mobile (<768px) | Tablet (≥768px) | Desktop (≥1024px) |
|---------|-----------------|-----------------|-------------------|
| `<section>` | `bg-black text-white py-24` — solid black, no parallax | `md:py-32` | Same |
| Container | `max-w-7xl mx-auto px-6` | `px-8` | `px-12` |
| Logo | `text-center mb-16` — **centered** | Same | Same |
| Logo `<img>` | `h-20 w-auto mx-auto` (80px) | `md:h-24` (96px) | Same |
| Grid | `grid grid-cols-1 gap-16 items-start` — **stacked** | `md:grid-cols-2` — **2 columns, top-aligned** | Same |

#### Form Column (Left)
| Element | Mobile | Tablet | Desktop |
|---------|--------|--------|---------|
| Form wrapper | `space-y-6` — 24px vertical gaps | Same | Same |
| Name/Email row | `grid grid-cols-1 gap-6` — **stacked** | `md:grid-cols-2` — **side by side** | Same |
| Input fields | `width:100%`, `padding: 16px 20px`, border-radius 4px | Same | Same |
| Textarea | `min-height: 150px`, `resize: vertical` | Same | Same |
| Submit button wrapper | `text-right` — **right aligned** | Same | Same |
| Submit button | `inline-block px-12 py-4 bg-accent` — accent color | Same | Same |
| Privacy text | `mt-8 text-sm text-white/50` — below form | Same | Same |

#### Social/Platforms Column (Right)
| Element | Mobile | Tablet | Desktop |
|---------|--------|--------|---------|
| "Sígueme" heading | `text-lg uppercase tracking-wider mb-6` — **left aligned** | Same | Same |
| Social icons row | `flex items-center gap-4` — **left aligned** | Same | Same |
| Social icons | `40×40px` circles | Same | Same |
| "Escúchame en" heading | Same style — **left aligned** | Same | Same |
| Music platform grid | `grid grid-cols-3 gap-16px` — **3 columns, left aligned** | Same | Same |
| Platform items | `aspect-ratio: 1`, centered content, rounded 8px | Same | Same |
| Spotify button | `inline-flex items-center gap-3 px-8 py-4 bg-accent rounded-lg` — **left aligned** | Same | Same |
| Spacing above Spotify | `mt-12` (48px) | Same | Same |

---

## 8. FOOTER — `<Footer.astro>`

### Structure
```
<footer>  ← bg-dark
  <div>  ← max-w-7xl container
    <p> copyright  ← CENTERED
  </div>
</footer>
```

### Alignment Breakdown

| Element | Mobile | Tablet | Desktop |
|---------|--------|--------|---------|
| `<footer>` | `bg-dark text-white/50 py-8 border-t border-white/10` | Same | Same |
| Container | `max-w-7xl mx-auto px-6 text-center` | `px-8` | `px-12` |
| Copyright text | `text-sm` — **centered** | Same | Same |

---

## PARALLAX WRAPPER — `<ParallaxSection.astro>`

Used by Hero, About, Discography, Concerts, Collage. **Not** used by Contact or Footer.

### Layer Stack (bottom to top)
```
z-index: 0  →  .parallax-bg      ← background image (absolute, inset: -20% 0)
z-index: 1  →  .parallax-overlay  ← gradient overlay (absolute, inset: 0)
z-index: 2  →  .parallax-content  ← actual content (relative)
```

| Property | Value |
|----------|-------|
| Section | `position: relative; overflow: hidden` |
| Background | `position: absolute; inset: -20% 0` — extends 20% above and below |
| Background JS | Translated via `translate3d(0, ${offset}px, 0)` on scroll |
| Content | `position: relative; z-index: 2` — sits above bg and overlay |

---

## RESPONSIVE BREAKPOINT SUMMARY

### Container Padding (all sections using `max-w-7xl`)
| Breakpoint | Padding | Content Width (at 1280px max) |
|------------|---------|-------------------------------|
| Mobile (<768px) | `px-6` = 24px each side | 100% - 48px |
| Tablet (≥768px) | `px-8` = 32px each side | 100% - 64px |
| Desktop (≥1024px) | `px-12` = 48px each side | min(1280px, 100%) - 96px |

### Vertical Spacing
| Section | Mobile | Tablet+ |
|---------|--------|---------|
| Navigation | `py-6` (24px) | Same |
| Hero | `min-h-screen` | Same |
| About | `py-24` (96px) | `py-32` (128px) |
| Discography | `py-24` | `py-32` |
| Concerts | `py-24` | `py-32` |
| Collage | `min-h-[60vh]` | Same |
| Contact | `py-24` | `py-32` |
| Footer | `py-8` (32px) | Same |

### Grid Layout Changes
| Section | Mobile | Tablet+ |
|---------|--------|---------|
| About | 1 column (stacked) | 2 columns (image left, text right) |
| Contact form fields | 1 column (stacked) | 2 columns (name + email side by side) |
| Contact layout | 1 column (form top, social bottom) | 2 columns (form left, social right) |
| Music platforms | 3 columns (always) | 3 columns |

### Elements Hidden on Mobile
| Element | Hidden When |
|---------|-------------|
| Desktop nav menu | `<768px` (`hidden md:flex`) |
| Hamburger button | `≥768px` (`md:hidden`) |
| Carousel arrows | `≤768px` (`display: none`) |

### Elements Hidden on Desktop
| Element | Hidden When |
|---------|-------------|
| Mobile menu overlay | Only visible when `.open` class added |
| Mobile menu close button | Same |

---

## Z-INDEX MAP (bottom to top)

```
z-0    parallax-bg          (background images)
z-1    parallax-overlay     (gradient overlays)
z-2    parallax-content     (section content)
z-10   carousel arrows      (inside relative wrapper)
z-50   navigation           (fixed nav bar)
z-50   logo, hamburger      (inside nav, above nav bg)
z-100  mobile menu overlay  (fullscreen, above everything)
```

---

## ALIGNMENT QUICK REFERENCE

| Section | Horizontal Alignment | Vertical Alignment |
|---------|---------------------|-------------------|
| Navigation | Logo LEFT, Menu RIGHT | Vertically centered in bar |
| Hero | CENTER (everything) | CENTER (everything) |
| About | Image LEFT, Text RIGHT | Vertically centered |
| Discography heading | CENTER | — |
| Discography carousel | LEFT (scroll horizontal) | — |
| Concerts heading | CENTER | — |
| Concerts carousel | LEFT (scroll horizontal) | — |
| Collage | CENTER | CENTER |
| Contact logo | CENTER | — |
| Contact form | LEFT (in left column) | Top-aligned with right column |
| Contact social | LEFT (in right column) | Top-aligned with left column |
| Footer | CENTER | — |

---

## HOW TO CONTROL ANY ELEMENT'S POSITION

### Move something left/right
```html
<!-- Tailwind approach -->
<div class="text-left">         <!-- or text-right, text-center -->
<div class="ml-auto">           <!-- push right -->
<div class="mr-auto">           <!-- push left -->
<div class="mx-auto">           <!-- center horizontally -->
```

### Move something up/down
```html
<div class="mt-8">              <!-- margin top 32px -->
<div class="py-24 md:py-32">    <!-- vertical padding, responsive -->
<div class="items-start">       <!-- grid/flex: align to top -->
<div class="items-center">      <!-- grid/flex: align to middle -->
<div class="items-end">         <!-- grid/flex: align to bottom -->
```

### Change column behavior at breakpoints
```html
<div class="grid grid-cols-1 md:grid-cols-2 gap-12">
  <!-- stacks on mobile, side-by-side on tablet+ -->
</div>
```

### Change padding per breakpoint
```html
<div class="px-6 md:px-8 lg:px-12">
  <!-- 24px mobile → 32px tablet → 48px desktop -->
</div>
```

### Position absolutely within a parent
```html
<div class="relative">           <!-- parent must be relative -->
  <div class="absolute top-0 left-0">   <!-- top-left corner -->
  <div class="absolute bottom-4 right-4"> <!-- bottom-right, 16px inset -->
  <div class="absolute top-1/2 -translate-y-1/2"> <!-- vertically centered -->
</div>
```
