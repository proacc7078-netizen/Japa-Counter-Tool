# deploy
Deploy the Japa Count Calculator to a web server.

## Steps
1. Commit and push all changes to the repository.
2. Build is not required; this is a static HTML site.
3. GitHub Pages: enable in repo Settings → Pages → source: main branch.
4. Netlify: drag-and-drop the project folder or connect the GitHub repo.
5. Vercel: `npx vercel --prod --yes`.
6. Local testing: run a static server, e.g. `npx serve .` or `python -m http.server 3000`.
