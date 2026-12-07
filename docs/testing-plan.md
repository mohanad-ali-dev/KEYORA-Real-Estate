# Testing Plan

## Static checks
- Confirm all referenced local files exist.
- Confirm eight unique property IDs and titles; verify 5 sale / 3 rent.
- Confirm all budget bands are lower-inclusive/upper-exclusive and final bands are unbounded.
- Confirm no postal code or unapproved business claim is embedded in the contact data.
- Confirm there is no external icon CDN or icon initialization routine.

## Functional test cases
| ID | Test | Expected result |
|---|---|---|
| NAV-01 | Activate each desktop navigation link | Scrolls to matching section |
| NAV-02 | Open and close mobile menu | Menu visibility and `aria-expanded` stay in sync |
| PROP-01 | Initial page load | Eight cards render |
| PROP-02 | Select For Sale | Five sale listings render |
| PROP-03 | Select For Rent | Three rental listings render |
| PROP-04 | Select House type | Only house listings remain |
| PROP-05 | Submit a sale budget | Only sale listings inside the selected range remain |
| PROP-06 | Submit a rent budget | Only rentals inside the selected monthly range remain |
| PROP-07 | Choose All properties | Budget selector disables and all eight listings return |
| PROP-08 | Select exact range boundary | Listing matches exactly one range |
| PROP-09 | Toggle a favourite twice | `aria-pressed` toggles and returns to false |
| PROP-10 | Search with no matches | Empty state and Clear filters action appear |
| QUOTE-01 | Previous/next testimonial | Quote, attribution, and index update |
| FORM-01 | Submit empty form | Required field errors appear |
| FORM-02 | Submit malformed email | Email error appears |
| FORM-03 | Submit valid form | Local success notice appears; no request is sent |
| FORM-04 | Edit invalid field | Field error clears |
| UX-01 | Scroll down | Back-to-top control appears |
| UX-02 | Activate back-to-top | Page scrolls to top |

## Responsive review
Inspect widths around 360px, 390px, 480px, 760px, 1024px, and 1440px. Check navigation, hero text, search form, card grid, service grid, contact form, and footer for overflow or clipping.

## Accessibility review
Keyboard traverse all controls; check visible focus; verify labels and button names; inspect `aria-expanded`, `aria-pressed`, `aria-invalid`, and live result announcements; check reduced-motion mode and image alternatives.

## Browser review
Smoke-test current Chromium, Firefox, and Safari/WebKit where available. Verify remote image/font failure does not break layout or core navigation.

## Deployment review
After hosting, verify all local asset paths, title/description, canonical URL, Open Graph metadata, JSON-LD URL, and mobile layout on the deployed origin.

## Evidence status
This plan describes the intended manual and automated checks. Only checks explicitly run during delivery may be reported as passed; no cross-browser or Lighthouse result is claimed in this document.
