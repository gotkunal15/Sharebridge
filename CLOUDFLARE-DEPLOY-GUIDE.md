# 🚀 Deploy ShareBridge to Cloudflare Pages

## Step-by-Step Setup Guide

### Step 1: Sign Up for Cloudflare Pages (2 minutes)

1. **Go to**: https://dash.cloudflare.com/sign-up
2. **Create account** with your email
3. **Verify email** (check your inbox)
4. **Log in** to Cloudflare dashboard

---

### Step 2: Connect GitHub (1 minute)

1. In Cloudflare dashboard, click **"Workers & Pages"** in the left sidebar
2. Click **"Create application"**
3. Select **"Pages"** tab
4. Click **"Connect to Git"**
5. Click **"Connect GitHub"**
6. Authorize Cloudflare to access your GitHub account
7. Select **"Only select repositories"**
8. Choose **"gotkunal15/Sharebridge"**
9. Click **"Install & Authorize"**

---

### Step 3: Configure Deployment (2 minutes)

1. **Select repository**: Choose `gotkunal15/Sharebridge`
2. **Project name**: `kunal-sharebridge` (use this exact name)
3. **Production branch**: `main`
4. **Build settings**:
   - Framework preset: **None**
   - Build command: (leave **empty**)
   - Build output directory: `/`
   - Root directory: `/`

5. Click **"Save and Deploy"**

---

### Step 4: Wait for Deployment (1-2 minutes)

Cloudflare will:
- Clone your repository
- Build and deploy your site
- Generate your URL: `sharebridge.pages.dev`

---

### Step 5: Get Your URL

Once deployed, you'll see:
```
✅ Success! Your site is live at:
https://kunal-sharebridge.pages.dev
```

---

## Important: Update Backend URL

After deployment, you need to update the frontend to use your Cloudflare domain for QR codes:

**In `index.html` and `sharebridge.html`, the FRONTEND_URL will need to be updated from:**
```javascript
const FRONTEND_URL = "https://gotkunal15.github.io/Sharebridge";
```

**To:**
```javascript
const FRONTEND_URL = "https://kunal-sharebridge.pages.dev";
```

I can help you update this once your Cloudflare deployment is complete.

---

## Configuration Files Created

I've created these files in your repository to help with deployment:

1. **`wrangler.toml`** - Cloudflare Pages configuration
2. **`.node-version`** - Specifies Node.js version 18
3. **This guide** - Step-by-step instructions

---

## After Deployment

### Commit and Push These Files

```bash
git add wrangler.toml .node-version CLOUDFLARE-DEPLOY-GUIDE.md
git commit -m "Add Cloudflare Pages configuration"
git push origin main
```

Cloudflare will automatically redeploy when you push changes!

---

## Custom Domain (Optional - Later)

Once you have your `.pages.dev` domain working, you can:
1. Get a free domain from EU.org or buy one
2. Add it in Cloudflare Pages settings
3. Cloudflare handles DNS and HTTPS automatically

---

## Troubleshooting

**If deployment fails:**
- Check that `index.html` exists in repository root
- Make sure the repository is public or Cloudflare has access
- Try redeploying from Cloudflare dashboard

**If the site loads but doesn't connect:**
- The backend at `sharebridge-server-rgbs.onrender.com` needs to be running
- Check browser console for connection errors
- May need to update CORS settings on Render

---

## Next Steps

1. **Follow the steps above** to deploy to Cloudflare Pages
2. **Let me know your new URL** (e.g., `sharebridge.pages.dev`)
3. **I'll update the configuration files** to use the new domain
4. **Test the deployment** together

---

## Benefits of Cloudflare Pages

✅ Free forever
✅ Automatic HTTPS
✅ Global CDN (fast worldwide)
✅ Unlimited bandwidth
✅ Auto-deploy on git push
✅ Free subdomain: `*.pages.dev`
✅ Support for custom domains

---

**Ready to deploy?** Follow the steps above and let me know when you've completed Step 2 (Connect GitHub)!
