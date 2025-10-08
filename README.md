# Enceladus Projects — Static Site Starter

A minimal, zero-cost static site ready for GitHub Pages.

## Quick Start

1. Create a new GitHub repo (e.g., `enceladusprojects-site`).
2. Upload these files or push via Git.
3. In **Settings → Pages**: set **Source = Deploy from a branch**, branch `main`, folder `/`.
4. Under **Custom domain**, enter `enceladusprojects.com` (this writes a `CNAME` file automatically).
5. In your domain registrar DNS:
   - For the apex (`enceladusprojects.com`), add four **A** records pointing to GitHub Pages:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - For `www.enceladusprojects.com`, add a **CNAME** to `<your-username>.github.io`.
6. Wait for DNS to propagate, then in **Settings → Pages** check **Enforce HTTPS**.

> Your Google Workspace MX records remain unchanged and will continue to deliver email.

## Customization
- Update the email address in `index.html` (search for `contact@enceladusprojects.com`).
- Edit copy in `About`, `Services`, and `Projects` sections.
- Add your Google Analytics tag in `index.html` (optional).

## Optional
- Add a `CNAME` file with `enceladusprojects.com` to the repo root to pin your custom domain in Git.
- Add images under `/assets` and reference them in `index.html`.

Generated 2025-10-01.
