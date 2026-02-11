# Cloudflare Pages Deployment Guide

This guide will help you deploy Ramu Gurrapu's portfolio to Cloudflare Pages with automated CI/CD using GitHub Actions.

## Prerequisites

1. A GitHub account with this repository
2. A Cloudflare account (free tier works)
3. Repository admin access to set secrets

## Step 1: Get Cloudflare Credentials

### 1.1 Get Your Cloudflare Account ID

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Click on any website or go to "Workers & Pages"
3. On the right sidebar, you'll see your **Account ID**
4. Copy this ID (format: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`)

### 1.2 Create Cloudflare API Token

1. Go to [Cloudflare API Tokens](https://dash.cloudflare.com/profile/api-tokens)
2. Click **"Create Token"**
3. Click **"Use template"** next to **"Edit Cloudflare Workers"**
4. Or create a custom token with these permissions:
   - **Account** → **Cloudflare Pages** → **Edit**
5. Click **"Continue to summary"**
6. Click **"Create Token"**
7. **IMPORTANT:** Copy the token immediately (you won't see it again!)

### 1.3 Create Cloudflare Pages Project

1. Go to [Cloudflare Pages](https://dash.cloudflare.com/pages)
2. Click **"Create a project"**
3. Choose **"Direct Upload"** (we'll use GitHub Actions)
4. Enter project name: `ramu-gurrapu-portfolio` (or your preferred name)
5. Click **"Create project"**
6. Note down the **Project Name** you used

## Step 2: Set GitHub Secrets

1. Go to your GitHub repository
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **"New repository secret"** for each of the following:

### Required Secrets:

| Secret Name | Description | Example |
|------------|-------------|---------|
| `CLOUDFLARE_API_TOKEN` | API token from Step 1.2 | `xxxxx-xxxxxxxxx-xxxxx` |
| `CLOUDFLARE_ACCOUNT_ID` | Account ID from Step 1.1 | `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` |
| `CLOUDFLARE_PROJECT_NAME` | Project name from Step 1.3 | `ramu-gurrapu-portfolio` |

### How to Add Each Secret:

1. Click **"New repository secret"**
2. Enter the **Name** (exactly as shown above)
3. Paste the **Value**
4. Click **"Add secret"**
5. Repeat for all three secrets

## Step 3: Deploy

### Automatic Deployment (Recommended)

Once secrets are set, deployment happens automatically:

1. Push code to `main` or `master` branch
2. GitHub Actions will automatically deploy to Cloudflare Pages
3. Check the **Actions** tab to see deployment progress
4. Your site will be live at: `https://ramu-gurrapu-portfolio.pages.dev`

### Manual Deployment

You can also trigger deployment manually:

1. Go to **Actions** tab in GitHub
2. Click **"Deploy to Cloudflare Pages"** workflow
3. Click **"Run workflow"**
4. Select branch and click **"Run workflow"**

## Step 4: Custom Domain (Optional)

### Add Your Own Domain

1. Go to [Cloudflare Pages](https://dash.cloudflare.com/pages)
2. Click on your project
3. Go to **"Custom domains"** tab
4. Click **"Set up a custom domain"**
5. Enter your domain (e.g., `ramugurrapu.com`)
6. Follow the DNS setup instructions

### DNS Configuration

If your domain is on Cloudflare:
- DNS records will be added automatically

If your domain is elsewhere:
- Add a CNAME record pointing to `ramu-gurrapu-portfolio.pages.dev`

## Step 5: Verify Deployment

1. Visit your Cloudflare Pages URL
2. Check all sections load correctly:
   - Home / Hero section
   - About
   - Global Journey
   - Skills
   - Experience
   - Portfolio
   - Flute & Charity sections
   - Contact form
3. Test resume downloads
4. Check mobile responsiveness

## Troubleshooting

### Deployment Fails

**Check GitHub Actions logs:**
1. Go to **Actions** tab
2. Click on the failed workflow
3. Check error messages

**Common issues:**
- Secrets not set correctly (check spelling and values)
- API token expired or has wrong permissions
- Project name doesn't match

### Site Not Loading

**Check Cloudflare Pages:**
1. Go to Cloudflare Dashboard → Pages
2. Check deployment status
3. View deployment logs

### 404 Errors

- Check that `_redirects` file is in the root folder
- Verify all file paths are correct
- Check Cloudflare Pages build settings

## File Structure

```
.
├── .github/
│   └── workflows/
│       └── deploy-cloudflare.yml    # GitHub Actions workflow
├── index.html                       # Main portfolio page
├── _headers                         # Cloudflare headers config
├── _redirects                       # URL redirects
├── wrangler.toml                   # Cloudflare configuration
├── assets/                          # CSS, JS, images
└── resumes/                         # Resume HTML files
```

## Workflow Features

✅ **Automatic deployment** on push to main/master  
✅ **Pull request previews** for testing  
✅ **Manual deployment** option  
✅ **Caching** for faster builds  
✅ **Security headers** configured  
✅ **Performance optimization** with CDN  

## Performance Optimizations

The deployment includes:
- **CDN caching** for static assets
- **Gzip/Brotli compression** automatic
- **HTTP/2 and HTTP/3** support
- **Global edge network** (300+ locations)
- **Automatic SSL/TLS** certificates
- **DDoS protection** included

## Monitoring

### View Analytics

1. Go to Cloudflare Dashboard → Pages
2. Click on your project
3. View **Analytics** tab for:
   - Page views
   - Unique visitors
   - Bandwidth usage
   - Geographic distribution

### Deployment History

1. Go to your project in Cloudflare Pages
2. View **Deployments** tab
3. See all deployment history
4. Rollback to previous versions if needed

## Cost

- **Cloudflare Pages:** FREE (unlimited bandwidth)
- **GitHub Actions:** FREE (2,000 minutes/month)
- **Custom domain:** FREE (if you own the domain)

## Support

If you encounter issues:

1. Check [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
2. Check [GitHub Actions Docs](https://docs.github.com/en/actions)
3. Review deployment logs in both platforms

## Security Notes

⚠️ **Never commit secrets to the repository!**
- All sensitive data is stored in GitHub Secrets
- API tokens are encrypted
- Secrets are not visible in logs

## Next Steps

After successful deployment:

1. ✅ Set up custom domain
2. ✅ Configure email forwarding for contact form
3. ✅ Set up Google Analytics (optional)
4. ✅ Add sitemap.xml for SEO
5. ✅ Submit to Google Search Console

---

**Deployed by:** GitHub Actions + Cloudflare Pages  
**Last Updated:** 2026  
**Maintained by:** Ramu Gurrapu
