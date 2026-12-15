# Amickode Technologies website

Static HTML and CSS for https://amickode.com/.

## Local preview

From the repository root, run `python -m http.server 8000 --directory public` and open `http://localhost:8000/`.

## Deployment

Publish the contents of `public/` as the site root. No build step or JavaScript dependencies are required. Keep the `fonts/` and `media/` directories alongside `index.html`.

## Media

The transparent banner in `public/media/amickode-technologies-banner-trans.webp` is the source for `amickode-technologies-wide.webp`, which preserves the previous wide canvas and artwork placement for the hero and page background. The wide WebP is also used in social sharing metadata. The Messier 54 Lightwalk artwork and SVG have descriptive filenames; the existing artwork is not recompressed.

Third-party notices are in `public/THIRD_PARTY_LICENSES.txt`.
