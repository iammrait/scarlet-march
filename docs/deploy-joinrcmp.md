# Deploy Scarlet March on joinrcmp.ca

The landing page is live on Vercel. To serve it at **https://joinrcmp.ca/scarlet-march**, choose one option below.

## Option A — Subdomain (fastest)

1. In [Vercel](https://vercel.com/moncifs-projects-8fa6ed99/scarlet-march/settings/domains), add domain: `scarlet-march.joinrcmp.ca`
2. In your DNS (Cloudflare/registrar), add a CNAME:
   - Name: `scarlet-march`
   - Target: `cname.vercel-dns.com`
3. Update canonical/OG URLs in `landing/index.html` if you prefer the subdomain over `/scarlet-march`

## Option B — Path on joinrcmp.ca (WordPress)

If joinrcmp.ca is WordPress:

1. Create a new page slug: `scarlet-march`
2. Use **Custom HTML** or Elementor HTML widget with an iframe, or paste key content from `landing/index.html`
3. Upload `landing/og/scarlet-march.png` to Media Library at path matching `https://joinrcmp.ca/og/scarlet-march.png` (for social previews)
4. Add a 301 redirect from old Vercel URL if you later move to WordPress-only

## Option C — Reverse proxy (Cloudflare)

Add a Cloudflare Worker or Page Rule to proxy:

- `joinrcmp.ca/scarlet-march` → `https://scarlet-march.vercel.app`

## OG image on main domain

Upload `assets/og-image.png` (or `landing/og/scarlet-march.png`) to:

`https://joinrcmp.ca/og/scarlet-march.png`

This matches the `og:image` and `twitter:image` meta tags in the landing page.
