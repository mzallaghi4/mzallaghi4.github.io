# mzallaghi4.github.io

Personal academic website built with [Quarto](https://quarto.org/) and deployed to GitHub Pages.

## Local Preview & Build

```bash
# Install PyYAML for the publications page
pip install pyyaml

# Start a live-reloading local preview server
quarto preview

# Build the full site (runs scripts/bib_to_yml.py and renders cv.pdf via Typst)
quarto render
```

## Updating Content

* **Add a blog post:** Create a new folder `blog/posts/YYYY-MM-DD-slug/index.qmd` with YAML front matter (`title`, `date`, `categories`, `description`).
* **Update publications:** Add or edit BibTeX entries in `references.bib`. The `publications.yml` file regenerates automatically on `quarto render`.
* **Regenerate the CV:** Edit `cv.qmd` and run `quarto render cv.qmd` (updates both the web page and `cv.pdf`).
* **Deploy:** Push to `main` to trigger GitHub Actions, or run `quarto publish gh-pages`.
