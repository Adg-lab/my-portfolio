# Deployment Guide

Get your portfolio live in minutes!

## 🚀 Quick Deploy Options

### Option 1: GitHub Pages (FREE & RECOMMENDED)

#### Setup Steps:
1. **Create GitHub Repository**
   - Go to [github.com/new](https://github.com/new)
   - Repository name: `portfolio` (or any name)
   - Make it **Public**
   - Click "Create Repository"

2. **Upload Files**
   ```bash
   cd "my portfolio"
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "GitHub Pages"
   - Select Branch: `main`
   - Folder: `/ (root)`
   - Save

4. **Access Your Site**
   - Your site: `https://YOUR-USERNAME.github.io/portfolio`
   - Or custom domain (optional, see below)

#### Custom Domain (Optional)
1. Buy domain from [Namecheap](https://namecheap.com) or [Google Domains](https://domains.google)
2. Update DNS records to point to GitHub Pages
3. Add domain in repository Settings → GitHub Pages → Custom domain
4. Your site: `https://yourdomain.com`

---

### Option 2: Netlify (EASIEST - Drag & Drop)

#### Setup Steps:
1. **Visit Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Sign up with GitHub account

2. **Deploy Folder**
   - Option A: Drag & drop `"my portfolio"` folder onto Netlify
   - Option B: Connect GitHub repo

3. **Auto-Generated URL**
   - Netlify creates: `https://your-site-12345.netlify.app`

4. **Custom Domain (Optional)**
   - Domain settings → Add custom domain
   - Update DNS with registrar

**Pros:** Simple, automatic deploys, free SSL

---

### Option 3: Vercel (Fast & Modern)

#### Setup Steps:
1. **Visit Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up with GitHub

2. **Import Project**
   - Click "New Project"
   - Select your GitHub repository
   - Configure settings
   - Deploy

3. **Get URL**
   - Auto-deployed to `https://your-project-name.vercel.app`

---

## 🔄 Continuous Deployment

### Automatic Updates with GitHub Pages

After first setup, just push changes:
```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

Site updates automatically within minutes!

---

## 🌐 Domain Setup Guide

### Buy a Domain
- [Namecheap](https://namecheap.com) - $8.88/year
- [Google Domains](https://domains.google) - $12/year
- [GoDaddy](https://godaddy.com) - Variable

### Connect to GitHub Pages

1. **Get GitHub Pages IP Address**
   - GitHub Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

2. **Update DNS Records** (varies by registrar)
   - A records: Point to GitHub IP addresses
   - CNAME record: Point to `YOUR-USERNAME.github.io`

3. **Add to Repository**
   - Create file: `CNAME` (no extension)
   - Content: `yourdomain.com`
   - Commit and push

4. **Enable HTTPS**
   - Repository Settings → GitHub Pages
   - Check "Enforce HTTPS" (auto after ~60 minutes)

---

## 📊 Post-Deploy Checklist

- [ ] Site loads correctly
- [ ] All pages responsive
- [ ] All links work
- [ ] Contact methods functional
- [ ] Social icons clickable
- [ ] No console errors (F12 → Console)
- [ ] Mobile view tested
- [ ] Desktop view tested

---

## 🔍 SEO Optimization (Optional)

Add meta tags to improve search rankings:

In `head` section of `index.html`:
```html
<meta name="description" content="Portfolio of Tobiloba - CS Student, System Designer & Project Manager">
<meta name="keywords" content="system design, project management, web development, cs student">
<meta name="author" content="Tobiloba Adegbola">
<meta property="og:title" content="Tobiloba - System Designer & PM">
<meta property="og:description" content="Showcasing my skills in system design and project management">
<meta property="og:image" content="https://your-domain.com/your-photo.jpg">
```

Submit to search engines:
- [Google Search Console](https://search.google.com/search-console)
- [Bing Webmaster Tools](https://www.bing.com/webmasters)

---

## 🛡️ Security Best Practices

- ✅ Enable HTTPS (free with GitHub Pages/Netlify)
- ✅ Use environment-specific configs for secrets
- ✅ Don't commit API keys
- ✅ Regularly update dependencies
- ✅ Monitor for broken links

---

## 🚨 Troubleshooting

### Site not showing after deployment?
1. Wait 5-10 minutes for GitHub Pages to process
2. Clear browser cache (Ctrl+Shift+Delete)
3. Check "Enforce HTTPS" setting
4. Verify branch is set correctly in Settings

### Custom domain not working?
1. Wait 24-48 hours for DNS propagation
2. Verify DNS records using [DNS Checker](https://dnschecker.org)
3. Check `CNAME` file exists in repository
4. Ensure domain is added in repository Settings

### Pages showing 404?
1. Check file names match exactly (case-sensitive)
2. Verify `index.html` is in root folder
3. Check branch and folder settings in GitHub Pages

---

## 📞 Support & Resources

- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [Netlify Docs](https://docs.netlify.com)
- [Vercel Docs](https://vercel.com/docs)
- [DNS Propagation Checker](https://www.whatsmydns.net)

---

**Now go live and share your portfolio! 🎉**
