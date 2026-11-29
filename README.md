# Print Away

The website of Print Away, a 3D printing production, custom design and
prototyping service, served at [print-away.com](https://print-away.com). It's a
single static page (plain HTML and CSS, no build step):

- `index.html`: services, about, process, materials, FAQ and contact details.
- `index.css` and `images/`.

This repository was split out of
[coolguy1333/WebDesign](https://github.com/coolguy1333/WebDesign) (its
`PrintAway` folder) with its history.

## Deploy with WebManager

The site is hosted by [WebManager](https://github.com/coolguy1333/WebManager):

1. In WebManager, press **New site** and paste
   `https://github.com/coolguy1333/Print-Away.git` (branch `main`).
2. WebManager finds `index.html` at the repository root; keep that as the
   folder to deploy.
3. Name the site, pick its subdomain and domain, and under **More options**
   turn on the bare domain (`print-away.com`) and add any extra domains.
4. Deploy.
5. Under **Sources**, choose whether new commits on `main` wait for
   **Approve update** or install automatically.

To preview locally, open `index.html` in a browser, or run
`python3 -m http.server` in this folder and open <http://localhost:8000>.

## Releases

Versions (`vMAJOR.MINOR.PATCH`) and GitHub releases are made automatically by
[release-please](https://github.com/googleapis/release-please):

- Start every commit message and PR title with `fix:` (raises PATCH) or `feat:`
  (raises MINOR); use `feat!:` or a `BREAKING CHANGE:` footer for a breaking
  change (raises MAJOR). `docs:`, `chore:`, `refactor:`, `test:`, `ci:`,
  `perf:` and `build:` are allowed too but don't make a release. Start the text
  after the colon with a lowercase letter.
- Merge PRs with a merge commit, not squash (squash merging is turned off).
  Every commit on the branch reaches main as written, so a check makes sure
  each one follows the rules above.
- After each merge to main, release-please opens or updates one release PR
  with the next version and changelog. Merge that PR when you want to ship: it
  updates `VERSION` and `CHANGELOG.md`, tags `vX.Y.Z` and publishes the GitHub
  release. Don't push tags or create releases by hand.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Selling this site or using it for any
commercial purpose needs prior written permission; see the Required Notice at
the top of `LICENSE`.
