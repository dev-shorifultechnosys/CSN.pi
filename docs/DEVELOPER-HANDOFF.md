# Developer Handoff — V9

## Project architecture

The package is intentionally framework-free so the templates can be transferred into a CMS, server-rendered theme or component system. Each page currently contains its own header and footer markup for simple static previewing; production integration should convert them into global partials/components.

## Naming convention

The stylesheet uses readable BEM-inspired classes, including:

- `.hero__content`
- `.benefit-strip__item`
- `.category-card__body`
- `.product-card__content`
- `.process-step`
- `.spotlight-panel`
- `.quick-inquiry`
- `.faq-item`
- `.trust-benefit`
- `.footer-consult`

State classes include:

- `.is-active`
- `.is-visible`
- `.is-open`
- `.is-zoomed`
- `.is-loading`
- `.is-success`

## Reusable global components

- Utility bar and sticky navigation
- Header search control
- PL/EN language switcher
- Mobile navigation
- Primary, dark, light, outline, ghost and icon buttons
- Four-benefit strip
- Promotional banner
- Product-category card
- Product grid/list card
- Mobile product-filter drawer
- Product gallery and thumbnail selector
- Featured-product carousel
- Process step
- Quick project-inquiry form
- Knowledge/article card
- FAQ accordion
- Trust benefit and reference-logo tile
- Footer consultation panel
- Five-column footer and floating quick actions

## JavaScript

`assets/js/main.js` contains:

- bilingual dictionaries and language persistence
- document title and meta-description translation
- mobile navigation
- header search routing
- intersection-based reveal animation
- featured-product rotation, pause and navigation
- product catalogue data, query-string category preselection, filters, sorting and grid/list state
- mobile filter drawer
- dynamic product-detail rendering
- image zoom and simulated 360° gallery cycling
- FAQ accordion behaviour
- file-selection labels
- demo form validation, loading and success states

There are no external JavaScript dependencies.

## Language behaviour

- Default locale: Polish (`pl`)
- Optional locale: English (`en`)
- Persistence: browser `localStorage`
- All new navigation, form, FAQ, CTA and footer strings are included in the translation dictionaries.
- When CMS data replaces the static product array, localized fields should remain separate rather than embedding both languages in one HTML field.

## Hero

The homepage hero uses three distinct local images:

- `assets/images/hero/hero-01.webp`
- `assets/images/hero/hero-02.webp`
- `assets/images/hero/hero-03.webp`

The crossfade, pan and zoom cycle is defined near the V9 homepage override block in `assets/css/style.css`. Keep the number of `.hero-slide` and `.hero-progress i` elements synchronized when changing the slide count.

## Product catalogue and CMS fields

The `productData` array is the temporary static data source. Map these fields to CMS collections/custom fields:

- ID / slug
- category
- mounting type
- traffic level
- height
- indoor/outdoor application
- localized name, description and application
- card image
- gallery images
- tags
- benefits
- insert/material options
- technical document links
- online-store URL
- custom-quotation availability

Homepage category cards already route to the catalogue with category query parameters. Preserve that deep-link behaviour in the CMS build.

## Forms

The homepage, contact and product-inquiry forms are presentation-ready UI demonstrations.

Production integration should:

- replace demo submission handling with the selected API, CMS form handler or CRM
- transmit selected files rather than showing filename only
- validate file type and size server-side
- add spam protection
- return accessible success/error messages
- log product/page context with each inquiry
- connect approved privacy and marketing-consent copy

Recommended accepted files: JPG, PNG, PDF and DWG, subject to server-side security policy.

## Trust/reference logos

Locally bundled full-colour PNG and SVG assets are in `assets/images/brands/`. Preserve proportions and colours. In production, use only the client-approved marks and reference permissions.

## Responsive breakpoints

- Full desktop navigation: above 1120 px
- Compact tablet/mobile navigation: 1120 px and below
- Tablet layout: 851–1120 px
- Mobile layout: 581–850 px
- Small mobile: 580 px and below

Important responsive transformations:

- category grid becomes horizontal image/text cards on small screens
- catalogue filters become a toggleable mobile drawer
- multi-column forms stack into one column
- footer columns collapse progressively
- floating message/call actions hide while the mobile hero is visible and appear after the hero to retain safe CTA clearance

## Recommended CMS components

- Global header / utility bar / navigation / search / language switch
- Global footer consultation panel / footer / quick actions
- Hero slide collection
- Benefit strip
- Promotional banner
- Product category collection
- Featured product collection
- Product catalogue and filter data
- Product-detail template and gallery
- Quick inquiry, contact and product-inquiry forms
- Knowledge articles and FAQ collection
- Reference/logo collection
- Final CTA

## V9 navigation and quick-contact behaviour

- Desktop navigation labels use `white-space: nowrap`; the Polish “Dla projektantów” label remains on one line.
- At 1120 px and below, the hamburger menu replaces the crowded desktop link row.
- Escape closes the mobile menu, and resizing back to desktop clears the open-menu state.
- On screens up to 850 px, `initQuickActions()` observes the hero and temporarily hides floating contact controls so they cannot cover hero actions.
