# Satyam Kumar — Machine Learning & Robotics Portfolio Website

A sleek, fast, and responsive dark-themed developer portfolio website for **Satyam Kumar** (ME23B198, Indian Institute of Technology Madras). Built with semantic HTML5, modern CSS3 variables, Space Grotesk & Space Mono typography, and optimized for instant deployment on **Vercel**.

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
   git remote add origin https://github.com/satyamk198/<REPO_NAME>.git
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

## 💻 Local Preview

You can preview the site locally using any local web server:

**Using Python:**
```bash
python -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

