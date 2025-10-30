# 🚀 Quick Start Guide

Welcome! This guide will help you get your Krishna Consciousness community website live in minutes.

## ✅ Pre-Launch Checklist

### 1. Customize Content (Optional but Recommended)

- [ ] **Update Contact Information** (contact.html)
  - Replace placeholder email: `info@krishnacommunity.org`
  - Replace placeholder phone: `+1 (555) 123-4567`
  - Update office hours and program schedule

- [ ] **Customize Community Name** (all HTML files)
  - Search for "Krishna Consciousness Community"
  - Replace with your actual community/temple name

- [ ] **Add Your Temple Address** (contact.html)
  - Add physical address in the "Visit Our Community" section

### 2. Set Up Google Form (Required for Contact Page)

- [ ] Go to [Google Forms](https://forms.google.com)
- [ ] Create a new form titled "Contact Krishna Community"
- [ ] Add three fields:
  - Name (Short answer - Required)
  - Email (Short answer - Required) 
  - Message (Paragraph - Required)
- [ ] Click **Send** → Click **<>** (Embed icon)
- [ ] Copy the iframe code
- [ ] Open `contact.html` and replace the placeholder section with your iframe
- [ ] Save the file

### 3. Add Images (Optional)

- [ ] Add a hero background image named `hero-bg.jpg` to `assets/images/`
  - Recommended size: 1920x1080px
  - Suggestions: Radha-Krishna deities, temple, lotus flowers, Vrindavan
- [ ] See `assets/images/README.md` for detailed image guidelines

### 4. Test Locally (Recommended)

**Option A: Using a Web Browser**
- [ ] Open `index.html` in your web browser
- [ ] Click through all navigation links
- [ ] Test on mobile view (resize browser window)
- [ ] Verify all links work

**Option B: Using a Local Server (Better)**
```bash
# If you have Python installed:
python -m http.server 8000

# Then open: http://localhost:8000
```

## 🌐 Deploy to AWS S3 (Static Website Hosting)

### Step 1: Create S3 Bucket

1. Log into [AWS Console](https://console.aws.amazon.com)
2. Go to **S3** service
3. Click **"Create bucket"**
4. Enter bucket name: `krishna-community-website` (must be globally unique)
5. Choose your region (e.g., us-east-1)
6. **UNCHECK** "Block all public access"
7. Acknowledge the warning
8. Click **"Create bucket"**

### Step 2: Enable Static Website Hosting

1. Open your bucket
2. Go to **Properties** tab
3. Scroll to **"Static website hosting"**
4. Click **"Edit"**
5. Select **"Enable"**
6. Index document: `index.html`
7. Error document: `index.html`
8. Click **"Save changes"**
9. **Copy the Bucket website endpoint URL** (you'll need this!)

### Step 3: Set Bucket Policy

1. Go to **Permissions** tab
2. Scroll to **"Bucket Policy"**
3. Click **"Edit"**
4. Paste this policy (replace `YOUR-BUCKET-NAME`):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
```

5. Click **"Save changes"**

### Step 4: Upload Files

1. Go to **Objects** tab
2. Click **"Upload"**
3. **Add files**: Select `index.html`, `prayers.html`, `contact.html`
4. Click **"Add folder"**: Select the entire `assets` folder
5. Click **"Upload"**
6. Wait for upload to complete

### Step 5: Visit Your Website! 🎉

1. Go back to **Properties** → **Static website hosting**
2. Click on the **Bucket website endpoint** URL
3. Your website is now LIVE!

Example URL: `http://krishna-community-website.s3-website-us-east-1.amazonaws.com`

## 🔧 Post-Launch Tasks

### Connect a Custom Domain (Optional)

To use your own domain (e.g., `www.krishnacommunity.org`):

1. **Using Route 53:**
   - Register domain or transfer existing domain to Route 53
   - Create hosted zone
   - Add alias record pointing to S3 bucket
   
2. **Using External Domain Provider:**
   - Add CNAME record pointing to your S3 website endpoint

### Set Up HTTPS (Recommended)

For secure HTTPS connection:

1. Create **CloudFront distribution** pointing to your S3 bucket
2. Request **SSL certificate** via AWS Certificate Manager
3. Attach certificate to CloudFront distribution
4. Update DNS to point to CloudFront domain

**Detailed Guide:** [AWS CloudFront with S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-cloudfront-walkthrough.html)

### Enable Form Submissions

Your Google Form will automatically collect responses at:
- **Google Forms Dashboard:** https://forms.google.com
- View responses in real-time
- Set up email notifications for new submissions
- Export to Google Sheets

## 📊 Monitor Your Website

### Google Analytics (Optional)

Add tracking to see visitor statistics:

1. Create [Google Analytics](https://analytics.google.com) account
2. Get your tracking code
3. Add before `</head>` in all HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🆘 Troubleshooting

### Website Shows 403 Forbidden
- Check bucket policy is correctly applied
- Ensure "Block public access" is OFF
- Verify file permissions

### Images Not Loading
- Ensure images are in `assets/images/` folder
- Check file names match exactly (case-sensitive)
- Verify images were uploaded to S3

### Google Form Not Showing
- Ensure you replaced the placeholder with actual iframe code
- Check iframe src URL is valid
- Test form URL directly in browser

### Mobile Menu Not Working
- Ensure `main.js` is uploaded
- Check browser console for JavaScript errors
- Clear browser cache

## 📞 Need Help?

- **AWS S3 Documentation:** https://docs.aws.amazon.com/s3/
- **Google Forms Help:** https://support.google.com/docs/answer/6281888
- **HTML/CSS Reference:** https://developer.mozilla.org/

## 🎯 Future Enhancements

Consider adding:
- [ ] Blog section for posting articles
- [ ] Event calendar
- [ ] Photo gallery
- [ ] Audio/video library
- [ ] Online donation system
- [ ] Newsletter subscription
- [ ] Multi-language support

---

## 🙏 Final Note

This website is meant to serve in spreading Krishna Consciousness. May it help many souls return to their eternal loving relationship with Krishna!

**Hare Krishna Hare Krishna Krishna Krishna Hare Hare**  
**Hare Rama Hare Rama Rama Rama Hare Hare**

*All glories to Srila Prabhupada!*

---

**Questions?** Update the contact information and let visitors reach you through the Google Form! 🌸
