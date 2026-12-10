Ahmed Gaber portfolio - static site.

Upload the contents of this folder to the web root of any static host
(or into a subfolder - the asset paths are relative, so both work).
index.html is the entry point. Nothing else to configure.

Files:
  index.html          the page shell
  assets/             compiled CSS, JS and the project screenshots
  ahmed-gaber-cv.pdf  the CV that the Download CV link points at
  og-image.png        the 1200x630 image used for link previews
  favicon.ico         browser tab icon (16/32/48/64)
  icon-512.png        touch icon for phones and tablets
  README.txt          this note

Link previews: og:image and og:url are written as full https://ahmedgaber.site/
addresses, because most link previews ignore relative image paths. If the site
is hosted on a different domain, change those two tags (and twitter:image) in
index.html to the new address, or the preview card will not show the image.

The contact form on the contact page is layout only: it is not connected to any
endpoint, so its fields are disabled until one is chosen.

No server-side code. No PHP, no database, no build step to host it.
Pages are addressed with a hash (#/work, #/ar/about), so the host does
not need any URL rewriting rules.
