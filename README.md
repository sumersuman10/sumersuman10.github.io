# Sumer Suman — Portfolio + Decap CMS

This package upgrades the GitHub Pages portfolio with a browser-based content editor.

## What is included

- `index.html` — existing dark glassmorphism portfolio design, now rendered from editable YAML content.
- `admin/index.html` — Decap CMS admin application.
- `admin/config.yml` — GitHub backend and content editor configuration.
- `data/portfolio.yml` — single source of editable portfolio content.
- `uploads/` — CMS media folder, including the current resume PDF.
- `playwright-framework.html` — dedicated Playwright project page.
- `cloudflare-worker/README.md` — secure GitHub OAuth proxy setup.

## Deploy to the existing GitHub Pages repository

Repository: `https://github.com/sumersuman10/sumersuman10.github.io`

1. Extract this ZIP.
2. Upload the **contents** of the extracted folder to the root of the existing repository.
3. Allow replacement of `index.html`, `README.md`, and the root resume PDF if prompted. Add the new `admin/`, `data/`, `uploads/`, and `cloudflare-worker/` folders. Keep `playwright-framework.html`.
4. Commit directly to `main`.
5. Keep GitHub Pages configured to deploy from `main` and `/(root)`.

The public site can render from `data/portfolio.yml` as soon as those files deploy. The CMS login will remain unconfigured until you complete the OAuth steps below.

## Enable the private editing workflow (one-time setup)

Decap CMS needs a server-side OAuth callback for GitHub. A static GitHub Pages site cannot safely hold a GitHub OAuth client secret. This package therefore uses a Cloudflare Worker OAuth proxy, following the integration path documented by Decap CMS.

1. Follow `cloudflare-worker/README.md` to create a GitHub OAuth App and deploy the Cloudflare Worker using the official community template.
2. Add the OAuth Client ID and Client Secret to Cloudflare Worker **Secrets** using the names required by the template (`GITHUB_OAUTH_ID`, `GITHUB_OAUTH_SECRET`). Never put these in this repository.
3. Replace the placeholder `base_url` in `admin/config.yml` with your actual Worker URL and commit the change.
4. Wait for GitHub Pages deployment.
5. Open `https://sumersuman10.github.io/admin/` and sign in with the GitHub account that has write permission to this repository.

The admin route is visible, but unauthenticated visitors cannot save changes. GitHub repository permissions determine who can edit. Keep write access limited to your own account/trusted collaborators.

## Editing content

After authentication, edit the `Portfolio Content` → `Website Content` file. You can update:

- Profile, headline, introduction and contact links
- Resume PDF (upload a new PDF through the media picker)
- QA achievements
- Featured projects and technology tags
- AI testing case studies and evidence/status notes
- Work experience and skills
- Certifications and education
- LinkedIn recommendations
- Project screenshots and source links

Saving uses Decap's simple publishing mode: changes are committed directly to `main`. GitHub Pages deploys the new content automatically. Allow a few minutes for the public site to refresh.

## LinkedIn recommendations

LinkedIn recommendations are not automatically fetched. Add them manually in the CMS with the author's name, relationship/title, exact recommendation text and the LinkedIn source URL. Confirm permission to republish before enabling `Permission to republish confirmed`. Only recommendations with that checkbox enabled appear publicly.

## Security notes

- No GitHub token or OAuth secret belongs in `index.html`, `admin/config.yml`, or any public file.
- The OAuth Client Secret and Cloudflare API token must be stored as Cloudflare Worker Secrets.
- `/admin/` is not a secret URL; authentication and GitHub write permissions protect editing.
- Enable two-factor authentication on GitHub and avoid granting repository write access to anyone who should not edit your portfolio.

## Local preview (optional)

The public page loads `data/portfolio.yml` with `js-yaml` from a CDN. For local testing, run a static server from this folder, for example `python -m http.server 8000`, then open `http://localhost:8000/`. The live CMS uses GitHub OAuth; do not expose a local Decap proxy on a public network.

## References

- Decap CMS GitHub OAuth proxy guide: https://decapcms.org/docs/backends-overview/#using-github-with-an-oauth-proxy
- Decap CMS GitHub backend: https://decapcms.org/docs/github-backend/
- Decap CMS file and collection configuration: https://decapcms.org/docs/configure-decap-cms/
- Cloudflare Worker OAuth proxy template: https://github.com/sterlingwes/decap-proxy

Free-tier availability and limits are controlled by GitHub and Cloudflare and may change. No provider can guarantee a free service for the lifetime of the website.
