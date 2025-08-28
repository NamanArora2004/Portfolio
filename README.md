# Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Features a clean design, smooth animations, and mobile-first responsive layout.

## 🚀 Features

- **Responsive Design**: Works perfectly on all devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, scroll animations, and smooth transitions
- **Contact Form**: Functional contact form with validation
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Scroll Progress**: Visual progress indicator
- **Loading Animation**: Smooth loading experience
- **SEO Optimized**: Proper meta tags and semantic HTML

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎨 Customization Guide

### 1. Personal Information

Update the following sections in `index.html`:

- **Hero Section**: Change "Your Name" to your actual name
- **About Section**: Update the description and statistics
- **Skills**: Modify the skills and technologies to match your expertise
- **Projects**: Replace with your actual projects
- **Contact**: Update email, phone, and location

### 2. Colors and Styling

The main color scheme is defined in `styles.css`:

```css
/* Primary Colors */
--primary: #667eea;
--secondary: #764ba2;
--accent: #ffd89b;
--text-dark: #2d3748;
--text-light: #4a5568;
```

### 3. Adding Your Projects

Replace the project cards in the projects section:

```html
<div class="project-card">
    <div class="project-image">
        <!-- Add your project image here -->
        <img src="path/to/your/image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description goes here...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="your-demo-link" class="btn btn-small">Live Demo</a>
            <a href="your-github-link" class="btn btn-small btn-outline">GitHub</a>
        </div>
    </div>
</div>
```

### 4. Adding Your Profile Picture

Replace the profile placeholder in the hero section:

```html
<div class="hero-image">
    <img src="path/to/your/photo.jpg" alt="Your Name" class="profile-photo">
</div>
```

And add this CSS:

```css
.profile-photo {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid rgba(255, 255, 255, 0.2);
}
```

### 5. Social Media Links

Update the social media links in the contact section:

```html
<div class="social-links">
    <a href="your-github-url" class="social-link"><i class="fab fa-github"></i></a>
    <a href="your-linkedin-url" class="social-link"><i class="fab fa-linkedin"></i></a>
    <a href="your-twitter-url" class="social-link"><i class="fab fa-twitter"></i></a>
    <a href="your-instagram-url" class="social-link"><i class="fab fa-instagram"></i></a>
</div>
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family

## 📱 Responsive Breakpoints

- **Mobile**: < 480px
- **Tablet**: 480px - 768px
- **Desktop**: > 768px

## 🚀 Getting Started

1. **Download/Clone** the files to your local machine
2. **Customize** the content as described above
3. **Open** `index.html` in your web browser
4. **Deploy** to your preferred hosting service

## 🌐 Deployment Options

### GitHub Pages
1. Create a new repository
2. Upload your files
3. Go to Settings > Pages
4. Select source branch and save

### Netlify
1. Drag and drop your folder to Netlify
2. Your site will be live instantly
3. Customize the domain if needed

### Vercel
1. Connect your GitHub repository
2. Deploy automatically on push
3. Get a live preview URL

## 📧 Contact Form Setup

The contact form currently shows a success message. To make it functional:

1. **Formspree**: Add your Formspree endpoint
2. **Netlify Forms**: Works automatically with Netlify
3. **Custom Backend**: Implement your own form handling

Example with Formspree:

```html
<form class="contact-form" action="https://formspree.io/f/your-form-id" method="POST">
    <!-- form fields -->
</form>
```

## 🎯 Performance Tips

- Optimize images (use WebP format)
- Minify CSS and JavaScript for production
- Enable GZIP compression on your server
- Use a CDN for external resources

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you have suggestions for improvements, please open an issue or submit a pull request.

## 📞 Support

If you need help customizing your portfolio or have questions, feel free to reach out!

---

**Happy coding! 🎉** 