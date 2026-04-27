# Nature Landing Page

A responsive landing page concept for a nature-themed collection and research project. The page is built with plain HTML and CSS and includes a hero section, artifact cards, a featured content block, and a support form section.

## Overview

This project is a static frontend layout focused on visual presentation. It does not require a build step or framework setup, so it can be opened directly in a browser or served with any simple local web server.

## Features

- Responsive layout for desktop and tablet/mobile screens
- Nature-themed visual design with custom typography and image assets
- Card-based artifact showcase section
- Featured article / artifact highlight block
- Support form call-to-action section
- Hover, active, and focus-visible interaction states
- Lazy-loaded image assets in the gallery cards

## Tech Stack

- HTML5
- CSS3
- Static image and SVG assets

## Project Structure

```text
.
├── index.html
├── styles.css
├── header/
├── main-hero1/
├── main-hero2/
├── main-hero3/
└── main-hero4/
```

## Run Locally

You can use either of the following options:

### Option 1: Open directly

Open `index.html` in your browser.

### Option 2: Start a local server

If you want the project to behave closer to a real deployment, run a simple local server:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Deployment Note

The current HTML and CSS reference assets with absolute paths such as `/header/logo.svg` and `/main-hero1/1_1.svg`.

That works when the site is served from the domain root, but it may break on platforms that host the project inside a subdirectory, including some GitLab Pages setups. If you plan to deploy it there, switch those asset paths to relative paths before publishing.

## Publish To GitLab

If this folder is not yet a Git repository, you can publish it with:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-gitlab-repository-url>
git push -u origin main
```

## Future Improvements

- Replace placeholder links with real navigation targets
- Connect the support form to a backend or form service
- Add JavaScript for sliders, navigation, or form validation
- Improve accessibility and semantic landmarks further

## License

This project is available for personal or educational use unless a different license is added later.
