# Deedease public site

This repo holds the **built output** of the React/Vite site in the main Deedease repo (`frontend/`). Do not edit the HTML here. Rebuild and copy instead:

```powershell
$env:VITE_WEB3FORMS_ACCESS_KEY='<key>'; $env:VITE_SITE_URL='https://deedease.com'; $env:VITE_WHATSAPP_NUMBER='91XXXXXXXXXX'
npm run build:static   # in Deedease/frontend, then copy dist/* here (keep CNAME and .github/)
```n
The old Coming Soon page and its main.js/styles.css were removed; privacy.html now redirects to /privacy/. The manual script .github/scripts/form-e2e.mjs targeted the old forms and needs updating before reuse. The hosting and DNS notes below still apply.

## 1. Enable GitHub Pages

1. Repo â†’ **Settings â†’ Pages**.
2. **Source:** *Deploy from a branch* â†’ Branch `master`, folder `/ (root)` â†’ **Save**.
3. **Custom domain:** `deedease.com` (already in [`CNAME`](./CNAME)) â†’ Save.
4. After DNS resolves (step 2), tick **Enforce HTTPS**.

## 2. GoDaddy DNS (My Products â†’ deedease.com â†’ DNS)

Remove any existing `A`/`CNAME` records for `@` and `www` that point elsewhere (e.g. the AWS EC2 IP), then add:

| Type  | Name | Value                      |
|-------|------|----------------------------|
| A     | @    | 185.199.108.153            |
| A     | @    | 185.199.109.153            |
| A     | @    | 185.199.110.153            |
| A     | @    | 185.199.111.153            |
| AAAA  | @    | 2606:50c0:8000::153        |
| AAAA  | @    | 2606:50c0:8001::153        |
| AAAA  | @    | 2606:50c0:8002::153        |
| AAAA  | @    | 2606:50c0:8003::153        |
| CNAME | www  | `surajkumar1992.github.io` |

Also disable GoDaddy **Domain Forwarding** for the domain if enabled. DNS can take up to an hour (rarely 48h) to propagate. Keep your MX records untouched so `info@deedease.com` keeps working.

Optional (recommended): verify the domain under GitHub â†’ **Settings (profile) â†’ Pages â†’ Add a domain** to prevent takeover.

## Local preview

```powershell
python -m http.server 8080
```n
