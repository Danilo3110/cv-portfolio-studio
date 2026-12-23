<div align="center">

<img src="./favicon.svg" alt="CV & Portfolio Studio logo" width="72" height="72">

# CV & Portfolio Studio

**Your CV. Your portfolio website.**

An interactive, bilingual demo of a studio that edits CVs and builds portfolio websites. The candidates are fictional and all inquiries are simulated in the browser.

[**Serbian site →**](https://danilo3110.github.io/cv-portfolio-studio/) &nbsp;·&nbsp; [**English site →**](https://danilo3110.github.io/cv-portfolio-studio/en/)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)

</div>

| A rough CV is edited line by line | Scrolling turns it into a website |
|---|---|
| ![Hero with an edited sample CV](./.github/screenshots/home.png) | ![The same content as a portfolio website](./.github/screenshots/website.png) |

## Features

- **Living document:** the hero edits a sample CV, then rearranges the same content into a portfolio website as the visitor scrolls. Each line can also be edited with a click.
- **Service cards to play with:** flip the CV between Serbian and English, or drag to narrow the sample site to phone width.
- **CV before and after:** three fictional candidates, with a drawn line from each original sentence to its edited version.
- **ATS illustration:** shows what a hiring system can read from a text CV and from an image, with links to Greenhouse, Workday and Europass guidance.
- **Portfolio builder:** choose a profession, a look and the sections, and the sample site updates at once.
- **Demo inquiry:** a letter fills in as the visitor types. Sample data is validated locally; no email is sent and no form data is stored.
- **Light and dark theme**, keyboard support, a skip link, and a version without motion for visitors who prefer it.
- **SEO:** prerendered HTML for each language with canonical and `hreflang` links, schema.org data, an Open Graph image, a sitemap and a bilingual 404 page.

| Services | CV before and after |
|---|---|
| ![Two services with prices and interactive previews](./.github/screenshots/services.png) | ![Original and edited CV linked line by line](./.github/screenshots/cv-before-after.png) |
| **Portfolio builder** | **Sample portfolio (dark theme)** |
| ![Controls and a live sample website](./.github/screenshots/builder.png) | ![Sample portfolio on a desktop and a phone](./.github/screenshots/work-dark.png) |

### On a phone

<img src="./.github/screenshots/mobile.png" alt="Sample CV on a phone" width="340">

## Tech stack

- React 19 and TypeScript, built with Vite
- Prerendered HTML for each language, hydrated section by section
- CSS and small React hooks for all motion, with no animation library
- Local form validation with Zod
- Self-hosted Bricolage Grotesque and DM Sans fonts
- GitHub Pages hosting

## Repository contents

This repository holds only the published static build. The source code is maintained privately.

```
.
├── index.html               # Serbian page (default language)
├── en/index.html            # English page
├── 404.html                 # bilingual "page not found"
├── assets/                  # hashed JS/CSS bundles and fonts
├── og-image.png             # social preview image
├── sample-portfolio*.webp   # fictional sample portfolio
├── favicon.svg, robots.txt, sitemap.xml
├── .github/screenshots/     # images used in this README
└── .nojekyll                # tells GitHub Pages to serve files as-is
```

## Local preview

The build uses absolute paths under `/cv-portfolio-studio/`, so serve the folder that contains the clone, not the clone itself:

```bash
git clone https://github.com/Danilo3110/cv-portfolio-studio.git
python -m http.server 8080
```

Then open http://localhost:8080/cv-portfolio-studio/ (Serbian) or http://localhost:8080/cv-portfolio-studio/en/ (English).

## License

No license has been specified; all rights reserved by the author.
