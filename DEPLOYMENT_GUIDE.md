# Mom's Chili Oil Website - Deployment Guide

## Files to Deploy
```
/MomChiliOil/
├── index.html                 (main website file)
├── images/
│   ├── gallery-1.jpg
│   ├── gallery-2.jpg
│   ├── gallery-3.jpg
│   ├── gallery-4.jpg
│   ├── gallery-5.jpg
│   └── gallery-6.jpg
├── moms-chili-oil-logo.png
└── chili-jar-icon.png
```

## Deployment Option: Netlify (Recommended)

### Step 1: Prepare Files
- ✅ All files are ready in `/MomChiliOil/` directory
- ✅ All images are optimized
- ✅ No database required (static site)

### Step 2: Create Netlify Account
1. Go to https://netlify.com
2. Click "Sign up"
3. Choose signup method (GitHub, Google, or email)

### Step 3: Deploy to Netlify
**Option A: Drag & Drop (Easiest)**
1. After login, go to Sites tab
2. Drag & drop entire `/MomChiliOil` folder
3. Wait for deployment to complete
4. Get live URL automatically

**Option B: Connect GitHub**
1. Push files to GitHub
2. Connect GitHub account to Netlify
3. Select repository
4. Netlify auto-deploys on every push

### Step 4: Connect Custom Domain
1. In Netlify Dashboard → Site Settings → Domain management
2. Add custom domain
3. Update DNS at domain registrar to point to Netlify
4. SSL certificate auto-generated (free)

## Alternative: GitHub Pages (Free, No Account Needed)
1. Create repo: `username.github.io`
2. Upload files
3. Site lives at `https://username.github.io`

## Performance Optimization
- ✅ Single HTML file (fast)
- ✅ All images optimized
- ✅ No external dependencies except Lucide Icons (CDN)
- ✅ Mobile responsive

## Monitoring
- Use Netlify Analytics (free tier available)
- Monitor site performance
- Check error logs if issues arise

---

**Estimated Time to Go Live: 10-15 minutes**
