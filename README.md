# 🌐 Hosting Multiple Static Websites in a Single S3 Bucket Using CloudFront and Route 53

## 🧭 Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Step 1 — Prepare S3 Bucket](#step-1--prepare-s3-bucket)
5. [Step 2 — Upload Website Files](#step-2--upload-website-files)
6. [Step 3 — Create Separate CloudFront Distributions](#step-3--create-separate-cloudfront-distributions)
7. [Step 4 — Configure Route 53 Subdomains](#step-4--configure-route-53-subdomains)
8. [Step 5 — (Optional) Configure SSL Certificates](#step-5--optional-configure-ssl-certificates)
9. [Step 6 — Test and Validate](#step-6--test-and-validate)
10. [Troubleshooting](#troubleshooting)
11. [References](#references)

---

## 🪶 Overview

This guide demonstrates how to **host multiple static websites** (for example, `site1.devops-ssr.site` and `site2.devops-ssr.site`) within a **single Amazon S3 bucket** using:

- **Amazon S3** for private storage  
- **CloudFront** for global content delivery  
- **Route 53** for DNS and domain management  

Each website gets its own **CloudFront distribution** and **Route 53 record**, pointing to its folder in the shared S3 bucket.

---

## 🏗 Architecture
User
↓
Route53 (subdomain)
↓
CloudFront Distribution (per site)
↓
Private S3 Bucket (Origin)


Example:
- **S3 Bucket:** `my-static-websites`
  - `/site1/` → website 1 files  
  - `/site2/` → website 2 files  
- **CloudFront:**
  - Distribution A → Origin Path `/site1`
  - Distribution B → Origin Path `/site2`
- **Route 53:**
  - `site1.devops-ssr.site` → CloudFront A  
  - `site2.devops-ssr.site` → CloudFront B  

---

## 🧰 Prerequisites
- AWS account  
- Registered domain (e.g., `devops-ssr.site`)  
- Domain managed in Route 53  
- Website build files (HTML/CSS/JS)  
- AWS CLI or console access  
- (Optional) ACM certificate for HTTPS  

---

## 🔹 Step 1 — Prepare S3 Bucket
1. Go to **S3 → Create bucket**
   - Name: `my-static-websites`
   - Region: `us-east-1`
   - Block all public access ✅  
   - Static website hosting ✅ Enabled
2. Note the **Bucket ARN**.
3. Create folders:


/site1/
/site2/


---

## 🔹 Step 2 — Upload Website Files
Upload builds to respective folders:


my-static-websites/
├── site1/
│ ├── index.html
│ └── assets/
└── site2/
├── index.html
└── assets/

✅ Each folder has its own `index.html` and the bucket remains private.
(We are using CloudFront to reach our website content present in S3)
---

## 🔹 Step 3 — Create Separate CloudFront Distributions

### For Site 1
1. **CloudFront → Create Distribution**
2. **Origin Type:** Amazon S3
3. **S3 Origin:** Select your S3 Bucket (and Bucket endpoint ✅)
4. **Origin path:** `/site1` 
5. **Recommended Settings:** Yes, Allow private S3 bucket access to CloudFront
6. **Web Application Firewall (WAF):** Do not enable security options
7. **Create distribution.**
CloudFront distribution will take around 10 minutes for creation.

Make following changes after creation of CloudFront distribution
8. **Default root object:** `index.html` 
9. **Origin access:** 
10. **Viewer protocol policy:** Redirect HTTP→HTTPS  

Repeat for Site 2 using `/site2`.

After creation, note:

Site 1 → d123.cloudfront.net
Site 2 → d456.cloudfront.net

---

## 🔹 Step 4 — Configure Route 53 Subdomains
1. Route 53 → Hosted Zones → `devops-ssr.site`
2. Add records:

| Record name | Type | Value | Alias | Routing |
|--------------|------|--------|--------|----------|
| `site1.devops-ssr.site` | A | CloudFront A | ✅ | Simple |
| `site2.devops-ssr.site` | A | CloudFront B | ✅ | Simple |

---

## 🔹 Step 5 — (Optional) Configure SSL Certificates
(It can also be requested via CloudFront)

1. AWS Certificate Manager (`us-east-1`)
2. Request a public certificate for:

*.devops-ssr.site
devops-ssr.site

3. Validate via DNS (Route 53 auto-adds records) 
4. Save and deploy.

## 🔹 Step 6 — Configure Route 53 Subdomains in CloudFront
1. CloudFront → Distributions → General → Alternate Domain Name → Add `site1.devops-ssr.site`
2. Edit each CloudFront distribution → Attach certificate 
---

## 🔹 Step 7 — Test and Validate
After CloudFront deploys, test:

https://site1.devops-ssr.site

https://site2.devops-ssr.site

✅ Checklist  
- Both sites resolve correctly  
- HTTPS works  
- Cache invalidations work  
- Bucket is private  

---

## 📚 References
- [Amazon S3 Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)  
- [CloudFront Docs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)  
- [Route 53 Docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

---

