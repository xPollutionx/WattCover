# WattCover V5

Zero-dependency Wattpad cover creator. Export perfect 1024x1600px PNGs.

## GitHub Pages setup (one time)

1. Push repo to GitHub
2. Settings > Pages > Deploy from branch > main / (root)
3. Fill in config.json with your details - that is the only file you ever edit

## Adding fonts - no manifest needed

Just drop font files into the fonts/ folder and push. The app calls the GitHub Contents API on load, finds every font file automatically, and loads them. Nothing to edit.

    your-repo/
    - index.html
    - config.json
    - fonts/
        - CrimsonPro-Regular.ttf   <- just drop files here
        - CrimsonPro-Bold.ttf
        - MyCoolFont.woff2

Commit and push. Done.

## Font name inference

Family name, weight, and style are read from the filename automatically:

CrimsonPro-Bold.ttf       -> family "Crimson Pro", weight 700, normal
CrimsonPro-BoldItalic.ttf -> family "Crimson Pro", weight 700, italic
OpenSans_Light.woff2      -> family "Open Sans",   weight 300, normal
Pacifico.ttf              -> family "Pacifico",    weight 400, normal

Supported formats: .ttf  .otf  .woff  .woff2

## Local dev

You cannot double-click the HTML file (browsers block fetch on file://).
Use a local server:

    npx serve .
    python -m http.server

Local dev uses a directory listing fallback and works without config.json.
