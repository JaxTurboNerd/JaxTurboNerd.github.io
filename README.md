# JaxTurboNerd.github.io

Personal portfolio site for **Gregory Boyd**, published with GitHub Pages at
<https://jaxturbonerd.github.io/>.

The site is static HTML, CSS, and JavaScript — no build step, no framework, no
dependencies to install.

## Pages

| Page | Description |
| --- | --- |
| [`index.html`](index.html) | Landing page with About Me, Skills, and Projects sections |
| [`contact.html`](contact.html) | Links to GitHub, LinkedIn, and email |
| [`rossi-notes-support.html`](rossi-notes-support.html) | Support and FAQ page for Rossi Notes, an iOS app for Jacksonville Humane Society dog-walking volunteers |

## Project structure

```text
.
├── index.html                 # Main portfolio page
├── contact.html               # Contact links
├── rossi-notes-support.html   # Rossi Notes support page
├── style.css                  # Shared styles (mobile-first, responsive)
├── main.js                    # Hover interactions on the skills list
├── _config.yml                # GitHub Pages / Jekyll theme configuration
└── resources/
    └── images/                # Site images and app icons
```

## Running locally

The site is purely static, so any static file server works. For example:

```sh
# Python 3
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Opening `index.html` directly in a browser also works, but serving over HTTP
better matches how GitHub Pages hosts the site.

## Deployment

Every push to the `main` branch is published automatically by GitHub Pages.
The site is served from the repository root, with `jekyll-theme-tactile`
configured in `_config.yml`. Because the pages are plain HTML, Jekyll only
processes them as static files.

To publish changes, commit and push:

```sh
git add .
git commit -m "Describe your change"
git push origin main
```

## Technologies

- HTML5
- CSS3 (custom properties, flexbox, media queries)
- JavaScript (vanilla, no libraries)
- [Font Awesome 4.7](https://fontawesome.com/v4/) for icons
- Google Fonts: Montserrat and Playfair Display

## Contact

- GitHub: [@JaxTurboNerd](https://github.com/JaxTurboNerd)
- LinkedIn: [Gregory Boyd](https://www.linkedin.com/in/gregory-boyd-429a56207/)
- Email: [gboyd69@yahoo.com](mailto:gboyd69@yahoo.com)
