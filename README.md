# Deep link hosting bundle

Backend handoff doc: `DEPLOYMENT.md`

This folder is deploy-ready for both iOS and Android deep-link verification.

## Files used in production

- `public/.well-known/assetlinks.json` (Android)
- `public/.well-known/apple-app-site-association` (iOS)
- `public/index.html` (fallback page)
- `vercel.json` (Vercel only)

For non-Vercel servers, `site-root/` is a direct copy of `public/`.
