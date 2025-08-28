# Shivani Shrestha's Portfolio

A lightweight, modern portfolio you can host for free on **GitHub Pages** (or Netlify/Vercel).

## Deploy — GitHub Pages (free)
1. Create a public repo named **shivani-boop.github.io**.
2. Upload all files in this folder to the repo root.
3. In the repo: **Settings → Pages** → Source = your default branch (root). Wait for the site to build.
4. Add your **custom domain**: go to **Settings → Pages** and enter `shivanishrestha.co.uk`. This creates a `CNAME` file.
5. At your domain registrar, set DNS:
   - **Apex/root (@) A records** → point to GitHub Pages:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - **www CNAME** → `shivani-boop.github.io`
6. After DNS propagates, in **Settings → Pages**, turn on **Enforce HTTPS**.

## Edit your info
- In `index.html`, replace the About text, add real project links, and update the LinkedIn URL.
- Email uses `hello@shivanishrestha.co.uk` — change if you prefer another address.

## Optional
- Contact form (no backend): Formspree, Getform, or Netlify Forms.
- Analytics: paste a Google Analytics tag into `<head>` of `index.html`.
