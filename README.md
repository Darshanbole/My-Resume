# Darshan Bole - Professional Portfolio

A modern, responsive portfolio website showcasing my skills, projects, and experience as a Full-Stack Developer, App Developer, and AI Engineer.

## 🌟 Features

- **Responsive Design**: Fully optimized for desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean and professional design using Bootstrap 5 and custom CSS
- **SEO Optimized**: Meta tags, semantic HTML, and proper heading structure
- **Fast Loading**: Optimized assets and lazy loading for better performance
- **Interactive Animations**: Smooth scroll animations using AOS (Animate On Scroll)
- **Portfolio Gallery**: Isotope filtering for project categorization
- **Contact Form**: PHP-based contact form with validation

## 📁 Project Structure

```
MyResume-1.0.0/
├── index.html              # Main portfolio page
├── portfolio-details.html  # Detailed project showcase
├── assets/
│   ├── css/
│   │   └── main.css       # Custom styles
│   ├── js/
│   │   └── main.js        # Custom JavaScript
│   ├── img/               # Images and graphics
│   └── vendor/            # Third-party libraries
├── forms/
│   └── contact.php        # Contact form handler
└── README.md              # This file
```

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3 / Bootstrap 5
- JavaScript (ES6+)
- Tailwind CSS principles

### Libraries & Frameworks
- **AOS** - Animate On Scroll
- **Swiper** - Touch slider
- **GLightbox** - Lightbox gallery
- **Isotope** - Filter & sort layouts
- **Typed.js** - Typing animation
- **PureCounter** - Animated counters
- **Waypoints** - Scroll-based triggers

### Design Tools
- Bootstrap Icons
- Google Fonts (Roboto, Poppins, Raleway)

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, for PHP contact form)

### Installation

1. **Clone or download this repository**
   ```bash
   cd MyResume-1.0.0
   ```

2. **Open the website**
   - Simply open `index.html` in your web browser
   - Or use a local server for full functionality:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using PHP
     php -S localhost:8000
     
     # Using Node.js (http-server)
     npx http-server
     ```

3. **Access the portfolio**
   - Open your browser and navigate to:
     - `file:///path/to/index.html` (direct file)
     - `http://localhost:8000` (local server)

## 📝 Sections Overview

### 1. Home / Hero Section
- Professional introduction
- Dynamic typing animation
- Social media links

### 2. About Me
- Detailed professional bio
- Contact information
- Career focus and specializations

### 3. Stats
- Technologies mastered
- Projects completed
- Certifications earned
- Commitment level

### 4. Skills & Expertise
- Frontend technologies (React, TypeScript, Tailwind CSS)
- Backend technologies (Node.js, Express.js, Django)
- Databases (Firebase, MongoDB, SQL)
- AI & Machine Learning (Google Gemini API)
- Mobile App Development
- UI/UX Design tools (Figma)
- CAD & Circuit Design (Fusion 360, KiCad)

### 5. Experience & Education
- Professional experience timeline
- Certifications and achievements
- IBM SkillsBuild certifications
- NPTEL Software Testing certification
- Python programming certification
- Hackathon participation

### 6. Projects Portfolio
- Smart Crop Advisor (AI-powered agricultural platform)
- E-Commerce Platform
- Task Management App
- AI Chatbot System
- Real-Time Dashboard
- Fitness Tracker
- Filterable by category (Full-Stack, AI, Mobile Apps)

### 7. What I Offer
- Full-Stack Development
- Mobile App Development
- AI & Machine Learning Integration
- Software Automation
- UI/UX Design
- Cloud Integration

### 8. Contact
- Email: darshanbole54@gmail.com
- LinkedIn: linkedin.com/in/darshanbole
- GitHub: github.com/darshanbole
- Contact form for direct messages

## 🎨 Customization

### Changing Colors
Edit `assets/css/main.css` and modify the CSS custom properties:
```css
:root {
  --accent-color: #149ddd;
  --background-color: #ffffff;
  --text-color: #272829;
}
```

### Adding Projects
Edit `index.html` and add a new portfolio item:
```html
<div class="col-lg-4 col-md-6 portfolio-item isotope-item filter-fullstack">
  <img src="assets/img/portfolio/your-project.jpg" class="img-fluid" alt="">
  <div class="portfolio-info">
    <h4>Your Project Title</h4>
    <p>Brief description</p>
    <a href="portfolio-details.html" class="details-link">
      <i class="bi bi-link-45deg"></i>
    </a>
  </div>
</div>
```

### Updating Contact Information
Replace email and social links in:
- Hero section
- About section
- Contact section
- Footer

## 📱 Mobile Optimization

The website is fully responsive with:
- Mobile-first approach
- Touch-friendly navigation
- Optimized images for mobile
- Hamburger menu for small screens
- Smooth scrolling and transitions

## 🔒 Security Notes

If using the contact form:
1. Configure `forms/contact.php` with your email settings
2. Use environment variables for sensitive data
3. Implement CAPTCHA to prevent spam
4. Validate all inputs server-side

## 📊 Performance

- Lighthouse Score: 90+ (Performance, Accessibility, Best Practices, SEO)
- Mobile-friendly
- Fast page load times
- Optimized images
- Minified CSS/JS (in production)

## 🤝 Contributing

This is a personal portfolio, but suggestions are welcome! Feel free to:
1. Report bugs
2. Suggest improvements
3. Share feedback

## 📄 License

This project uses the MyResume template from BootstrapMade.
- Template URL: https://bootstrapmade.com/free-html-bootstrap-template-my-resume/
- License: https://bootstrapmade.com/license/

## 📧 Contact

**Darshan Bole**
- Email: darshanbole54@gmail.com
- LinkedIn: [linkedin.com/in/darshanbole](https://www.linkedin.com/in/darshanbole)
- GitHub: [github.com/darshanbole](https://github.com/darshanbole)

---

## 🎯 Future Enhancements

- [ ] Add blog section
- [ ] Integrate CMS for easy updates
- [ ] Add dark mode toggle
- [ ] Implement multi-language support
- [ ] Add more interactive project demos
- [ ] Include downloadable resume
- [ ] Add testimonials section
- [ ] Integrate analytics

---

**Built with ❤️ by Darshan Bole**

Last Updated: December 2025
