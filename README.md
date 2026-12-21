# alexsandrospecht.github.io

Personal site of Alexsandro Specht, published with GitHub Pages at
<https://alexsandrospecht.github.io>.

It is a plain static site: hand-written HTML and CSS, no build step.

## Structure

| Path | What it is |
|---|---|
| `index.html` | Home page (parallax hero) |
| `about/index.html` | About page (profile and contact) |
| `api/index.html` | API explorer page ("I speak HTTP.") |
| `api/me.json`, `api/contact.json` | Static JSON endpoints used by the API page |
| `404.html` | Page shown by GitHub Pages for any address that doesn't exist |
| `css/style.min.css` | Base theme styles; each page adds its own styles in a `<style>` block |
| `images/` | Favicons |
| `sitemap.xml`, `robots.txt` | For search engines |

## Preview locally

Requires Python 3. From the repository root:

```sh
python -m http.server 8000
```

Then open <http://localhost:8000>.

Python's server doesn't use `404.html` for missing addresses the way GitHub Pages
does; to check the error page locally, open <http://localhost:8000/404.html>
directly.

Links in the pages start with `/` (for example `/about/`), so they work the same
locally and on the live site.

## Publish

GitHub Pages serves the `master` branch. Merge changes into `master` and push;
the live site updates within a minute or two.
