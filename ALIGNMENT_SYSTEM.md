# Horizontal Alignment System

## Global Container Rules

All sections must follow this structure:

```html
<section>
  <div class="max-w-7xl mx-auto px-6 md:px-8 lg:px-12">
    <!-- Content here -->
  </div>
</section>
```

### Container Specifications

| Property | Value | Purpose |
|----------|-------|---------|
| `max-w-7xl` | 1280px | Maximum content width |
| `mx-auto` | auto | Center container horizontally |
| `px-6` | 24px | Mobile padding (default) |
| `md:px-8` | 32px | Tablet padding (768px+) |
| `lg:px-12` | 48px | Desktop padding (1024px+) |

## Section Alignment Rules

### 1. Navigation
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Logo: Left aligned
- Menu: Right aligned (desktop), Centered (mobile overlay)

### 2. Hero Section
- Container: Full width (no max-width constraint)
- Content: Centered with `flex items-center justify-center`
- Logo: Centered with `mx-auto`
- Social icons: Centered with `flex justify-center`

### 3. About Section
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Grid: 2 columns on desktop, 1 on mobile
- Image: Left column
- Text: Right column

### 4. Discography Section
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Heading: Centered with `text-center`
- Carousel: Must align with container edges (not extend beyond)
- Arrows: Positioned within container padding area

### 5. Concerts Section
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Heading: Centered with `text-center`
- Carousel: Must align with container edges (not extend beyond)
- Arrows: Positioned within container padding area

### 6. Contact Section
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Logo: Centered with `mx-auto`
- Grid: 2 columns on desktop, 1 on mobile
- Form: Left column
- Social/Platforms: Right column

### 7. Footer
- Container: `max-w-7xl mx-auto px-6 md:px-8 lg:px-12`
- Text: Centered with `text-center`

## Carousel Alignment Rules

Carousels must:
1. Stay within parent container boundaries
2. Use `overflow-x-auto` for horizontal scrolling
3. Have items that respect container width
4. Have 32px horizontal padding (`padding: 2rem 2rem`) for balanced centering
5. Arrows positioned via CSS at wrapper edges, slightly outside

### Carousel Structure
```html
<div class="relative">
  <!-- Arrows positioned via CSS, slightly outside wrapper edges -->
  <button class="carousel-arrow carousel-arrow-left absolute top-1/2 -translate-y-1/2 ...">←</button>
  <button class="carousel-arrow carousel-arrow-right absolute top-1/2 -translate-y-1/2 ...">→</button>
  
  <!-- Carousel content -->
  <div class="carousel-wrapper overflow-x-auto">
    <div class="carousel-container">
      <!-- Items (32px padding on both sides for centering) -->
    </div>
  </div>
</div>
```

### Arrow Positioning (CSS-controlled, responsive)
| Breakpoint | Left Arrow | Right Arrow |
|------------|------------|-------------|
| Mobile (<768px) | Hidden | Hidden |
| Tablet (≥768px) | `left: -1rem` | `right: -1rem` |
| Desktop (≥1024px) | `left: -1.5rem` | `right: -1.5rem` |

## Common Issues to Avoid

1. ❌ Using different `max-width` values across sections
2. ❌ Inconsistent padding (`px-6` vs `px-12` vs no padding)
3. ❌ Carousels extending beyond container boundaries
4. ❌ Missing `mx-auto` on centered elements
5. ❌ Using `text-center` without proper container constraints

## Responsive Breakpoints

| Breakpoint | Width | Container Padding |
|------------|-------|-------------------|
| Mobile | < 768px | `px-6` (24px) |
| Tablet | 768px - 1023px | `md:px-8` (32px) |
| Desktop | ≥ 1024px | `lg:px-12` (48px) |
