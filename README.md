# lockedin-legal

Static legal pages for the LockedIn iOS app, hosted on GitHub Pages with zero build step.

## Live pages

After GitHub Pages is enabled on this repository, the served URLs are:

```
https://xicenn.github.io/lockedin-legal/privacy.html
https://xicenn.github.io/lockedin-legal/terms.html
https://xicenn.github.io/lockedin-legal/support.html
```

These exact URLs are linked from the iOS app's Settings → ABOUT section and from App Store Connect's app metadata.

## Files

| File | Purpose |
|---|---|
| `privacy.html` | Privacy Policy. Linked from Settings → ABOUT → Privacy Policy and from App Store Connect metadata. |
| `terms.html` | Terms of Service. Linked from Settings → ABOUT → Terms of Service. |
| `support.html` | Support / contact info. Linked from Settings → ABOUT → Contact Support and from App Store Connect's Support URL. |

Each HTML file is self-contained — inline CSS, no external dependencies, no JavaScript, no frameworks, no CDN. Mobile-first layout. Respects `prefers-color-scheme: dark` on iOS / macOS.

Support email used throughout: `lockedin.support@proton.me`.

## How GitHub Pages is configured for this repository

1. Public repository: `xicenn/lockedin-legal` (root of `main` branch).
2. Repository → **Settings** → **Pages** → Source: **Deploy from a branch**, Branch: **`main`**, Folder: **`/ (root)`**.
3. GitHub builds the site on every push to `main` and serves the three files at the URLs above.

## How to re-deploy after editing

```bash
cd lockedin-legal
# edit privacy.html / terms.html / support.html as needed
git add -A
git commit -m "Update legal pages"
git push origin main
```

Wait 1-2 minutes for GitHub Pages to redeploy. Verify with `curl -I` returning `HTTP/2 200`:

```bash
curl -I https://xicenn.github.io/lockedin-legal/privacy.html
curl -I https://xicenn.github.io/lockedin-legal/terms.html
curl -I https://xicenn.github.io/lockedin-legal/support.html
```

If any URL returns 404, double-check the file is committed at the repo root (not in a subfolder) and that `main` is the branch configured under Settings → Pages.

## Optional: custom domain later

If you buy a domain (e.g. `lockedin.app`) and want pages at `https://lockedin.app/privacy.html` instead of the `github.io` URL:

1. Add a `CNAME` file at the repo root containing only your domain on one line, e.g.:
   ```
   lockedin.app
   ```
2. Configure your DNS provider per GitHub's instructions: <https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site>.
3. In repo Settings → Pages → Custom domain, enter the domain and enable **Enforce HTTPS**.
4. Update the three constants in `LockedIn/Services/LegalURLs.swift` to the new domain and re-run the App Store readiness gate in the iOS project.

## Index page

There is no `index.html`. Visiting `https://xicenn.github.io/lockedin-legal/` directly will return 404; the iOS app links to the per-page URLs only, so this is fine for App Store / TestFlight purposes. Add a minimal `index.html` later if you want a landing page.

## Re-use note

These pages are tailored to the LockedIn iOS app: local-only SwiftData, AI relay via Supabase Edge Function → OpenRouter → Anthropic, no analytics, no IAP, no account. If you adapt these pages for another product, audit every disclosure against that product's actual data handling — over-claiming or under-claiming privacy practices is a real App Store risk.
