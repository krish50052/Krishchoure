# Ink Portfolio

[Visit Krrish Choure’s portfolio](https://ink-portfolio-cyan.vercel.app/)

A fountain pen writes the opening signature, traces a path through four stages of development and checks off six projects. Scroll back to unwind the drawing.

![Krrish Choure's handwritten portfolio](docs/preview.jpg)

## Open it

Open [index.html](index.html) directly in a browser. The site uses plain HTML, CSS, Canvas and SVG. No package manager, build command, server, API keys or paid generation services are required.

- Draw on the blank paper with a mouse or stylus. Use **clear** to erase the drawing.
- Click the ink bottle or focus it and press Enter. Each dip changes the ink for future strokes. The browser remembers the ink colour.
- Scroll or press Escape to skip the introduction. Reduced motion shows the finished page immediately.

## Update the content

Find the first script in [index.html](index.html). Edit `ME` for the introduction, contact details and links. **Replace `hello@yourname.example` in `ME.email` before using email for enquiries.** GitHub and LinkedIn are live contact options.

Edit `SKILLS` and `STEPS` for the biography and process. To change a project, drop a 960 × 600 JPG or SVG into `assets/work/` and update its entry in `WORK`. Each item has an `id`, `name`, short `line`, `link`, relative `image` path and `demo: false` for real projects.

## Artwork and deployment

The pen, bottle, cap details and seal use SVG gradients. The signature uses a sampled Catmull–Rom spline and an angled nib on Canvas. Scroll paths are measured again after resizing. The inline SVG ink layer follows the measured document layout.

The project uses screenshots from Testo, Resume Analyzer, Face Recognition and Comet Shoes. Bank Management and Survey System use illustrated project covers. All six link to real projects.

Vercel serves the repository root as a static site. Push changes to `main` to publish an update. See [vercel.json](vercel.json) for the deployment settings.

Instrument Serif and Caveat are bundled with their font licenses. Satoshi loads from Fontshare with a system sans-serif fallback. The Ink Portfolio concept and handwriting brief were curated by ui.debbie. Personal use only, not for sale.
