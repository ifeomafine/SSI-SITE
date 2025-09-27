SSI static site bundle
=======================

This bundle contains a small static website for SSI (Soil & Silicon Initiative) you can deploy quickly.

Files included:
- index.html
- styles.css
- README.md (this file)

How to deploy (non-developer friendly):
1. Download the ZIP file (ssi_static_site.zip).
2. Create a GitHub account if you don't already have one.
3. Create a new repository on GitHub (e.g., ssi-site). In the repo, click "Add file" → "Upload files" and drag the contents of the ZIP (index.html and styles.css). Commit changes.
4. Go to https://vercel.com and sign up / log in. Connect your GitHub account when prompted.
5. Click "New Project" → Import Git repository → choose the repo you just created.
   - Framework: Other
   - Build Command: (leave blank)
   - Output Directory: (leave blank)
6. Click Deploy. Vercel will give you a `*.vercel.app` URL when done.
7. To add a custom domain: In Vercel project settings → Domains → Add domain. Follow Vercel's DNS instructions (recommended: use Vercel nameservers).

Replace images and links:
- Edit index.html (use GitHub web editor: click the file in GitHub → pencil icon → edit → commit). Replace image URLs or text where needed.

If you'd like, I can:
- Convert this bundle into a Next.js repo ready for Vercel (better SEO & scalability).
- Create the GitHub repo for you (if you grant access) or produce the ZIP with a single click (I already created it here).

