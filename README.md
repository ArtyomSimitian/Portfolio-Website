# artyomsimitian.com

Personal portfolio for Artyom Simitian: CS senior at CSU Northridge building backend
systems, data pipelines, and algorithm visualizers.

**Live:** https://artyomsimitian.com

## Stack

Plain HTML, CSS, and vanilla JavaScript. No build step, no framework: open `index.html`
or serve the folder with any static host.

- `index.html`: single page of windows: Notepad hero, setup (tools), projects, experience, about, contact
- `style.css`: all styles (theme tokens in `:root`, responsive rules at the bottom)
- `script.js`: the sorting-name hero (generator-based sorts), the six live project demos (canvas, SVG, DOM), active taskbar link, window minimize, taskbar clock
- `assets/`: WebP images, favicon, résumé PDF

Theme: a 90s-style retro desktop. Every section is a window (`.win`) with a title bar and a
minimize button, the projects open as program windows with their live demo inside, and the
taskbar at the bottom holds the main navigation, a light/dark toggle, and a clock.

Fonts: Pixelify Sans for titles and the name tiles, IBM Plex Mono for body text, self-hosted as WOFF2 under `assets/fonts/`.

## Updating content

- **Add a project:** copy one `<article class="win win-wide project">` block in `index.html`, give it
  a new `id`, and edit the window title, `data-demo` name, stack line, title, description, and
  links. Add a matching row to the file list in the Projects window. Demos live in `script.js` as `demos.<name>`; a static image works too: put it in
  `assets/` as a ~1200 px-wide WebP.
- **Change colors:** edit the tokens in `:root` in `style.css` (`--desk` wallpaper, `--win` window grey, `--title` title bars, `--select` highlight). The bevels come from `--hi` and `--lo`; the live demos draw with the `--demo-*` tokens.
- **Résumé:** replace `assets/Artyom_Simitian_Resume.pdf` (keep the filename so the link in
  `index.html` keeps working).

## Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then open http://127.0.0.1:8000
```

## License

Personal portfolio: content and images © Artyom Simitian. Feel free to borrow the structure.
