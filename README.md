# RASHED – Digital Growth Expert (Website + Admin CMS)
Node.js >= 22.13, no npm dependencies. SQLite (built-in), vanilla JS front end.

## Run
    ADMIN_EMAIL=you@mail.com ADMIN_PASSWORD='StrongPass123' node server.js   # http://localhost:3000
    node test.js
Admin panel: **/gogorashed** (the hidden URL is not security by itself; the login, hashing, rate limit and roles are).
Without ADMIN_* a random first password is printed once in the terminal.

## Admin
Dashboard, Services, Case Studies, FAQs, Messages, SEO & Tools (Search Console code, siteUrl, robots.txt, redirects, per-page title/description/canonical/Open Graph/noindex), Media (upload + alt text), Users & roles, Settings (brand, hero text/buttons/image, stats, about text/image, contact info, footer, maintenance), Audit log.
sitemap.xml and robots.txt are generated live (/sitemap.xml, /robots.txt).

## Deploy (VPS)
1. Install Node 22+, copy this folder, set env: NODE_ENV=production PORT=3000 ADMIN_EMAIL ADMIN_PASSWORD.
2. Run with pm2 or systemd: `pm2 start server.js --name rashed`.
3. Put Caddy or Nginx in front for HTTPS (cookies are Secure in production, HSTS is sent). Caddy: `yourdomain.com { reverse_proxy localhost:3000 }`
4. Admin > SEO & Tools: set Site URL, paste the Search Console code, then submit /sitemap.xml in Search Console.
5. Back up `data.db` and the `uploads/` folder.

## Not included
Full server-side rendering of page content, per-section visual page builder, editable menu/footer link lists, automatic WebP conversion/resizing, forgot-password email, real email sending, a measured Lighthouse score.
