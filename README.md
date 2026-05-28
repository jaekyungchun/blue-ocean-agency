# Blue Ocean Agency — Website

A single-page React site for Blue Ocean Agency (B.O.A), a Yangon-based logistics company.
Built with React + Vite. Eight sections (Home, Philosophy, Logistics, Customs, Overseas
Networks, Myanmar, Tour, Contact), animated hero slideshow, live shipment-tracker demo,
animated world map, and a working contact form.

---

## 1. Run it on your computer

You need **Node.js 18+** installed (https://nodejs.org — get the "LTS" version).

Open a terminal in this folder, then:

```bash
npm install      # downloads dependencies (one time, ~30 sec)
npm run dev      # starts a local preview
```

It will print a link like `http://localhost:5173` — open it in your browser.
Click through every page, check the photos load and the map looks right.
Press `Ctrl + C` in the terminal to stop.

---

## 2. Turn on the contact form (Formspree — free)

Right now the form shows a success message but doesn't email anyone until you connect Formspree.

1. Go to https://formspree.io and sign up (free).
2. Create a new form. Set the destination email to where you want messages to land
   (e.g. info@myanmarblueocean.com).
3. Formspree gives you an endpoint like `https://formspree.io/f/abcdwxyz`.
   The ID is the last part — `abcdwxyz`.
4. In this project, copy `.env.example` to a new file named `.env` and put the ID in:

   ```
   VITE_FORMSPREE_ID=abcdwxyz
   ```

5. Restart `npm run dev`. The form now sends real emails.
   (On Netlify/Vercel, add the same `VITE_FORMSPREE_ID` as an Environment Variable in the dashboard.)

If you skip this step the site still works — the form just shows success without sending.

---

## 3. Build the production version

```bash
npm run build
```

This creates a **`dist/`** folder — that's the finished website (plain HTML/CSS/JS).

To preview the built version locally:

```bash
npm run preview
```

---

## 4. Publish it (pick one)

### Option A — Netlify drag-and-drop (easiest)
1. Run `npm run build`.
2. Go to https://app.netlify.com/drop
3. Drag the **`dist`** folder onto the page.
4. You get a live URL instantly (e.g. `blue-ocean-agency.netlify.app`).
   - To set the Formspree variable here: Site settings → Environment variables → add `VITE_FORMSPREE_ID`, then redeploy.

### Option B — Netlify or Vercel via GitHub (auto-deploys on every change)
1. Push this folder to a GitHub repo.
2. On Netlify or Vercel, "Import from GitHub" and select the repo.
3. Build command: `npm run build`  ·  Publish/output directory: `dist`
4. Add the `VITE_FORMSPREE_ID` environment variable in the dashboard.
5. Every time you push to GitHub, the site rebuilds automatically.

---

## 5. Custom domain (optional)

In Netlify or Vercel: Domain settings → add your domain (e.g. `myanmarblueocean.com`)
and follow the DNS instructions they give you (point the domain at their servers).
HTTPS is automatic and free.

---

## Things still using placeholder content (swap before going fully public)

- **Stats** on the home page (23+ years, 40+ countries, etc.) — confirm real figures.
- **Testimonials** — three are placeholders; replace with real client quotes.
- **Shipment tracker** — it's a visual demo, not connected to a real tracking system.
- **Photos** — currently the AI-branded B.O.A vehicle images; swap for real company photos when available.

To edit text, open `src/App.jsx` and search for the data arrays near the top
(`SERVICES`, `STATS`, `TESTI`, `TIMELINE`, `PHONES`, `ADDR1`, `ADDR2`, etc.).
