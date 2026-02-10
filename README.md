# sau5age's Fortress

> a home on the internet for poorly researched ideas

A minimal, cyber-aesthetic personal website built with pure HTML, CSS, and JavaScript. No frameworks, no bloat, just raw web fundamentals.

## 🌲 Features

- **Dark Forest Aesthetic** - Atmospheric background with moody forest imagery
- **Terminal-Style Typography** - Monospace fonts for that authentic terminal feel
- **Cyan Accent System** - High-contrast color scheme for maximum readability
- **Blinking Cursor** - Animated terminal cursor effect
- **CRT Scanlines** - Subtle retro monitor overlay
- **Minimal Blog** - Clean, distraction-free writing platform
- **Spotify Integration** - Music player embedded in homepage
- **Zero Dependencies** - No external frameworks or libraries
- **Mobile Responsive** - Works seamlessly on all devices

## 🎨 Design Philosophy

**Core Principles:**
- Content is king
- Minimal UI, maximum impact
- Fast loading (no external dependencies)
- Authentic hacker/terminal aesthetic
- High contrast for readability

**Color Palette:**
```
Background:      #0a0a0a (near-black)
Primary Text:    #e8e8e8 (bright gray)
Links:           #00d9ff (cyan)
Accent (CTA):    #ff3333 (red)
Metadata:        #a0a0a0 (muted gray)
```

## 📁 Project Structure

```
sau5age-blog/
├── index.html                  # Homepage with manifesto
├── README.md                   # This file
├── assets/
│   ├── css/
│   │   └── style.css          # Main stylesheet
│   ├── js/
│   │   └── main.js            # Interactive features
│   └── images/
│       └── background.png     # Forest background image
└── blog/
    ├── index.html             # Blog listing (geohot-style)
    └── posts/
        └── how-to-not-be-a-noob.html
```

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/sau5age-blog.git
   cd sau5age-blog
   ```

2. **Open with Live Server (VS Code)**
   - Install the "Live Server" extension
   - Right-click `index.html`
   - Select "Open with Live Server"
   - Site opens at `http://127.0.0.1:5500/`

3. **Or use Python's built-in server**
   ```bash
   python -m http.server 8000
   # Visit: http://localhost:8000
   ```

### Deployment

**GitHub Pages:**
1. Push to GitHub
2. Go to repository Settings → Pages
3. Source: Deploy from main branch
4. Your site will be live at `https://yourusername.github.io/`

**Netlify:**
1. Drag and drop the `sau5age-blog` folder to Netlify
2. Site goes live in seconds
3. Optional: Add custom domain

## ✍️ Writing Blog Posts

### Create a New Post

1. **Copy the template:**
   ```bash
   cp blog/posts/how-to-not-be-a-noob.html blog/posts/your-new-post.html
   ```

2. **Edit the content:**
   ```html
   <h1 class="post-title">your post title</h1>
   <p class="post-meta">
     <time datetime="2026-02-09">Feb 9, 2026</time>
   </p>
   
   <div class="post-content">
     <p>your content here...</p>
   </div>
   ```

3. **Add to blog index:**
   Open `blog/index.html` and add:
   ```html
   <li>
     <span class="post-meta">Feb 9, 2026</span>
     <h3>
       <a class="post-link" href="posts/your-new-post.html">
         your post title
       </a>
     </h3>
   </li>
   ```

## 🎯 Customization

### Change Background Image

Replace `assets/images/background.png` with your image, or update `style.css`:

```css
body::before {
  background: url('../images/your-image.png');
}
```

### Adjust Background Visibility

In `style.css`, modify:

```css
filter: blur(0.5px) brightness(0.5) contrast(1.4);
opacity: 0.9;
```

### Change Color Scheme

Update these values in `style.css`:

```css
body { color: #e8e8e8; }           /* Main text */
a { color: #00d9ff; }              /* Links */
.instagram-link { color: #ff3333; } /* CTA accent */
```

### Modify Interactive Features

Edit `assets/js/main.js` for:
- Cursor blink speed
- Matrix rain effect (press 'm' key)
- Konami code easter egg
- Link glitch animations

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations
- **Vanilla JavaScript** - No frameworks
- **System Fonts** - No web fonts for instant load

## 📊 Performance

- **Load Time:** <1 second
- **Total Size:** ~150KB (including background image)
- **Requests:** 4 (HTML, CSS, JS, Image)
- **No External Dependencies:** Everything self-hosted

## 🎨 Design Inspirations

- **geohot.github.io** - Minimal blog aesthetic
- **Terminal emulators** - Monospace typography
- **Cold** - Dark themes, cyan accents
- **CRT monitors** - Scanline effects

## 🔧 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

## 📝 Writing Style

Posts follow a minimal, lowercase aesthetic:
- No excessive capitalization
- Short paragraphs for readability
- Line breaks for emphasis
- Raw, unfiltered voice

## 🐛 Known Issues

None currently. If you find bugs, please don't report them—this is a feature, not a bug. Embrace the chaos.

## 🤝 Contributing

This is a personal site, but feel free to fork and adapt for your own use. No pull requests needed.

## 📄 License

Do whatever you want with this. No restrictions.

## 🔗 Links

- **Live Site:** [sau5age.github.io](https://sau5age.github.io) *(update with your URL)*
- **Medium:** [@sau5age](https://medium.com/@sau5age)
- **HTB Profile:** [sau5age](https://app.hackthebox.com/users/2593879)
- **Instagram:** [@sau5age_](https://www.instagram.com/sau5age_/)

## 💭 Philosophy

> "one day i will explain how this started quietly.  
> late nights, broken systems, unfinished thoughts.  
> i did not chase shortcuts.  
> i studied patterns."

This site is a fortress on the internet. Built with intention, not templates.

---

**Last Updated:** February 8, 2026  
**Maintained by:** sau5age  
**Status:** Live and evolving

---

*ain't my web design skills sick?*