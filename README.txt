AI LAB · "Who are we?" page — how to put it on WordPress
=========================================================

WHAT'S IN THIS FOLDER
- who-are-we-standalone.html   Complete page in one file (preview in any browser).
- wordpress/paste-into-custom-html-block.html   Same page, prepared for WordPress.
- wordpress/images/   All photos and logos (.webp), incl. University of Gdańsk and
                      Faculty of Economics logos in blue (light background) and white (dark).

STEPS (about 10 minutes, needs an Administrator account)
1. WordPress → Media → Add New → upload ALL files from wordpress/images at once.
2. Click any uploaded image → copy its "File URL" → delete the file name at the end:
   e.g. https://ailab-ug.com/wp-content/uploads/2026/12/
3. Open wordpress/paste-into-custom-html-block.html in a text editor and
   Find & Replace All:  AILAB_IMG/  →  that folder URL. Save.
4. Pages → Add New → "Who are we?" → same full-width template as the UGotU page →
   add a "Custom HTML" block → paste the whole file → Publish.

GOOD TO KNOW
- UGie (the Hyperrealistic Cloud) is drawn live by a script at the end of the code.
  Any <canvas class="ugie-cloud"> becomes UGie: click = hearts, ~11 s idle = sleeps.
- Only Administrators can save pages with scripts. If animations don't work,
  re-paste the block while logged in as an Administrator.
- If your theme shows its own menu, delete everything between
  <!-- NAV START ... --> and <!-- NAV END -->.
- Email on the page: ailab@studms.ug.edu.pl
