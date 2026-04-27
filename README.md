# Raveesh Hamsa - Personal Portfolio Website

A clean, responsive, and visually appealing personal portfolio website for Raveesh Hamsa, a BCA student and aspiring web developer.

## 📁 File Structure

```
portfolio/
├── index.html      # Main HTML file with all sections
├── styles.css      # CSS styling with responsive design
├── script.js       # JavaScript for interactivity
└── README.md       # Documentation
```

## 🎨 Features

✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
✅ **Modern UI** - Clean and professional appearance with gradient backgrounds
✅ **Navigation Bar** - Sticky navbar with smooth scrolling and mobile hamburger menu
✅ **Hero Section** - Eye-catching introduction with profile image
✅ **About Section** - Skills, education, and personal information
✅ **Projects Section** - Showcase of 3 sample projects with descriptions
✅ **Contact Section** - Email, phone, social media, and contact form
✅ **Footer** - Copyright information
✅ **Animations** - Smooth transitions and hover effects

## 🚀 How to Use

1. **Open the Website**
   - Open `index.html` in your web browser
   - Or use a local server: `python -m http.server 8000`

2. **Customize Content**
   - Replace placeholder text with actual information
   - Update email and phone number in the Contact section
   - Add real social media links

3. **Update Profile Image**
   - Replace the placeholder image URL in the Hero section with your profile photo
   - Update the project images with screenshots of your actual projects

4. **Add Real Projects**
   - Edit the project cards in the Projects section
   - Replace titles, descriptions, and project links

5. **Customize Colors**
   - Open `styles.css` and modify the CSS variables in `:root`
   - Change `--primary-color`, `--secondary-color`, `--accent-color`

## 🛠️ Customization Guide

### Change Color Scheme
In `styles.css`, modify these color variables:
```css
:root {
    --primary-color: #1e3c72;      /* Main blue */
    --secondary-color: #2a5298;    /* Secondary blue */
    --accent-color: #f39c12;       /* Orange accent */
    --text-color: #333;
    --light-bg: #f8f9fa;
}
```

### Update Contact Information
In `index.html`, find the Contact section and update:
- Email: Change `raveesh.hamsa@email.com`
- Phone: Change `+91-9876543210`
- Social media links: Update GitHub, LinkedIn, Twitter URLs

### Add Projects
Copy a project card and modify:
```html
<div class="project-card">
    <div class="project-image">
        <img src="your-image-url" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Title</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Technology</span>
        </div>
        <a href="project-link" class="project-btn">View Project</a>
    </div>
</div>
```

### Modify Skills
In the About section, update the skills list:
```html
<span class="skill-tag">Your Skill</span>
```

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 JavaScript Features

- **Mobile Menu**: Hamburger menu toggle for mobile devices
- **Smooth Scrolling**: Smooth scroll behavior for navigation links
- **Form Validation**: Contact form validation with error handling
- **Scroll Animations**: Elements animate in as they come into view
- **Active Link Highlighting**: Navigation links highlight current section
- **Mobile Menu Close**: Menu closes when a link is clicked

## 📸 Placeholder Images

The portfolio currently uses placeholder images from `via.placeholder.com`. Replace these URLs with:
1. Your profile photo URL
2. Your project screenshots

## 🎯 To Make It Live

1. **Get a Domain** - Purchase from GoDaddy, Namecheap, or similar
2. **Host It** - Use GitHub Pages, Netlify, Vercel, or any web hosting
3. **Add Your Content** - Customize with your real information

## 💡 Tips

- Use high-quality images for profile and projects
- Keep the content concise and professional
- Ensure all links are working correctly
- Test on multiple devices before publishing
- Add Google Analytics for tracking visitors

## 📝 License

This portfolio template is free to use and customize.

## 🤝 Support

For any issues or customization help, feel free to modify the HTML, CSS, or JavaScript files directly.

---

**Created**: April 2026
**For**: Raveesh Hamsa - BCA Student
