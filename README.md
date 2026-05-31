# Kyra Hu — Portfolio Site

Personal portfolio website for overseas social media operations and integrated marketing.

## Quick Deploy to GitHub Pages

### 1. Create a GitHub repository

Go to [github.com/new](https://github.com/new) and create a new repository named:

```
kyrahu.github.io
```

(Replace `kyrahu` with your actual GitHub username. The repo name **must** be `<username>.github.io` for GitHub Pages to work.)

### 2. Upload the files

```bash
git init
git add index.html README.md
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/kyrahu.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages

Go to your repo → Settings → Pages. Under "Branch", select `main` and click Save. Your site will be live at `https://kyrahu.github.io` within a few minutes.

---

## Before You Publish — Content Review Checklist

Since you mentioned needing to confirm what can be made public, please review these items in `index.html`:

- [ ] **Brand names**: ANTHBOT, LeDong Robot, Roborock — confirm these are okay to mention publicly
- [ ] **Campaign names**: "Send to Space", "Dealer Conference" — confirm public use
- [ ] **Performance metrics**: 10M+ exposure, 813% growth, 47.1M impressions, 300K followers — confirm these numbers are cleared for external sharing
- [ ] **Timeline details**: Specific months and project dates — verify accuracy
- [ ] **Contact info**: Email and phone number — confirm you want these public
- [ ] **Political affiliation**: Not included on the site — confirmed intentional

### How to Edit

Open `index.html` in any text editor (VS Code recommended). Search for the content you want to change and edit directly. The file is self-contained — no build step needed.

---

## How to Update the Site

### Adding a new project
Find the `<!-- === PROJECTS === -->` section and copy a `.project-card` block. Edit the tags, title, description, and metrics.

### Changing stats
Find the `<!-- === STATS === -->` section and update the `data-count` values and labels.

### Updating experience
Find the `<!-- === EXPERIENCE === -->` section and add/edit `.timeline-item` blocks.

### Changing design
The entire stylesheet is in the `<style>` block at the top. Key colors:
- Background: `#0a0a14` (dark navy)
- Primary accent: `#6c5ce7` (purple)
- Secondary accent: `#a78bfa` (light purple)

After making changes, commit and push — GitHub Pages rebuilds automatically.

---

## Tech Stack

- Pure HTML, CSS, and vanilla JavaScript
- No frameworks, no build tools, no dependencies
- Canvas-based particle background
- Intersection Observer for scroll animations
- Fully responsive
