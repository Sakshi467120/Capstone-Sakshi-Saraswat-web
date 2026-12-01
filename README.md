# WANDERLY — Travel Agency Website

**Course:** Web Development I — Lab Assignment 5 (Capstone)  
**Theme:** Travel Agency Website  
**Technology:** HTML5 and CSS3

## Project overview
Wanderly is a responsive travel agency landing page concept that introduces destinations, curated tour packages, the agency's values, traveller testimonials, and a travel inquiry form. The visual direction is premium and editorial, using natural photography, warm neutrals, forest green, and serif display typography.

## Sections implemented
- Header and responsive navigation with internal links and a skip-to-content link
- Hero banner with call-to-action
- About / introduction
- Popular destinations image grid
- Tour package cards with duration, rating, and sample price
- Sample five-day itinerary with an ordered HTML list
- Why choose us / benefits
- Brand quote section
- Traveller testimonials
- Contact details and labelled inquiry form
- Footer with social links and copyright

## HTML and CSS techniques
- Semantic HTML5: `header`, `nav`, `main`, `section`, `article`, `footer`, `form`
- CSS Flexbox for navigation, alignment, footer, and content groups
- CSS Grid for destination cards, packages, testimonials, and form rows
- CSS custom properties in `:root` for colours, typography, and layout width
- Relative units and responsive sizing with `clamp()`
- Hover transitions on links, cards, and buttons
- CSS keyframe animation on the hero content
- Semantic ordered and unordered lists
- Inline SVG social media icons
- Accessible labels, descriptive image alt text, and visible keyboard focus styles

## Responsive breakpoints
- Desktop: default layout (above 1024px)
- Tablet: `@media (max-width: 768px)`
- Mobile: `@media (max-width: 520px)`

At tablet and mobile sizes, multi-column layouts reduce to fewer columns or a single column, and the navigation becomes a CSS-only menu.

## How to run
1. Download or clone this project folder.
2. Keep `index.html` and `style.css` in the same folder.
3. Open `index.html` in a web browser.

An internet connection is needed for Google Fonts and the remote Unsplash photos used in this demo.

## Notes
- This is a static HTML/CSS capstone interface. No JavaScript or backend is used.
- The inquiry form uses a `mailto:` action and opens the visitor's default email app; it does not store submissions.
- Package prices, ratings, reviews, and contact details are sample content for the academic project and should be replaced with verified information if used commercially.
