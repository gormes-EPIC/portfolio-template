# Portfolio Template

A minimal one-page portfolio. The content is written in Markdown; the page is plain HTML and one small stylesheet.

```
index.html          page layout: your name, nav links, and the three sections
style.css           styles (follows the system light/dark setting)
content/about.md    About section
content/projects.md Projects section
content/resume.md   Resume section
```

## Editing

- Change your name, email and GitHub link in `index.html`.
- Edit the files in `content/`. They're ordinary Markdown.
- Lines in *italics* (like the dates and tech lists) show up small and grey, as metadata.
- To change the color scheme, edit `--accent` at the top of `style.css`.
- To add a section, create `content/whatever.md` and add
  `<section id="whatever" data-src="content/whatever.md"></section>` to `index.html`
  (plus a nav link if you want one).
- Put your resume at `resume.pdf` next to `index.html`.

## Previewing

The Markdown files are loaded with `fetch`, and browsers block that for files
opened straight from disk, so run a small local server:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

Markdown is rendered with [marked](https://marked.js.org), loaded from a CDN.

## Publishing

Any static host works. On GitHub Pages: push the repo, then go to
Settings → Pages and deploy from the `main` branch.
