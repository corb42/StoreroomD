Storeroom Lookup - GitHub Pages deployment

Files:
- index.html : the mobile-friendly searchable page

How to publish on GitHub Pages:
1. Create a new public repository on GitHub (e.g., storeroom-lookup).
2. Upload (drag-and-drop) all files from this ZIP into the repository root, or push via git.
3. In the repository Settings -> Pages:
   - Select 'Deploy from a branch' (main branch) and root (/) as the folder.
   - Save. GitHub will provide a URL like: https://<your-username>.github.io/<repo-name>/
4. Wait a minute, then open the Pages URL. The searchable page should load.
5. Create a QR code that points to that Pages URL.

Notes:
- The page is static and works entirely client-side.
- To update items, edit index.html and re-upload, or maintain a small script to regenerate it.
