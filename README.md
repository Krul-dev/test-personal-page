# Raul Gomez — Personal Website

This repository contains the source for Raul Gomez's personal academic website. It presents his professional background, research publications and teaching activities at Tecnologico de Monterrey, with interests spanning Mathematics, Statistics and Data Science.

## Website contents

| Page | Description |
|---|---|
| [Home](index.html) | Professional profile, contact information and an overview of research and teaching. |
| [CV Highlights](CVHighlights.html) | Academic appointments, education, selected talks, event organization and teaching experience. |
| [Research](Research.html) | Research interests, journal articles, conference proceedings and book chapters. |
| [Teaching](Teaching.html) | Current courses and their descriptions. |

## Repository structure

- `index.html`, `CVHighlights.html`, `Research.html`, `Teaching.html`: website pages.
- `style.css`: shared layout, typography and colors.
- `academic.css`: styles for academic timelines and publication lists.
- `images/`: photographs and other visual assets.
- `favicon.ico`: browser icon.
- `CHANGELOG.md`: significant changes to the website.
- `LICENSE`: licensing terms.

## Local preview

The website uses plain HTML and CSS. No build step or package installation is required. Open `index.html` in a browser, or serve the repository locally with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit <http://127.0.0.1:8000>. Stop the server with `Ctrl+C`.

## Maintenance

Edit the HTML files directly to update the content. Shared navigation, headers and footers appear in each page and should be kept consistent. Use `style.css` for site-wide presentation and `academic.css` for academic lists.

Before publishing, review all four pages at desktop and mobile widths, check navigation and external links, and confirm that images load. Preserve filename capitalization in links, since hosting environments may distinguish uppercase and lowercase paths. Record significant changes in `CHANGELOG.md`.

## Author and license

Developed and maintained by [Raul Gomez](https://github.com/Krul-dev/).

Distributed under the MIT License. See [LICENSE](LICENSE) for the complete terms.
