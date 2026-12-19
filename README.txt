SESSION BOOKER DOWNLOAD PAGE
============================

This folder is the whole website:

  index.html               the page
  SessionBookerSetup.exe   <-- YOU add this file here (from installer\Output\ in the project)

The button on the page links to "SessionBookerSetup.exe" in the same folder, so the file name must match exactly.

TO PUBLISH (pick one; all are free)
-----------------------------------
* Cloudflare Pages (you already have an account): Workers & Pages > Create > Pages > Upload assets,
  then drag this whole folder in.
* GitHub Pages: put the two files in a repository and turn on Pages in the repository settings.
* Netlify Drop (app.netlify.com/drop): drag the folder onto the page.

FILE SIZE WARNING
-----------------
Free hosts limit the size of a single file. Cloudflare Pages is around 25 MB per file; GitHub is around
100 MB. If your installer is bigger than the limit, upload it somewhere that allows it (for example a
GitHub "Release"), then open index.html and change  href="SessionBookerSetup.exe"  to that file's full link.

TO UPDATE
---------
Replace SessionBookerSetup.exe with the new one, and change "Version 1.0.0" in index.html if you want.
