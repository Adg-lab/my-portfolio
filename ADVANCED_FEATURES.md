# Optional Advanced Features

This file contains code snippets for advanced features you might want to add to your portfolio.

## 1. Dark Mode Toggle

### Add to HTML (in navbar):
```html
<button id="dark-mode-toggle" class="theme-toggle">
    <i class="fas fa-moon"></i>
</button>
```

### Add to CSS (styles.css):
```css
:root.dark-mode {
    --text-dark: #f5f5f5;
    --text-light: #1a1a1a;
    --card-bg: #1e1e1e;
    --primary-color: #00ff00;
}

.theme-toggle {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 1.5rem;
    color: var(--text-dark);
    transition: color 0.3s;
}

.theme-toggle:hover {
    color: var(--primary-color);
}
```

### Add to JavaScript (script.js):
```javascript
const darkModeToggle = document.getElementById('dark-mode-toggle');

darkModeToggle.addEventListener('click', () => {
    document.documentElement.classList.toggle('dark-mode');
    const isDark = document.documentElement.classList.contains('dark-mode');
    localStorage.setItem('darkMode', isDark);
});

// Load dark mode preference
if (localStorage.getItem('darkMode') === 'true') {
    document.documentElement.classList.add('dark-mode');
}
```

---

## 2. Contact Form

### Add to HTML (in connect section):
```html
<form id="contact-form" class="contact-form">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea placeholder="Your Message" rows="5" required></textarea>
    <button type="submit" class="cta-button">Send Message</button>
</form>
```

### Add to CSS:
```css
.contact-form {
    max-width: 500px;
    margin: 2rem auto;
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.contact-form input,
.contact-form textarea {
    padding: 12px;
    border: 2px solid var(--border-color);
    border-radius: 5px;
    font-family: inherit;
    font-size: 1rem;
    transition: border-color 0.3s;
}

.contact-form input:focus,
.contact-form textarea:focus {
    outline: none;
    border-color: var(--primary-color);
}
```

### Using Formspree (Free - No coding required):
1. Visit [formspree.io](https://formspree.io)
2. Create account and form
3. Replace form action:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- inputs here -->
</form>
```

---

## 3. Search Functionality

### Add to HTML:
```html
<div class="search-bar">
    <input type="text" id="search-input" placeholder="Search skills...">
</div>
```

### Add to JavaScript:
```javascript
const searchInput = document.getElementById('search-input');
const techItems = document.querySelectorAll('.tech-item');

searchInput.addEventListener('keyup', (e) => {
    const searchTerm = e.target.value.toLowerCase();
    
    techItems.forEach(item => {
        const text = item.textContent.toLowerCase();
        item.style.display = text.includes(searchTerm) ? 'block' : 'none';
    });
});
```

---

## 4. Blog Section

### Add to HTML (after projects):
```html
<section id="blog" class="blog">
    <div class="container">
        <h2 class="section-title">Latest Articles</h2>
        <div class="blog-grid">
            <article class="blog-card">
                <span class="blog-date">March 15, 2024</span>
                <h3>Understanding System Design Patterns</h3>
                <p>Deep dive into common system design patterns and when to use them...</p>
                <a href="#" class="read-more">Read More →</a>
            </article>
            <!-- More blogs -->
        </div>
    </div>
</section>
```

### Add to CSS:
```css
.blog {
    padding: 80px 20px;
    background-color: var(--card-bg);
}

.blog-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.blog-card {
    background: white;
    padding: 2rem;
    border-radius: 8px;
    box-shadow: var(--shadow);
    transition: all 0.3s;
}

.blog-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg);
}

.blog-date {
    color: var(--primary-color);
    font-size: 0.9rem;
    font-weight: 600;
}

.read-more {
    display: inline-block;
    margin-top: 1rem;
    color: var(--primary-color);
    text-decoration: none;
    font-weight: 600;
    transition: transform 0.3s;
}

