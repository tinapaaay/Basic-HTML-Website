# Development and maintenance

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.

## Implementation and boundaries

Five linked HTML pages share `styles.css`. Both contact forms use `action="#"` with POST; no message delivery backend is implemented.

## Make changes

Edit biography and experience in `index.html` and `about.html`, projects in `projects.html`, reviews in `articles.html`, and contact fields in `contact.html`. Keep shared navigation consistent across pages.

## Source map

- [`about.html`](../about.html)
- [`articles.html`](../articles.html)
- [`contact.html`](../contact.html)
- [`index.html`](../index.html)
- [`projects.html`](../projects.html)
- [`styles.css`](../styles.css)

## Verification

No automated test command is provided by this repository. The following manual checks are a checklist, not a claim that browser QA has been completed.

1. Open Home, About, Projects, Articles, and Contact and check all navigation links.
2. Inspect both contact forms using dummy input; a static host cannot process their POST requests.
3. Inspect the browser console and Network panel for missing assets or script errors; check keyboard access, phone width, and 200% zoom.

## Deployment

Serve the tracked HTML, CSS, JavaScript, and required assets from a static host, preserving relative paths and filename case. There is no application server or environment-variable configuration in this checkout. Verify the actual deployment URL, external resources, and the checks below after publishing. A repository existing on GitHub does not by itself prove Pages is enabled.

## Keep documentation current

Update the README and this guide when entry points, dependencies, behavior, or deployment steps change. Record commands actually run and distinguish them from pending manual checks.
