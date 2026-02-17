# Mystic - Terms of Service

Static HTML pages for Mystic app Terms of Service in English and Spanish.

## Pages

- `index.html` - Language selector landing page
- `terms-en.html` - Terms of Service in English
- `terms-es.html` - Terms of Service in Spanish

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
- `https://your-domain.vercel.app/` - Language selector
- `https://your-domain.vercel.app/terms-en.html` - English terms
- `https://your-domain.vercel.app/terms-es.html` - Spanish terms
- `https://your-domain.vercel.app/en` - Redirects to English (via vercel.json)
- `https://your-domain.vercel.app/es` - Redirects to Spanish (via vercel.json)

## Customization

Edit the HTML files directly to update:
- Company information
- Contact details
- Specific terms and conditions
- Last updated date
- Colors and styling
