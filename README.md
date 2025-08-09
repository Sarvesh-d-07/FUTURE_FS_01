# Sarvesh D - Personal Portfolio Website

A stunning, modern personal portfolio website built with **HTML, CSS, and JavaScript** (no frameworks). Features a beautiful gradient design, smooth animations, and fully responsive layout.

## 🚀 Features

### ✨ Design & UI
- **Modern Gradient Design** - Beautiful blue to purple gradients throughout
- **Responsive Layout** - Works perfectly on mobile, tablet, and desktop
- **Smooth Animations** - Fade-in, slide-up, and hover effects
- **Interactive Elements** - Floating animations, parallax effects, and micro-interactions
- **Typography** - Clean Poppins font with gradient text effects

### 🎯 Sections
1. **Hero Section** - Bold landing with name, degree, and tagline
2. **About Me** - Personal bio with education timeline
3. **Projects** - Featured projects with tech stack badges
4. **Skills** - Categorized skill badges (Programming, Web, AI/ML, Soft Skills, Languages)
5. **Achievements** - Timeline of accomplishments
6. **Certifications** - Professional certifications grid
7. **Coding Profiles** - Links to GitHub, LinkedIn, LeetCode, Skillrack
8. **Contact** - Contact form with validation and download resume button
9. **Footer** - Social media links and copyright

### 🔧 Functionality
- **Smooth Scrolling Navigation** - Sticky navbar with active section highlighting
- **Mobile Menu** - Hamburger menu for mobile devices
- **Form Validation** - JavaScript validation with success/error messages
- **Scroll Animations** - Elements animate when scrolling into view
- **Typing Effect** - Animated text in hero section
- **Parallax Effects** - Floating elements with scroll-based movement

## 📁 Project Structure

```
again_portfolio/
├── index.html          # Main HTML file with all sections
├── style.css           # Complete CSS styling with variables
├── script.js           # JavaScript functionality
├── assets/             # Images, icons, and other assets
└── README.md           # Project documentation
```

## 🎨 Color Scheme

The website uses CSS variables for consistent theming:

```css
--primary-color: #667eea
--secondary-color: #764ba2
--accent-color: #f093fb
--gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%)
--gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%)
--gradient-accent: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required!

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. That's it! The website is ready to use

### Local Development
For development, you can use any local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

## 🛠️ Customization

### Personal Information
Edit the following sections in `index.html`:

1. **Hero Section** (lines 60-75):
   - Name: Change "Sarvesh D" to your name
   - Degree: Update "AI/ML Engineering Student"
   - Tagline: Modify "Engineering Intelligence, Automating the Future."

2. **About Section** (lines 85-105):
   - Personal bio
   - Education details

3. **Projects** (lines 115-155):
   - Project titles, descriptions, and tech stacks
   - Add/remove project cards as needed

4. **Skills** (lines 165-205):
   - Update skill categories and badges
   - Add your specific skills

5. **Achievements** (lines 215-245):
   - Add your accomplishments and dates

6. **Certifications** (lines 255-285):
   - List your professional certifications

7. **Contact Information** (lines 315-335):
   - Update email, phone, and location
   - Add your actual social media links

### Styling Customization
Modify `style.css` to change the appearance:

1. **Colors**: Update CSS variables in `:root` section
2. **Fonts**: Change Google Fonts import link
3. **Layout**: Adjust grid layouts and spacing
4. **Animations**: Modify animation durations and effects

### JavaScript Features
Customize `script.js` for:

1. **Form Handling**: Modify contact form validation
2. **Animations**: Adjust scroll animations and effects
3. **Navigation**: Customize smooth scrolling behavior

## 📱 Responsive Design

The website is fully responsive with breakpoints:
- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🌟 Key Features Explained

### Smooth Scrolling Navigation
- Fixed navbar that changes background on scroll
- Active section highlighting
- Mobile hamburger menu

### Contact Form
- Real-time validation
- Success/error message notifications
- Form reset after successful submission

### Scroll Animations
- Intersection Observer API for performance
- Fade-in animations for cards and sections
- Parallax effects for floating elements

### Accessibility
- Keyboard navigation support
- Focus management
- Screen reader friendly
- High contrast design

## 🎯 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📞 Support

If you have any questions or need help customizing the portfolio, feel free to reach out!

---

**Built with ❤️ using HTML, CSS, and JavaScript** 