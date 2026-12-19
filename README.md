# Roots of Heritage — Jemaah in Motion

Mobile-first static exhibition for Gedung Tabib, Pulau Penyengat.

## Local editing
Extract the ZIP. Open the folder in VS Code and open index.html in a browser (or use a local static preview). No build or npm install is required.

- index.html: page shell/navigation
- style.css: visual design and animations
- app.js: page content, plant data, search, filters and profiles; the plants array is at the top
- assets/: WebP images (illustrative, not verified specimen photographs)
- netlify.toml: Netlify publish directory

## GitHub + Netlify
1. Create a private GitHub repository and upload or push the extracted files into its root.
2. In Netlify, import an existing GitHub repository and select that repository.
3. Set production branch to main (or your repository default branch), leave the build command empty, and use . for the publish directory.
4. Deploy, test on a phone, and keep the same public site URL in the plaque QR code.
5. For future updates, commit and push the edited files to the production branch; Netlify redeploys automatically.

Plant identifications and project status are preliminary. Replace illustrative imagery with actual specimen photographs and confirm local names before public use.
