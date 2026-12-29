# Mehdi Zallaghi

My Personal academic website built wit

## Local Preview & Build




## Updating Content

* **Add a blog post:** Create a new folder `blog/posts/YYYY-MM-DD-slug/index.qmd` with YAML front matter (`title`, `date`, `categories`, `description`).
* **Update publications:** Add or edit BibTeX entries in `references.bib`. The `publications.yml` file regenerates automatically on `quarto render`.
* **Regenerate the CV:** Edit `cv.qmd` and run `quarto render cv.qmd` (updates both the web page and `cv.pdf`).
* **Deploy:** Push to `main` to trigger GitHub Actions, or run `quarto publish gh-pages`.
