# ISKCON Guna - Static Website

![ISKCON Logo](https://img.shields.io/badge/ISKCON-Guna-blue?style=for-the-badge)
![Static Website](https://img.shields.io/badge/Type-Static%20Website-green?style=for-the-badge)
![AWS S3](https://img.shields.io/badge/Hosting-AWS%20S3-orange?style=for-the-badge)

A beautiful, devotional static website for ISKCON Guna, featuring a Krishna-blue theme and responsive design. This website is ready to be hosted on AWS S3 with static website hosting enabled.

---

## 📖 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Pages](#pages)
- [Customization Guide](#customization-guide)
- [AWS S3 Deployment Instructions](#aws-s3-deployment-instructions)
- [Post-Deployment Configuration](#post-deployment-configuration)
- [Maintenance](#maintenance)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

---

## 🕉️ Project Overview

This is a static, multi-page website for ISKCON Guna that showcases:
- The temple's mission and spiritual lineage
- Daily temple schedule and deity worship information
- Activities and preaching programs
- Contact information and inquiry forms

The website is built with pure HTML5 and CSS3, requiring no server-side processing, making it perfect for AWS S3 static website hosting.

---

## ✨ Features

- **Krishna-Blue Theme**: Beautiful devotional color scheme with gold accents
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Fast Loading**: Minimal dependencies, optimized for performance
- **Easy to Maintain**: Clean HTML structure with well-commented code
- **Ready for S3**: All internal links work with S3 static hosting
- **Google Integrations**: Support for Google Forms and Google Maps
- **Accessibility**: Semantic HTML and proper ARIA labels

---

## 📁 Project Structure

```
ISKCON-Guna/
│
├── index.html                 # Home page
├── about.html                 # About Us page
├── activities.html            # Activities & Preaching page
├── contact.html               # Contact Us page
├── README.md                  # This file
│
└── assets/
    ├── css/
    │   └── style.css          # Main stylesheet
    │
    ├── img/                   # Images directory
    │   ├── radha-govinda.jpg  # Deity images (add your own)
    │   ├── temple-scene-1.jpg # Temple photos (add your own)
    │   └── temple-scene-2.jpg # Temple photos (add your own)
    │
    └── js/                    # JavaScript directory (for future use)
```

---

## 📄 Pages

### 1. **Home (index.html)**
- Welcome message with Krishna-blue hero section
- Introduction to ISKCON Guna's mission
- Deity images of Sri Sri Radha-Govinda
- Links to ISKCON resources (iskcon.org, vedabase.io, krishna.com)
- Call-to-action sections

### 2. **About Us (about.html)**
- Temple history and mission statement
- Daily temple schedule with detailed timings
- Importance of deity worship
- Spiritual lineage from Lord Krishna to ISKCON Guna
- Community service information

### 3. **Activities & Preaching (activities.html)**
- Sunday Feast Program details
- Book Distribution information
- Harinama Sankirtan (street chanting)
- Youth Programs
- Bhakti Vriksha / Home Programs
- Volunteer opportunities

### 4. **Contact Us (contact.html)**
- Temple address, phone, and email
- Embedded Google Form for inquiries
- Alternative HTML contact form
- Google Maps integration
- FAQ section
- Social media links

---

## 🎨 Customization Guide

### Update Contact Information

1. Open `contact.html`
2. Replace placeholder text in the contact information section:
   - Temple address
   - Phone numbers
   - Email addresses
   - Temple hours

### Add Google Form

1. Create a Google Form at [Google Forms](https://docs.google.com/forms)
2. Click "Send" → Select "<>" (Embed HTML)
3. Copy the iframe code
4. In `contact.html`, find the Google Form section and replace the placeholder

### Add Google Maps

1. Go to [Google Maps](https://www.google.com/maps)
2. Search for your temple location
3. Click "Share" → "Embed a map"
4. Copy the iframe code
5. In `contact.html`, replace the map placeholder with your iframe

### Add Images

1. Place your images in the `assets/img/` directory
2. Recommended images:
   - `radha-govinda.jpg` - Your temple deities
   - `temple-scene-1.jpg` - Temple interior
   - `temple-scene-2.jpg` - Evening arati or similar
3. Ensure images are optimized (recommended: under 500KB each)

### Update Social Media Links

In `contact.html`, update the social media section with your actual profile URLs:
```html
<a href="https://facebook.com/yourpage" target="_blank">Facebook</a>
<a href="https://instagram.com/yourprofile" target="_blank">Instagram</a>
<a href="https://youtube.com/yourchannel" target="_blank">YouTube</a>
```

### Modify Colors

To change the color scheme, edit `assets/css/style.css`:
```css
:root {
    --krishna-blue: #1e3a8a;        /* Primary blue color */
    --krishna-blue-light: #3b82f6;  /* Lighter blue */
    --gold-accent: #d4af37;         /* Gold accent color */
    --cream-bg: #fef9f3;            /* Background color */
}
```

---

## 🚀 AWS S3 Deployment Instructions

### Prerequisites

- AWS Account ([Create one here](https://aws.amazon.com/))
- Basic familiarity with AWS Console

### Step 1: Create an S3 Bucket

1. **Log in to AWS Console**: https://console.aws.amazon.com/
2. **Navigate to S3**: Search for "S3" in the services menu
3. **Create Bucket**:
   - Click "Create bucket"
   - **Bucket name**: Choose a unique name (e.g., `iskcon-guna-website`)
   - **Region**: Select your preferred region (e.g., `ap-south-1` for Mumbai)
   - **Uncheck** "Block all public access" (required for website hosting)
   - Check the warning acknowledgment box
   - Click "Create bucket"

### Step 2: Enable Static Website Hosting

1. **Open your bucket**: Click on the bucket name
2. **Go to Properties tab**: Scroll to the bottom
3. **Static website hosting**:
   - Click "Edit"
   - Select "Enable"
   - **Index document**: `index.html`
   - **Error document**: `index.html` (or create a custom 404.html)
   - Click "Save changes"
4. **Note the endpoint URL**: You'll see something like:
   ```
   http://iskcon-guna-website.s3-website-ap-south-1.amazonaws.com
   ```

### Step 3: Configure Bucket Policy

1. **Go to Permissions tab**
2. **Bucket Policy**: Click "Edit"
3. **Paste this policy** (replace `YOUR-BUCKET-NAME` with your actual bucket name):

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

4. Click "Save changes"

### Step 4: Upload Website Files

#### Option A: Using AWS Console (Recommended for beginners)

1. **Go to Objects tab**
2. **Click "Upload"**
3. **Add files and folders**:
   - Upload all HTML files (index.html, about.html, activities.html, contact.html, README.md)
   - Upload the entire `assets` folder
4. **Click "Upload"**
5. **Wait for completion**

#### Option B: Using AWS CLI (For advanced users)

```bash
# Install AWS CLI first: https://aws.amazon.com/cli/

# Configure AWS CLI
aws configure

# Sync your local directory to S3
aws s3 sync . s3://YOUR-BUCKET-NAME --exclude ".git/*" --exclude "README.md"

# Verify upload
aws s3 ls s3://YOUR-BUCKET-NAME --recursive
```

### Step 5: Test Your Website

1. **Copy the S3 website endpoint URL** from the Properties tab
2. **Open in a browser**: Test all pages and links
3. **Verify**:
   - All pages load correctly
   - Images display properly
   - Navigation works
   - Responsive design functions on mobile

### Step 6: Optional - Set Up CloudFront CDN

For better performance and HTTPS support:

1. **Go to CloudFront**: In AWS Console
2. **Create Distribution**:
   - Origin Domain: Your S3 website endpoint (NOT the bucket URL)
   - Default Root Object: `index.html`
   - Enable "Compress Objects Automatically"
3. **Wait for deployment** (15-20 minutes)
4. **Access via CloudFront URL**: You'll get a URL like:
   ```
   https://d1234567890.cloudfront.net
   ```

### Step 7: Optional - Custom Domain Setup

To use your own domain (e.g., www.iskconguna.org):

1. **Register domain** (Route 53, GoDaddy, Namecheap, etc.)
2. **Create CloudFront distribution** (see Step 6)
3. **In Route 53** (or your DNS provider):
   - Create an A record (alias) pointing to CloudFront distribution
4. **In CloudFront**:
   - Add alternate domain name (CNAME)
   - Request SSL certificate via AWS Certificate Manager (free)

---

## ⚙️ Post-Deployment Configuration

### Update Links and Forms

After deployment, remember to:

1. ✅ Add your Google Form embed URL
2. ✅ Add your Google Maps embed URL
3. ✅ Update all contact information
4. ✅ Add actual temple images
5. ✅ Update social media links
6. ✅ Test all forms and links

### Set Up Analytics

Add Google Analytics to track visitors:

1. Create a Google Analytics account
2. Add the tracking code before `</head>` in all HTML files:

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

---

## 🔧 Maintenance

### Updating Content

1. **Edit HTML files locally**
2. **Test changes** by opening files in a browser
3. **Upload to S3**:
   - Via AWS Console: Upload → Select files → Upload
   - Via AWS CLI: `aws s3 sync . s3://YOUR-BUCKET-NAME`

### Cache Invalidation (if using CloudFront)

After updating files:

```bash
# Invalidate all files
aws cloudfront create-invalidation --distribution-id YOUR-DIST-ID --paths "/*"
```

Or via AWS Console: CloudFront → Distributions → Invalidations tab

---

## 🐛 Troubleshooting

### Website shows 403 Forbidden

- **Check bucket policy**: Ensure it's set to allow public read
- **Check static website hosting**: Must be enabled
- **Check file permissions**: Files should be publicly readable

### Images not loading

- **Check file paths**: Ensure `assets/img/filename.jpg` exists
- **Check file upload**: Verify images were uploaded to S3
- **Check file names**: Must match exactly (case-sensitive)

### CSS not applying

- **Check style.css upload**: Verify `assets/css/style.css` exists in S3
- **Clear browser cache**: Force refresh with Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)

### Links not working

- **Use relative paths**: All internal links should be relative (e.g., `about.html` not `/about.html`)
- **Check file names**: Must match exactly (case-sensitive)

---

## 📞 Support

For questions or assistance:

- **ISKCON Official**: [www.iskcon.org](https://www.iskcon.org)
- **AWS S3 Documentation**: [AWS S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- **Web Development Help**: Contact your local web developer

---

## 📝 License & Credits

This website is created for **ISKCON Guna** to spread Krishna consciousness.

**Founder-Acharya**: His Divine Grace A.C. Bhaktivedanta Swami Prabhupada

**Hare Krishna 🙏**

---

## 🙏 Acknowledgments

All glories to Sri Sri Radha-Govinda and to Srila Prabhupada, who has given us the opportunity to serve in this wonderful mission of spreading Krishna consciousness.

> "Always think of Me, become My devotee, worship Me and offer your homage unto Me. Thus you will come to Me without fail. I promise you this because you are My very dear friend."
> 
> **— Bhagavad Gita 18.65**

---

**Last Updated**: October 2025  
**Version**: 1.0.0
