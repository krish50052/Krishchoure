# Ink Portfolio

[Visit Krrish Choure’s portfolio](https://krrish-choure.vercel.app/)

A fountain pen writes the opening signature, traces a path through four stages of development and checks off twelve projects. Scroll back to unwind the drawing.

![Krrish Choure's handwritten portfolio](docs/preview.jpg)

## Open it

Open [index.html](index.html) directly in a browser. The site uses plain HTML, CSS, Canvas and SVG. No package manager, build command, server, API keys or paid generation services are required.

- Draw on the blank paper with a mouse or stylus. Use **clear** to erase the drawing.
- Click the ink bottle or focus it and press Enter. Each dip changes the ink for future strokes. The browser remembers the ink colour.
- Scroll or press Escape to skip the introduction. Reduced motion shows the finished page immediately.

## Update the content

Find the first script in [index.html](index.html). Edit `ME` for the introduction, contact details and links. **Replace `hello@yourname.example` in `ME.email` before using email for enquiries.** GitHub and LinkedIn are live contact options.

Edit `SKILLS` and `STEPS` for the biography and process. To change a project, drop a 960 × 600 JPG or SVG into `assets/work/` and update its entry in `WORK`. Each item has an `id`, GitHub `repo`, `name`, short `line`, `link`, relative `image` path and `demo: false` for real projects.

## Artwork and deployment

The pen, bottle, cap details and seal use SVG gradients. The signature uses a sampled Catmull–Rom spline and an angled nib on Canvas. Scroll paths are measured again after resizing. The inline SVG ink layer follows the measured document layout.

Each card links to a live site and its repository. The ATM, survey and grayscale tools are browser editions. Resume Analyzer uses local PDF text matching on the hosted site.

- [Pigment Post](https://pigment-post.vercel.app/) · [Source](https://github.com/krish50052/pigment-post)
- [Orbit Interval](https://orbit-interval.vercel.app/) · [Source](https://github.com/krish50052/orbit-interval)
- [Split Picnic](https://split-picnic.vercel.app/) · [Source](https://github.com/krish50052/split-picnic)
- [Testo](https://testo-mock-exams.vercel.app/) · [Source](https://github.com/krish50052/testo)
- [Resume Analyzer](https://krrish-resume-analyzer.vercel.app/) · [Source](https://github.com/krish50052/Resume_Analyzer)
- [Comet Shoes](https://comet-shoes.vercel.app/) · [Source](https://github.com/krish50052/Comet-Shoes-Site)
- [ATM Simulator](https://atm-simulator-krrish.vercel.app/) · [Source](https://github.com/krish50052/Bank_Management_System)
- [Survey Board](https://krrish-survey-board.vercel.app/) · [Source](https://github.com/krish50052/Survey_System)
- [Face Recognition Lab](https://face-recognition-lab.vercel.app/) · [Source](https://github.com/krish50052/Face_Recog)
- [Spotify Player](https://krrish-spotify-player.vercel.app/) · [Source](https://github.com/krish50052/Spotify)
- [Tic Tac Toe](https://krrish-tic-tac-toe.vercel.app/) · [Source](https://github.com/krish50052/tic_tac_toc)
- [Commit Metro](https://krrish-commit-metro.vercel.app/) · [Source](https://github.com/krish50052/krish50052)

Vercel serves the repository root as a static site. Push changes to `main` to publish an update. See [vercel.json](vercel.json) for the deployment settings.

Instrument Serif and Caveat are bundled with their font licenses. Satoshi loads from Fontshare with a system sans-serif fallback. The Ink Portfolio concept and handwriting brief were curated by ui.debbie. Personal use only, not for sale.
