# Blockbench model — Vercel AR site

## Files
- `index.html` — the AR viewer webpage
- `model.glb` — your original exported 3D model (renamed only; artwork is unchanged)

## Deploy to Vercel (laptop)
1. Extract this ZIP.
2. Create a new GitHub repository and upload `index.html` and `model.glb` to its root.
3. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
4. Leave Framework Preset as **Other**. No build command or output directory is needed for this static site.
5. Open the deployed URL on your iPhone in Safari and tap **View in your space (AR)**.

The page uses Google's `<model-viewer>` web component. It enables iPhone Quick Look AR and supported Android AR modes. iPhone Quick Look may handle animation differently from the in-browser 3D preview; check the model in Safari before relying on animation in AR.
