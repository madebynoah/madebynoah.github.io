# Noah Brown — personal site

A plain HTML/CSS site. No frameworks, no build step. Hosted free on GitHub Pages.

```
index.html     ← all page content (edit this)
style.css      ← fonts, colors, spacing
files/         ← put your PDFs here
.nojekyll      ← tells GitHub Pages to serve the files as-is
```

---

## 1. Hosting

This repo (`madebynoah/madebynoah.github.io`) is published by GitHub Pages at
**https://madebynoah.github.io**.

To check or change the setting: **Settings → Pages → Build and deployment →
Source: Deploy from a branch, Branch: `main`, folder `/ (root)`**.

The Private Equity Post-Mortem files are kept in a separate repo,
[madebynoah/noah-brown-research](https://github.com/madebynoah/noah-brown-research),
and the Investing section links to them there. If you rename those files, update the
links in `index.html` to match.

---

## 2. Fill in the placeholders

Everything in `[square brackets]` in `index.html` is a placeholder. Search for `[` to find them all:

- Investing: the Private Equity Post-Mortem date and description
- About: your bio paragraphs
- Resume: the "last updated" date
- Contact: email, LinkedIn, GitHub (delete any line you don't want)

## 3. Add your PDFs

Put your resume in the `files/` folder as `files/Noah_Brown_Resume.pdf` (or change the link in `index.html`).

For future projects you host on the site itself, put the PDFs in `files/` too.
Use lowercase names with hyphens and no spaces, so the links stay clean.

## 4. Add a new project

In `index.html`, copy one whole `<article class="entry"> … </article>` block,
paste it into the right section (Research, Investing, or Writing), and edit it:

```html
<article class="entry">
  <h3>Project title</h3>
  <p class="meta">Month Year · Type</p>
  <p>Short description.</p>
  <p class="links">
    <a href="files/project-name.pdf">PDF</a>
    <a href="https://github.com/...">Code</a>
  </p>
</article>
```

The Investing and Writing sections have a commented-out template ready to use. When you add
your first entry there, delete the `<p class="placeholder">…</p>` line above it.

Put the newest entries first.

## 5. Updating the live site

- **In the browser:** open a file on GitHub → pencil icon → edit → **Commit changes**.
  To add a PDF, open the `files` folder → **Add file → Upload files**.
- **With git:** edit locally, then `git add . && git commit -m "Update" && git push`.

Changes go live in about a minute. If you don't see them, hard-refresh (`Cmd/Ctrl + Shift + R`).

## 6. Optional: custom domain

If you buy a domain (e.g. `noahbrown.com`), add it under **Settings → Pages → Custom domain**
and follow GitHub's DNS instructions there.

## Preview locally

Open `index.html` in any browser. Nothing else is needed.
