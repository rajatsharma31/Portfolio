# Rajat Sharma~ | Student Portfolio Website

A responsive portfolio website built with plain **HTML5** and **CSS3** as part of the BCA first-year curriculum at **Dezyne École College, Ajmer**.

It has a main portfolio page and a separate **Assignments** page. Every assignment card opens its own small project.

No frameworks. Everything is HTML and CSS.

---

## Preview

Live: https://rajatsharma31.github.io/Portfolio/

The main page has six sections, from top to bottom:

| Section | What it shows |
|---|---|
| **Home** | Name, short intro, buttons, social icons, and a photo in an arch frame with a rotating dashed circle |
| **Marquee** | A scrolling strip of skills (HTML5, CSS3, JavaScript, Responsive Design, Flexbox & Grid) |
| **About** | A sticky photo on the left, with the story, college card and learning path on the right |
| **Skills** | Skill cards on a dark background |
| **Assignments** | A preview of my assignments, with a link to the full Assignments page |
| **Contact** | Banner image, contact details and a message form |

A footer closes the page.

---

## Assignments page

`assignment.html` lists all of my assignments as cards in a 3-column grid. Each card shows:

- a colored header with an icon
- the title of the project
- the task, written in one line
- four points about what I built

Clicking a card opens that project's own page. Hovering a card lifts it and adds a shadow.

### All assignments

| No. | Project | Folder | What it shows |
|---|---|---|---|
| 1 | Background | `background-main` | Full-screen hero banner with a background image and overlay |
| 2 | Newspaper Layout | `newspaper-main` | Multi-column layout with semantic HTML |
| 3 | Dynamic Gallery | `Dynamic-Gallery-main` | Responsive masonry photo gallery |
| 4 | Flex Box | `flex-box-main` | Page wireframe made with nested Flexbox |
| 5 | UI/UX Card | `UI-Card-main` | Developer profile card |
| 6 | Navbar | `Navbar-main` | Centered glass-effect navigation bar |
| 7 | IFrame | `IFrame-main` | Split-screen viewer that loads projects in an iframe |
| 8 | Box-Plot | `Box-Plot-main` | CSS box model shown with nested containers |
| 9 | Electronics Table | `Table-main` | Styled inventory and billing table |
| 10 | Login/Signup Form | `Login-main` | Login form linked to a sign-up page |
| 11 | Animations | `Animation-main` | Showcase of CSS animations and loaders |
| 12 | Pushkar | `Pushkar-main` | Travel webpage with a three-column layout |
| 13 | Biography | `tepito-main` | Photographer portfolio page for Alex Tepito |
| 14 | Pasta Recipe | `ingredient` | Recipe card with a checkable ingredient list |
| 15 | Quote of the Day | `quote` | Quote card with a color theme switcher |
| 16 | Business Card | `card` | Digital business card with a shine effect |
| 17 | Event Countdown | `Countdown` | Tech Fest page with an animated gradient background |
| 18 | Responsive Navbar | `Responsive-navbar` | Navbar with a mobile hamburger menu |
| 19 | Pricing Table | `subscription` | Pricing page with a monthly and yearly switch |
| 20 | Hover Image Cards | `hover` | Image cards with grayscale to color hover effects |
| 21 | Floating Label Login | `floating-login` | Login form with floating labels |

---

## Features

- Fully responsive layout for desktop, tablet and mobile
- Rotating dashed circle in the hero section (CSS animation)
- Infinite scrolling marquee (CSS animation)
- Sticky photo in the About section while the text scrolls
- Floating HTML5 and CSS3 tags in the hero section
- Smooth zoom on the hero photo when hovered
- Slow automatic zoom on the contact banner image
- A separate Assignments page where every card links to its own project
- Hover lift and shadow on the assignment cards
- A Back button on the assignment pages that returns to the Assignments page
- Contact form that opens the visitor's email app
- Colors and fonts controlled from one place using CSS variables

---

## Project structure

```
Portfolio/
├── index.html           # main portfolio page
├── assignment.html      # page with all assignment cards
├── style.css            # styling for both pages
├── laptop.jpg           # hero section photo
├── about.jpg            # about section photo
├── contact.jpg          # contact banner photo
├── assignments/
│   ├── back.css         # shared style for the Back button
│   ├── background-main/
│   ├── newspaper-main/
│   ├── Dynamic-Gallery-main/
│   ├── ...              # one folder per project, each with its own index.html
│   └── hover/
└── README.md
```

> Make sure the image files have exactly these names, or update the `src` in `index.html`.

---

## How to run

1. Download or clone the project folder.
2. Keep every file in the same folders as shown above.
3. Double-click `index.html` to open it in your browser.

An internet connection is needed the first time, because the fonts and icons load from the web.

Some assignments (for example the one that reads files with `fetch()`) need a local server, such as the VS Code **Live Server** extension, or GitHub Pages.

---

## Built with

- **HTML5**: semantic structure
- **CSS3**: Flexbox, Grid, variables, transitions, keyframe animations, `:has()`, media queries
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

The header of each assignment card uses one of four colors: blue (`--cobalt`), green (`--turquoise`), gold (`--marigold`) and dark (`--ink`).

---

## Responsive breakpoints

| Screen width | Layout |
|---|---|
| Above 1024px | Full desktop layout, 3 assignment cards per row |
| 601px to 1024px | Tablet: sections stack, cards show 2 per row |
| 600px and below | Mobile: single column, smaller text and images |

The responsive CSS is at the very end of `style.css`.

---

## How to add a new assignment

1. Put the project in `assignments/your-folder/index.html`.
2. Copy an existing card in `assignment.html` and change the link, icon, title, task and the four points.
3. Pick a header color: `blue`, `green`, `gold` or `dark`.
4. Update the number in the line "All 21 assignments and projects".
5. To add a Back button to the new page, link `../back.css` in its `<head>` and add this right after `<body>`:
   `<a href="../../assignment.html" target="_top" class="back-btn">← Back</a>`

---

## How to customize

- **Name and text:** edit the content in `index.html`.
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
- Building interactive parts with only CSS (checkbox and radio toggles, `:has()`, `:focus`)
- Styling forms, cards, tables and hover effects
- Organizing many small projects in one website

---

## Author

**Rajat Sharma**
BCA First Year, Dezyne École College, Ajmer

© 2026 Rajat Sharma | Student Portfolio | HTML5 & CSS3 Assignment Project
