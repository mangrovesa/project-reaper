Project Reaper download page
============================

Files:
  index.html                     the page (single file, edit links at the top)
  downloads/ProjectReaper.zip    launcher bundle (exe + required DLLs + certs)

To put it online, easiest options:
  1. GitHub Pages: push this folder to a repo, enable Pages (main branch).
  2. Netlify / Vercel / Cloudflare Pages: drag this folder onto the dashboard.
  3. Any static host / your VPS: serve this folder as-is.

To preview locally:
  cd D:\windows-23.30\website
  python -m http.server 8000
  then open http://localhost:8000

Notes:
- The CLIENT button links to an external mirror
  (https://builds.rebootfn.org/windows-23.30.zip). If you host the 40 GB
  client yourself, put the zip in downloads/ and change the href in
  index.html (see the EDIT comment at the top of the file).
- The launcher ZIP contains a sanitized launcher.ini (no accounts/tokens).
  Players set their own Game Dir in launcher Settings after first run.
- Rebuild the launcher ZIP after updating Launcher\dlls\Erbium.dll etc.:
  copy the fresh DLLs into website\bundle\ProjectReaper\dlls\ and re-zip
  the bundle folder contents into downloads\ProjectReaper.zip.
