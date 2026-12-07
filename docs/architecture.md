# Front-end Architecture

## Delivery model
A static single-page website using HTML, CSS, and vanilla JavaScript. No bundler, framework, backend, database, or package manager is required.

## Files
- `index.html`: document structure, metadata, JSON-LD, and semantic content regions.
- `css/styles.css`: design tokens, layout, responsive rules, component styles, and reduced-motion handling.
- `js/app.js`: one canonical in-memory listing dataset and all page interactions.

## Listing rendering
The property grid is rendered from the single `properties` array in `js/app.js`. Filtering composes status, type, and budget conditions. Favourites are stored in a JavaScript `Set` for the current page session only; they are not persisted. The HTML contains a meaningful `<noscript>` explanation because the interactive property grid requires JavaScript.

## Price range contract
Ranges use minimum-inclusive/maximum-exclusive comparisons; the last band has no upper bound. Budget ranges are selected by sale/rent mode and remain disabled until a mode is chosen. This prevents overlapping inclusive endpoints.

## Icons and external resources
There is no Lucide CDN and no `createIcons()` initialization. Service symbols are simple text marks. Google Fonts and Unsplash images are external resources; system font fallbacks are defined and the page remains structurally usable if those resources fail.

## Form behavior
The enquiry form validates required name, email, and interest fields in the browser. It does not call a service, send email, or store data. The UI explicitly discloses this limitation.

## Hosting
Any static HTTP host can serve the root directory. A local HTTP server is recommended for preview. Final canonical metadata should be updated after a public deployment URL is known.
