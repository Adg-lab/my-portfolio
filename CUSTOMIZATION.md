# Portfolio Customization Guide

## Quick Start Checklist

Before deploying, make these updates:

### ✅ Critical Updates (MUST DO)
- [ ] Replace `https://linkedin.com/in/your-linkedin` with your actual LinkedIn URL
- [ ] Replace `your.email@example.com` with your real email
- [ ] Verify Twitter handle `@MrAdegbola` is correct or update it
- [ ] Update GitHub username if different from `MrAdegbola`

### 🎨 Personalization (Recommended)

#### Colors
Edit the CSS variables in `styles.css` (lines 15-22):

| Variable | Default | Use Case |
|----------|---------|----------|
| `--primary-color` | `#00ff00` | Main accent (green) |
| `--accent` | `#ff3333` | Secondary accent (red) |
| `--text-dark` | `#1a1a1a` | Primary text |
| `--text-light` | `#f5f5f5` | Light text |

**Suggested Color Schemes:**
- **Professional Blue**: Primary: `#0066cc`, Accent: `#ff6b6b`
- **Modern Purple**: Primary: `#7c3aed`, Accent: `#ec4899`
- **Tech Green**: Primary: `#10b981`, Accent: `#f59e0b` (current style)

#### Hero Section Gradient
Edit line 120 in `styles.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

Try these alternatives:
- Ocean: `linear-gradient(135deg, #667eea 0%, #64b5f6 100%)`
- Sunset: `linear-gradient(135deg, #f093fb 0%, #f5576c 100%)`
- Forest: `linear-gradient(135deg, #134e5e 0%, #71b280 100%)`

### 📝 Content Updates

#### About Cards
Find and modify your learning focus (lines 95-110 in `index.html`):
- Edit learning topics
- Update current projects
- Add new exploration areas
- Refine your interests

#### Tech Stack
Add/remove technologies (lines 130-165):
```html
<div class="tech-item">
    <i class="fab fa-python"></i>
    <h3>Your Tech</h3>
    <p>Description</p>
</div>
```

[Find Font Awesome icons here](https://fontawesome.com/icons)

#### Projects
Customize project cards (lines 180-220):
- Add real project links
- Include technology used
- Add GitHub repo links
- Include live demo links

### 🔐 Privacy & Security

- [ ] Never commit API keys or secrets
- [ ] Review all URLs before deployment
- [ ] Test all links work correctly
- [ ] Check contact form (if added)

### 🚀 Deployment

#### Option 1: GitHub Pages (Recommended)
```bash
# 1. Create repository: <your-username>.github.io
# 2. Push files to repository
# 3. Site goes live automatically
```

#### Option 2: Netlify (Drag & Drop)
1. Visit [netlify.com](https://netlify.com)
2. Drag folder onto Netlify
3. Custom domain setup (optional)

#### Option 3: GitHub Pages (Project)
```bash
# 1. Create repository: portfolio
# 2. Enable GitHub Pages in settings
# 3. Site at: github.com/username/portfolio
```

### 📊 Analytics (Optional)

Add Google Analytics to track visitors:

1. Get tracking code from [google.com/analytics](https://analytics.google.com)
2. Add before `</head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

### 🎯 Advanced Customizations

#### Dark Mode
Toggle dark mode by modifying CSS variables dynamically (add to `script.js`):
```javascript
const darkModeToggle = () => {
    document.documentElement.style.setProperty('--primary-color', '#00ff00');
};
```

#### Add Smooth Page Transitions
Already included! Animations trigger on scroll.

#### Add Blog Section
Add new section in `index.html`:
```html
<section id="blog" class="blog">
    <div class="container">
        <h2 class="section-title">Latest Articles</h2>
        <!-- Add blog posts here -->
    </div>
</section>
```

### 🧪 Testing Checklist

- [ ] All links work (internal and external)
- [ ] Mobile responsive (test at 320px, 768px, 1200px)
- [ ] Images load correctly
- [ ] Navigation highlights current section
- [ ] Hover effects work smoothly
- [ ] All social icons display correctly
- [ ] Contact methods are current

### 🆘 Troubleshooting

**Styles not applying?**
- Clear browser cache (Ctrl+Shift+Delete)
- Check CSS file path in HTML
- Restart live server

**Images not showing?**
- Use relative paths: `./images/photo.jpg`
- Ensure files are in project folder
- Check file names for typos

**Slow performance?**
- Compress images (use TinyPNG)
- Minify CSS/JS for production
- Use CDN for Font Awesome

### 📈 Maintenance Tips

- Update projects quarterly
- Keep GitHub activity current
- Review links monthly
- Add new skills as you learn
- Ask for feedback from peers

---

**Last Updated:** March 2024
**Version:** 1.0
