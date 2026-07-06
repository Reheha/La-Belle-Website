# La Belle Montessori Website

A modern, responsive marketing website for La Belle Montessori preschool. Built with clean HTML, CSS, and vanilla JavaScript—no build step, no dependencies.

## Features

- **Responsive Design** — Mobile-first layout that adapts beautifully across all devices
- **Fast & Lightweight** — Pure HTML/CSS/JavaScript with no framework overhead
- **Accessible** — WCAG AA color contrast compliance and keyboard navigation
- **Smooth Interactions** — Animated accordions, wave transitions, and subtle decorative elements
- **Contact Forms** — Integrated form handling via Formspree

## Pages

- **index.html** — Home page with hero, featured programs, and call-to-action
- **about.html** — School philosophy, curriculum, and team values
- **programs.html** — Detailed program descriptions (Infant, Toddler, Primary)
- **admissions.html** — Enrollment information, required documents, and tours
- **contact.html** — Contact form, hours, location, and FAQ

## Design System

- **Typography** — Fredoka (headings) + Nunito (body) via Google Fonts
- **Colors** — Sage green, gold, blush, cream, and ink
- **Spacing** — 8px incremental scale for consistent rhythm
- **Icons** — Hand-crafted SVG decorative elements

## Getting Started

1. Clone this repository
2. Open any `.html` file in your browser, or serve locally:
   ```bash
   python -m http.server 8000 --directory .
   ```
3. Visit `http://localhost:8000`

## File Structure

```
La Belle Website/
├── index.html          # Home page
├── about.html          # About & philosophy
├── programs.html       # Program details
├── admissions.html     # Enrollment & tours
├── contact.html        # Contact & FAQ
├── style.css           # Shared stylesheet
└── [assets]            # Images, PDFs, etc.
```

## Notes

- All content is static HTML/CSS/JS — no backend server required
- Forms are powered by [Formspree](https://formspree.io/) for email delivery
- Images and branding assets should be added to match the design system

## License

© 2026 La Belle Montessori. All rights reserved.
