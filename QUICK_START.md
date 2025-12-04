# Quick Start Guide - Darshan Bole Portfolio

## 🚀 Launch Your Portfolio in 3 Steps

### Step 1: Verify Your Files
Make sure you have all the required files:
```
✓ index.html
✓ portfolio-details.html
✓ assets/ folder with all resources
✓ forms/ folder
```

### Step 2: Open the Portfolio
**Option A: Direct File Access (Simplest)**
- Double-click on `index.html`
- Your default browser will open the portfolio

**Option B: Local Server (Recommended for full features)**

**Using Python:**
```bash
# Navigate to the folder
cd "C:\Users\darsh\OneDrive\Desktop\MyResume-1.0.0"

# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

**Using PHP:**
```bash
cd "C:\Users\darsh\OneDrive\Desktop\MyResume-1.0.0"
php -S localhost:8000

# Then open: http://localhost:8000
```

**Using VS Code Live Server Extension:**
1. Install "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Step 3: Customize (Optional)

#### Update Profile Picture
Replace these image files:
- `assets/img/profile-img.jpg` - Your professional photo
- `assets/img/hero-bg.jpg` - Background image

#### Add Your GitHub Username
Search and replace in both HTML files:
- Find: `github.com/darshanbole`
- Replace with: `github.com/YOUR_GITHUB_USERNAME`

## 📝 Important Customizations

### 1. Update Meta Tags (for better SEO)
Already optimized with:
- ✅ Your name in titles
- ✅ Professional descriptions
- ✅ Relevant keywords
- ✅ Contact information

### 2. Navigation is Ready
All menu items link correctly:
- Home → Hero section
- About → About section
- Experience → Resume/Experience section
- Projects → Portfolio section
- Skills → Skills section
- Contact → Contact form

### 3. Social Links are Set
- LinkedIn: https://www.linkedin.com/in/darshanbole
- Email: darshanbole54@gmail.com
- GitHub: https://github.com/darshanbole

## 🎨 Optional Enhancements

### Add Real Project Images
Replace placeholder images in `assets/img/masonry-portfolio/`:
1. masonry-portfolio-1.jpg → Smart Crop Advisor screenshot
2. masonry-portfolio-2.jpg → E-Commerce Platform screenshot
3. masonry-portfolio-3.jpg → Task Management App screenshot
4. masonry-portfolio-4.jpg → AI Chatbot screenshot
5. masonry-portfolio-5.jpg → Dashboard screenshot
6. masonry-portfolio-6.jpg → Fitness Tracker screenshot

### Add Your Profile Photo
Replace `assets/img/profile-img.jpg` with your professional headshot
- Recommended size: 400x400px or 800x800px
- Format: JPG or PNG
- Keep the filename the same

### Configure Contact Form
Edit `forms/contact.php`:
```php
$receiving_email_address = 'darshanbole54@gmail.com';
```

## 🌐 Deploy Online

### Option 1: GitHub Pages (Free)
```bash
# Initialize git repository
git init
git add .
git commit -m "Initial portfolio commit"

# Create repository on GitHub named: darshanbole.github.io
# Push to GitHub
git remote add origin https://github.com/darshanbole/darshanbole.github.io.git
git branch -M main
git push -u origin main

# Your site will be live at: https://darshanbole.github.io
```

### Option 2: Netlify (Free)
1. Go to https://netlify.com
2. Drag and drop your folder
3. Site will be live in seconds!

### Option 3: Vercel (Free)
1. Go to https://vercel.com
2. Import your GitHub repository
3. Deploy with one click!

## ✅ Pre-Launch Checklist

Before going live, verify:
- [ ] All links work correctly
- [ ] Social media links are updated
- [ ] Profile picture is added
- [ ] Project images are added
- [ ] Contact form email is configured
- [ ] All text content is reviewed
- [ ] Test on mobile devices
- [ ] Test on different browsers
- [ ] Check all sections scroll smoothly

## 🆘 Troubleshooting

**Problem: Page doesn't load properly**
- Solution: Use a local server instead of opening the file directly

**Problem: Contact form doesn't work**
- Solution: Configure `forms/contact.php` with your email settings
- Alternative: Use form services like Formspree or Netlify Forms

**Problem: Images don't show**
- Solution: Check file paths and ensure images exist in `assets/img/`

**Problem: Navigation doesn't work**
- Solution: Ensure you're using a web server, not opening file:// directly

## 📞 Need Help?

Contact Darshan Bole:
- Email: darshanbole54@gmail.com
- LinkedIn: https://www.linkedin.com/in/darshanbole

---

**Your professional portfolio is ready! 🎉**

Open `index.html` in your browser to see your live portfolio!
