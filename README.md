# Problem Gambling Advocates — Website

A 4-page static HTML site (Home, About, Services, Contact) styled with a calm, professional aesthetic. No build step, no frameworks — just open `index.html` in a browser.

---

## 1. Files in this project

```
/
├── index.html        Home page (hero, dual paths, full service menu, CTA)
├── about.html        Mission, founder bio (Jeff Gasior), approach, proof points
├── services.html     Six full services in detail
├── contact.html      Contact form + Calendly embed
├── styles.css        Shared stylesheet
├── logo.svg          Placeholder logo (community ring + peer figures)
├── headshot.jpg      ← YOU ADD THIS: founder photo for the About page
└── README.md         This file
```

### Founder headshot

Save the headshot photo you shared as **`headshot.jpg`** in the same folder as the HTML files. The About page references `headshot.jpg` directly; if the file is missing, the page hides the photo gracefully and shows the bio without it.

If your photo is a PNG or different filename, either rename it or update the `<img src="headshot.jpg">` references in `about.html`.

---

## 2. Before you publish — replace these placeholders

Open each HTML file and find/replace the values below. They appear in multiple files, so use your editor's "Find in Files" (or VS Code's Cmd/Ctrl + Shift + F).

| Placeholder | Replace with | Found in |
|---|---|---|
| `(555) 123-4567` | Your real phone number (display format) | All 4 HTML files + footer |
| `+15551234567` | Your phone in tel-link format (no spaces, with country code) | All 4 HTML files |
| `hello@problemgamblingadvocates.org` | Your real email address | All 4 HTML files |
| `your-calendly-username/intro` | Your Calendly link slug (e.g. `jeff/intro-call`) | `contact.html` (2 places) |
| `YOUR_FORM_ID` | Your Formspree form ID (see Section 4) | `contact.html` |

Then review the copy itself — the mission statement, services descriptions, and "Hours" line are all editable plain text.

---

## 3. Logo

`logo.svg` is a placeholder concept: a soft-blue circle (community), three figures (peer support), an upward arrow (recovery), and a connecting arc beneath. When you have a real logo, simply replace `logo.svg` with your own file (keep the filename, or update the references in each HTML `<img src="logo.svg">` and `<link rel="icon">`).

---

## 4. Contact form: activate Formspree (5 minutes)

The form in `contact.html` is wired up but inactive until you connect a backend. Easiest free option:

1. Go to **https://formspree.io** and create a free account.
2. Create a new form. Formspree gives you a form ID like `xyzabcde`.
3. In `contact.html`, find:
   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
   Replace `YOUR_FORM_ID` with your real ID.
4. Submit a test from your live site to confirm emails arrive.

Alternatives that work the same way: Netlify Forms, Web3Forms, Basin.

---

## 5. Calendly embed

1. In Calendly, create a 20-minute "Intro Consultation" event type.
2. Copy your event link (e.g. `https://calendly.com/jeff-pga/intro`).
3. In `contact.html`, replace **both** instances of `your-calendly-username/intro` with your real slug (`jeff-pga/intro`).

---

## 6. Push to GitHub

**One-time setup** (skip if you already have a GitHub account & Git installed):
- Create a GitHub account at https://github.com
- Install Git: https://git-scm.com/downloads
- Install GitHub Desktop (easier than command line): https://desktop.github.com

### Option A — GitHub Desktop (no terminal needed)

1. Open GitHub Desktop → **File → New Repository**.
2. Name it `problem-gambling-advocates` (or anything you want).
3. Choose a local folder on your computer, click **Create Repository**.
4. Copy all files from this project into that folder.
5. Back in GitHub Desktop, you'll see the new files listed → write a commit message like "Initial site" → click **Commit to main**.
6. Click **Publish repository** at the top. Uncheck "Keep this code private" so GitHub Pages works on the free tier.

### Option B — Command line

```bash
cd /path/to/your/website-files
git init
git add .
git commit -m "Initial site"
git branch -M main
# Create an empty repo at github.com/YOUR_USERNAME/problem-gambling-advocates first, then:
git remote add origin https://github.com/YOUR_USERNAME/problem-gambling-advocates.git
git push -u origin main
```

---

## 7. Enable GitHub Pages

On github.com, open your repo:

1. **Settings** (top tab) → **Pages** (left sidebar).
2. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → click **Save**.
3. Wait 1–2 minutes. GitHub will show a green checkmark and a URL like:
   ```
   https://YOUR_USERNAME.github.io/problem-gambling-advocates/
   ```
4. Open it — your site is live.

---

## 8. Connect your GoDaddy domain

You'll do this in two places: GitHub (tell it your domain) and GoDaddy (point DNS at GitHub).

### Step 1 — On GitHub

1. **Settings → Pages**.
2. In the **Custom domain** field, type your domain (e.g. `problemgamblingadvocates.org`) → click **Save**.
3. GitHub will create a `CNAME` file in your repo automatically.
4. Leave the "Enforce HTTPS" checkbox alone for now — you'll enable it after DNS propagates.

### Step 2 — In GoDaddy

Log into GoDaddy → **My Products → Domains → DNS** for your domain.

**Delete any existing A records or CNAME records** that point to GoDaddy's parking page (rows with names `@` or `www`).

Then add the following records:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | @ | `185.199.108.153` | 600 |
| A | @ | `185.199.109.153` | 600 |
| A | @ | `185.199.110.153` | 600 |
| A | @ | `185.199.111.153` | 600 |
| CNAME | www | `YOUR_USERNAME.github.io` | 600 |

(The four A records are GitHub Pages' IPs. The CNAME makes `www.yourdomain.com` work too. Replace `YOUR_USERNAME` with your actual GitHub username — note the trailing `.github.io`, no repo name.)

Click **Save**.

### Step 3 — Wait, then enable HTTPS

- DNS changes can take 10 minutes to a few hours to propagate.
- Once your domain loads the site (try it in an incognito window), go back to **GitHub → Settings → Pages** and check **Enforce HTTPS**. GitHub provisions a free SSL certificate automatically.

You're live at your custom domain.

---

## 9. Making updates later

Edit the HTML files locally, commit & push (or "Commit to main" + "Push origin" in GitHub Desktop). GitHub Pages re-deploys automatically within a minute.

---

## 10. Things you might want to add later

- **Real photos** — replace the icon-only feel with photos of your team or program work. Add to a `/images/` folder and reference in HTML.
- **Crisis banner** — uncomment the `<div class="crisis-banner">` block at the top of `index.html` if you want a visible helpline number on every page.
- **Analytics** — add a Plausible or Google Analytics snippet inside `<head>` of each page.
- **More pages** — Resources, FAQ, Team bios all use the same header/footer pattern; copy `about.html` as a starting template.
- **Blog** — for written content, consider adding it to GitHub Pages via a Jekyll setup, or use a service like Beehiiv/Substack with a link from the nav.

---

If anything breaks during setup, the most common issues are:
- DNS not propagated yet (wait longer, try an incognito window).
- `YOUR_USERNAME.github.io` typo in the CNAME (must include `.github.io`).
- Forgetting to delete the GoDaddy default A records before adding the new ones.
