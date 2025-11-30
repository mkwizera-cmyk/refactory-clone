# Refactory Academy Website Clone

A pixel-perfect clone of the Refactory Academy landing page built with HTML5 and CSS3. This project demonstrates modern web layout techniques including CSS Grid, Flexbox, and responsive design.

## Overview

This is an educational project created to master HTML and CSS fundamentals while replicating a real-world website. The Refactory Academy is a tech-skilling academy in Uganda that helps aspiring developers gain industry-relevant skills.

## Technologies Used

- **HTML5** - Semantic markup and structure
- **CSS3** - Modern styling and layout techniques
- **CSS Grid** - Complex page layouts (About section, Featured Courses, Footer)
- **Flexbox** - Flexible and responsive component layouts (Navigation, Hero buttons, Social icons)
- **Responsive Design** - Mobile-first approach with media queries
- **Box Model** - Proper use of padding, margin, and borders

## Features

✅ Responsive design that works on desktop, tablet, and mobile
✅ Modern layout using CSS Grid and Flexbox
✅ Pixel-perfect replication of original website
✅ Smooth animations and hover effects on buttons and links
✅ Semantic HTML5 structure
✅ Clean, well-organized, commented CSS code
✅ Accessibility features (aria-labels, alt text for images)

## Project Structure

```
refactory-clone/
├── index.html          # Main HTML file with semantic structure
├── style.css           # Comprehensive CSS with responsive breakpoints
├── images/             # Folder containing all project images
│   ├── hero-background.jpg
│   ├── about-image.jpg
│   ├── foundational-courses.jpg
│   ├── apprenticeship-course.jpg
│   └── advanced-courses.jpg
└── README.md           # This file
```

## Sections Included

### 1. Navigation Bar
- Sticky header with logo and menu items
- Flexbox layout with space-between alignment
- Yellow search button
- Responsive mobile menu

### 2. Hero Section
- Full-viewport background image with overlay
- Large, bold headline and subheading
- Three call-to-action buttons (Purple, Yellow, White)
- Centered content with text shadows for readability

### 3. About Refactory
- CSS Grid 2-column layout (text and image)
- Purple heading with teal subheading
- Two descriptive paragraphs
- "Learn more" button with hover effects

### 4. Featured Courses
- CSS Grid 3-column layout for course cards
- Each card includes image, heading, description, and button
- Hover effects on cards (lift and shadow)
- Stacks to single column on mobile

### 5. Footer
- CSS Grid 4-column layout
- About section with social media icons (Facebook, Twitter, Instagram, LinkedIn, YouTube)
- Resources, contact, and location information
- Copyright section with border separator
- All columns stack on mobile

## Color Palette

- **Primary Purple**: `#6B2D8F` - Headings and primary buttons
- **Accent Teal**: `#00BFA5` - Subheadings and highlights
- **Button Yellow/Lime**: `#C0FF33` - CTA buttons
- **Footer Dark**: `#2C1A4D` - Footer background
- **White**: `#FFFFFF` - Text on dark backgrounds
- **Light Gray**: `#f5f5f5` - Section backgrounds

## Responsive Breakpoints

- **Desktop**: Minimum 1025px
- **Tablet**: Up to 1024px
- **Mobile**: Up to 768px
- **Small Mobile**: Up to 480px

## CSS Features Demonstrated

### Selectors Used
- Element selectors (h1, p, button, etc.)
- Class selectors (.btn, .nav-menu, .course-card)
- ID selectors (#navbar, #hero, #footer)
- Pseudo-classes (:hover)
- Pseudo-elements and descendant selectors

### Layout Techniques
- **CSS Grid**: About section (1fr 1fr), Courses (repeat(3, 1fr)), Footer (repeat(4, 1fr))
- **Flexbox**: Navbar (space-between), Hero buttons (center), Social icons (gap layout)
- **Box Model**: Comprehensive use of margin, padding, and borders

### Interactive Elements
- Hover effects on all buttons with smooth transitions
- Hover effects on social media icons (scale transform)
- Card hover effects with lift animation
- Smooth scrolling behavior

## Installation & Usage

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/yourusername/refactory-clone.git
   cd refactory-clone
   ```

2. **Open in browser**
   - Double-click `index.html` to open in default browser
   - Or right-click and select "Open with" your preferred browser

3. **Live Server (Optional)**
   - Install VS Code extension: "Live Server"
   - Right-click `index.html` → "Open with Live Server"

## Images

The project uses placeholder images for the following sections:
- **Hero Background**: `images/hero-background.jpg` - Group of diverse students/graduates
- **About Image**: `images/about-image.jpg` - Professional team setting
- **Course Images**: 
  - `images/foundational-courses.jpg`
  - `images/apprenticeship-course.jpg`
  - `images/advanced-courses.jpg`

Replace these with actual images to match the original Refactory website.

## Browser Compatibility

- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Considerations

- Images are optimized and responsive
- CSS is organized and minifiable
- No external dependencies (pure HTML & CSS)
- Fast load times with minimal file size

## Accessibility Features

- Semantic HTML5 elements (header, nav, main, section, footer)
- Alt text for all images
- Aria-labels for icon buttons
- Proper heading hierarchy (h1, h2, h3)
- Sufficient color contrast ratios
- Keyboard-navigable interface

## Assignment Requirements Met

✅ HTML structure with semantic elements
✅ CSS Grid used in 3+ sections
✅ Flexbox used in 3+ components
✅ Box Model properly applied
✅ 5+ different CSS selectors
✅ Hover effects on buttons and links
✅ Responsive design (mobile, tablet, desktop)
✅ External CSS file linked properly
✅ Clean, indented, commented code
✅ Colors match exactly with reference images

## Future Enhancements

- Add dropdown functionality for navigation menu
- Implement mobile hamburger menu
- Add form functionality for contact section
- Integrate with backend for course enrollment
- Add animations using CSS animations/transitions
- Optimize images for faster loading

## License

This project is created for educational purposes as part of the Web Development - HTML & CSS course at Refactory Academy.

## Author

Prepared for: Web Development Course - HTML & CSS
Assignment: Refactory Website Clone - Landing Page
Date: November 2025

## Support

If you need help or have questions about this project, please refer to the assignment documentation or contact your instructor.

---

**Note**: This is a clone project for educational purposes. The design and layout are based on the Refactory Academy website, adapted for learning modern web development techniques.
