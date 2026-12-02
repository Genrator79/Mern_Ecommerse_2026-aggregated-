# Fixing `404: NOT_FOUND` on Vercel (Vite + React Router SPA)

## Problem
After deploying the `client/` app (Vite + React Router) to Vercel, visiting or refreshing any nested route (such as `/cart`, `/products/...`, or `/admin/...`) returned Vercel's `404: NOT_FOUND` error:

> This page doesn’t exist  
> It may have been moved, removed, or never existed.  
> `404 NOT_FOUND`

### Why this happens
This frontend is a **Single-Page Application (SPA)**. `vite build` outputs a single `dist/index.html` and static JS/CSS assets under `dist/assets/`. Routing is handled on the client side by `react-router-dom`.

When you navigate directly to a path like `/cart` or refresh the browser on a nested route, the browser sends a request for `/cart` to Vercel's servers. Because there is no physical `cart.html` file in `dist/`, Vercel responds with `404 NOT_FOUND`.

---

## Solution
Added [`client/vercel.json`](./client/vercel.json) with a rewrite rule that routes all non-file requests to `/index.html`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### How it works
- Requests for real static files in `dist/` (JS bundles, CSS, images, fonts) are served directly by Vercel.
- Any other path (e.g., `/cart`, `/products/123`, `/admin/orders`) is rewritten internally to `/index.html`, allowing `react-router-dom` to take over and render the matching page.

---

## Next Steps to Apply on Vercel
1. Commit and push `client/vercel.json` (and this file) to your `main` branch.
2. Vercel will automatically trigger a new deployment (since **Root Directory** is set to `client`, it will pick up `client/vercel.json`).
3. Verify that refreshing nested routes works without a `404`.
