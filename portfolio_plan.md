# Plan: Build Malav Jayswal's GitHub Portfolio

## Context
The user wants a personal portfolio website on GitHub Pages, modelled on the sample site at https://jaiswalsuraj487.github.io/. The portfolio content comes from their resume at `D:\Malav\github_profile\Malav_Jayswal_Resume.pdf`. The site will use Quarto (the same framework as the sample), hosted at `https://malavjayswal.github.io`.

---

## Step 1 — Create the repository folder locally ✅

Create the project directory at:
```
D:\Malav\github_profile\malavjayswal.github.io\
```

Subfolder structure to create:
```
malavjayswal.github.io/
├── _quarto.yml
├── index.qmd
├── about.qmd
├── projects.qmd
├── styles.css
├── .gitignore
├── portfolio_plan.md        ← this plan, accessible on GitHub from any device
├── images/
│   └── profile.jpg          ← copy from D:\Malav\github_profile\profile_photo.jpg
└── resume/
    └── Malav_Jayswal_Resume.pdf   ← copy from D:\Malav\github_profile\Malav_Jayswal_Resume.pdf
```

---

## Step 2 — Write `_quarto.yml` ✅

Configure site navigation and theme, mirroring the sample's layout:

```yaml
project:
  type: website
  output-dir: docs

website:
  title: "Malav Jayswal"
  navbar:
    left:
      - href: index.qmd
        text: Home
      - href: about.qmd
        text: About
      - href: projects.qmd
        text: Projects
      - href: resume/Malav_Jayswal_Resume.pdf
        text: Resume

format:
  html:
    theme: cosmo
    css: styles.css
    toc: false
```

---

## Step 3 — Write `index.qmd` (Landing Page) ✅

Sections:
- Hero: profile photo, name, tagline, social links (GitHub, LinkedIn, Email, Resume)
- About / Objective from resume
- Work Experience (3 roles, chronological, with bullet points)
- Technical Skills (6 categories, tag pills)

---

## Step 4 — Write `about.qmd` ✅

- Name, location, contact details
- Education:
  - B.E. Computer Science & Engineering — Parul University (CGPA: 6.96), 2021–2024
  - Diploma in Computer Science & Engineering — Parul University (CGPA: 7.72), 2018–2021
- Short bio

---

## Step 5 — Write `projects.qmd` ✅

### Real Time Violence Detection System
- Computer vision system (Python, deep learning) for live surveillance feeds
- Automated alert mechanism notifying nearby control rooms
- Trained on annotated video datasets; reliable across varied lighting/crowd conditions

*(Placeholder section for future projects to be added)*

---

## Step 6 — Write `styles.css` ✅

- Dark navbar (#1a1a2e) with white text
- Card-style experience and project entries
- Skill tag pills
- Responsive layout for mobile
- Color palette: deep navy `#1a1a2e` + accent `#e94560`

---

## Step 7 — Copy assets ✅

```powershell
Copy-Item "D:\Malav\github_profile\profile_photo.jpg" `
          "D:\Malav\github_profile\malavjayswal.github.io\images\profile.jpg"

Copy-Item "D:\Malav\github_profile\Malav_Jayswal_Resume.pdf" `
          "D:\Malav\github_profile\malavjayswal.github.io\resume\Malav_Jayswal_Resume.pdf"
```

---

## Step 8 — Install Quarto and preview locally

```powershell
# If not already installed — download from https://quarto.org/docs/get-started/
quarto --version

# Preview in browser:
cd "D:\Malav\github_profile\malavjayswal.github.io"
quarto preview
```

Verify all sections render correctly before publishing.

---

## Step 9 — Render and push to GitHub

```powershell
# Build the static site into /docs
quarto render

# Initialise git and push
cd "D:\Malav\github_profile\malavjayswal.github.io"
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/malavjayswal/malavjayswal.github.io.git
git push -u origin main
```

---

## Step 10 — Enable GitHub Pages

1. Go to https://github.com/malavjayswal/malavjayswal.github.io
2. Click **Settings → Pages**
3. Under **Source**, select branch `main` and folder `/docs`
4. Save — the site will go live at **https://malavjayswal.github.io** within a few minutes

---

## Verification Checklist

- [x] Directory structure and assets created
- [x] _quarto.yml written
- [x] index.qmd written (hero, experience, skills)
- [x] about.qmd written (bio, education, contact)
- [x] projects.qmd written
- [x] styles.css written
- [x] .gitignore written
- [x] portfolio_plan.md saved to repository
- [ ] `quarto preview` runs without errors locally
- [ ] Hero section shows profile photo, name, links
- [ ] Experience section lists all three roles with bullets
- [ ] Skills section shows all categories
- [ ] About page shows education
- [ ] Projects page shows Real Time Violence Detection System
- [ ] Resume PDF opens correctly from nav link
- [ ] Site is live at https://malavjayswal.github.io
- [ ] Mobile layout is responsive

---

## Access This Plan From Any Device

Once pushed to GitHub, this file is always available at:
```
https://github.com/malavjayswal/malavjayswal.github.io/blob/main/portfolio_plan.md
```

To continue working on another machine:
```powershell
git clone https://github.com/malavjayswal/malavjayswal.github.io.git
```
