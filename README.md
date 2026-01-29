# Interactive 3D Portfolio - Manisha Priya

A stunning, interactive 3D portfolio website featuring Three.js animations, particle effects, and modern UI design.

## Features

🎨 **Interactive 3D Background**
- Animated particle system with 2000+ particles
- Floating geometric shapes (torus and icosahedron)
- Mouse parallax effect for immersive experience
- Real-time camera movement based on mouse position

✨ **Modern Design Elements**
- Gradient text effects and smooth animations
- 3D tilt effect on project cards
- Animated skill progress bars
- Typing animation for role display
- Custom cursor trail effect
- Floating particles on mouse movement

📱 **Fully Responsive**
- Mobile-friendly navigation with hamburger menu
- Adaptive layouts for all screen sizes
- Optimized for desktop, tablet, and mobile

🚀 **Sections Included**
- Hero section with animated text
- About section with education and experience
- Projects showcase with 5 featured projects
- Technical skills with animated progress bars
- Achievements and recognition
- Contact form with social links

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradients, animations, and transitions
- **JavaScript (ES6+)** - Interactive functionality
- **Three.js** - 3D graphics and animations
- **Font Awesome** - Icons

## Installation & Usage

1. **Extract the ZIP file** to your desired location

2. **Open the portfolio**:
   - Simply double-click `index.html` to open in your default browser
   - OR use a local server (recommended for best performance):
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js
     npx serve
     ```

3. **View in browser**:
   - Navigate to `http://localhost:8000` if using a local server
   - Or directly open the `index.html` file

## Customization

### Update Personal Information

1. **Contact Details** (in `index.html`):
   - Email: Line 220, 344
   - Phone: Line 347
   - LinkedIn: Line 30, 350
   - GitHub: Line 33, 353

2. **Projects** (in `index.html`):
   - Edit project cards starting at line 136
   - Update project names, descriptions, stats, and tech tags

3. **Skills** (in `index.html`):
   - Modify skill categories starting at line 288
   - Update progress bars by changing `data-progress` values

4. **Colors** (in `styles.css`):
   - Primary color: `--primary-color: #6366f1;`
   - Secondary color: `--secondary-color: #8b5cf6;`
   - Accent color: `--accent-color: #ec4899;`

### Add/Remove Sections

Simply edit the HTML structure in `index.html` and adjust styling in `styles.css` as needed.

## File Structure

```
portfolio-3d/
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality and Three.js
└── README.md           # This file
```

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

**Note**: For the best experience, use a modern browser with WebGL support.

## Performance Tips

- The 3D background is optimized for performance
- Particle count can be adjusted in `script.js` (line 18)
- Disable 3D effects on low-end devices by commenting out `init3DBackground()`

## Deployment

### GitHub Pages
1. Create a new repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch and save

### Netlify/Vercel
1. Drag and drop the folder to their dashboard
2. Your site will be live instantly

### Traditional Hosting
1. Upload all files to your web server
2. Ensure `index.html` is in the root directory

## Credits

- **Three.js** - 3D graphics library
- **Font Awesome** - Icon library
- **Google Fonts** - Typography

## License

This portfolio template is free to use for personal and commercial projects.

## Support

For issues or questions:
- Email: manishapriya1325@gmail.com
- LinkedIn: linkedin.com/in/manishapriya
- GitHub: github.com/M1325-source

---

Built with ❤️ and creativity by Manisha Priya
