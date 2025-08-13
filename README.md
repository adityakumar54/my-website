# Deploying a Static Website with GitHub Pages

This guide will help you host your HTML, CSS, and JavaScript website for free using **GitHub Pages**.

---

## 🚀 Steps to Deploy

### 1️⃣ Prepare Your Project
- Place all website files (`index.html`, `style.css`, `script.js`, etc.) in a folder.
- The main file **must** be named `index.html`.
- Test locally before uploading.

---

### 2️⃣ Create a GitHub Repository
1. Go to [GitHub](https://github.com) → **New repository**.
2. Give it a name (e.g., `my-website`).
3. Set it to **Public**.
4. Click **Create repository**.

---

### 3️⃣ Upload Your Files

#### **Option A – Upload via GitHub Website**
- Open the repo → Click **"Add file" → "Upload files"**.
- Drag and drop your project files.
- Click **Commit changes**.

#### **Option B – Upload via Git (Command Line)**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
