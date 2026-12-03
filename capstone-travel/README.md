# Trailnest: Travel Agency Website (HTML5 and CSS3 Capstone)

**Theme:** Travel Agency Website with tour packages and banners, reviews, itinerary sections and an inquiry form. All tours, prices and reviews are demo content.

## Sections implemented
- **Header / Nav:** logo, brand, internal links, skip link, CSS-only mobile menu
- **Hero banner:** full-width SVG landscape, headline, two CTAs and three quick facts
- **Tour packages:** four cards (Manali, Goa, Rajasthan, Kerala), each with a banner image, tag, duration chips, inclusions, price and button
- **Itinerary:** a five-day Kerala timeline built with an ordered list
- **Reviews:** three review cards with star ratings, avatars and package names
- **Inquiry form:** name, email, phone, destination, travel date, travellers and message, all with labels
- **Footer:** contact link, copyright, SVG social icons

## Layout techniques
- CSS Grid for packages, reviews, itinerary and form layouts; Flexbox for header, cards, footer and chips
- CSS variables in `:root` for colours, fonts and radius; relative units (`rem`, `%`, `clamp()`)
- Hover effects (card lift, image zoom, button states), `transition` and a hero keyframe animation (`rise`)
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `figure`, `blockquote`, `footer`

## Breakpoints
| Range | Behaviour |
|---|---|
| ≥1440px | Larger root font size |
| ≤1024px | Reviews become 2 columns |
| ≤768px | Single-column layouts; hamburger menu |
| ≤480px | Full-width buttons; form fields stack |

## Accessibility
Alt text on informative images, labels on every field, `aria-label` on nav and toggle, rating `aria-label`s, visible focus styles and `prefers-reduced-motion` support.

## How to run
1. Download or clone the repository.
2. Open `index.html` in a browser (internet needed only for Google Fonts).
3. Optional GitHub Pages link: _add your link here_

## Folder structure
```
capstone-travel/
├── index.html
├── style.css
├── README.md
└── images/ (hero, manali, goa, jaipur, kerala, logo and avatar SVGs)
```
