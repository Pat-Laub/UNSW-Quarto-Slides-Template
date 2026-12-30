# UNSW-Quarto-Slides-Template

This is a template for using Quarto to produce slides with the UNSW theme.

UNSW students or staff may find this useful for preparing teaching or research materials.

Take a look at the generated slides at [https://pat-laub.github.io/UNSW-Quarto-Slides-Template/template.html](https://pat-laub.github.io/UNSW-Quarto-Slides-Template/template.html).

## Getting started

With [Quarto](https://quarto.org) installed, run

```bash
quarto use template Pat-Laub/UNSW-Quarto-Slides-Template
```

in an empty directory.
This downloads just the files you need to start a new set of slides: `template.qmd` (renamed after your folder), the `unsw-theme` folder and the extensions.
Then render the slides with `quarto render`, or use the Render button in RStudio or VS Code (with the Quarto extension).

The demo slides include a couple of Python code cells, so rendering them as-is requires the `jupyter`, `matplotlib` and `seaborn` Python packages.
If you don't need Python, just delete those cells from `template.qmd`.

## Dark slides

[template-dark.html](https://pat-laub.github.io/UNSW-Quarto-Slides-Template/template-dark.html) is the same deck in dark colours.
For your own, add `- unsw-theme/unsw-theme-dark.scss` to the front matter, straight after `unsw-theme.scss`, and change the logo to `unsw-theme/unsw-logo-dark.png`.

## PDF slides

Open `template.html` in Chrome and press <kbd>⌘P</kbd>/<kbd>Ctrl+P</kbd>, then choose "Save as PDF".
The deck prints its own print layout, one full slide per page, so the text and figures stay vector and the presentation controls stay out of the PDF.

## Drawing on the slides

Press <kbd>D</kbd> during a presentation, or click the pen in the bottom-left corner, to open the drawing tools, and press it again to put them away.
Draw with a mouse, a finger or a stylus; an Apple Pencil on an iPad is what it is meant for.
To rub something out, use the eraser, scribble over it with the pen, or hold the right mouse button.
What you draw is saved in the browser, so it is still there after a reload.
The **•••** button makes a PDF of the slides with your notes on them, or saves the notes to a file that you can open on another device.
See [annotate](https://github.com/Pat-Laub/annotate) for the rest.

## What this template is made of

- `_extensions/Pat-Laub/lecture-slides`: the fixed 16:9 slide, scaled as a whole so
  that a deck looks the same on a laptop, a projector and an iPad, and fixes to
  reveal.js
- `_extensions/Pat-Laub/annotate`: the drawing tools
- `unsw-theme`: the UNSW colours, type and logo

The first two are Quarto extensions, and all three are git subtrees here.
`quarto use template` installs the extensions into a new project for you.

## Testing

```sh
npm install
npx playwright install chromium firefox webkit
npm run render
npm test        # chromium, firefox, webkit
```

The suite checks the deck a new user is handed: it loads with no failed
requests, it is drawn on the shared stage in authored units, the UNSW rail and
title artwork come through the stage hooks, the drawing tools draw, and the deck
does not grow pages (which belongs to the blank pad, not a lecture deck).
