# GSM Utility — MA Water & Sewer Certificate Library

Public document portal for Greystar Massachusetts utility compliance certificates.

---

## 🚀 One-Time Setup (~15 minutes)

### Step 1 — Create a GitHub account
1. Go to [github.com](https://github.com) and click **Sign up**
2. Use a company email (e.g. yourname@greystar.com)
3. Choose the **Free** plan

### Step 2 — Create your repository
1. Click the **+** icon (top right) → **New repository**
2. Name it: `gsmautility`
3. Set to **Public**
4. Click **Create repository**

### Step 3 — Upload the website files
1. In your new repo, click **uploading an existing file**
2. Drag and drop the entire `gsmautility` folder contents
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages (free hosting)
1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under "Source" select **Deploy from a branch**
3. Branch: `main` / Folder: `/ (root)`
4. Click **Save**
5. Your site will be live at: `https://YOUR-USERNAME.github.io/gsmautility`

### Step 5 — Register your domain on Namecheap
1. Go to [namecheap.com](https://namecheap.com)
2. Search for `gsmautility.com` (or similar)
3. Purchase (~$8–12/year)

### Step 6 — Connect your custom domain
1. In Namecheap → **Manage** your domain → **Advanced DNS**
2. Add these 4 "A Record" entries:
   ```
   Host: @    Value: 185.199.108.153
   Host: @    Value: 185.199.109.153
   Host: @    Value: 185.199.110.153
   Host: @    Value: 185.199.111.153
   ```
3. Add 1 "CNAME Record":
   ```
   Host: www    Value: YOUR-USERNAME.github.io
   ```
4. In GitHub → repo Settings → Pages → enter `gsmautility.com` under "Custom domain"
5. Check **Enforce HTTPS** ✓
6. Wait 10–30 minutes for DNS to propagate — your site is now live at `gsmautility.com`

---

## 📄 Monthly Update Process (5 minutes)

### Adding or replacing a certificate PDF

1. Go to [github.com](https://github.com) and open your `gsmautility` repo
2. Navigate to the correct folder:
   - Water certificates → click `docs` → click `water`
   - Sewer certificates → click `docs` → click `sewer`
3. Click **Add file** → **Upload files**
4. Drag your PDF in (name it clearly, e.g. `avalon-prudential-water.pdf`)
5. Click **Commit changes**

### Updating the website card list

When you add a new property (first time only):

1. Open `index.html` in your repo (click the file, then the ✏️ pencil icon)
2. Find the section labeled `ADMIN EDIT THIS SECTION ONLY`
3. Copy an existing entry and update the fields:
   ```javascript
   {
     name:    "Your Property Name",
     address: "123 Main St, Boston, MA",
     file:    "docs/water/your-property-water.pdf",
     date:    "June 2025",
     type:    "water"
   },
   ```
4. Click **Commit changes** — site updates in ~60 seconds

---

## 📁 Folder Structure

```
gsmautility/
├── index.html          ← The website (edit document list here)
├── README.md           ← This guide
└── docs/
    ├── water/          ← Upload water certificate PDFs here
    └── sewer/          ← Upload sewer certificate PDFs here
```

---

## ❓ FAQ

**How long until changes appear on the site?**
Usually under 60 seconds after you commit.

**Can I delete old PDFs?**
Yes — navigate to the file in GitHub, click it, then click the trash icon.

**What if I forget how to do something?**
Re-read this README or contact whoever helped you set this up.
