# Coldplay — Fan Website

An unofficial, responsive, multi-page fan website dedicated to Coldplay. Developed as a Web Design team project at Antonine University in 2025, it brings band information, music, tour listings and merchandise together in a cohesive interface.

## Features

- Video-based homepage with featured songs
- Band history, member profiles and values
- Music catalog featuring songs, albums and external listening links
- Tour schedule with external ticketing links
- Merchandise showcase with separate clothing and music stores
- Sign-up interface, FAQ and contact page
- Responsive navigation, layouts and a consistent visual identity

## Technologies

- HTML5
- CSS3
- Bootstrap
- Adobe Illustrator — custom logo design
- Adobe Photoshop — image preparation

## Website pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Our Story | `story.html` |
| Tours | `Tours.html` |
| Music | `music.html` |
| Store | `store.html` |
| Clothing Store | `clothing store.html` |
| Music Store | `music store.html` |
| Sign Up | `sign up.html` |
| Contact & FAQ | `contact.html` |

The `css/` directory contains page-specific stylesheets, while `else/` and `icons/` contain media and interface assets. Additional images are located in the project root.

## Run locally

1. Download or clone the repository.
2. Extract all files if you downloaded a ZIP.
3. Open `index.html` in a browser.

Alternatively, start a local web server from the project root:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000. An internet connection may be needed to load external styles and links.

## Project scope

This is a static front-end project. The sign-up and contact interfaces are visual demonstrations; no back-end authentication, message processing, database or real checkout is implemented. Tour listings are project-era content rather than a live schedule.

## Contributors

- **Aya Zrein** — page layouts, Bootstrap integration, initial styling and custom logo design.
- **Mathilda Stephan** — visual styling, typography, image preparation and design consistency.

Both contributors collaborated on the development and refinement of the website.

## Disclaimer

This is an unofficial educational fan project and is not affiliated with or endorsed by Coldplay. The artist's name and any third-party artwork, photographs, recordings, videos, logos or merchandise imagery belong to their respective rights holders. Obtain the necessary permissions or replace those assets before publicly publishing the site or its source files.
