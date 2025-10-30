# 🖼️ Images Directory

This folder is for storing devotional images used throughout the website.

## Recommended Images to Add

### 1. Hero Background Image
**Filename:** `hero-bg.jpg`  
**Recommended Size:** 1920x1080px  
**Description:** Beautiful devotional image for the hero section background  
**Suggestions:**
- Radha Krishna deity picture
- Beautiful temple architecture
- Lotus flowers
- Vrindavan scenery
- Srila Prabhupada image

**Note:** The CSS currently references `hero-bg.jpg`. If you add a background image with this name, it will automatically appear on all hero sections.

### 2. Optional Additional Images

You can add more images for future enhancements:

- **logo.png** - Community or ISKCON logo (200x200px)
- **temple.jpg** - Your local temple photo
- **deity.jpg** - Deity darshan photos
- **events/** - Create a subfolder for event photos
- **gallery/** - Create a subfolder for community photos

## Image Guidelines

### Format
- Use **JPG** for photos
- Use **PNG** for logos and graphics with transparency
- Use **WebP** for better compression (optional)

### Size Optimization
- **Hero images:** Max 1920px wide
- **Thumbnails:** 400x400px
- **Content images:** 800-1200px wide
- Keep file sizes under 500KB for faster loading

### Free Devotional Image Resources

1. **ISKCON Official Media**
   - Contact your local ISKCON temple for authorized images
   - Use only authorized deity photos

2. **Free Stock Photo Sites** (for backgrounds)
   - Unsplash.com (search: lotus, temple, India, spiritual)
   - Pexels.com (search: meditation, spiritual, temple)
   - Pixabay.com

3. **Create Your Own**
   - Take photos at your local temple (with permission)
   - Capture beautiful natural scenes (sunrises, flowers, nature)

## Important Notes

⚠️ **Copyright & Respect:**
- Only use images you have permission to use
- Respect the sanctity of deity images
- Follow ISKCON guidelines for deity photography
- Give proper credit when required

🙏 **Devotional Sensitivity:**
- Use tasteful, respectful images
- Avoid commercial or inappropriate imagery
- Focus on devotional mood and spiritual atmosphere

## How to Add Images

1. Place your images in this folder (`assets/images/`)
2. Update the image references in the HTML files
3. For the hero background, name your image `hero-bg.jpg`

Example HTML:
```html
<img src="assets/images/your-image.jpg" alt="Description">
```

Example CSS (for backgrounds):
```css
background-image: url('../images/your-image.jpg');
```

## Current Image References in Code

- `style.css` line ~181: `url('../images/hero-bg.jpg')` - Hero section background

---

**May your website serve in spreading Krishna Consciousness! 🙏**

*Hare Krishna!*
