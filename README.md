# KEYORA Real Estate

**Find Your Place. Build Your Future.**

A fictional real-estate agency landing page built as a front-end portfolio project. The experience introduces the brand, showcases eight sample listings, explains its services, and provides a locally validated enquiry form.

## Preview locally

No build step or package installation is required. Serve this directory with any static HTTP server (ES modules are not currently required):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Features

- Responsive navigation and mobile menu
- Property collection with sale/rent, property-type, and budget filters
- Non-overlapping price bands (minimum inclusive, maximum exclusive; final band has no upper bound)
- In-memory property favourites
- Testimonial carousel controls
- Client-side enquiry form validation; **no network submission or data storage**
- Smooth in-page navigation, back-to-top control, reduced-motion support
- Semantic landmarks, labels, focus styles, descriptive image alternatives, metadata, and JSON-LD

## Project structure

- `index.html` — page structure, metadata, and fictional organization structured data
- `css/styles.css` — responsive design system and components
- `js/app.js` — sample property data and interactions
- `docs/` — project brief, requirements, design system, content/data, architecture, testing plan, and implementation report

## Technology

HTML5, CSS3, and vanilla JavaScript. Google Fonts are loaded remotely with system fallbacks. Icons are implemented with text/typographic marks; there is no external icon CDN or runtime icon dependency.

## Important notes

This is a portfolio demonstration. Property listings, testimonials, and company details are sample content and do not represent real offers or a real agency. Contact details are the project owner's approved details. The form does not send or retain submitted information.

Property photography is loaded from Unsplash image URLs and therefore requires an internet connection. Google Fonts also requires an internet connection; local fallback fonts remain available.

## Deployment

The site is static and can be hosted on GitHub Pages or any static hosting provider. Set the final canonical URL and social preview image after the repository and deployment URL have been created. No repository initialization, commit, push, or deployment has been performed in this delivery.
