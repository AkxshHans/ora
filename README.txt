ORA MERIDIAN WEBSITE
====================
Built for GitHub Pages: every photo and font is a real file in assets/, not
embedded data, so the repo stays easy to diff and the files load with normal
browser caching.

Files
  index.html                 the whole website
  assets/img/                all 31 photos (17 hero reel cards + Build/Brand/Learn grids)
  assets/fonts/               OraSerif.woff2, OraMono.woff2
  assets/sky.webp, clouds.webp   the painted sunset sky
  assets/vainqueur-logo.png  your wax seal beside "Crafted by Vainqueur Agency"
  assets/three.min.js        3D engine (three.js r160)

Put it on GitHub Pages
  1. Create a new repository on GitHub (any name, e.g. ora-meridian).
  2. Upload every file in this folder, keeping the assets/ structure intact.
  3. In the repo: Settings -> Pages -> Source -> Deploy from a branch -> main / (root) -> Save.
  4. GitHub gives you a live URL in a minute or two, something like
     https://yourusername.github.io/ora-meridian/

Note: since images are now plain files (not embedded), double-clicking
index.html straight from a folder may show broken photos in some browsers
because of local file security rules. On GitHub Pages (or any other host,
or a local server like `python3 -m http.server`) everything loads normally.

Change things (open index.html in any code editor and search for these words)
  YOUR MEDIA GOES HERE       hero reel photos and the grid photos
  hello@example.com          your email
  Ora Meridian               company name
  We build websites for      the big line under the sky

Use your own logo
  Your seal is assets/vainqueur-logo.png (transparent PNG). To change it, replace
  that file with another PNG of the same name.
