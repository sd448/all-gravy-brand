# All Gravy — Brand Guide

A single-page brand guide for the All Gravy team. Covers our values, product overview, logos, colours, typography, stickers, voice & tone, and practical tools like email signatures and presentation templates.

## 🌐 View the guide

Once GitHub Pages is enabled, the guide is live at:
**https://sd448.github.io/all-gravy-brand/**

## 🚀 Setup (one-time)

1. Push this repo to `sd448/all-gravy-brand`
2. Go to **Settings → Pages**
3. Under "Source", select **Deploy from a branch**
4. Choose the `main` branch and `/ (root)` folder
5. Click Save — the site will be live in ~1 minute

## 📁 Project structure

```
index.html                          ← The brand guide (single page)
assets/
  fonts/
    Studio_Sun_-_Balgin_...ttf      ← Balgin display font
  images/
    logos/                          ← All logo files (SVG + PNG)
    stickers/                       ← Full sticker library (41 PNGs)
    values/                         ← Value illustration posters
```

## ✏️ How to edit

The entire guide is a single `index.html` file. To update content:

1. Edit `index.html` directly on GitHub (click the pencil icon) or clone the repo locally
2. Commit your changes to `main`
3. GitHub Pages will redeploy automatically within a minute

### Common edits

- **Update a resource link:** Search for `href="#"` and replace `#` with the actual URL
- **Change text content:** Find the section and edit the HTML directly
- **Add a sticker:** Drop the PNG into `assets/images/stickers/` and add an `<img>` tag in the sticker gallery section
- **Update a value illustration:** Replace the image in `assets/images/values/`

## 🔗 Resource links to fill in

The guide has placeholder `#` links that need real URLs. Search for `href="#"` and replace with:

- Logo files (Google Drive folder URL)
- Balgin font (Google Drive folder URL)
- Sticker library (Google Drive folder URL)
- Figma brand file (Figma URL)
- Claude Presentation Skill (Google Drive or instructions URL)

## 💡 Notes

- The Balgin font is loaded from `assets/fonts/` — it renders for anyone viewing the site, no installation needed
- Sticker filenames have spaces in them (e.g. `Smiley - purple.png`) — this works fine but be mindful when editing
- The guide is fully responsive — works on mobile via a hamburger menu
