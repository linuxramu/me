# Contact Form Setup Instructions

## Overview
The contact form is configured to use **Web3Forms** - a free, serverless form backend service that sends form submissions directly to your email.

## Setup Steps

### 1. Get Your Web3Forms Access Key (FREE)

1. Visit [https://web3forms.com](https://web3forms.com)
2. Click on "Get Started" or "Create Access Key"
3. Enter your email: **ramuoncloud@gmail.com**
4. Click "Create Access Key"
5. You'll receive an email with your unique access key
6. Copy the access key from the email

### 2. Update the Contact Form

1. Open `index.html`
2. Find this line (around line 1677):
   ```html
   <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
   ```
3. Replace `YOUR_ACCESS_KEY_HERE` with your actual access key from Web3Forms
4. Save the file

### 3. Test the Form

1. Deploy your changes to GitHub Pages
2. Visit your website
3. Fill out the contact form and submit
4. Check your email at **ramuoncloud@gmail.com**

## Features

✅ **Free Forever** - No credit card required
✅ **No Backend Required** - Works with static sites
✅ **Spam Protection** - Built-in honeypot and reCAPTCHA support
✅ **Email Notifications** - Instant email delivery
✅ **Custom Redirect** - Redirects back to your site after submission
✅ **Form Validation** - Client-side and server-side validation
✅ **Mobile Friendly** - Works on all devices

## Email Format

You'll receive emails with:
- **From**: The sender's name and email
- **Subject**: The subject they entered
- **Message**: Their full message
- **Reply-To**: Set to the sender's email for easy replies

## Troubleshooting

### Form not working?
1. Make sure you've replaced `YOUR_ACCESS_KEY_HERE` with your actual key
2. Check browser console for any JavaScript errors
3. Verify your email is correct in Web3Forms dashboard

### Not receiving emails?
1. Check your spam/junk folder
2. Verify the access key is correct
3. Make sure the email in Web3Forms matches ramuoncloud@gmail.com

### Want to customize?
- Change the redirect URL in the hidden input field
- Modify the success/error messages in `assets/js/main.js`
- Add more form fields as needed

## Alternative Options

If you prefer a different service:

### Option 1: Formspree (Also Free)
1. Visit [https://formspree.io](https://formspree.io)
2. Sign up with ramuoncloud@gmail.com
3. Create a new form
4. Replace the form action URL

### Option 2: EmailJS
1. Visit [https://www.emailjs.com](https://www.emailjs.com)
2. Set up email service
3. Update the form to use EmailJS SDK

### Option 3: Cloudflare Workers (Advanced)
Since you're using Cloudflare Pages, you can create a custom Worker to handle form submissions.

## Support

For Web3Forms support:
- Documentation: https://docs.web3forms.com
- Support: support@web3forms.com

For form customization help, contact your developer.
