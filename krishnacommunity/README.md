# 🕉️ Krishna Consciousness Community Website

A beautiful, static devotional website for spreading Krishna Consciousness. This site includes community information, authentic Vaishnava prayers, and a contact form.

## 📁 Project Structure

```
Krishna-Community-Website/
│
├── index.html              # Home page
├── prayers.html            # Prayers and mantras page
├── contact.html            # Contact form page
│
├── assets/
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   ├── js/
│   │   └── main.js        # JavaScript for interactivity
│   └── images/
│       └── (add your devotional images here)
│
└── README.md              # This file
```

## 🌸 Features

- **Home Page**: Community introduction and links to authentic ISKCON resources
- **Prayers Page**: Complete text of traditional Vaishnava prayers including:
  - Mangalacharan Prayers
  - Guruvastakam
  - Guru Puja
  - Damodarastakam
  - Nrsimha Prayers
  - Govindam Adi Purusham
  - Gopi Gita
- **Contact Page**: Google Form integration for visitor inquiries
- **Fully Responsive**: Works beautifully on desktop, tablet, and mobile
- **Static Hosting Ready**: No server required - perfect for AWS S3

## 🚀 AWS S3 Deployment Instructions

### Step 1: Create an S3 Bucket

1. Log into your AWS Console
2. Navigate to S3 service
3. Click **"Create bucket"**
4. Enter a unique bucket name (e.g., `krishna-community-website`)
5. Select your preferred region
6. **Uncheck** "Block all public access" (we need public access for a website)
7. Acknowledge the warning
8. Click **"Create bucket"**

### Step 2: Enable Static Website Hosting

1. Open your newly created bucket
2. Go to the **Properties** tab
3. Scroll down to **"Static website hosting"**
4. Click **"Edit"**
5. Select **"Enable"**
6. Set **Index document**: `index.html`
7. Set **Error document**: `index.html`
8. Click **"Save changes"**
9. Note the **Bucket website endpoint** URL (e.g., `http://krishna-community-website.s3-website-us-east-1.amazonaws.com`)

### Step 3: Configure Bucket Policy for Public Access

1. Go to the **Permissions** tab
2. Scroll to **Bucket Policy**
3. Click **"Edit"**
4. Paste the following policy (replace `YOUR-BUCKET-NAME` with your actual bucket name):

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

### Step 4: Upload Your Website Files

1. Go to the **Objects** tab
2. Click **"Upload"**
3. Add all files:
   - `index.html`
   - `prayers.html`
   - `contact.html`
4. Click **"Add folder"** and upload the `assets` folder with all its contents
5. Click **"Upload"**

### Step 5: Access Your Website

Visit your bucket website endpoint URL. Your site is now live! 🎉

## 🔧 Google Form Setup Instructions

### Creating Your Contact Form:

1. Go to [Google Forms](https://forms.google.com)
2. Click **"+ Blank"** to create a new form
3. Add a title: "Contact Krishna Community"
4. Add three fields:
   - **Short answer**: "Name" (Required)
   - **Short answer**: "Email" (Required)
   - **Paragraph**: "Message" (Required)
5. Click **"Send"** button (top right)
6. Click the **"<>"** (embed) icon
7. Copy the iframe code
8. Open `contact.html` in a text editor
9. Replace the placeholder iframe code with your actual Google Form embed code

### Example of what you'll copy:
```html
<iframe src="https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform?embedded=true" 
        width="100%" height="800" frameborder="0" marginheight="0" marginwidth="0">
    Loading…
</iframe>
```

## 🎨 Customization

### Adding Your Own Images:
- Place devotional images (Krishna, Radha, Temple, Lotus, etc.) in `assets/images/`
- Update the background image in `style.css` (search for `background-image`)
- Update the Home page image in `index.html`

### Adding More Prayers:
Open `prayers.html` and add new prayer sections following the existing format:

```html
<section class="prayer-section">
    <h2>Prayer Name</h2>
    <div class="verse">
        <p>Verse in Sanskrit/Bengali</p>
        <p class="translation">English translation</p>
    </div>
</section>
```

### Changing Colors:
Edit the CSS variables in `assets/css/style.css`:

```css
:root {
    --primary-color: #ff9933;
    --secondary-color: #f4e4d7;
    --text-color: #333;
    --accent-color: #d4af37;
}
```

## 📱 Responsive Design

The website is fully responsive and will automatically adapt to:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (up to 767px)

## 🙏 Support

For questions about Krishna Consciousness, please visit:
- [Vedabase.io](https://vedabase.io)
- [Krishna.com](https://krishna.com)
- [Srila Prabhupada Books](https://srilaprabhupadabooks.com)

## 📄 License

This website is created for devotional service. Feel free to use and modify for spreading Krishna Consciousness.

---

**Hare Krishna! 🙏**

*All glories to Srila Prabhupada*
