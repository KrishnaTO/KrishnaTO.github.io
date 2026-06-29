# KrishnaTO.github.io

Personal portfolio site for Krishna Udaiwal — Ontologist & Semantic Data Engineer.
Hosted on GitHub Pages.

## Stack

Plain HTML, CSS, and vanilla JavaScript. No build step, no framework, no dependencies.
This is intentional: a static personal site doesn't need a bundler or component
framework, and a single `index.html` is the simplest thing GitHub Pages can serve.

## Structure

```
index.html       Single-page site (About, Skills, Experience, Projects, Education, Contact)
css/style.css     All styling
js/script.js      Mobile nav toggle + footer year (no other behavior)
assets/resume.pdf Downloadable resume, linked from the hero section
```

## Local preview

Any static file server works, e.g.:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

This repo is the special `<username>.github.io` repo, so GitHub Pages serves the
`main` branch root automatically — no Pages configuration or workflow needed.
Merge a feature branch into `main` and the live site updates.

## Updating content

All resume content (experience, skills, projects, education) lives directly in
`index.html`. Update the relevant `<section>` and commit — there is no separate
data file or CMS layer by design.

## Versioning

See [CHANGELOG.md](CHANGELOG.md). Bump the version there for any content or
feature update.
