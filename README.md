# GageGuage

Landing page for GageGuage — a gas and grocery spending tracker with rewards.

## Preview

Open `index.html` in a browser, or serve locally:

```bash
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Custom domain

Production site: [https://gageguage.com](https://gageguage.com)

This repo is configured for GitHub Pages with the custom domain `gageguage.com` (`CNAME`).

### One-time GitHub setup

1. Merge to `main`.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Under **Custom domain**, enter `gageguage.com` and save.
5. Enable **Enforce HTTPS** once DNS has propagated.

The `Deploy to GitHub Pages` workflow publishes `index.html` on every push to `main`.

### DNS records (Namecheap)

Add these in your domain registrar for `gageguage.com`:

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `dsanghub.github.io` |

GitHub may take up to 24 hours to verify the domain and issue TLS. Until then, the default Pages URL (`https://dsanghub.github.io/GageGuage/`) will work after the first deploy.

## Hero section

The hero includes:

- Navigation with brand, links, and CTA
- Headline, subcopy, and dual CTAs
- Trust line (4x gas, 3x groceries, $0 annual fee)
- Interactive-style gauge card with SVG arc, needle, and savings breakdown
