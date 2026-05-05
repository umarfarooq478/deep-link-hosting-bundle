# WikiSleep Deep Link Deployment (Backend Handoff)

This folder already contains everything needed to host deep-link verification files for both platforms.

**Folder:** `apps/deep-link-hosting-bundle`
**Domain expected by app:** `app.wikisleep.com`

---

## 1) Files required at runtime

Use these exact files:

- `public/.well-known/assetlinks.json` (Android App Links verification)
- `public/.well-known/apple-app-site-association` (iOS Universal Links verification)
- `public/index.html` (fallback page if app does not open)
- `vercel.json` (only required if deploying on Vercel)

`site-root/` is a copy of `public/` for non-Vercel servers.

---

## 2) Backend developer quick deploy

### Option A: Vercel (recommended)

1. Create/import project on Vercel.
2. Set project root to `apps/deep-link-hosting-bundle`.
3. Add domain `app.wikisleep.com`.
4. Point DNS to Vercel (records shown by Vercel).
5. Deploy.

### Option B: Any HTTPS static server (nginx/Apache/S3/cPanel)

1. Upload contents of `site-root/` to the web root.
2. Ensure these URLs are publicly accessible over HTTPS:
   - `https://app.wikisleep.com/.well-known/assetlinks.json`
   - `https://app.wikisleep.com/.well-known/apple-app-site-association`
3. Set `Content-Type: application/json` for both files above.
4. Avoid redirects on `.well-known/*` paths.

---

## 3) Mandatory verification (copy/paste)

Run after deployment:

```bash
curl -i https://app.wikisleep.com/.well-known/assetlinks.json
curl -i https://app.wikisleep.com/.well-known/apple-app-site-association
```

Both responses must be:

- `HTTP 200`
- `Content-Type: application/json`
- valid JSON body (not HTML)

---

## 4) Android requirements (must match Play Console)

- Package name in `assetlinks.json` must be `com.wikisleepmobile.app`.
- SHA-256 fingerprint in `assetlinks.json` must match **Google Play App Signing certificate**.
- If fingerprint changes, update `assetlinks.json` and redeploy.

Current file:
- `public/.well-known/assetlinks.json`

---

## 5) iOS requirements (must match Apple app identity)

- `apple-app-site-association` contains:
  - Team ID: `84D8G3MFJ5`
  - Bundle ID: `com.wikisleepmobile.app`
  - Combined as `84D8G3MFJ5.com.wikisleepmobile.app`
- If Team ID or Bundle ID changes, update this file and redeploy.

Current file:
- `public/.well-known/apple-app-site-association`

---

## 6) Link behavior expected by current app code

- `https://app.wikisleep.com/{code}` -> treated as partner offer code.
- Promo deep links are expected via `wikisleep://promo/...` or Branch routes that resolve to promo handling.

---

## 7) Final go-live checklist

- [ ] Domain `app.wikisleep.com` points to deployed server
- [ ] SSL certificate valid (HTTPS works)
- [ ] Both `.well-known` URLs return `200` + JSON content type
- [ ] Android test device opens app from `https://app.wikisleep.com/TEST30`
- [ ] iOS test device opens app from same domain link
- [ ] Fallback `index.html` loads if app is not installed

---

## 8) If something fails

Check in this order:

1. Wrong domain or DNS not propagated.
2. `.well-known` path returns HTML/redirect instead of raw JSON.
3. Android SHA-256 mismatch (Play App Signing vs local key confusion).
4. iOS Team ID / Bundle ID mismatch in `apple-app-site-association`.
5. App build does not include matching Associated Domains / App Links config.
