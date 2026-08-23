# Aerospace & Robotics Portfolio Website

A sleek, fast, and responsive dark-themed developer portfolio website inspired by [leeiitm.vercel.app](https://leeiitm.vercel.app/). Built with semantic HTML5, modern CSS3 variables, Space Grotesk & Space Mono typography, and optimized for instant zero-configuration deployment on **Vercel**.

---

## 📁 Project Structure

```text
MyWork/
├── index.html        # Main HTML file with all sections & meta tags
├── css/
│   └── style.css     # Responsive styles, design tokens & animations
├── assets/
│   └── avatar.jpeg   # Profile photo
├── vercel.json       # Vercel caching and security header config
└── README.md         # Documentation & deployment guide
```

---

## 🚀 How to Deploy on Vercel (Choose Any Method)

### Method 1: Deploy via GitHub (Recommended)

1. **Initialize Git and Push to GitHub**:
   In your terminal (inside the `MyWork` folder):
   ```bash
   git init
   git add .
   git commit -m "Initial commit of portfolio website"
   ```
2. **Create a new repository** on [GitHub](https://github.com/new).
3. **Link your local repo and push**:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<REPO_NAME>.git
   git push -u origin main
   ```
4. **Deploy on Vercel**:
   - Go to [vercel.com](https://vercel.com/) and log in (e.g., using GitHub).
   - Click **"Add New..."** > **"Project"**.
   - Select your GitHub repository.
   - Leave the Framework Preset as **"Other"** (it will automatically detect the static HTML).
   - Click **"Deploy"**.
   - Your site will be live instantly with a free `*.vercel.app` domain and SSL certificate! Any future Git pushes will auto-deploy.

---

### Method 2: Deploy via Vercel Web Dashboard (No Git Required)

1. Go to [vercel.com](https://vercel.com/) and log in.
2. Drag and drop the `MyWork` folder directly into the Vercel dashboard.
3. Click **Deploy**.

---

## ✏️ How to Customize Your Content

Open `index.html` in your favorite editor to edit your information:

| Section | What to Edit in `index.html` |
| :--- | :--- |
| **Profile & Hero** | Update your name in `<h1>`, institute/personal emails, and short bio in `<p class="hero-tagline">`. |
| **Avatar Photo** | Replace `assets/avatar.jpeg` with your own image, or update the `src` attribute of `<div class="avatar-wrap"><img ... />`. |
| **Social Links** | Update the URLs for GitHub, LinkedIn, and Resume in `.hero-links`. |
| **Experience** | Modify the job titles, companies, dates, and descriptions inside `<section id="experience">`. |
| **Projects** | Edit project titles, descriptions, tech stack pills, and GitHub repository links in `<section id="projects">`. |
| **Skills** | Add or remove skill pills under `<section id="skills">`. |
| **Education** | Update degree, graduation year, institute name, GPA, and coursework under `<section id="education">`. |

---

## 💻 Local Preview

You can preview the site locally using any local web server:

**Using Python:**
```bash
python -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

