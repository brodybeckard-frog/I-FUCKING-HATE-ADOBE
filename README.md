# I-FUCKING-HATE-ADOBE

A free PDF editor and creator that runs entirely in your browser. No account, no subscription, and your files never leave your computer.

## What it does

- **Open** any PDF (or images, which become PDF pages). Drag and drop works too.
- **Create** a blank PDF (Letter, A4, Legal, Tabloid, A5; portrait or landscape).
- **Edit text**: click a line of existing text and retype it (it covers the old line and writes the new one in a matching size).
- **Add text** with size, bold, color and 13 fonts: Helvetica, Times, Courier, Roboto, Open Sans, Lato, Montserrat, Oswald, Merriweather, Lora, Playfair Display, Roboto Mono and Dancing Script.
- **Mark up**: highlight, whiteout, freehand draw, rectangle, ellipse, line, arrow, check mark, cross.
- **Images**: place any picture on a page, then move or resize it.
- **Sign**: draw or type a signature; the last few are remembered in your browser.
- **Stamps**: Approved, Draft, Paid, Confidential and more, or your own text, with an optional date.
- **Fill forms**: fillable PDF fields show up as boxes you can type in, tick or choose from.
- **Pages**: rotate, reorder (drag thumbnails), move up/down, insert blank, duplicate, delete, extract to a new PDF.
- **Combine** several PDFs and images into one.
- **Find** text in the document.
- Undo/redo, zoom, keyboard shortcuts (V select, E edit text, T text, H highlight, P draw, R rectangle, S sign, Ctrl+Z, Ctrl+S).

**Save PDF** writes a real PDF. When the document is a single PDF with its pages in the original order, the edits are written into that file, so bookmarks, links and fillable fields are kept. After combining or reordering, a fresh PDF is built and filled-in form fields are flattened into the page.

## Running it

It's a static page with no build step. Serve the folder with any web server and open `index.html`:

```sh
npx http-server .
# or
python3 -m http.server
```

Opening `index.html` straight from disk (`file://`) mostly works too, but some browsers block the PDF worker that way, so a local server is better. ## Free hosting with a shareable link (GitHub Pages)

This repo is ready for GitHub Pages, so anyone with the link can use the editor and save their PDFs:

1. Merge this branch into `main`.
2. In the repo go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, pick **main** and **/ (root)**, and press **Save**.

After a minute or two the editor is live at https://brodybeckard-frog.github.io/I-FUCKING-HATE-ADOBE/

## Limits

- "Edit text" replaces a line visually (white box plus new text in a standard font: Helvetica, Times or Courier); it doesn't rewrite the original font's glyphs.
- Text in Helvetica, Times or Courier covers Western European characters only; others are saved as `?`. The other fonts cover more languages.
- Password-protected PDFs can't be opened.

## Built with

- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (Apache-2.0) for rendering and text search
- [pdf-lib](https://pdf-lib.js.org/) 1.17.1 (MIT) for writing PDFs

- [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 (MIT) for embedding the extra fonts
- Fonts from Google Fonts (Apache-2.0 / SIL OFL 1.1), see `vendor/fonts/README.md`

All are vendored in `vendor/`.
