# 🎨 Modern Personal Portfolio Website

A beautiful, fully-responsive, single-file personal portfolio website built with **HTML5**, **Tailwind CSS (CDN)**, and **Vanilla JavaScript**. Perfect for developers, designers, and creative professionals to showcase their work and skills.

![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## ✨ Features

### 🎯 Core Sections
- **Hero Section** - Typewriter animation, CTA buttons, social links, floating background effects
- **About Me** - Personal bio with profile image and personality tags
- **Skills & Expertise** - Animated skill bars + tech stack grid (9+ tools)
- **Featured Projects** - 6 project cards with tech tags and hover animations
- **Achievements & Certifications** - 6 achievement cards with icons and details
- **Contact Section** - Functional contact form + direct links + social media
- **Footer** - Quick navigation and social links

### 🎨 Design & UX
- 🌓 **Dark/Light Mode Toggle** (with localStorage persistence)
- 📱 **Fully Responsive Design** (Mobile, Tablet, Desktop)
- ✨ **Smooth Animations** (fade-in, slide-in, typewriter, floating elements)
- 🎯 **Active Navigation Highlighting** (scroll-aware)
- 📊 **Scroll Progress Bar** (visual feedback)
- 🎨 **Modern Premium Aesthetic** (Purple + Pink gradient theme)
- 🔤 **Clean Sans-Serif Typography** (Tailwind defaults)

### ⚡ Interactive Features
- Animated skill bars (trigger on scroll)
- Project card hover animations
- Mobile hamburger menu
- Smooth scroll behavior
- Contact form with success feedback
- SEO meta tags
- Accessibility-friendly markup
- Prefers reduced motion support

## 🚀 Quick Start

### Option 1: Direct Download
1. Download `portfolio.html`
2. Open in your web browser
3. Edit with any text editor
4. Customize with your information

### Option 2: Clone Repository
```bash
git clone https://github.com/yourusername/personal-portfolio.git
cd personal-portfolio
# Open portfolio.html in your browser
```

### Option 3: Use as Template
1. Fork this repository
2. Clone to your local machine
3. Customize the content
4. Deploy to GitHub Pages, Netlify, or Vercel

## 📝 Customization Guide

### 1. Personal Information
Find and replace these placeholders:

```html
<!-- Hero Section -->
<h1 class="text-5xl md:text-7xl font-bold mb-4">Your Name</h1>
<h2 class="text-2xl md:text-3xl text-gray-600">Full-Stack Developer & AI Builder</h2>

<!-- Contact Section -->
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="https://github.com">GitHub</a>
<a href="https://linkedin.com">LinkedIn</a>
```

### 2. Add Profile Photo
Replace the placeholder icon in hero section:

```html
<!-- Before: Placeholder -->
<div class="w-24 h-24 mx-auto mb-6 rounded-full bg-gradient-to-br from-purple-500 to-pink-500 p-1">
    <div class="w-full h-full rounded-full bg-white dark:bg-slate-900 flex items-center justify-center">
        <i class="fas fa-user text-3xl text-gray-400"></i>
    </div>
</div>

<!-- After: Your Photo -->
<div class="w-24 h-24 mx-auto mb-6 rounded-full bg-gradient-to-br from-purple-500 to-pink-500 p-1">
    <img src="your-photo.jpg" alt="Your Name" class="w-full h-full rounded-full object-cover">
</div>
```

### 3. Update Skills
Edit the skill bars section with your actual skills:

```html
<div class="skill-item">
    <div class="flex justify-between mb-2">
        <span class="font-semibold">Your Skill</span>
        <span class="text-sm text-gray-600 dark:text-gray-400">85%</span>
    </div>
    <div class="w-full bg-gray-200 dark:bg-slate-700 rounded-full h-3 overflow-hidden">
        <div class="skill-bar bg-gradient-to-r from-purple-500 to-pink-500 h-full rounded-full" style="width: 85%;"></div>
    </div>
</div>
```

### 4. Customize Projects
Update project cards with your own projects:

```html
<div class="project-card bg-white dark:bg-slate-800 rounded-xl overflow-hidden shadow-md hover:shadow-2xl">
    <div class="h-48 bg-gradient-to-br from-purple-500 to-pink-500 flex items-center justify-center">
        <i class="fas fa-rocket text-6xl text-white opacity-30"></i>
    </div>
    <div class="p-6">
        <h3 class="text-xl font-bold mb-2">Your Project Name</h3>
        <p class="text-gray-600 dark:text-gray-400 text-sm mb-4">
            Project description goes here
        </p>
        <div class="flex flex-wrap gap-2 mb-4">
            <span class="px-3 py-1 bg-purple-100 dark:bg-purple-900/30 text-purple-700 dark:text-purple-300 rounded-full text-xs font-semibold">Tech 1</span>
            <span class="px-3 py-1 bg-blue-100 dark:bg-blue-900/30 text-blue-700 dark:text-blue-300 rounded-full text-xs font-semibold">Tech 2</span>
        </div>
        <a href="your-project-link">View Project →</a>
    </div>
</div>
```

### 5. Change Color Scheme
Global color gradient used throughout:

```html
<!-- Find and replace these Tailwind classes -->
from-purple-600 to-pink-600    <!-- Primary -->
from-purple-500 to-pink-500    <!-- Secondary -->

<!-- Suggested alternatives -->
from-blue-600 to-cyan-600
from-green-600 to-teal-600
from-orange-600 to-red-600
from-indigo-600 to-purple-600
```

### 6. Update Social Links
```html
<a href="https://github.com/yourusername" target="_blank">
    <i class="fab fa-github"></i>
</a>
<a href="https://linkedin.com/in/yourprofile" target="_blank">
    <i class="fab fa-linkedin"></i>
</a>
```

### 7. Contact Form Integration (Optional)
The contact form currently shows a success message locally. To send emails:

**Option A: Formspree.io (Free, No Backend Needed)**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- form fields -->
</form>
```

**Option B: EmailJS (Client-side email)**
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/index.min.js"></script>
<script>
    emailjs.init("YOUR_PUBLIC_KEY");
    document.getElementById("contactForm").addEventListener("submit", (e) => {
        e.preventDefault();
        emailjs.sendForm("service_id", "template_id", this);
    });
</script>
```

**Option C: Netlify Forms (If hosting on Netlify)**
```html
<form name="contact" method="POST" netlify>
    <!-- form fields -->
</form>
```

## 🎨 Color Palette

The portfolio uses a modern purple and pink gradient theme:

| Element | Colors |
|---------|--------|
| Primary Gradient | Purple → Pink |
| Secondary Gradient | Various (Blue, Green, Orange, etc.) |
| Light Mode Background | White (#FFFFFF) |
| Dark Mode Background | Slate-900 (#0F172A) |
| Text (Light) | Gray-900 (#111827) |
| Text (Dark) | White (#FFFFFF) |

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

All sections are fully optimized for each breakpoint.

## 🌙 Dark Mode

Dark mode is automatically enabled based on system preference (`prefers-color-scheme`). Users can toggle manually, and their preference is saved to `localStorage`.

## 🔍 SEO Features

- ✅ Meta tags (description, keywords, author)
- ✅ Open Graph tags (for social media sharing)
- ✅ Semantic HTML5 markup
- ✅ Proper heading hierarchy
- ✅ Alt text for images
- ✅ Mobile-friendly viewport

## ♿ Accessibility

- Semantic HTML structure
- ARIA labels where needed
- Keyboard navigation support
- Focus states on interactive elements
- Color contrast compliance
- Prefers reduced motion support

## 🚀 Deployment Options

### GitHub Pages (Free)
```bash
# Rename portfolio.html to index.html
mv portfolio.html index.html

# Push to GitHub
git add .
git commit -m "Add portfolio"
git push origin main

# Enable GitHub Pages in repository settings
# Select: Settings → Pages → Source: main branch
```

### Netlify (Free + Premium)
1. Sign up at [netlify.com](https://netlify.com)
2. Drag and drop the `portfolio.html` file
3. Custom domain available with premium

### Vercel (Free)
1. Sign up at [vercel.com](https://vercel.com)
2. Import repository
3. Auto-deploys on push

### Traditional Hosting
1. Upload `portfolio.html` to your web server
2. Access via your domain

## 📦 Technologies Used

- **HTML5** - Semantic markup
- **Tailwind CSS 3** - Utility-first CSS framework (via CDN)
- **JavaScript (Vanilla)** - No frameworks or build tools
- **Font Awesome 6** - Icon library
- **Intersection Observer API** - For scroll animations

## 📄 File Structure

```
portfolio/
├── portfolio.html          # Complete single-file portfolio
├── README.md              # This documentation
└── LICENSE                # MIT License
```

## 🎯 Browser Support

- ✅ Chrome/Edge (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📚 Resources

- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Formspree.io](https://formspree.io/)
- [Can I Use](https://caniuse.com/)

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

You are free to:
- ✅ Use this template for personal or commercial projects
- ✅ Modify and customize as needed
- ✅ Distribute your customized version
- ✅ Use for commercial purposes

Just keep the license notice included.

## 💡 Tips & Tricks

### Optimize Performance
- Minify CSS/JS for production
- Compress images before uploading
- Use a CDN for faster asset loading

### Enhance SEO
- Add Schema.org structured data
- Create a `sitemap.xml`
- Add `robots.txt`
- Use descriptive project links

### Add More Sections
- Blog/Articles section
- Testimonials carousel
- Pricing plans
- FAQ section

### Integrate Analytics
Add Google Analytics to track visits:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 🆘 Troubleshooting

**Dark mode not persisting?**
- Clear browser cache and localStorage
- Check if dark mode is enabled in browser settings

**Forms not styling correctly?**
- Ensure Tailwind CDN is loaded
- Check for conflicting CSS

**Images not displaying?**
- Verify image paths are correct
- Use relative paths for GitHub Pages
- Ensure images are in the correct folder

**Animations not smooth?**
- Check browser hardware acceleration
- Reduce animation complexity on older devices
- Use `prefers-reduced-motion` media query

## 📞 Support

If you found this helpful, please:
- ⭐ Star this repository
- 🍴 Fork and customize it
- 💬 Share feedback in Issues
- 📢 Share with your network

## 🎉 Showcase Your Portfolio

Once you've customized your portfolio, share it on:
- Twitter/X
- LinkedIn
- Dev.to
- Product Hunt
- Your resume/CV

---

**Made with ❤️ for developers, designers, and creative professionals.**

Happy coding! 🚀

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024 | Initial release with all core features |

---

**Questions or feedback?** Feel free to open an issue or reach out!
