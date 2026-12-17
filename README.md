# Photo darkroom

A website so that I can turn my sketches and photos into ASCII art, cross stitch patterns embossed metal plates and spray-painted stencils, and make repeating backgrounds.

Live at https://nicoleesther.github.io/PHOTO-darkroom/

## Ascii darkroom

`ascii/index.html` turns any photo into ASCII art, shaded with a full range of characters instead of just `@`.

- Drag and drop a photo, choose one from a folder, or paste a copied photo
- Character sets: Fine (about 70 characters), Classic, Blocks, Dots, Braille, Lines, Binary, or your own
- Width, brightness and contrast sliders, plus looks: dither, invert, colour, outline, sharpen, mirror, scanlines and vignette
- Paper styles: paper, dark, terminal, blueprint, sepia and riso pink
- Copy the text, or save it as `.txt` or `.png`, with or without a background
- Works on phones

## Stitch darkroom

`stitch/index.html` turns a photo into a counted cross stitch chart.

- A stitched preview on Aida fabric, and a symbol chart with a bold line every 10 stitches
- Width in stitches, 2 to 40 thread colours, and 11, 14, 16 or 18-count Aida, with the finished size and fabric to cut
- A colour key with stitch counts; tap a square to change a thread
- Save the chart or the preview as `.png`, with or without a background

## Metal darkroom

`metal/index.html` presses a picture into a 3D embossed plate, rendered live with WebGL2.

- Metals (aluminium, steel, silver, gold, brass, copper, rose gold, gunmetal) with polished, satin, brushed or mirror chrome finishes, or card stocks (white, cream, blush, kraft, black)
- Embossed (raised) or debossed (pressed in); crisp die-cut shapes with rounded shoulders, or a soft photo relief
- A Photoshop-style chrome emboss look (fill opacity 0, pillow-rounded edges, banded chrome highlights) on grey, dark, light or rose surfaces
- Soft self-shadows and real-time lighting; move over the card to tilt it into the light, or turn on Gyro on a phone
- Rounded, square-edge, coin or tag plates, with margin and bevel
- Save a `.png`, with or without a background

## Pattern darkroom

`pattern/index.html` makes repeating backgrounds.

- Shapes (stars, hearts, dots, sparkles, flowers, moons, diamonds, clovers, plus signs, or your own image), stripes, plaid (gingham, tartan, windowpane) and checks
- Grid, offset rows or scattered, at any angle for diagonal patterns
- Spacing, size, rotation, opacity, randomness, and pastel or custom colours with an optional second colour
- One-tap presets, and output sizes for phone wallpapers, desktops, Instagram posts and stories, or A4 print
- Save a `.png`, with or without a background

## Spray darkroom

`spray/index.html` turns a drawing into a white silhouette with a speckled spray-paint halo, like paint sprayed over a cut-out stencil.

- Spray around the outside, inside the edge, or both
- Halo size, density, edge darkness, clumps and grain, with a Re-spray button
- Threshold, gap closing and filling of enclosed shapes, so line drawings become solid silhouettes
- Any spray, background and silhouette colours; save a `.png`, with or without a background

## Border darkroom

`border/index.html` is a drawing page for collage and junk journal frames. Draw with a fine pen, marker, brush, pencil, outline pen, spray, dots or stars, and every stroke is mirrored left and right, up and down, into all four corners, or as a kaleidoscope. Pick ink and paper colours and an A5, A4, square, phone or post page, trace over your own picture, undo and redo, and save a PNG with or without the paper.

## Print darkroom

`print/index.html` turns a photo into one of three old print processes. X-ray gives glowing inverted film with edge detail and a blue, teal or grey tint. Cyanotype gives a Prussian blue print on paper with a ragged brushed coating edge, mottling, a sun print (photogram) mode and classic, indigo or tea toning. Lino print gives a one-colour block print with hand-cut line shading, threshold, line spacing and angle, ink texture and ink and paper colours. Save a PNG.

## Running it

Each page is a single HTML file with no build step. With GitHub Pages on, the home page is at the root and lets you pick a tool: the ASCII page is at `/ascii/`, the stitch page is at `/stitch/`, the metal page is at `/metal/`, the pattern page is at `/pattern/` the spray page is at `/spray/`, the border page is at `/border/` and the print page is at `/print/`.
