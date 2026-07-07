# MyPorto — Personal Portfolio

A clean, responsive personal portfolio website showcasing my work, resume, and contact information — built with vanilla HTML, CSS, and JavaScript.

**Live site:**https://my-porto-personal-portofolio.vercel.app/
---

## Overview

This is my personal vCard-style portfolio site. It's a single-page application with tabbed navigation between sections, a responsive sidebar, and interactive components like a testimonials carousel and portfolio filter — all built without any frontend framework.

## Features

- **About** — a short introduction, services offered, testimonials carousel, and client logos
- **Resume** — education timeline, work experience, and skill progress bars
- **Portfolio** — filterable project gallery (All / Web Development / Applications)
- **Blog** — a grid of blog post previews
- **Contact** — an embedded location map and a contact form
- Fully responsive layout, from mobile up through large desktop screens
- Accessible markup — proper `aria-label`s on icon-only buttons/links, an accessible `title` on the embedded map, and no inline styles

## Tech Stack

- **HTML5** — semantic structure
- **CSS3** — custom properties (CSS variables), responsive design with media queries, no CSS framework
- **Vanilla JavaScript** — tab switching, sidebar toggle, testimonials modal, portfolio filtering, form validation
- **[Ionicons](https://ionic.io/ionicons)** — icon set

## Project Structure

```
.
├── index.html              # Main page
├── assets/
│   ├── css/
│   │   └── style.css       # All styling
│   ├── js/
│   │   └── script.js       # Interactivity
│   └── images/              # Avatars, project thumbnails, icons, logos
└── README.md
```

## Getting Started

This is a static site with no build step or dependencies — just open it in a browser.

### Option 1 — Open directly
Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/Shamil11/MyPorto-Personal-Portofolio.git
cd MyPorto-Personal-Portofolio
```

Then double-click `index.html`, or open it via your browser's File > Open.

### Option 2 — Local dev server (recommended)
Some browsers restrict certain features (like loading local images) when opening HTML files directly via `file://`. Using a simple local server avoids this:

```bash
# Using Python
python -m http.server 8000

# Or using Node's http-server
npx http-server
```

Then visit `http://localhost:8000` in your browser.

## Customization

To make this your own:

- Replace images in `assets/images/` (avatar, project thumbnails, client logos, blog banners)
- Update personal details in `index.html` — name, title, contact info, social links, bio, resume timeline, and skills
- Update the embedded map in the Contact section with your own location (get an embed URL from [Google Maps](https://www.google.com/maps) → Share → Embed a map)
- Adjust colors and fonts via the CSS custom properties defined at the top of `assets/css/style.css`

## Accessibility

This project has been reviewed and fixed for common accessibility issues, including:
- Accessible names (`aria-label`) on icon-only buttons and links
- An accessible `title` on the embedded map iframe
- No inline styles — all styling lives in the external stylesheet
- Proper vendor-prefix ordering and fallbacks (e.g. `-webkit-backdrop-filter`) for broader browser support

## Live Demo

https://my-porto-personal-portofolio.vercel.app/

## Contact

**Shamil Mustefa**
📍 Addis Ababa, Ethiopia
📧 shamilmustefa1@gmail.com
📞 +251 945355026