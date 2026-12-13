# GitHub OAuth proxy for Decap CMS (Cloudflare Worker)

This portfolio uses Decap CMS with the GitHub backend. GitHub OAuth requires a server-side callback; do not put a GitHub OAuth client secret or access token in this public repository.

## Recommended maintained setup path

Use the Cloudflare Worker proxy template linked by the official Decap CMS documentation:

- Decap OAuth proxy guidance: https://decapcms.org/docs/backends-overview/#using-github-with-an-oauth-proxy
- Worker template: https://github.com/sterlingwes/decap-proxy

The template is maintained separately from this portfolio. Follow its current README exactly; its setup steps may change.

## Configure it for this portfolio

1. Create a GitHub OAuth App while signed in to `sumersuman10`:
   GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
2. Give it a descriptive name such as `Sumer Portfolio CMS`.
3. Set Homepage URL to the Cloudflare Worker URL you will deploy, for example `https://YOUR-WORKER.YOUR-ACCOUNT.workers.dev`.
4. Set Authorization callback URL to that same URL plus `/callback`.
5. Create the OAuth App and keep its Client ID and Client Secret private.
6. Deploy the `sterlingwes/decap-proxy` Cloudflare Worker using its README. Set the Worker secrets `GITHUB_OAUTH_ID` and `GITHUB_OAUTH_SECRET` as Cloudflare **Secrets**, not plain variables.
7. Copy the deployed Worker base URL (without `/auth` or `/callback`).
8. Open `admin/config.yml` and replace `https://REPLACE-WITH-YOUR-WORKER-URL` with your exact Worker base URL. Commit that change to `main`.
9. Wait for GitHub Pages to deploy, then visit `https://sumersuman10.github.io/admin/` and sign in with the GitHub account that has write access to `sumersuman10/sumersuman10.github.io`.

## Security checklist

- Never commit `GITHUB_OAUTH_SECRET`, GitHub access tokens, Cloudflare API tokens, or personal access tokens.
- Store OAuth credentials as Cloudflare Worker Secrets only.
- Keep repository write access limited to your own trusted GitHub account.
- Enable GitHub two-factor authentication.
- Do not share your GitHub login or OAuth credentials with recruiters or testimonial authors.
- If you suspect a credential leak, revoke the OAuth app authorization and rotate the affected secret immediately.
- The `/admin/` page itself is publicly reachable; the ability to read/write repository content is protected by GitHub OAuth and repository permissions. Do not treat obscuring the admin URL as security.

## Immediate publishing

The CMS config uses `publish_mode: simple`, so saving an edit commits directly to `main`. GitHub Pages then publishes the updated static site after its deployment workflow completes. A short delay is normal.
