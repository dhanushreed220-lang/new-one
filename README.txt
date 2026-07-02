CLARITAS RCM — WEBSITE PACKAGE
================================

WHAT'S INSIDE
- index.html   → the entire website (HTML + CSS + JS in one file, no build step)

HOW TO USE IT
1. Double-click index.html to preview it in any browser right now.
2. No dependencies to install, no build step, no package.json needed.
   It loads Google Fonts (Fraunces, IBM Plex Sans, IBM Plex Mono) from the
   web — layout still works offline, just with a system-font fallback.

DEPLOY ON GITHUB (repo) + VERCEL (hosting) — fastest path
1. Create a new GitHub repo, e.g. "claritas-rcm-website".
2. Upload all files in this zip to the repo root:
   index.html, vercel.json, .gitignore, README.txt
   (git commands: git init && git add . && git commit -m "site" &&
   git remote add origin <your-repo-url> && git push -u origin main)
3. Go to vercel.com → "Add New Project" → Import that GitHub repo.
4. Vercel auto-detects it as a static site (the included vercel.json
   forces zero build step) → click Deploy. Live in under a minute,
   no build errors possible since nothing needs compiling.
5. Every future push to the repo auto-redeploys.

ALTERNATE: GitHub Pages only (no Vercel)
- Repo → Settings → Pages → Deploy from branch → main → / (root) → Save.
  Live at https://<username>.github.io/<repo-name>/

I validated this build before packaging:
- HTML tag structure: balanced, zero mismatches
- JavaScript: passed a syntax check
- All in-page nav links (#services, #compliance, etc.): all resolve,
  zero dead links
- Only external calls are to Google Fonts — no other network
  dependency, so nothing to break on deploy

WHAT TO CUSTOMIZE BEFORE GOING LIVE
- Company name "Claritas RCM" → replace with your real business name
  (search-replace it across the file — it appears in the nav, hero,
  footer and page title).
- Contact section → real email, phone number and office address
  (currently placeholders: hello@claritasrcm.com / +1 (000) 000-0000).
- The contact form is front-end only (no backend yet) — it shows a
  "message received" confirmation but doesn't actually send email.
  Wire it to Formspree, Netlify Forms, or your own backend endpoint
  when ready.

STRUCTURE OF THE PAGE (in order)
1. Hero — headline + animated 8-stage revenue cycle diagram
2. Trust bar — compliance badges
3. Services — the 8 RCM stages
4. Compliance & legal — BAA, NDA, SOPs, DPDP/HIPAA
5. Security infrastructure — VPN, CCTV, RBAC, encrypted storage
6. Technology stack — billing, CRM, security, hardware
7. Team — staffing structure (core + advanced roles)
8. Pricing models — per-claim / % of collections / per-hour / hybrid
9. Who we serve — clinic types
10. Metrics — KPI tracking callouts
11. Daily operations — trackers and logs
12. Call-to-action band
13. Contact form + details
14. Footer

Design: light, clinical navy/teal palette with an amber accent,
Fraunces display serif + IBM Plex Sans/Mono for a precise, data-driven
healthcare-billing feel. Fully responsive (desktop → mobile), keyboard
focus states included, and respects reduced-motion settings.
