# CV & Portfolio Studio

A bilingual (Serbian and English) website for two services: professional CV editing and personal portfolio websites. This repository holds only the published static build. The source code is maintained privately.

**Live site:** [Serbian](https://danilo3110.github.io/cv-portfolio-studio/) · [English](https://danilo3110.github.io/cv-portfolio-studio/en/)

![CV & Portfolio Studio social preview](og-image.png)

## Features

- **Services and pricing:** two services, CV editing and a personal portfolio website, with what each includes, indicative timelines and an option for a custom quote. Serbian and English versions are included in both.
- **Real example:** the author's own portfolio is shown as a sample of the work, with a screenshot (`portfolio-preview.png`) and a link.
- **CV before and after:** three fictional, clearly labelled example candidates show how editing improves a CV. A short section explains how applicant tracking systems (ATS) and AI screening tools read CVs, with links to Greenhouse, Workday and Europass guidance.
- **Process and FAQ:** a four-step process and answers to common questions about scope, languages, timing, code and hosting.
- **Inquiry form:** service, preferred timeline, extra languages, message and a consent checkbox. Messages are sent through EmailJS. A privacy note explains what is collected, and the site has no analytics or ad pixels.
- **Light and dark theme**, remembered between visits, plus a skip link and reduced-motion support.
- **SEO:** each language has its own prerendered HTML with canonical and `hreflang` links, schema.org `ProfessionalService` data, Open Graph image, `sitemap.xml`, `robots.txt` and a bilingual 404 page.

## Tech stack

- React 19 and TypeScript, built with Vite
- Prerendered HTML for each language, hydrated by React on load
- EmailJS for the inquiry form
- Self-hosted DM Sans and IBM Plex Mono fonts
- GitHub Pages hosting

## Repository contents

```
.
├── index.html             # Serbian page (default language)
├── en/index.html          # English page
├── 404.html               # bilingual "page not found"
├── assets/                # hashed JS/CSS bundles and fonts
├── og-image.png           # social preview image
├── portfolio-preview.png  # screenshot of the author's portfolio, used on the site
├── favicon.svg, robots.txt, sitemap.xml
└── .nojekyll              # tells GitHub Pages to serve files as-is
```

## Local preview

The build uses absolute paths under `/cv-portfolio-studio/`, so serve the folder that contains the clone, not the clone itself:

```bash
git clone https://github.com/Danilo3110/cv-portfolio-studio.git
python -m http.server 8080
```

Then open http://localhost:8080/cv-portfolio-studio/ (Serbian) or http://localhost:8080/cv-portfolio-studio/en/ (English).

## Deployment

GitHub Pages serves the root of the `main` branch. Each release replaces the contents of this repository with a fresh production build (`dist/`) from the private source. Changes are made in the source, not in these files.

## License

No license has been specified; all rights reserved by the author.
