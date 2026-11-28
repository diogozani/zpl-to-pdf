# zpl-to-pdf

Convert marketplace shipping labels from ZPL to PDF, right in the browser.

**Live demo:** https://etiquetas-idealcooler.vercel.app

## The problem

Shopee and Mercado Livre hand sellers their shipping labels in ZPL, the language of Zebra thermal printers. If you do not own a thermal printer, that file is useless: you cannot open it, preview it or print it on a regular printer.

This page takes the file exactly as the marketplace delivers it and gives back a PDF.

## Features

- Drop the `.zip` downloaded from the marketplace, a loose `.zpl` / `.txt` / `.prn` file, or paste the ZPL code
- Reads every ZPL file inside the zip and joins them into a single job
- Surfaces the content declaration PDF that comes in the same zip
- Label-by-label preview before downloading
- One PDF with all labels
- Size presets (10 x 15 cm by default), custom sizes, resolution and rotation
- Light and dark themes, works on mobile
- Clear messages for invalid code, bad sizes and rate limiting

## How it works

A single static page, with no build step and no backend.

1. [JSZip](https://stuk.github.io/jszip/) unpacks the marketplace zip in the browser.
2. The ZPL is sent to the public [Labelary API](https://labelary.com/service.html), which renders it as PNG (preview) or PDF (download).
3. The result is shown or downloaded from memory. Nothing is stored.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Any static host works for deployment (Vercel, GitHub Pages, Netlify).

## Limits and privacy

- Requires an internet connection: rendering is done by Labelary and JSZip is loaded from a CDN.
- The ZPL code is sent to Labelary. A shipping label contains the recipient's name and address, so check that this is acceptable for your use.
- The free Labelary API is rate limited and accepts up to 50 labels per PDF.

## Stack

HTML, CSS and vanilla JavaScript. The interface is in Brazilian Portuguese, because it was built for the shipping desk of a Brazilian auto parts store.

## License

MIT for the code. The Ideal Cooler name and logo are not covered by the license.
