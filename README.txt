ANTON BENOIS WEBSITE UPDATE — 1 DECEMBER 2026

The prepared files add a new project, "Lost in Space: The Exhibition", at the very
start of the homepage, above Ingenmannsland and aligned further left.
The existing "Lost in Space" book page and the rest of the website are preserved.

Files to add/replace in your GitHub repository antonbenois/antonbenois-site:

REPLACE: index.html
ADD:     lost-in-space-exhibition/index.html
ADD:     assets/images/lost-in-space-exhibition/fossekleiva-archive-backs.webp

REMOVE (old Fotobokfestivalen Archive page):
          archive/index.html

OPTIONAL: remove assets/images/Archive/Archive_1.jpg if nothing else uses it.

No changes to assets/css/site.css are required.

LOCAL GIT METHOD (if you have a local checkout of antonbenois-site):
1. Unzip this package.
2. Copy its index.html, lost-in-space-exhibition/ and assets/images/lost-in-space-exhibition/
   into the corresponding locations in your site folder.
3. Delete archive/index.html from the site checkout.
4. From the site folder, run:
   git add -A
   git commit -m "Add Lost in Space exhibition documentation"
   git push

If you only edit using GitHub's web interface, add/upload the 3 new/changed
files at the exact paths above, and delete archive/index.html through its
GitHub file view (three-dot menu > Delete file).

The new homepage image uses the supplied 2048 x 1382 WebP file, kept at its
original resolution and size (~91 KB).

The new exhibition page currently contains one photograph. More photographs
can be added later without altering the homepage layout.
