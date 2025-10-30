BRANDSYNC LANDING – QUICK DEPLOY (NO CODE)
===========================================

This tiny folder gives you a working link on Vercel within minutes.
It provides a Shukran-branded landing page that auto-redirects to /demo.
Use it as a stable entry point: brandsync.vercel.app

FILES
-----
- index.html       Home page (auto-redirects to /demo after 2 seconds)
- styles.css       Minimal styling
- shukran-logo.svg Placeholder logo (replace with your real one any time)
- demo.html        Optional placeholder if your /demo route isn’t ready yet
- vercel.json      Ensures / loads index.html (drag-and-deploy friendly)

DEPLOY STEPS (NO TECH TERMS)
----------------------------
1) Go to https://vercel.com → Log in with Google or email.
2) Click **Add New… → Project** → **Deploy Web Project** (drag & drop).
3) Drag this whole folder in → Vercel builds it in ~10–20 seconds.
4) After it says **Ready**, click **Visit** — you’ll get a working link.
5) To use your custom subdomain (brandsync.vercel.app):
   - Project → Settings → Domains → Add Domain → type brandsync.vercel.app → Add.
   - If Vercel asks to transfer, confirm. Now the link is live.
6) When your real app is ready at /demo:
   - This landing will auto-redirect to it after 2 seconds.
   - If you prefer, remove the meta refresh line in index.html and keep the button only.

WHERE TO PUT YOUR VIDEO LINK
----------------------------
- In index.html, find “Watch 90‑sec Demo” and replace the link with your Loom/Drive URL.

SUPPORT
-------
If you still see “404”, make sure the project has **index.html** at the root,
and that the Domain is assigned to this project in Settings → Domains.
