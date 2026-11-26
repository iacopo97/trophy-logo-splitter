# Logo Colour Splitter

Splits any logo or icon (SVG, PNG or JPG — e.g. from svgrepo.com) into 1–4 one-colour SVG files
for the **Customizable Trophy** on MakerWorld. All files share the same canvas, so the colours line
up perfectly on the trophy's logo coin.

Everything runs in your browser: your logo is never uploaded anywhere.

## Use it
1. Drop in your logo and pick the number of colours.
2. Download the zip: one SVG per colour + `colours.txt` with the colour codes.
3. On MakerWorld → Customize: set `logo_colours`, upload file 1 in `logo_file`, file 2 in
   `logo_file_2`, … and paste each colour code into the picker below its file. Click Generate.

## Host it yourself (GitHub Pages)
1. Create a public repository, e.g. `trophy-logo-splitter`, and upload `index.html` and this README.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)` → Save.
3. After a minute it is live at `https://<your-username>.github.io/trophy-logo-splitter/`.
