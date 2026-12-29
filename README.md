# Rajat Sharma~ | Student Portfolio Website

A responsive portfolio website built with plain **HTML5** and **CSS3** as part of the BCA first-year curriculum at **Dezyne École College, Ajmer**.

No frameworks, no JavaScript. Just HTML and CSS.

---

## Preview

Live : https://rajatsharma31.github.io/Portfolio/

The home page has these sections, from top to bottom. Assignments open on a separate page (`assignment.html`).

| Section | What it shows |
|---|---|
| **Home** | Name, short intro, buttons, social icons, and a photo in an arch frame with a rotating dashed circle |
| **Marquee** | A scrolling strip of skills (HTML5, CSS3, JavaScript, Responsive Design, Flexbox & Grid) |
| **About** | A sticky photo on the left, with the story, college card and learning path on the right |
| **Skills** | Six skill cards with progress bars on a dark background |
| **Contact** | Banner image, contact details and a message form |

A footer closes the page.

-------

## Assignments

`assignment.html` shows all 20 assignments and projects from the HTML & CSS curriculum. Each card lists the task and what was done, and clicking it opens the project.

| # | Assignment | Task | Folder |
|---|---|---|---|
| 1 | [Background](assignments/background-main/index.html) | Full-screen hero banner with a background image | `assignments/background-main/` |
| 2 | [Newspaper Layout](assignments/newspaper-main/index.html) | Multi-column layout with semantic HTML | `assignments/newspaper-main/` |
| 3 | [Dynamic Gallery](assignments/Dynamic-Gallery-main/index.html) | Responsive masonry photo gallery | `assignments/Dynamic-Gallery-main/` |
| 4 | [Flex Box](assignments/flex-box-main/index.html) | Page wireframe using nested Flexbox | `assignments/flex-box-main/` |
| 5 | [UI/UX Card](assignments/UI-Card-main/index.html) | Modern developer profile card | `assignments/UI-Card-main/` |
| 6 | [Navbar](assignments/Navbar-main/index.html) | Centered glass-effect navigation bar | `assignments/Navbar-main/` |
| 7 | [IFrame](assignments/IFrame-main/index.html) | Split-screen viewer that loads projects in an iframe | `assignments/IFrame-main/` |
| 8 | [Box-Plot](assignments/Box-Plot-main/index.html) | CSS box model shown with nested containers | `assignments/Box-Plot-main/` |
| 9 | [Electronics Table](assignments/Table-main/index.html) | Styled inventory and billing table | `assignments/Table-main/` |
| 10 | [Login/Signup Form](assignments/Login-main/index.html) | Login form linked to a sign-up page | `assignments/Login-main/` |
| 11 | [Animations](assignments/Animation-main/index.html) | Showcase of CSS animations | `assignments/Animation-main/` |
| 12 | [Pushkar](assignments/Pushkar-main/index.html) | Travel webpage about Pushkar | `assignments/Pushkar-main/` |
| 13 | [Biography](assignments/tepito-main/index.html) | Photographer portfolio for Alex Tepito | `assignments/tepito-main/` |
| 14 | [Pasta Recipe](assignments/ingredient/index.html) | Recipe page with a checkable ingredient list | `assignments/ingredient/` |
| 15 | [Quote of the Day](assignments/quote/index.html) | Quote card with a CSS-only color theme switcher | `assignments/quote/` |
| 16 | [Business Card](assignments/card/index.html) | Digital business card for a web developer | `assignments/card/` |
| 17 | [Event Countdown](assignments/Countdown/index.html) | Countdown page for Tech Fest 2026 | `assignments/Countdown/` |
| 18 | [Responsive Navbar](assignments/Responsive-navbar/index.html) | Navbar with a mobile hamburger menu | `assignments/Responsive-navbar/` |
| 19 | [Pricing Table](assignments/subscription/index.html) | Pricing page with a monthly/yearly switch | `assignments/subscription/` |
| 20 | [Hover Image Cards](assignments/hover/index.html) | Three image cards with hover effects | `assignments/hover/` |

-------

## Features

- Fully responsive layout for desktop, tablet and mobile
- Rotating dashed circle in the hero section (CSS animation)
- Infinite scrolling marquee (CSS animation)
- Sticky photo in the About section while the text scrolls
- Floating HTML5 and CSS3 tags in the hero section
- Smooth zoom on the hero photo when hovered
- Slow automatic zoom on the contact banner image
- Hover lift and shadow on the assignment cards
- Progress bars with a gradient fill in the Skills section
- Contact form that opens the visitor's email app
- Colors and fonts controlled from one place using CSS variables

---

## Project structure

```
Project/
├── index.html       # home page content
├── assignment.html  # list of all 20 assignments
├── assignments/     # one folder per assignment, each with its own index.html
├── style.css        # shared styling
├── laptop.jpg       # hero section photo
├── about.jpg        # about section photo
├── contact.jpg      # contact banner photo
└── README.md
```

> Make sure the three image files have exactly these names, or update the `src` in `index.html`.

---

## How to run

1. Download or clone the project folder.
2. Keep `index.html`, `assignment.html`, `style.css`, the images and the `assignments/` folder together.
3. Double-click `index.html` to open it in your browser.

An internet connection is needed the first time, because the fonts and icons load from the web.

---

## Built with

- **HTML5**: semantic structure
- **CSS3**: Flexbox, Grid, variables, transitions, keyframe animations, media queries
- **Google Fonts**: Bricolage Grotesque (headings) and Figtree (body text)
- **Font Awesome 6**: icons

---

## Color palette

All colors are set once at the top of `style.css` in `:root`.

| Variable | Color | Used for |
|---|---|---|
| `--paper` | `#F4F7FF` | page background |
| `--white` | `#FFFFFF` | cards and text on dark backgrounds |
| `--ink` | `#0E1B4D` | main text, dark sections |
| `--muted` | `#4A5578` | paragraph text |
| `--cobalt` | `#1E40D8` | buttons, links, icons |
| `--turquoise` | `#0E9F9A` | accents and progress bars |
| `--marigold` | `#FFB627` | yellow highlights |

To change the look of the whole site, edit these values.

---

## Responsive breakpoints

| Screen width | Layout |
|---|---|
| Above 1024px | Full desktop layout |
| 601px to 1024px | Tablet: sections stack, cards show 2 per row |
| 600px and below | Mobile: single column, smaller text and images |

The responsive CSS is at the very end of `style.css`.

---

## How to customize

- **Name and text:** edit the content in `index.html`.
- **Skill levels:** in each skill card, change the number in `style="width:95%"` and the percentage text next to it.
- **Marquee speed:** change `20s` in `.track { animation: scroll 20s ... }`. A smaller number is faster.
- **Circle speed:** change `25s` in `.dashed` (hero) or `50s` in `.skills-circle` (skills).
- **Contact email:** change the address in the form's `action="mailto:..."`.
- **Photos:** replace `laptop.jpg`, `about.jpg` and `contact.jpg` with your own pictures.

---

## What I learned

- Building page layouts with Flexbox and Grid
- Making a website responsive with media queries
- Using CSS variables to keep colors consistent
- Creating animations with `@keyframes` and `transition`
- Using `position: sticky` for the About photo
- Styling forms, cards and hover effects

---

## Author

**Rajat Sharma**
BCA First Year, Dezyne École College, Ajmer

© 2026 Rajat Sharma | Student Portfolio | HTML5 & CSS3 Assignment Project