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

### Fix: domain shows GitHub / "Site not found"

The site files are on `main`, but **GitHub Pages is not enabled yet**. The deploy workflow fails until you turn it on:

1. Open **[Settings → Pages](https://github.com/DSangHub/GageGuage/settings/pages)**
2. Under **Build and deployment**, set **Source** to **GitHub Actions**
3. Under **Custom domain**, enter `gageguage.com` and click **Save**
4. Go to **[Actions](https://github.com/DSangHub/GageGuage/actions)** → **Deploy to GitHub Pages** → **Re-run all jobs**
5. After DNS verifies (a few minutes), enable **Enforce HTTPS**

Until step 1 is done, `gageguage.com` will show GitHub's "There isn't a GitHub Pages site here" page instead of the landing page.

### Fix: Namecheap URL forward (required)

Your apex domain (`gageguage.com`) currently has a **Namecheap URL Redirect** that forwards HTTP traffic to `www`. That blocks GitHub Pages from serving the site.

In Namecheap → **Domain List** → `gageguage.com` → **Manage** → **Redirect Domain** (or **URL Redirect Record**):

- **Delete** any redirect/forward for `@` or the bare domain
- Keep **only** the DNS records below (no parking, no forwarding)

### DNS records (Namecheap)

In **Advanced DNS**, use **only** these records for `gageguage.com`:

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `dsanghub.github.io` |

Remove any extra A record pointing to `192.64.119.100` (Namecheap parking/forward).

GitHub may take up to 24 hours to verify the domain and issue TLS. After Pages is enabled, the default URL `https://dsanghub.github.io/GageGuage/` will also work.

## Hero section

The hero includes:

- Navigation with brand, links, and CTA
- Headline, subcopy, and dual CTAs
- Trust line (4x gas, 3x groceries, $0 annual fee)
- Interactive-style gauge card with SVG arc, needle, and savings breakdown
