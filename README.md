<p align="center">
  <img src=".github/assets/logo.svg" alt="art logo" width="160">
</p>

<h1 align="center">art</h1>

<p align="center">
  Shared images for my GitHub READMEs, hotlinked straight from this repo.
</p>

<p align="center">
  <a href="#assets">Assets</a> ·
  <a href="#embedding">Embedding</a> ·
  <a href="#adding-an-asset">Adding an asset</a>
</p>

This repository holds small images that several of my other repositories show in their README files. Instead of copying the same file into every project, each README links to the copy here. It was inspired by [laravel/art](https://github.com/laravel/art).

## Assets

| Preview | File | Format | Used for |
|---|---|---|---|
| <img src="see-at-turkish.ico" alt="Turkish flag" height="20"> | `see-at-turkish.ico` | ICO, 48x48 and 32x32 | A "view this page in Turkish" link next to a README |

## Embedding

GitHub only renders an image when the URL points at the raw file. Use one of these forms:

```text
https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico
https://github.com/enesthedev/art/raw/master/see-at-turkish.ico
```

Do not use a `/blob/` URL (`https://github.com/enesthedev/art/blob/master/...`). That address returns the GitHub file page, not the image, so the image shows up broken.

Markdown:

```markdown
![View in Turkish](https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico)
```

HTML, for a right-aligned link to a Turkish README with a fixed height:

```html
<p align="right">
  <a href="README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle">
    <img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico" alt="Türkçe">
  </a>
</p>
```

## Adding an asset

1. Put the image in the repository root and push it to `master`.
2. Link to it with `https://raw.githubusercontent.com/enesthedev/art/master/<file>`.
3. Add a row to the [Assets](#assets) table.

Files are linked from `master` by name, so renaming or deleting one breaks every README that uses it.
