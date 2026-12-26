# Plumber's Night Shift

Turn the pipes so water from one pump reaches every house on the network. Bigger towns, wrap-around pipes and power cuts included.

**Live site:** https://vadym-rogynskyi.github.io/plumbers-night/

![Screenshot of Plumber's Night Shift](cover.jpg)

## What it does

- Endless solvable networks from a spanning-tree generator
- Water you can watch flow through the pipes
- Wrap-around and power-cut modes
- Turn counter against the true minimum
- Works with one finger or the keyboard

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
