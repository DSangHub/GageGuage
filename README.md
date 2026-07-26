# GageGuage

Landing page for GageGuage — a gas and grocery spending tracker with rewards.

## Preview locally

```bash
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Custom domain: gageguage.com

### Why the site is not loading

DNS is pointed at GitHub, but **GitHub Pages is still turned off** for this repo (`has_pages: false`). Until that one setting is enabled, every visit to `gageguage.com` returns GitHub's "Site not found" page.

This cannot be enabled by the deploy bot. **You must do it once in the browser.**

### Enable the site (required — 60 seconds)

1. Open **[github.com/DSangHub/GageGuage/settings/pages](https://github.com/DSangHub/GageGuage/settings/pages)**
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**
3. Under **Branch**, select **`main`** and **`/ (root)`**, then click **Save**
4. Wait 1–2 minutes, then open [https://dsanghub.github.io/GageGuage/](https://dsanghub.github.io/GageGuage/) — you should see the GageGuage hero page
5. Under **Custom domain**, enter `gageguage.com` and click **Save**
6. When DNS checks pass, enable **Enforce HTTPS**

The `CNAME` file in this repo tells GitHub to serve the site on `gageguage.com` once step 5 is done.

### DNS records (Namecheap)

In **Advanced DNS**, you must have **only** these five records. Delete everything else for `@` and `www` (including URL Redirect, parking, and extra A records).

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `dsanghub.github.io` |

**Remove these if present:**

- A record for `@` → `192.64.119.100` (Namecheap parking — still active as of last check)
- Any **URL Redirect Record** or **Domain Forward** on `@` or `www`

To verify from a terminal:

```bash
dig +short gageguage.com A
```

You should see **only** the four `185.199.x.x` addresses. If `192.64.119.100` appears, the parking record is still there.

## Hero section

- Navigation with brand, links, and CTA
- Headline, subcopy, and dual CTAs
- Trust line (4x gas, 3x groceries, $0 annual fee)
- Gauge card with SVG arc, needle, and savings breakdown
