# GitHub Pages upload notes

Upload the contents of this folder to your repository root, not the ZIP file itself.

Required structure:

```
index.html
styles.css
script.js
assets/
  hero-pack.jpg
  hero-pack.webp
  lamjung.jpg
  gulmi.jpg
  ...
```

If images do not show on GitHub Pages, check these common causes:

1. The `assets` folder was not uploaded.
2. Files were placed inside an extra folder, e.g. `himalayan-microlots-photo-quality/index.html`, while GitHub Pages is serving the repository root.
3. Filename case changed. GitHub is case-sensitive: `hero-pack.jpg` is different from `Hero-Pack.jpg`.
4. The site was opened from the GitHub file preview instead of the Pages URL. Use the GitHub Pages deployment URL.
