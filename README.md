# TRACE — Project Page

Static project page for **"TRACE: Training-Free Output-Feedback Control of Multi-Condition Diffusion Models"** (AAAI-27).

Self-contained: one `index.html` plus `figures/`. Fonts load from Google Fonts; everything else is inline. No build step.

## Deploy to GitHub Pages
1. Put this folder's contents at the published root:
   - a `USER.github.io` repo root, **or** a project repo's `docs/` folder, **or** a `gh-pages` branch root.
2. Repo **Settings -> Pages**, pick the branch and folder.
3. Open `https://USER.github.io/REPO/`. The `.nojekyll` file disables Jekyll so nothing is reprocessed.

## Fill in before going public
- **Authors**: replace `[Co-author]` and `[Advisor]` in the hero line and in the BibTeX block of `index.html`.
- **Links**: the buttons currently point to `href="#"`. Set real URLs for **Paper**, **arXiv**, **Code**, and **Video**.
- **BibTeX**: update the author list (and anything else) in the `<pre id="bibtex-code">` block.

## Figures
Rendered from the paper's own PDFs/TikZ (`architecture` is the compiled TikZ figure). To swap one, replace the file in `figures/` keeping the same name.

Note: the page is ~16 MB, mostly the two large qualitative galleries (`conflict_ext.png`, `conflict.png`, `qualitative_appendix.png`). Downscale those if load time matters.

Website template adapted from [Nerfies](https://nerfies.github.io/) (CC-BY-SA 4.0).
