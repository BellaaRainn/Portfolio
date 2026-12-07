# Isabella Fasula – Portfolio

My portfolio website: graphic design, game design and 3D modeling.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub, for example `portfolio`.
2. Add every file in this folder to the repository, keeping the `img` and `vid` folders as they are.
   - **Easiest:** use GitHub Desktop. Clone the new repository, copy everything from this folder into it, then commit and push.
   - **In the browser:** the upload page takes up to 100 files at a time, and the `img` folder has 104. Upload in two rounds: first drag in everything except `img`, then on the repository page choose **Add file → Upload files** and drag in the `img` folder.
3. In the repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Notes

- `index.html` is the whole site. `edits.json` holds the text changes made with the site's editor, and the page applies them when it loads, so keep that file with it.
- The **Edit text** toolbar only appears when the site is opened inside Claude. On GitHub the site is view-only. To change it, edit it in Claude and export again, or edit `index.html` and `edits.json` directly.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.
