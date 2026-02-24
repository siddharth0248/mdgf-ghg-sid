# Deployment Instructions

## Option 1: GitHub Pages (Recommended - Free)

### Steps:

1. **Initialize Git repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: GHGC Data Governance Framework website"
   ```

2. **Create a GitHub repository:**
   - Go to https://github.com/new
   - Create a new repository (e.g., `ghgc-data-governance`)
   - Don't initialize with README (we already have files)

3. **Push to GitHub:**
   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click "Settings" → "Pages"
   - Under "Source", select "GitHub Actions"
   - The workflow will automatically deploy your site

5. **Access your site:**
   - Your site will be available at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
   - Wait a few minutes for the first deployment to complete

---

## Option 2: Quarto Pub (Free, No GitHub needed)

```bash
quarto publish quarto-pub
```

Follow the prompts to create an account and publish. Your site will be at:
`https://YOUR-USERNAME.quarto.pub/YOUR-SITE-NAME/`

---

## Option 3: Netlify (Free tier available)

1. **Build the site:**
   ```bash
   quarto render
   ```

2. **Deploy to Netlify:**
   - Go to https://app.netlify.com/drop
   - Drag and drop the `_site` folder
   - Your site will be live instantly with a random URL
   - You can customize the URL in Netlify settings

---

## Option 4: Local Preview (For testing before deployment)

```bash
quarto preview
```

This opens a local server at http://localhost:XXXX for you to review before publishing.

---

## Updating the Site

After making changes:

### For GitHub Pages:
```bash
git add .
git commit -m "Update content"
git push
```
The site will automatically rebuild and deploy.

### For Quarto Pub:
```bash
quarto publish quarto-pub
```

### For Netlify:
```bash
quarto render
```
Then drag the `_site` folder to Netlify again, or set up continuous deployment.

---

## Recommended: GitHub Pages

GitHub Pages is recommended because:
- ✅ Free hosting
- ✅ Automatic deployment on every push
- ✅ Version control included
- ✅ Easy to share with team
- ✅ Custom domain support (optional)
- ✅ Professional and reliable
