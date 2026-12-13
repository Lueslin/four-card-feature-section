# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Product preview card component screenshot](./images/screenshot.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/Lueslin/four-card-feature-section)
- Live Site URL: [Live Site](https://lueslin.github.io/four-card-feature-section/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<section>`, `<h1>`, `<h2>`)
- CSS custom properties (`:root` variables)
- CSS Grid (two-dimensional diamond layout on desktop)
- CSS Flexbox (internal card alignment and heading stack)
- BEM-inspired modifier classes (`card--supervisor`, `card--team-builder`, `card--karma`, `card--calculator`)
- [Google Fonts](https://fonts.google.com/) - Poppins (200, 400, 600)

### What I learned

In this second challenge of the Responsive Design path, I practiced building a multi-column asymmetric grid layout on desktop and collapsing it smoothly into a single stacked column on smaller screens. Key takeaways include:

- **Two-Dimensional CSS Grid Placement:** Using a 3-column, 2-row grid (`grid-template-columns: 1fr 1fr 1fr`) combined with `grid-row: 1 / 3` and `align-self: center` on the outer cards (`Supervisor` and `Calculator`) created the signature diamond layout while keeping the middle cards (`Team Builder` and `Karma`) stacked cleanly.
- **Responsive Grid Reset:** Inside `@media (max-width: 900px)`, resetting `grid-template-columns: 1fr` on `.card-group` alongside `grid-column: auto` and `grid-row: auto` on `.card` allowed the cards to stack vertically in natural document order on mobile and tablet screens.
- **Internal Card Alignment with Flexbox:** Combining `flex-direction: column` on `.card` with `margin-top: auto` and `align-self: flex-end` on the SVG icons pinned each illustration cleanly to the bottom-right corner regardless of description length.

```html
<section class="card-group">
  <section class="card card--supervisor">
    <h2>Supervisor</h2>
    <p>Monitors activity to identify project roadblocks</p>
    <img src="./images/icon-supervisor.svg" alt="" />
  </section>
  <!-- ... -->
</section>

### Continued development

Moving forward in the Responsive Design path, I want to keep practicing mobile-first CSS (min-width queries in em units), fluid typography with clamp(), and consistent lowercase naming conventions across all CSS custom properties.

### AI Collaboration

I collaborated with Gemini as a code reviewer during this challenge. I wrote the semantic HTML structure, BEM card modifiers, and CSS Grid placement rules independently, using AI feedback to catch minor syntax details, refine mobile breakpoint resets, and structure this README.

## Author

- Website - [Lueslin Camacho](www.behance.net/logicbylueslin)
- Frontend Mentor - [@lueslin](https://www.frontendmentor.io/profile/lueslin)
 
