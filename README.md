# belki website

This repository contains the public website for [belki](https://github.com/aribuga/obsidian-belki-tasks), an open-source, local-first task manager for Obsidian. It also provides the privacy policy, terms, and support information used for the optional Google Calendar integration.

The site is deliberately simple: semantic HTML, plain CSS, and a small vanilla JavaScript file. There are no package dependencies, build tools, analytics, cookies, remote fonts, or third-party scripts.

## Local preview

Because the site uses root-relative links, preview it through a local HTTP server from the repository root rather than opening the HTML files directly.

With Python:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/`.

Other static file servers work too. No install or build step is required.

## Editing content

- Edit homepage content in `index.html`.
- Edit global presentation and responsive behavior in `styles.css`.
- Edit the mobile navigation and current-year enhancement in `script.js`.
- Edit legal and support content in each directory's `index.html`.
- Keep public copy in English and the product name lowercase as `belki`.
- Keep internal links root-relative so they work on `https://belki.aribuga.com`.

## File structure

```text
.
├── index.html
├── styles.css
├── script.js
├── 404.html
├── CNAME
├── .nojekyll
├── robots.txt
├── sitemap.xml
├── README.md
├── privacy/
│   └── index.html
├── terms/
│   └── index.html
├── support/
│   └── index.html
└── assets/
    ├── favicon.svg
    └── belki-mark.svg
```

## GitHub Pages configuration

In the repository's **Settings → Pages** section, configure:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

The `CNAME` file sets the custom domain to `belki.aribuga.com`. The `.nojekyll` file tells GitHub Pages to serve the static files directly.

## Custom domain and DNS

When the site is ready to use the custom domain, create this DNS record with the domain provider:

| Type | Host | Target |
|---|---|---|
| CNAME | `belki` | `aribuga.github.io` |

DNS is managed outside this repository. Do not remove the `CNAME` file after the custom domain is enabled in GitHub Pages.

## Deployment

GitHub Pages serves the repository root directly. Merge or copy the completed site to `main`, confirm the Pages settings above, and enable HTTPS after DNS has resolved. No GitHub Actions workflow is required for this site.
