# Responsive One-Page Portfolio

## What I built
A one-page portfolio website for an aspiring web developer. It includes:
- A navigation bar and introduction section
- About section and skill tags
- Two sample project cards
- A contact section with an email link
- Real written content and illustrative photos

## Responsive decisions
- The desktop layout uses a two-column hero and about section, plus a two-column project grid.
- At widths of 700px and below, the sections stack into a single column.
- At 390px and below, spacing and navigation sizes are tightened for narrow phones.
- The viewport meta tag makes the layout use the device width.
- `box-sizing: border-box`, `max-width: 100%` on images, and responsive grid columns help prevent overflow.
- Images use `object-fit: cover` so they fill their frames without stretching.

## How to run
1. Open `index.html` in a browser.
2. Resize the browser or use developer tools to test a 375px-wide viewport.
3. Check that the page has no horizontal scrollbar and that images stay inside their cards.

## Customise
Replace “Alex Morgan”, the sample project details, and `hello@example.com` with your own information. The photos are loaded from Unsplash, so an internet connection is needed to display them.
