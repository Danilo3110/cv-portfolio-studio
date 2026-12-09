<div align="center">

<img src="./favicon.svg" alt="CV & Portfolio Studio logo" width="72" height="72">

# CV & Portfolio Studio

**Your CV. Your portfolio website.**

A bilingual (Serbian and English) website for two services: professional CV editing and personal portfolio
websites. Prerendered for each language, fast to load and easy to find in search.

[**Serbian site →**](https://danilo3110.github.io/cv-portfolio-studio/) &nbsp;·&nbsp; [**English site →**](https://danilo3110.github.io/cv-portfolio-studio/en/)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![EmailJS](https://img.shields.io/badge/EmailJS-FF6B35?logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)

</div>

![Home page with both services and prices](./.github/screenshots/home.png)

## Features

- **Services and pricing:** two services, CV editing and a personal portfolio website, with what each includes, indicative timelines and an option for a custom quote. Serbian and English versions are included in both.
- **Real example:** the author's own portfolio is shown as a sample of the work, with a screenshot (`portfolio-preview.png`) and a link.
- **CV before and after:** three fictional, clearly labelled example candidates show how editing improves a CV. A short section explains how applicant tracking systems (ATS) and AI screening tools read CVs, with links to Greenhouse, Workday and Europass guidance.
- **Process and FAQ:** a four-step process and answers to common questions about scope, languages, timing, code and hosting.
- **Inquiry form:** service, preferred timeline, extra languages, message and a consent checkbox. Messages are sent through EmailJS. A privacy note explains what is collected, and the site has no analytics or ad pixels.
- **Light and dark theme**, remembered between visits, plus a skip link and reduced-motion support.
- **SEO:** each language has its own prerendered HTML with canonical and `hreflang` links, schema.org `ProfessionalService` data, Open Graph image, `sitemap.xml`, `robots.txt` and a bilingual 404 page.

| Services and pricing | CV before and after |
|---|---|
| ![Two services with what each includes](./.github/screenshots/services.png) | ![Example CV before and after editing](./.github/screenshots/cv-before-after.png) |
| **The author's portfolio as an example (dark theme)** | **Process and FAQ** |
| ![Portfolio example section in the dark theme](./.github/screenshots/work-dark.png) | ![Four-step process and FAQ](./.github/screenshots/process.png) |

### On a phone

![CV & Portfolio Studio on a phone: home, pricing in the dark theme and CV examples](./.github/screenshots/mobile.png)

## Tech stack

- React 19 and TypeScript, built with Vite
- Prerendered HTML for each language, hydrated by React on load
- EmailJS for the inquiry form
- Self-hosted DM Sans and IBM Plex Mono fonts
- GitHub Pages hosting

## Repository contents

This repository holds only the published static build. The source code is maintained privately.

```
.
├── index.html             # Serbian page (default language)
├── en/index.html          # English page
├── 404.html               # bilingual "page not found"
├── assets/                # hashed JS/CSS bundles and fonts
├── og-image.png           # social preview image
├── portfolio-preview.png  # screenshot of the author's portfolio, used on the site
├── favicon.svg, robots.txt, sitemap.xml
├── .github/screenshots/   # images used in this README
└── .nojekyll              # tells GitHub Pages to serve files as-is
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
