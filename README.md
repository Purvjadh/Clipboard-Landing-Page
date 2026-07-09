# 📋 Clipboard Landing Page
A responsive landing page for **Clipboard**, a fictional app that tracks and organizes everything you copy. Built with HTML and CSS as a solution to a Frontend Mentor challenge.

🔗 **Live Site:** [View Project](https://clipboard-landing-page-123.netlify.app/)

---

## Table of Contents
- [Overview](#overview)
- [Screenshot](#screenshot)
- [Built With](#built-with)
- [What I Learned](#what-i-learned)
- [Author](#author)

---

## Overview
A clean, responsive marketing page for **Clipboard**, where the layout includes:
- A hero section with a logo, heading, description, and download buttons
- A "Keep track of your snippets" section with Quick Search, iCloud Sync, and Complete History highlights
- An "Access Clipboard anywhere" section with a devices image
- A "Supercharge your workflow" section with feature icons and trusted-company logos
- A closing call-to-action section for iOS and Mac downloads
- A footer with quick links and social icons

The layout is mobile-first and scales up to desktop using Flexbox and a single breakpoint media query — no CSS framework, no JavaScript.

---

## Screenshot
![Clipboard Landing Page](./screenshot.png)

---

## Built With
- Semantic HTML5
- CSS Custom Properties
- **Flexbox** for layout (hero, feature sections, footer)
- A single `min-width` media query for the desktop breakpoint
- Responsive header background image (mobile vs. desktop variants)
- Google Fonts — Bai Jamjuree

---

## What I Learned

### 🟣 CSS Custom Properties for a Scalable Design System
All colors, spacing, and typography values were defined once in `:root`, so every section of the page pulls from the same source of truth:

```css
:root {
  --clr-primary-green: hsl(171, 66%, 44%);
  --clr-primary-blue: hsl(233, 100%, 69%);
  --clr-neutral-gray: hsl(210, 10%, 33%);
  --font-family: "Bai Jamjuree", sans-serif;
  --space-md: 3rem;
}
```

| Part | What it does |
|---|---|
| `:root` variables | Define once, use everywhere in the project |
| `--clr-*` | Changing a brand color means editing a single line |
| `--space-*` | Keeps spacing consistent across every section |

---

### 🖼️ Responsive Header Background Image
Rather than stretching one image across every screen size, the hero background swaps between a mobile and desktop asset at the breakpoint:

```css
.hero {
  background-image: url(./images/bg-header-mobile.png);
}

@media (min-width: 768px) {
  .hero {
    background-image: url(./images/bg-header-desktop.png);
  }
}
```

| Value | Result |
|---|---|
| Below 768px | Loads the mobile-optimized background |
| 768px and up | Swaps in the wider desktop background |
| Benefit | Each screen size gets an image proportioned correctly for it |

---

### 🧩 Flexbox for Every Section Layout
Every section on the page — hero, "Keep track," "Supercharge your workflow," and the footer — is structured with Flexbox using a shared `.flex` utility class:

```css
.flex {
  display: flex;
  flex-direction: column;
}

@media (min-width: 768px) {
  .flex {
    flex-direction: row;
  }
}
```

This keeps every section stacked on mobile and side-by-side on larger screens, without duplicating layout code per section.

---

### 📱 Mobile-First with a Single Breakpoint
Rather than managing multiple breakpoints, the whole page was built mobile-first and adjusted with one clean `min-width: 768px` media query for tablet and desktop:

```css
@media (min-width: 768px) {
  .keep__track {
    flex-direction: row;
  }
}
```

| Approach | Result |
|---|---|
| Mobile-first | Small screens are the default, fewer overrides needed |
| One breakpoint | Simpler to maintain than several scattered media queries |

---

## Author
- **GitHub** — [Clipboard-Landing-Page](https://github.com/Purvjadh/Clipboard-Landing-Page)
- **Live Site** — [clipboard-landing-page-123.netlify.app](https://clipboard-landing-page-123.netlify.app/)
