# ZenXSecurity — Single File Site

One file. Drop and deploy.

## GitHub → Vercel → GoDaddy

1. Create a new GitHub repo
2. Upload **only** `index.html` (and optional `vercel.json`) to the root
3. On Vercel: Import the repo → Deploy (Framework: Other)
4. Connect your GoDaddy domain in Vercel → Domains
   - `@` A record → `76.76.21.21`
   - `www` CNAME → `cname.vercel-dns.com`

That’s it.

Contact form opens email to: **zensec-xerot@proton.me**
