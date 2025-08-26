# ChaithraArt - Arabic Calligraphy Academy Website

A modern, responsive single-page website for ChaithraArt, an Arabic calligraphy teaching academy based in Kerala, India.

## Overview

This website showcases ChaithraArt's Arabic calligraphy programs and services with a focus on traditional art education. The site features a dark, elegant design with yellow accents that reflects the artistic nature of Arabic calligraphy.

## Features

- **Responsive Design**: Mobile-first approach with seamless desktop experience
- **Modern Tech Stack**: HTML5, Tailwind CSS, Vanilla JavaScript
- **SEO Optimized**: Proper meta tags, Open Graph tags, and semantic HTML
- **Accessibility**: WCAG compliant with keyboard navigation and screen reader support
- **Performance**: Optimized images, lazy loading, and minimal JavaScript
- **WhatsApp Integration**: Direct CTA buttons linking to WhatsApp for inquiries

## Sections

1. **Hero Section**: Eye-catching introduction with main CTA
2. **Programs**: Three featured calligraphy programs (Naskh, Thuluth, Digital)
3. **What's Included**: Comprehensive list of course offerings
4. **Contact Footer**: Business information and contact details

## Programs Offered

- **Naskh Fundamentals**: Perfect for kids and beginners
- **Thuluth Mastery**: Advanced program for elegant script mastery
- **Digital Calligraphy**: Modern techniques bridging traditional and digital art

## Contact Information

- **Address**: Chaithra, Kodimaram, Kondotty, Malapuram, Kerala, India 673638
- **Phone**: +91 7907557157
- **Email**: artchaithra@gmail.com
- **Tagline**: "We are the bridge that passes tradition from one generation to the next."

## Technical Details

### File Structure
```
chaithraart-website/
├── index.html              # Main HTML file
├── assets/
│   ├── css/
│   │   └── styles.css      # Custom CSS styles
│   └── img/                # Images directory (to be populated)
├── scripts/
│   └── main.js            # JavaScript functionality
├── CNAME                  # Domain configuration for GitHub Pages
└── README.md              # This file
```

### Technologies Used

- **HTML5**: Semantic markup with proper accessibility
- **Tailwind CSS**: Utility-first CSS framework via CDN
- **Vanilla JavaScript**: Lightweight interactions and animations
- **Google Fonts**: Playfair Display (serif) and Inter (sans-serif)

### Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Deployment

### GitHub Pages Deployment

1. **Create a new repository** on GitHub
2. **Upload all files** to the repository
3. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"
4. **Custom Domain** (optional):
   - The CNAME file is already configured for `chaithraart.com`
   - Configure DNS settings with your domain provider:
     - Add CNAME record pointing to `yourusername.github.io`
     - Or add A records pointing to GitHub Pages IPs

### Local Development

To run locally for testing:

```bash
# Option 1: Using Python (if installed)
python -m http.server 8000

# Option 2: Using Node.js (if installed)
npx serve .

# Option 3: Using PHP (if installed)
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Customization

### Colors
The color scheme can be modified in the Tailwind config within `index.html`:
- **Accent Yellow**: `#f5c400`
- **Deep Maroon**: `#8B1538`
- **Deep Emerald**: `#064E3B`
- **Deep Navy**: `#1E3A8A`

### Content
- Update contact information in the footer section
- Modify program descriptions in the programs section
- Adjust the tagline and hero content as needed

### Images
Add images to the `assets/img/` directory:
- `hero-bg.webp`: Hero section background
- `logo.svg`: Company logo
- `program-*.jpg`: Program card images

## Performance Optimization

- Images should be optimized and served in WebP format when possible
- The site uses CDN resources for Tailwind CSS and Google Fonts
- JavaScript is minimal and loads asynchronously
- CSS animations respect `prefers-reduced-motion` settings

## SEO Features

- Proper meta tags and descriptions
- Open Graph tags for social media sharing
- Semantic HTML structure
- Fast loading times
- Mobile-responsive design

## Accessibility Features

- Keyboard navigation support
- Screen reader compatibility
- High contrast mode support
- Focus indicators
- Skip links for screen readers
- Proper heading hierarchy

## Analytics Integration

The site is prepared for analytics integration. To add Google Analytics:

1. Add your GA4 tracking code to the `<head>` section
2. The JavaScript already includes event tracking for CTA clicks

## Future Enhancements

- Contact form with Formspree integration
- Image gallery for student work
- Blog section for calligraphy tips
- Online course booking system
- Multi-language support (Arabic/English)

## License

This project is created for ChaithraArt. All rights reserved.

## Support

For technical support or modifications, contact the development team or refer to the documentation above.
