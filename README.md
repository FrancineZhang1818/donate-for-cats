# DONATE FOR CATS — GitHub Pages website

This folder is **ready to deploy** to the existing GitHub Pages project `donate-for-cats`.

## Upload

1. Open the existing GitHub repository `donate-for-cats`.
2. Replace the original `index.html` with the new one.
3. Add `thank-you.html`, `styles.css`, and the complete `assets/` folder **at the repository root**.
4. Commit your changes and use Settings → Pages → Deploy from a branch → main → /(root).
5. Visit your original URL and scan the printed QR code to confirm.

**Preserve the repository name and your GitHub username** so the physical QR remains valid.

## Pages and interaction

- `index.html`: scrollable 01 Home → 02 Idea → 03 Donation (one document).
- All five orange amounts in the donation section are clickable and lead to `thank-you.html`.
- `thank-you.html`: 03_1 Thank You.
- CSS automatically switches to the provided phone composition below 901px screen width, but the URL and website are the same on all devices.
- Mobile thank-you cats are sourced only from the user-supplied desktop thank-you imagery, per specification.
- No hover animation, floating elements, or added design changes.

## Important design/export notes

The provided Figma exports are SVGs with typography outlined as vectors (font shapes embedded in SVG). Their exact ABC Bubblegum and Gotham Rounded outlines, colors, strokes, layering and imagery were preserved. No font replacements are used. Raster photos already embedded in the original SVG have their original pixel limits; the website does not apply blur or recompression to these.

This is a **visual campaign prototype**; the amount tiles show the thank-you design and **do not charge money or process real donations**. Do not publicly present clicks as completed donations.
