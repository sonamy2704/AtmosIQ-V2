# 🚀 AtmosIQ v2 — Deploy to Render (Free)

Render is the best fit for AtmosIQ because it:
- Supports Node.js + Socket.io (WebSockets) natively
- Has a generous free tier
- Needs zero server management

---

## Prerequisites

Before you start, get these two things:

### 1. OpenWeather API Key (Free)
1. Go to https://openweathermap.org/api
2. Sign up → go to **API Keys** tab
3. Copy your default key (or create a new one)
4. ⚠️ New keys take ~2 hours to activate

### 2. MongoDB Atlas URI (Free)
1. Go to https://www.mongodb.com/atlas
2. Sign up → create a **Free M0** cluster
3. Click **Connect** → **Drivers** → copy the connection string
4. Replace `<password>` with your DB user password
5. Your URI looks like:
   `mongodb+srv://youruser:yourpass@cluster0.xxxxx.mongodb.net/atmosiq`

---

## Step 1 — Push to GitHub

```bash
# Create a new repo on github.com, then:
cd atmosiq-enhanced
git init
git add .
git commit -m "AtmosIQ v2 - initial deploy"
git remote add origin https://github.com/YOUR_USERNAME/atmosiq.git
git push -u origin main
```

---

## Step 2 — Deploy on Render

1. Go to **https://render.com** and sign up (free)
2. Click **New +** → **Web Service**
3. Connect your GitHub account → select your `atmosiq` repo
4. Fill in the settings:

| Setting | Value |
|---|---|
| **Name** | `atmosiq-v2` |
| **Root Directory** | `backend` |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `node server.js` |
| **Instance Type** | Free |

---

## Step 3 — Add Environment Variables

In the Render dashboard, scroll to **Environment Variables** and add:

| Key | Value |
|---|---|
| `NODE_ENV` | `production` |
| `PORT` | `10000` |
| `OPENWEATHER_API_KEY` | *(your key from Step 0)* |
| `MONGODB_URI` | *(your Atlas URI from Step 0)* |
| `SESSION_SECRET` | *(any long random string, e.g. `atmosiq-prod-secret-xyz123`)* |
| `JWT_SECRET` | *(another long random string)* |
| `BASE_URL` | *(leave blank for now — fill after first deploy)* |
| `FRONTEND_URL` | *(leave blank for now — fill after first deploy)* |

> **Tip**: For SESSION_SECRET and JWT_SECRET, use https://generate-secret.vercel.app/64

---

## Step 4 — Deploy!

1. Click **Create Web Service**
2. Render will install dependencies and start the server (~2-3 minutes)
3. You'll get a URL like: `https://atmosiq-v2.onrender.com`

---

## Step 5 — Set BASE_URL & FRONTEND_URL

Once deployed:
1. Copy your Render URL (e.g. `https://atmosiq-v2.onrender.com`)
2. Go to **Environment** → update these two variables:
   - `BASE_URL` = `https://atmosiq-v2.onrender.com`
   - `FRONTEND_URL` = `https://atmosiq-v2.onrender.com`
3. Render will auto-redeploy

---

## ✅ Done!

Your app is live at `https://atmosiq-v2.onrender.com`

---

## 🔧 Troubleshooting

**App won't start**
→ Check the Render logs tab for errors
→ Most common: missing `OPENWEATHER_API_KEY`

**"Weather data unavailable"**
→ OpenWeather keys take up to 2 hours to activate after signup

**MongoDB errors in logs**
→ App still works without MongoDB (uses in-memory mode)
→ Check your Atlas URI has the password substituted correctly
→ Ensure Atlas network access allows `0.0.0.0/0`

**Free tier goes to sleep**
→ Render free services sleep after 15 min of inactivity
→ First request after sleep takes ~30 seconds (cold start)
→ Upgrade to Starter ($7/month) for always-on

**Socket.io not working**
→ Render free tier supports WebSockets — should work automatically
→ Check browser console for connection errors

---

## Optional: Google / GitHub OAuth

After deploying, to enable social login:

**Google OAuth:**
1. Go to https://console.cloud.google.com
2. Create a project → APIs & Services → Credentials → OAuth 2.0 Client
3. Authorized redirect URI: `https://atmosiq-v2.onrender.com/auth/google/callback`
4. Add `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to Render env vars

**GitHub OAuth:**
1. Go to https://github.com/settings/developers → New OAuth App
2. Callback URL: `https://atmosiq-v2.onrender.com/auth/github/callback`
3. Add `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` to Render env vars
