# PicMachine Web — STACK.md

> Cloud image viewer — upload, store, browse photos with slideshow.
> Last updated: 2026-02-28

## Services & Env Vars (7 on Vercel)

| Service | Purpose | Env Var(s) |
|---------|---------|------------|
| Clerk | Auth (Google OAuth + email) | `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` |
| Cloudflare R2 | Image storage (S3-compatible) | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_ENDPOINT` |

Env vars stored in: Vercel (production), `.env.local` (local dev)

## Gotchas

| Issue | Fix |
|-------|-----|
| Vercel ES module imports need `.js` extensions | `from "../../lib/auth.js"` not `"../../lib/auth"` |
| `echo` adds `\n` to Vercel env vars | Use `printf "value" \| vercel env add` |
| Clerk CDN script is `async` | Must wait for `window.Clerk` before calling `.load()` |
| `Content-Type: application/json` on GET/DELETE | Causes unnecessary CORS preflight — only set when body exists |
| R2 CORS must allow PUT from app origin | Configure in Cloudflare dashboard |

## Deployment

```bash
vercel --prod --yes    # deploy to Vercel
```
