# Harrison Dong

Personal website for Harrison Dong. The site is static HTML and CSS.

## Add your details

- **Headshot:** save a photo as `images/headshot.jpg`. A monogram placeholder shows until that file exists.
- **About, research, and contact:** edit `index.html`. Search for `[` to find text to replace, then update the email and profile links.
- **Publications:** edit `publications.html`. Duplicate an `<article class="paper">` block for each paper and point the links at the PDF, arXiv page, or code.

## Preview locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Publish

In the GitHub repository, open Settings → Pages → Deploy from branch, and choose `main` and `/ (root)`. `.nojekyll` is included so Pages serves the HTML as-is.
