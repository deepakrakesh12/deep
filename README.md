# Academic website

A plain HTML/CSS site with no build step, ready for GitHub Pages.

## Files
- `index.html` (home), `education.html`, `research.html`, `publications.html`, `teaching.html`, `contact.html`: one file per page. The menu is repeated at the top of each file, so a new page needs adding to every menu.
- `style.css`: colours and layout (navy and gold, institutional style).
- `photo.jpg`: add a portrait headshot (about 4:5); until then a "DR" placeholder shows.
- `cv.pdf`: your CV (replace it to update).

## Live site
https://deepakrakesh12.github.io/deep.github.io/

## Publish on GitHub Pages (reference)
1. Create a public repository named `<username>.github.io` (or any name; the site then lives under `/<repo-name>/`).
2. Upload these files to the `main` branch.
3. In the repository, go to Settings > Pages and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at https://<username>.github.io within a minute or two.

To edit later, open `index.html` on GitHub, click the pencil icon, and commit.