.read-more:hover {
    transform: translateX(5px);
}
```

---

## 5. Timeline (Experience/Education)

### Add to HTML:
```html
<section id="timeline" class="timeline">
    <div class="container">
        <h2 class="section-title">My Journey</h2>
        <div class="timeline-items">
            <div class="timeline-item">
                <div class="timeline-date">2024</div>
                <div class="timeline-content">
                    <h3>Tech Lead - Project X</h3>
                    <p>Led team of 5 developers in building restaurant ordering system</p>
                </div>
            </div>
            <!-- More items -->
        </div>
    </div>
</section>
```

### Add to CSS:
```css
.timeline {
    padding: 80px 20px;
    background-color: var(--card-bg);
}

.timeline-items {
    max-width: 600px;
    margin: 0 auto;
    position: relative;
}

.timeline-items::before {
    content: '';
    position: absolute;
    left: 30px;
    top: 0;
    bottom: 0;
    width: 2px;
    background: var(--primary-color);
}

.timeline-item {
    margin-bottom: 2rem;
    padding-left: 100px;
    position: relative;
}

.timeline-date {
    position: absolute;
    left: 0;
    top: 0;
    background: var(--primary-color);
    color: var(--text-dark);
    width: 60px;
    height: 60px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
}

.timeline-content {
    background: white;
    padding: 1.5rem;
    border-radius: 8px;
    box-shadow: var(--shadow);
}
```

---

## 6. Scroll Progress Bar

### Add to HTML (in body, at top):
```html
<div id="progress-bar"></div>
```

### Add to CSS:
```css
#progress-bar {
    position: fixed;
    top: 70px;
    left: 0;
    height: 4px;
    background: linear-gradient(90deg, var(--primary-color), var(--accent));
    z-index: 999;
    transition: width 0.2s;
}
```

### Add to JavaScript:
```javascript
window.addEventListener('scroll', () => {
    const scrollPercent = (window.scrollY / (document.documentElement.scrollHeight - window.innerHeight)) * 100;
    document.getElementById('progress-bar').style.width = scrollPercent + '%';
});
```

---

## 7. Testimonials Section

### Add to HTML:
```html
<section id="testimonials" class="testimonials">
    <div class="container">
        <h2 class="section-title">What Others Say</h2>
        <div class="testimonials-grid">
            <div class="testimonial-card">
                <p>"Tobiloba's system design skills are exceptional..."</p>
                <h4>John Doe</h4>
                <p class="role">Senior Developer</p>
            </div>
            <!-- More testimonials -->
        </div>
    </div>
</section>
```

### Add to CSS:
```css
.testimonials {
    padding: 80px 20px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
}

.testimonials-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.testimonial-card {
    background: rgba(255, 255, 255, 0.1);
    padding: 2rem;
    border-radius: 8px;
    border-left: 4px solid var(--primary-color);
}

.testimonial-card p:first-child {
    font-style: italic;
    margin-bottom: 1rem;
}

.testimonial-card h4 {
    margin-top: 1rem;
    font-weight: 600;
}

.role {
    font-size: 0.9rem;
    opacity: 0.9;
    margin-top: 0.3rem !important;
}
```

---

## 8. PDF Resume Download

### Add to HTML (in connect section):
```html
<a href="resume.pdf" download class="cta-button">
    <i class="fas fa-download"></i> Download Resume
</a>
```

Steps:
1. Convert resume to PDF
2. Place `resume.pdf` in project folder
3. Add link to HTML

---

## 9. Analytics Tracking

### Add Google Analytics:
```html
<!-- In <head> section -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Steps:
1. Visit [google.com/analytics](https://analytics.google.com)
2. Create new property
3. Get Measurement ID
4. Replace `GA_MEASUREMENT_ID` in code

---

## 10. Newsletter Subscription

### Using Mailchimp:
```html
<form action="https://YOUR_MAILCHIMP_URL" method="POST">
    <input type="email" name="EMAIL" placeholder="Enter your email" required>
    <button type="submit" class="cta-button">Subscribe</button>
</form>
```

Steps:
1. Sign up at [mailchimp.com](https://mailchimp.com)
2. Create audience
3. Get form action URL
4. Add to your site

---

## 🚀 How to Add These Features

1. Copy the code snippets
2. Paste into appropriate files (HTML/CSS/JS)
3. Customize as needed
4. Test in browser
5. Deploy!

---

**Remember:** Start simple, then add features as you need them!
