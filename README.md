# malbay1.github.io

Static personal website served by GitHub Pages at <https://mariannealbay.com/>.

- `index.html`: homepage and links to the unchanged resume PDF and Project demo.
- `demo/index.html`: Guided Notes prototype introduction and silent walkthrough.
- `demo/media/`: the approved app-only walkthrough video and its poster.

The demo uses fictional details and is not legal advice. It is a recorded
prototype, not a live protection-order application.

## Preview locally

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root, then
open <http://127.0.0.1:8000/> and <http://127.0.0.1:8000/demo/>.
No build step or package installation is required.
The basic Python server does not support HTTP byte ranges; use a range-capable
static server to check video seeking locally, as GitHub Pages supports it.

## Publish

Submit changes in a pull request targeting `main`. After review, merging the
pull request triggers GitHub Pages' `pages-build-deployment` workflow, which
publishes the root (`/`) of `main`. The `CNAME` file preserves the custom domain.

The demo will be available at <https://mariannealbay.com/demo/> after that
deployment succeeds. A feature-branch push or an open pull request alone does
not update the live site.
