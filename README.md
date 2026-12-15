# Focus (a Presio plugin)

Draw a rectangle over the slide and everything outside it dims — a shade with
a hole, spotlighting the area you choose — then zoom into it. On the
projector and every viewer's phone.

- Click **Focus** in the controller's bottom bar (or press **F**) to arm the
  tool, then drag a rectangle on the current slide. Release, and the rest of
  the page goes dark around it.
- **Drag the spotlight** to move it around the slide; every screen follows
  as you drag.
- Press **Z** (or click **Zoom**) to zoom the spotlighted area to fill the
  slide; press **Z** again to zoom back out. The zoomed area is rendered from
  the PDF itself, so text and vector graphics stay sharp.
- **While zoomed, drag anywhere on the slide to pan** around the page (it
  moves with your hand, like a map); it sharpens again where you stop.
- Press **F** again (or tap the slide without dragging) to cancel while
  drawing; press **F** once a spotlight is up to clear it (and any zoom).
- Settings: how dark the shade is (percent), and whether the spotlight clears
  when you change slides.

Permissions: **deck** (to render the zoomed area from the PDF).

It's a Presio plugin: an HTML page plus a manifest, loaded from this repo.
Load it with:

**https://presio.ch/?plugins=bedw8/focus@v0.3.0**

or, on a self-hosted Presio with this folder served locally
(`npx http-server --cors -p 5174 .`):

**http://localhost:3001/?plugins=http://localhost:5174/**

Bundles [pdf.js](https://github.com/mozilla/pdf.js) 4.10.38 (Apache-2.0) in
`vendor/pdfjs/`.
