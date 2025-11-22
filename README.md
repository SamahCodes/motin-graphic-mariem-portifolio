# 3D Motion Graphic Designer Portfolio

A fully interactive, futuristic 3D portfolio website for Motion Graphic Designer Mariam Mohamed, featuring a dark cyberpunk aesthetic with neon glowing accents.

## Features

### 🎨 Design & Theme
- **Dark Cyberpunk Background** with neon glowing accents
- **Futuristic Techno Palette**:
  - Electric Blue (#00AEEF)
  - Cyan Neon (#00FFF5)
  - Purple Glow (#8A2BE2)
  - Magenta Neon (#FF00FF)
  - Dark Background (#0A0F1F)

### ✨ Interactive Sections

1. **Hero Section**
   - 3D floating text with designer's name and role
   - Animated particle system background
   - Call-to-action buttons with hover glow and scale effects
   - Smooth scroll indicator

2. **About Me Section**
   - 3D animated panels with parallax effects
   - Biography and skills summary
   - Smooth fade-in animations
   - Neon accent highlights

3. **Projects/Showreel Section**
   - Interactive 3D grid/carousel for portfolio items
   - Filter buttons by type (3D, Animation, Motion Graphic)
   - Hover effects with glow, rotation, and scale
   - Smooth transitions between projects

4. **Skills/Services Section**
   - 3D neon icons for each skill
   - Animated progress bars
   - Motion hover effects (glow, rotation, bouncing)
   - Circular indicators for skill levels

5. **Contact Section**
   - Neon input fields with animated glow
   - Social media icons with hover effects
   - Floating 3D shapes and particle effects
   - Form validation

### 🎭 Motion & Interaction
- Smooth scrolling with parallax effects
- Fade-in/out, slide, and 3D flip transitions
- Interactive 3D elements and floating particles
- Light trails and holographic effects
- Glimmering neon borders
- Background animations synced with scroll/hover
- Mobile-responsive layout

## Technologies Used

- **HTML5** - Semantic structure
- **CSS3** - Advanced styling with animations and gradients
- **JavaScript (ES6+)** - Interactive features and animations
- **Canvas API** - Particle system
- **Google Fonts** - Montserrat and Poppins

## Getting Started

### Installation

1. Clone or download this repository
2. Open `index.html` in a modern web browser
3. No build process or dependencies required!

### File Structure

```
mariem-graphic-motion/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # Interactive features and 3D effects
└── README.md           # This file
```

## Customization

### Updating Personal Information

1. **Name and Role** - Edit the hero section in `index.html`:
   ```html
   <h1 class="name-3d">YOUR NAME</h1>
   <h2 class="role-3d">YOUR ROLE</h2>
   ```

2. **About Section** - Update the content in the `.about-panel` divs

3. **Contact Information** - Modify the contact section:
   - Email: `momariam940@gmail.com`
   - Phone: `+20 101 836 4606`
   - Location: Update as needed

4. **Social Media Links** - Update the `href` attributes in the social links section

### Adding Projects

To add new projects to the portfolio:

1. Find the `.projects-grid` section in `index.html`
2. Add a new project card:
   ```html
   <div class="project-card" data-category="motion">
       <div class="project-image">
           <div class="project-placeholder">
               <span>Your Project Name</span>
           </div>
           <div class="project-overlay">
               <h3>Project Title</h3>
               <p>Project Description</p>
               <a href="#" class="project-link">View Project</a>
           </div>
       </div>
   </div>
   ```
3. Replace `data-category` with: `"3d"`, `"animation"`, or `"motion"`

### Modifying Skills

1. Find the `.skills-grid` section
2. Add or modify skill items:
   ```html
   <div class="skill-item">
       <div class="skill-icon">
           <!-- SVG icon here -->
       </div>
       <h3>Skill Name</h3>
       <div class="skill-progress">
           <div class="progress-bar" data-progress="85">
               <div class="progress-fill"></div>
           </div>
           <span class="progress-text">85%</span>
       </div>
   </div>
   ```

### Color Customization

To change the color scheme, update the CSS variables in `styles.css`:

```css
:root {
    --electric-blue: #00AEEF;
    --cyan-neon: #00FFF5;
    --purple-glow: #8A2BE2;
    --magenta-neon: #FF00FF;
    --dark-bg: #0A0F1F;
}
```

### Particle System

The particle system can be customized in `script.js`:
- `particleCount`: Number of particles (line ~15)
- Colors: Modify the `getRandomColor()` function
- Connection distance: Change the `150` value in the animate function

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Optimization

- Canvas-based particle system (lightweight)
- CSS animations (GPU accelerated)
- Throttled scroll events
- Lazy loading for animations
- Optimized for 60fps

## Mobile Responsive

The portfolio is fully responsive and includes:
- Mobile navigation menu
- Adaptive grid layouts
- Touch-friendly interactions
- Optimized font sizes
- Responsive particle system

## Future Enhancements

Potential additions:
- Integration with Three.js for more complex 3D models
- Video background support
- Dark/light theme toggle
- Multi-language support
- Blog section
- Client testimonials

## License

This project is created for Mariam Mohamed's portfolio. Feel free to use and modify for your own portfolio.

## Contact

For questions or customization help, contact:
- Email: momariam940@gmail.com
- Phone: +20 101 836 4606

---

**Designed with ❤️ for Motion Graphic Designers**
