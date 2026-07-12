# GitHub Repository Setup Guide

Use this checklist to configure the repository itself (things that live in
GitHub's settings, not in files) after you push this structure.

## 1. Repository Description (top of repo page)

```
AI & Data Science portfolio — Python, ML, Deep Learning, Computer Vision, SQL & Power BI projects, IEEE research, and resume, built by Ganesh A (MCA student).
```

## 2. Website field

Link to your live portfolio site (the Three.js/anime-cyberpunk one) or your
LinkedIn if the site isn't hosted yet.

## 3. Topics (add via the ⚙️ gear icon next to "About")

```
python
data-science
machine-learning
deep-learning
computer-vision
artificial-intelligence
sql
power-bi
data-analysis
data-analyst-portfolio
nlp
rag
langchain
opencv
tensorflow
scikit-learn
portfolio
student-project
mca
ieee-paper
```

## 4. Social Preview Image

Settings → General → Social Preview → upload `assets/banner.png`
(recommended size 1280×640) so shared links look polished on LinkedIn/WhatsApp.

## 5. Pin the repository

Go to your GitHub profile → Customize your pins → pin this repo so it's the
first thing recruiters see.

## 6. Things you must personalize before publishing

| Placeholder | Where | Replace with |
|---|---|---|
| `Gan63` | README badges/stats URLs | Confirm this is your GitHub username (used for github-readme-stats, streak stats, trophies, snake action) |
| `your.email@example.com` | README contact badges | Your real email |
| `your-kaggle-handle` | README Kaggle badge | Your Kaggle username |
| `resume/Ganesh_A_Resume.pdf` | README Resume badge | Upload your actual resume PDF at this path |
| `assets/banner.png`, `assets/profile.png` | README top | Upload real images (banner: 1584×396, profile: square) |
| IEEE paper link `(#)` | Research Paper section | Link to the published paper once available |

## 7. Enabling the Snake Animation workflow

1. Push this repo to GitHub with the `.github/workflows/snake.yml` file included.
2. In repo Settings → Actions → General → Workflow permissions, select
   **"Read and write permissions"** (required for the workflow to push to the
   `output` branch).
3. Run the workflow once manually (Actions tab → "Generate Snake Animation" →
   Run workflow) to generate the first SVG.
4. The snake SVG will then appear automatically in the README's trophy section.

## 8. Recommended repo name

`ganesh-tech-portfolio` (already in use) or `AI-Developer-Portfolio` both work —
keep it lowercase-hyphenated for consistency with GitHub conventions.

## 9. Badges reference

All badges use [shields.io](https://shields.io) — to change colors, edit the
`color` query parameter in any badge URL in `README.md`.
