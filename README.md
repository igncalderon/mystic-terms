# Mystic - Legal Documents

Static HTML pages for Mystic app legal documents (Terms of Service & Privacy Policy) in English and Spanish.

## Pages

- `index.html` - Document and language selector landing page
- `terms-en.html` - Terms of Service in English
- `terms-es.html` - Terms of Service in Spanish
- `privacy-en.html` - Privacy Policy in English
- `privacy-es.html` - Privacy Policy in Spanish

## Deploy to Vercel

### Option 1: Vercel CLI

```bash
# Install Vercel CLI if you haven't already
npm i -g vercel

# Deploy from this directory
cd /Users/igncalderon/Desktop/otros/mystic-terms/
vercel
```

### Option 2: Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New Project"
3. Import this Git repository or upload the folder
4. Deploy

### Option 3: Git Integration

1. Initialize git in this directory:
```bash
cd /Users/igncalderon/Desktop/otros/mystic-terms/
git init
git add .
git commit -m "Initial commit: Terms of Service pages"
```

2. Push to GitHub/GitLab/Bitbucket
3. Connect the repository to Vercel

## URLs

After deployment, your pages will be available at:
- `https://your-domain.vercel.app/` - Document and language selector

**Terms of Service:**
- `https://your-domain.vercel.app/terms-en.html` - English
- `https://your-domain.vercel.app/terms-es.html` - Spanish
- `https://your-domain.vercel.app/terms/en` - Redirects to English
- `https://your-domain.vercel.app/terms/es` - Redirects to Spanish

**Privacy Policy:**
- `https://your-domain.vercel.app/privacy-en.html` - English
- `https://your-domain.vercel.app/privacy-es.html` - Spanish
- `https://your-domain.vercel.app/privacy/en` - Redirects to English
- `https://your-domain.vercel.app/privacy/es` - Redirects to Spanish

## Features

- Bilingual support (English & Spanish)
- Language switcher on each page
- Cross-links between Terms and Privacy Policy
- Mobile responsive design
- Clean URLs with Vercel redirects
- Modern gradient design
- No dependencies - pure HTML/CSS

## Customization

Edit the HTML files directly to update:
- Company information
- Contact details
- Specific terms and conditions
- Third-party services mentioned
- Last updated date
- Colors and styling

## App Store Requirements

These pages fulfill App Store requirements for:
- Terms of Service (Terms & Conditions)
- Privacy Policy

Both are required for app submission. Use the URLs provided after deployment in your App Store Connect settings.
