# Ark Fintech Co., Ltd. — Website

This folder is ready for **one-click deployment** on GitHub Pages, Netlify, or Vercel.

## Option A — GitHub Pages (fastest)
1. Create a new GitHub repo (public or private).
2. Upload everything in this folder to the repo root and commit.
3. Go to **Settings → Pages**.
   - **Source**: set to **GitHub Actions**.
   - GitHub will auto-detect the included `./.github/workflows/pages.yml` and deploy.
4. After the workflow finishes, your site will be live at:  
   `https://<your-username>.github.io/<your-repo>/`  
   (You can also set a custom domain in **Settings → Pages → Custom domain**. Then create a CNAME DNS record.)

## Option B — Netlify
1. Go to https://app.netlify.com/ → **Add new site → Deploy manually**.
2. Drag-and-drop the entire folder into Netlify.
3. Netlify will publish immediately (using `netlify.toml`).  
   - To set a custom domain: **Site settings → Domain management → Add custom domain** and add your DNS `CNAME` to Netlify.

## Option C — Vercel
1. Go to https://vercel.com/ → **Add New Project**.
2. Import your GitHub repo (or upload manually).
3. Vercel will auto-detect this as a static site (due to `vercel.json`) and deploy.
4. Add your custom domain via **Settings → Domains** and follow the DNS steps (CNAME to `cname.vercel-dns.com`).

---

### Optional: Custom domain DNS quick guide
- **Root domain (apex)** like `arkfintech.co`: use an **A** record to the platform (Pages/Netlify/Vercel) or provider’s ALIAS/ANAME if supported.
- **Subdomain** like `www.arkfintech.co`: use a **CNAME** to your platform URL (e.g. `<site>.netlify.app`, `<project>.vercel.app`, or `<user>.github.io`).

If you tell me your preferred platform + domain, I can tailor the exact DNS values.
