# Malav Jayswal — Portfolio Website

Personal portfolio website built with [Quarto](https://quarto.org/) and hosted on GitHub Pages.

🌐 **Live site:** https://malavjayswal.github.io

---

## Pages

| Page | File | Description |
|---|---|---|
| Home | `index.qmd` | Hero, work experience, technical skills |
| About | `about.qmd` | Bio, education, contact details |
| Projects | `projects.qmd` | Project showcase |

---

## How to Update the Site

### 1. Edit content

Open any `.qmd` file in a text editor and make your changes:

- **Add a project** → edit `projects.qmd`
- **Update experience** → edit `index.qmd`
- **Update bio or education** → edit `about.qmd`

### 2. Preview locally

```powershell
cd "D:\Malav\github_profile\malavjayswal.github.io"
quarto preview
```

This opens a live preview in your browser at `http://localhost:4848`. The page refreshes automatically as you save changes.

### 3. Build and deploy

```powershell
quarto render
git add .
git commit -m "your message describing the change"
git push
```

GitHub Pages will auto-redeploy within 1–2 minutes. Check the **Actions** tab on GitHub to monitor the deployment.

---

## Next Steps / Planned Improvements

- [ ] Add more projects (game dev, UI designs, 3D work)
- [ ] Add screenshots and images to the projects section
- [ ] Add a Gallery page for 3D models, concept art, and UI mockups (using Quarto lightbox)
- [ ] Add a Blog page for game dev and design articles
- [ ] Add a contact form (e.g. via [Formspree](https://formspree.io/))
- [ ] Pin this repository on your GitHub profile

---

## Tech Stack

- **Framework:** [Quarto](https://quarto.org/) 1.9+
- **Hosting:** GitHub Pages (served from `/docs` folder, `main` branch)
- **Styling:** Custom CSS (`styles.css`) — navy `#1a1a2e` + accent `#e94560`
- **Theme:** Cosmo (Bootstrap-based)

---

## Project Structure

```
malavjayswal.github.io/
├── _quarto.yml           # Site config and navigation
├── index.qmd             # Home page
├── about.qmd             # About page
├── projects.qmd          # Projects page
├── styles.css            # Custom styling
├── portfolio_plan.md     # Build plan (accessible from any device)
├── .gitignore
├── images/
│   └── profile.jpg
├── resume/
│   └── Malav_Jayswal_Resume.pdf
└── docs/                 # Generated site output (served by GitHub Pages)
```

---

## Cloning on a New Device

```powershell
git clone https://github.com/malavjayswal/malavjayswal.github.io.git
cd malavjayswal.github.io
quarto preview
```
