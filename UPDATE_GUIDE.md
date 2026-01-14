# AASIFA INTERIORS Website - Complete Update Guide

This guide will help you update **ANY** content on your website without needing coding knowledge. Follow the simple instructions below to make changes.

---

## 📁 File Structure Overview

```
AASIFA INTERIORS/
├── index.html          # Main website file (all content)
├── styles.css          # Design and colors
├── script.js           # Interactive features
├── LOGO.jpg            # Your logo
└── images/
    └── portfolio/      # Portfolio images folder
        ├── kitchen.png
        ├── wardrobe.png
        ├── vanity.png
        ├── tv-unit.png
        ├── display-unit.png
        └── sofa.png
```

---

## 🎨 How to Change Colors

**File:** `styles.css`  
**Lines:** 6-15

To change the color scheme, edit these values:

```css
--color-primary: #D4AF37;        /* Main gold color */
--color-primary-light: #F4E4C1;  /* Light gold */
--color-primary-dark: #B8941F;   /* Dark gold */
```

**Example:** To make it blue instead of gold, change to:
```css
--color-primary: #1E90FF;        /* Blue */
--color-primary-light: #87CEEB;  /* Light blue */
--color-primary-dark: #104E8B;   /* Dark blue */
```

---

## 📱 How to Change WhatsApp Number

### 1. Floating WhatsApp Button
**File:** `index.html`  
**Line:** 341-345

Find this code and replace the number:
```html
<a href="https://wa.me/918274997878?text=...
```
Change `918274997878` to your new number (format: country code + number, no spaces or +)

### 2. Schedule a Meeting Button
**File:** `index.html`  
**Line:** 51-54

Same process - replace `918274997878` with your number.

### 3. Contact Form
**File:** `script.js`  
**Line:** 81

Find:
```javascript
const whatsappNumber = '918274997878';
```
Replace with your number.

### 4. Contact Section Phone Display
**File:** `index.html`  
**Lines:** 289-294

Update the displayed phone number:
```html
<p><a href="tel:+918274997878">+91 82749 97878</a></p>
```

---

## 🏠 How to Change Hero Section

### Change Hero Title
**File:** `index.html`  
**Lines:** 44-48

```html
<h1 class="hero-title animate-fade-in">
    <span class="hero-subtitle">Welcome to</span>
    AASIFA INTERIORS
</h1>
```

**To change:**
- Replace "Welcome to" with your text
- Replace "AASIFA INTERIORS" with your company name

### Change Hero Description
**File:** `index.html`  
**Line:** 49-51

```html
<p class="hero-description animate-fade-in-delay">
    Transforming Spaces into Timeless Masterpieces
</p>
```

Replace the text between `<p>` and `</p>`.

### Change Hero Background
**File:** `styles.css`  
**Line:** 229

To use a different background image:
```css
background: url('LOGO.jpg') center/cover no-repeat;
```

Replace `LOGO.jpg` with your image filename (must be in the same folder).

---

## 👥 How to Change About Us Section

### Change About Us Text
**File:** `index.html`  
**Lines:** 72-82

Find the about section paragraphs and edit the text:
```html
<p class="about-intro">
    Based in the heart of Kolkata, <strong>AASIFA INTERIORS</strong>...
</p>
```

### Change About Us Image
**File:** `index.html`  
**Line:** 67

```html
<img src="images/portfolio/kitchen.png" alt="AASIFA INTERIORS Design">
```

Replace `images/portfolio/kitchen.png` with your image path.

### Change Experience Badge
**File:** `index.html`  
**Lines:** 70-73

```html
<span class="badge-number">10+</span>
<span class="badge-text">Years of Excellence</span>
```

Change the numbers and text as needed.

---

## 🖼️ How to Change Portfolio Images

### Add New Portfolio Image

1. **Save your image** in the `images/portfolio/` folder
2. **Open** `index.html`
3. **Find** the portfolio section (around line 115)
4. **Copy** one of the existing portfolio items:

```html
<div class="portfolio-item">
    <div class="portfolio-image">
        <img src="images/portfolio/YOUR-IMAGE.png" alt="Description">
        <div class="portfolio-overlay">
            <div class="portfolio-info">
                <h3>Project Title</h3>
                <p>Project description</p>
            </div>
        </div>
    </div>
</div>
```

5. **Paste** it and change:
   - `YOUR-IMAGE.png` to your image filename
   - `Project Title` to your project name
   - `Project description` to your description

### Remove Portfolio Image

Simply **delete** the entire `<div class="portfolio-item">...</div>` block for the image you want to remove.

### Change Existing Portfolio Image

**File:** `index.html`  
**Lines:** 116-175 (Portfolio section)

Find the image you want to change and update:
```html
<img src="images/portfolio/kitchen.png" alt="Modern Kitchen Design">
```

Replace `kitchen.png` with your new image filename.

---

## 🔄 How to Change Our Process Section

**File:** `index.html`  
**Lines:** 186-243

Each process step looks like this:

