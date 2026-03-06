# FACTS-H Responsible AI Decision Cockpit
**FACTS-H Lab · IIIT Kottayam**

---

## Deploy to Vercel in 5 minutes (free, shareable link)

### Step 1 — Get an Anthropic API Key
1. Go to https://console.anthropic.com
2. Sign in / sign up
3. Click **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-...`)

---

### Step 2 — Put this project on GitHub
1. Go to https://github.com/new → create a new **private** repository
2. Upload all the files from this folder to that repo
   - Easiest: drag-and-drop the files in the GitHub web UI

---

### Step 3 — Deploy on Vercel
1. Go to https://vercel.com → sign in with GitHub
2. Click **Add New → Project**
3. Select the GitHub repo you just created
4. Click **Deploy** (Vercel auto-detects Next.js — no config needed)

---

### Step 4 — Add your API key (critical!)
1. In Vercel, go to your project → **Settings → Environment Variables**
2. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (your key from Step 1)
3. Click **Save**
4. Go to **Deployments** → click the three dots on the latest → **Redeploy**

---

### Step 5 — Share!
Vercel gives you a URL like:
```
https://facts-h-rai-cockpit.vercel.app
```
Share this with anyone. They can upload any CSV and use the full tool — no login required.

---

## Local development (optional)
```bash
npm install
# Create a .env.local file:
echo "ANTHROPIC_API_KEY=sk-ant-your-key-here" > .env.local
npm run dev
# Open http://localhost:3000
```

---

## How it works
- Users upload a CSV → it's parsed **entirely in the browser** (never sent to any server)
- Column statistics are computed client-side
- When a user clicks an analysis button, a summary of the dataset (column names, types, stats, sample rows) is sent to `/api/claude`
- The Next.js API route adds the Anthropic API key server-side and streams the response back
- **No data is stored anywhere**

---

## Project structure
```
rai-cockpit/
├── pages/
│   ├── index.js          ← Main app UI
│   ├── _app.js           ← Next.js wrapper
│   └── api/
│       └── claude.js     ← Server-side API proxy (keeps key secure)
├── styles/
│   └── globals.css
├── package.json
└── README.md
```
