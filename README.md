# Uduka Ngozi — Professional Student Portfolio

Welcome! This is your personalized, friendly portfolio website. It's built with clean HTML, CSS, and is ready to showcase your skills, projects, and personality.

## 📁 What's Inside

- `index.html` — Home page with your intro and skills
- `projects.html` — Showcase of your projects and work
- `about.html` — Your education, journey, and detailed skills
- `contact.html` — Contact form and email
- `styles.css` — Modern, responsive styling
- `assets/` — Folder for your profile photo and project screenshots

## 🚀 Quick Start

### View it locally
Open a terminal in this folder and run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Done!

## ✏️ How to Customize

### 1. Add your profile photo
- Save your headshot as `profile.jpg` in the `assets/` folder (or rename `assets/profile.jpg` with your photo)
- Recommended size: 400×400px or 500×500px

### 2. Update your projects
In `projects.html`, edit the project cards:
- Replace "Portfolio Starter" and "Python Practice" with real project titles
- Add your project descriptions (what it does, what you learned)
- Add tech tags (HTML, CSS, Python, Canva, etc.)
- Add screenshots: save them as `project1.jpg`, `project2.jpg` in `assets/`

### 3. Add more projects
Copy the project card HTML and paste it again to add more projects. Here's the template:

```html
<article class="card" style="background:var(--card);padding:14px;border-radius:12px;box-shadow:0 6px 14px rgba(16,24,40,0.03)">
  <img src="assets/projectX.jpg" alt="Screenshot of Project X" style="width:100%;border-radius:8px;object-fit:cover;height:140px">
  <h3 style="margin:12px 0 6px">Project Title</h3>
  <p style="margin:0 0 8px;color:var(--muted);font-size:0.95rem">Brief description of what the project does.</p>
  <div style="margin-top:8px"><span class="tag">HTML</span> <span class="tag">CSS</span></div>
</article>
```

### 4. Update contact info
In `contact.html`:
- Change `ngoziuduka@example.com` to your real email
- Add your GitHub link (replace `github.com/uduka-ngozi`)

### 5. Fine-tune colors (optional)
In `styles.css`, edit the `:root` colors:
```css
:root{
  --bg: #f7fbff;        /* Light blue background */
  --accent: #3b82f6;    /* Bright blue accent */
  --text: #1f2937;      /* Dark gray text */
  --muted: #6b7280;     /* Medium gray */
}
```

## 🌐 Deploy for Free

### GitHub Pages (Recommended)
1. Create a GitHub account (if you don't have one)
2. Create a new public repository named `uduka-ngozi.github.io`
3. Push your portfolio files to the `main` branch
4. Your site will be live at `https://uduka-ngozi.github.io`

### Netlify (Also Free)
1. Go to `netlify.com` → Sign up
2. Click "Add new site" → "Deploy manually"
3. Drag and drop your portfolio folder
4. Done! You'll get a live URL

## 💡 Content Tips for a Friendly Tone

- **About section:** Write like you're chatting with a friend. Share your learning goals and what excites you about tech.
- **Projects:** Explain *why* you built it and what you learned, not just *how*.
- **Contact:** Be warm and inviting. Let people know you're open to questions and feedback.

## 📝 Next Steps I Can Help With

Tell me if you'd like me to:
1. **Write project case studies** — turn your projects into detailed, impressive write-ups
2. **Create a PDF resume** — generate a downloadable resume from your info
3. **Add a contact form backend** — so form submissions come to your email
4. **Make a single-page site** — condense everything into one scrollable page
5. **Add dark mode** — a toggle for light/dark theme

## 🎨 Design Features

- ✨ Friendly, modern aesthetic with smooth interactions
- 📱 Fully responsive (works great on phone, tablet, desktop)
- ♿ Accessible design with clear contrast and readable fonts
- ⚡ Fast loading with no external dependencies
- 🎯 Easy to edit and customize

---

**Have questions?** Feel free to reach out. I'm here to help! 🙌