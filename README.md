# Photo to PDF

A small Android app (installable web app / PWA) that takes photos and turns them into a PDF.
Everything happens on the phone: no photos are uploaded anywhere, and it works offline once installed.

## Using it
1. **Take photo** opens the phone camera. Take one, it's added as a page. Repeat for more pages.
   **Gallery** adds existing photos.
2. Under each page: ◀ ▶ reorder, ⟳ rotate 90°, ✕ delete.
3. Optionally type a file name and pick a page size (A4, Letter, or Fit photo = page the size of the photo).
4. **Create PDF**, then **Share…** (email, Drive, WhatsApp…), **Save to phone** (goes to Downloads) or **Open**.

Photos are kept until you tap **Clear all photos**, so nothing is lost if Android closes the app
while the camera is open.

## Files
- `index.html` – the whole app (UI, image handling and a built-in PDF writer, no libraries)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` – makes it installable with an icon
- `sw.js` – lets it work offline

## Putting it on the phone
The camera and "install" only work when the page is served over **https**, so the folder has to be
hosted somewhere once. Free options:
- **GitHub Pages** – push this folder to a GitHub repo, then Settings → Pages → deploy from the main branch.
- **Netlify Drop** – drag this folder onto https://app.netlify.com/drop.

Then on the phone, open the URL in **Chrome** → ⋮ menu → **Add to Home screen / Install app**.
It then opens full-screen from its own icon like any other app.

To update it later, change the files, re-upload, and bump `CACHE` in `sw.js` (e.g. `v2`).
