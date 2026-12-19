# aischaton.org

The aischaton.org website: an argument against AI doom, with a catalog of threats, a compendium of defenses, and a list of open problems.

It is a [Hugo](https://gohugo.io/) site with a small hand-written theme and no JavaScript.

- `content/`: the pages, in Markdown.
- `layouts/`: the templates.
- `static/css/style.css`: all of the styling.
- `.github/workflows/hugo.yml`: builds the site and deploys it to GitHub Pages on every push to `master`.

To preview locally: `hugo server`, then open http://localhost:1313/.

Entry IDs (T-, D-, C-, R-, I-) are anchors on their pages, e.g. `/compendium/defenses/#d-12`. Don't renumber them.

Comments are GitHub issues. Each page links to a pre-filled new issue whose title contains the page's path, and to a search for existing ones.