```html
<div class="process-step">
    <div class="step-number">01</div>
    <div class="step-content">
        <i class="fas fa-comments"></i>
        <h3>Consultation</h3>
        <p>We begin with understanding your vision...</p>
    </div>
</div>
```

**To change:**
- Update the number in `<div class="step-number">01</div>`
- Change the title in `<h3>Consultation</h3>`
- Edit the description in `<p>...</p>`

**To add a new step:** Copy the entire `<div class="process-step">...</div>` block and paste it.

---

## 📧 How to Change Contact Information

### Change Location
**File:** `index.html`  
**Lines:** 257-262

```html
<h4>Location</h4>
<p>Kolkata, West Bengal, India</p>
```

### Change Business Hours
**File:** `index.html`  
**Lines:** 281-286

```html
<h4>Business Hours</h4>
<p>Mon - Sat: 10:00 AM - 7:00 PM</p>
```

### Change Contact Form Services
**File:** `index.html`  
**Lines:** 303-313

Add or remove services from the dropdown:
```html
<option value="Kitchen">Kitchen Design</option>
<option value="Wardrobe">Wardrobe</option>
```

---

## 🎯 How to Change Logo

1. **Replace** the `LOGO.jpg` file in the main folder with your new logo
2. **Keep the same filename** (`LOGO.jpg`) OR
3. **If using a different filename**, update these locations:

**Navigation Logo:**
- **File:** `index.html`
- **Line:** 26

```html
<img src="LOGO.jpg" alt="AASIFA INTERIORS Logo">
```

**Footer Logo:**
- **File:** `index.html`
- **Line:** 330

```html
<img src="LOGO.jpg" alt="AASIFA INTERIORS Logo">
```

---

## 📝 How to Change Footer Content

**File:** `index.html`  
**Lines:** 325-351

### Change Footer Tagline
**Line:** 332
```html
<p>Transforming Spaces into Timeless Masterpieces</p>
```

### Change Footer Links
**Lines:** 335-343
Add or remove links as needed.

### Change Copyright Year
**Line:** 349
```html
<p>&copy; 2026 AASIFA INTERIORS. All rights reserved.</p>
```

---

## 🎨 Advanced Customization

### Change Font Styles
**File:** `styles.css`  
**Lines:** 17-18

```css
--font-heading: 'Playfair Display', serif;
--font-body: 'Poppins', sans-serif;
```

To use different fonts, visit [Google Fonts](https://fonts.google.com/), select fonts, and update the link in `index.html` (line 17).

### Change Animation Speed
**File:** `styles.css`  
**Lines:** 26-28

```css
--transition-fast: 0.2s ease;
--transition-normal: 0.3s ease;
--transition-slow: 0.5s ease;
```

Increase numbers for slower animations, decrease for faster.

---

## 🚀 How to Publish Your Website

### Option 1: Simple Hosting (Recommended for Beginners)

1. **Netlify (Free)**
   - Go to [netlify.com](https://www.netlify.com/)
   - Drag and drop your entire `AASIFA INTERIORS` folder
   - Get a free website link instantly

2. **GitHub Pages (Free)**
   - Create a GitHub account
   - Upload your files to a repository
   - Enable GitHub Pages in settings

### Option 2: Custom Domain

1. Buy a domain from GoDaddy, Namecheap, etc.
2. Use the hosting service above
3. Connect your custom domain in their settings

---

## ⚠️ Important Tips

1. **Always make a backup** before editing files
2. **Test changes** by opening `index.html` in your browser
3. **Keep image sizes reasonable** (under 500KB for faster loading)
4. **Use consistent naming** for images (lowercase, no spaces)
5. **Save files with UTF-8 encoding** to avoid character issues

---

## 🆘 Common Issues & Solutions

### Images Not Showing
- Check the image path is correct
- Ensure image is in the right folder
- Check filename spelling (case-sensitive)

### WhatsApp Not Working
- Verify phone number format (no + or spaces)
- Test the link in a browser first

### Layout Looks Broken
- Make sure you didn't accidentally delete closing tags (`</div>`, `</p>`, etc.)
- Check for missing quotation marks

### Changes Not Visible
- Clear browser cache (Ctrl + F5)
- Make sure you saved the file
- Check you're editing the right file

---

## 📞 Need Help?

If you encounter any issues:
1. Double-check the line numbers in this guide
2. Make sure you saved all changes
3. Try refreshing your browser with Ctrl + F5
4. Restore from your backup and try again

---

**Last Updated:** January 2026  
**Version:** 1.0

---

## Quick Reference Checklist

- [ ] Changed WhatsApp number in all 4 locations
- [ ] Updated company name and tagline
- [ ] Added/replaced portfolio images
- [ ] Updated contact information
- [ ] Changed logo (if needed)
- [ ] Tested all WhatsApp links
- [ ] Checked website on mobile
- [ ] Made a backup of all files

---

**Remember:** Always test your changes by opening `index.html` in a web browser before publishing!
