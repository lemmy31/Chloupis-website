# Giorgos Chloupis — portfolio site

Single-page portfolio site of **Giorgos Chloupis**, architect and visual artist in Athens:
architectural visualization in Blender + Cycles — summer villas in Lefkada (Kastri, Sivota,
Politeia), houses in Athens, the Bezesteni, interiors and night renders.

## Structure

`
index.html   Single page. All CSS and JS are inline; no build step, no dependencies.
assets/      Renders, 48 JPG files, referenced relatively as assets/<name>.jpg
`

The only external resources are the Google Fonts stylesheet
(Cormorant Garamond, Commissioner, JetBrains Mono) and outbound links to ArtStation,
LinkedIn and blender3darchitect.com.

## Running locally

Open index.html in a browser, or serve the folder:

`
python -m http.server 8000
`

then visit http://localhost:8000

## Deploying

The site is fully static with relative paths, so any static host works
(GitHub Pages, Netlify, Cloudflare Pages, a plain web server).
