NOVA EDUCATIONAL AND CHARITABLE TRUST — WEBSITE
=================================================

WHAT'S IN THIS FOLDER
----------------------
index.html          The whole site (one page, with anchor sections: About,
                     Our Work, Impact, Gallery, Contact)
css/styles.css       All styling
js/script.js         Mobile menu + gentle scroll-in animation
assets/              Logo + photos used on the site
DESIGN_NOTES.md      The design plan this was built from (colors, type,
                     layout) — keep for future reference, doesn't need
                     to be uploaded to your host
README.txt           This file

This is a plain static website: just HTML, CSS and JS. No build step,
no database, no server-side code required.


HOW TO VIEW IT ON YOUR OWN COMPUTER (fastest option)
------------------------------------------------------
1. Unzip the folder if it isn't already.
2. Double-click "index.html".
   It will open directly in your web browser (Chrome, Edge, Safari, etc.)
   and look exactly as it will online.

That's it — no installation needed for a quick look. (Some browsers block
things like fonts when opening a file directly with a "file://" address;
if anything looks slightly off, use the "local server" method below,
which is what real hosting behaves like anyway.)


RUNNING IT WITH A LOCAL SERVER (recommended before publishing)
-----------------------------------------------------------------
This mimics how the site will behave once it's actually online.

Option A — Python (already on most Mac/Linux computers, and easy to
install on Windows from python.org):
  1. Open a terminal / command prompt.
  2. Move into this folder, e.g.:
       cd path/to/this-folder
  3. Run:
       python3 -m http.server 8000
     (On Windows it may be just "python" instead of "python3".)
  4. Open your browser to:
       http://localhost:8000

Option B — VS Code "Live Server" extension:
  1. Open this folder in VS Code.
  2. Install the "Live Server" extension (by Ritwick Dey).
  3. Right-click index.html → "Open with Live Server".


PUTTING IT ON THE INTERNET (choose one — all are free or very cheap)
------------------------------------------------------------------------
Because this is a plain static site, any of the following work with
zero code changes:

1) Netlify Drop (easiest, no account strictly required)
   - Go to https://app.netlify.com/drop
   - Drag this whole folder onto the page.
   - You get a live public link in seconds. You can add a custom domain
     (e.g. www.novatrust.org) later from the site settings.

2) GitHub Pages (free, good if you're already using GitHub)
   - Create a new GitHub repository and upload these files.
   - In the repo: Settings → Pages → set the source to the main branch.
   - Your site will be live at https://yourusername.github.io/reponame

3) A regular web host / cPanel (if you already pay for hosting or a
   domain like novatrust.org)
   - Upload all files in this folder (index.html, css/, js/, assets/)
     into the "public_html" (or "www") folder via FTP or the host's
     File Manager.
   - Visit your domain — the site is live immediately.

In every case, keep the folder structure exactly as it is (css/, js/
and assets/ sitting next to index.html) — the page links to them using
those relative paths.


UPDATING CONTENT LATER
-------------------------
- Text: open index.html in any text editor (Notepad, TextEdit, VS Code)
  and edit the wording between the HTML tags — you don't need to know
  code to change a sentence.
- Photos: replace a file in assets/ with a new photo of the *same file
  name* (e.g. save a new photo over "hero-women.jpg"), or add a new file
  and update its filename in index.html where it's referenced.
- Colors/fonts: all defined once at the top of css/styles.css under
  ":root" — change a hex code there and it updates everywhere.
- Email address: search index.html for "mailto:info@novatrust.org" and
  replace with your real email address.


A NOTE ON THE EMAIL ADDRESS
-------------------------------
The "Email us" button currently points to a placeholder address
(info@novatrust.org). Replace it with NOVA's real contact email before
publishing — search for "mailto:" in index.html.
