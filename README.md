# Bilingual_Japanese-English_Catechism
Bilingual Japanese-English Explanation of Luther's Small Catechism 
Installable web app (PWA)
================================================

Upload ALL of these files to the root of your GitHub Pages site
(or to the folder GitHub Pages serves from), keeping them together:

  index.html
  manifest.webmanifest
  sw.js
  icon-192.png
  icon-512.png

Then open the site in Chrome on Android, tap the three-dot menu,
and choose "Install app" (or "Add to Home screen"). The installed
app opens full-screen with no address bar or browser toolbars,
and works offline after the first load.

When you update index.html later, also bump the version in sw.js
(catechism-v1 -> catechism-v2) so installed copies pick up the
new version promptly.
