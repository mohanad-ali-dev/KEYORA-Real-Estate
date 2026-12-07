# Requirements

**Status:** Implementation baseline for Project Lead review.

## Functional requirements
- FR-01: Provide a responsive header with in-page navigation.
- FR-02: Provide a working mobile navigation toggle with accessible expanded state.
- FR-03: Present eight fictional property listings: five for sale and three for rent.
- FR-04: Filter listings by all/sale/rent.
- FR-05: Filter listings by property type.
- FR-06: Filter listings by a budget range appropriate to sale or rent.
- FR-07: Keep the budget selector disabled until the user chooses sale or rent.
- FR-08: Support property favourites during the current page session only.
- FR-09: Provide previous/next testimonial controls.
- FR-10: Validate required contact fields and email format on the client.
- FR-11: Clearly disclose that the contact form does not submit or store data.
- FR-12: Provide back-to-top and smooth in-page navigation.
- FR-13: Provide an empty state and a clear-filters action when no listings match.

## Non-functional requirements
- NFR-01: Mobile-first responsive behavior across narrow phones, tablets, laptops, and wide screens.
- NFR-02: Semantic HTML, landmarks, labels, visible focus, and keyboard-operable controls.
- NFR-03: Respect `prefers-reduced-motion`.
- NFR-04: Use descriptive alternative text for meaningful property photography.
- NFR-05: Include title, description, Open Graph basics, and structured data.
- NFR-06: Avoid unnecessary runtime libraries and build dependencies.
- NFR-07: Use clear typography, adequate contrast, and consistent spacing.
- NFR-08: No dead interactive controls or fabricated live integrations.
- NFR-09: Static-hosting compatibility.
- NFR-10: No real personal data, credentials, or genuine property claims.

## Budget semantics
All ranges are lower-inclusive and upper-exclusive. The final range has no upper bound. This avoids double matching at exact boundary values.

| Sale range | Rule |
|---|---|
| Under $1,000,000 | `0 <= price < 1,000,000` |
| $1,000,000 to under $2,500,000 | `1,000,000 <= price < 2,500,000` |
| $2,500,000 to under $4,000,000 | `2,500,000 <= price < 4,000,000` |
| $4,000,000 and above | `price >= 4,000,000` |

| Rent range | Rule |
|---|---|
| Under $3,000/month | `0 <= price < 3,000` |
| $3,000 to under $5,000/month | `3,000 <= price < 5,000` |
| $5,000 to under $7,000/month | `5,000 <= price < 7,000` |
| $7,000/month and above | `price >= 7,000` |

## Explicit exclusions
No backend/API, data persistence, actual email delivery, user accounts, payments, map search, live inventory, real testimonials, or production business claims.
