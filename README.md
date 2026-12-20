# Akash Kawale — Portfolio

A responsive, single-page personal portfolio for Akash Kawale, built with plain HTML, CSS, and JavaScript. It uses a dark navy visual theme, glass-style panels, responsive navigation, project highlights, and the supplied profile portrait.

## Project structure

```text
.
├── index.html                  # Page structure, styles, and menu behavior
├── assets/
│   ├── akash-kawale-portrait.png # Profile photo used in the hero
│   └── akash-kawale-resume.pdf   # Downloadable résumé
└── README.md                   # This guide
```

## Run locally

No dependencies or build step are required. Open `index.html` in a modern browser. For a local HTTP server, run this command from the project folder:

```sh
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Personalize

- Update the experience and education copy in `index.html` with verified details.
- Add a resume PDF in `assets/` and link the hero button or contact area to it when available.
- Replace the GitHub links on project cards with repository URLs when those projects are published.

## Features

- Responsive navigation with an accessible mobile menu.
- Light and dark theme toggle that remembers the selected theme.
- Résumé download from the navigation bar.
- Hero profile card using the supplied portrait.
- About, categorized skills, experience and education, featured projects, and contact sections.
- Links to GitHub and LinkedIn.
- Reduced-motion support and semantic page structure.
