# Salon Serendipity Website

A modern, stylish business website for Salon Serendipity, a professional nail salon located in Dumbrăvița, Romania.

## Features

- **Modern Design**: Clean, elegant, and feminine aesthetic perfect for a nail salon
- **Fully Responsive**: Works beautifully on desktop, tablet, and mobile devices
- **Multiple Pages**: Complete website with Home, About, Services, Gallery, Reviews, and Contact pages
- **Professional Content**: Engaging copy that highlights the salon's quality, friendly service, and 4.8/5 rating
- **Call-to-Action**: Prominent booking buttons and contact information throughout
- **Smooth Navigation**: Mobile-friendly menu with smooth scrolling

## Pages

1. **Homepage (index.html)**: Hero section, features, why choose us, and quick contact
2. **About Us (about.html)**: Salon story, philosophy, team information, and values
3. **Services (services.html)**: Comprehensive list of manicure, pedicure, nail art, and additional services
4. **Gallery (gallery.html)**: Placeholder sections for nail designs and salon interior photos
5. **Reviews (reviews.html)**: Highlights 4.8/5 rating and client testimonials
6. **Contact (contact.html)**: Address, phone number, map placeholder, and directions

## Business Information

- **Name**: Salon Serendipity
- **Category**: Nail Salon
- **Rating**: 4.8/5 based on 20 Google reviews
- **Address**: Bulevardul Șegesvárului, Dumbrăvița, Romania
- **Google Plus Code**: R647+QQ Dumbrăvița
- **Phone**: +40 723 144 117
- **Hours**: Opens at 9:00 AM

## Design Features

- **Color Scheme**: Soft pink and elegant purple tones with clean whites
- **Typography**: Playfair Display for headings, Poppins for body text
- **Icons**: Emoji-based icons for a modern, friendly feel
- **Layout**: Grid-based responsive layouts with smooth hover effects
- **Accessibility**: Semantic HTML, proper heading structure, and ARIA labels

## File Structure

```
Salon Serendipity/
├── index.html          # Homepage
├── about.html          # About Us page
├── services.html       # Services page
├── gallery.html        # Gallery page
├── reviews.html        # Reviews page
├── contact.html        # Contact & Location page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript for interactivity
└── README.md           # This file
```

## Customization

### Adding Real Images

Replace the placeholder divs in the gallery and about pages with actual images:

```html
<!-- Replace this -->
<div class="image-placeholder">
    <p>Salon Interior Photo</p>
</div>

<!-- With this -->
<img src="path/to/image.jpg" alt="Salon Interior" class="salon-image">
```

### Adding Google Maps

Replace the map placeholder in `contact.html` with an embedded Google Map:

```html
<iframe 
    src="https://www.google.com/maps/embed?pb=YOUR_EMBED_CODE"
    width="100%" 
    height="400" 
    style="border:0;" 
    allowfullscreen="" 
    loading="lazy">
</iframe>
```

### Updating Colors

Modify the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #d4a5b8;  /* Change this to your preferred color */
    --primary-dark: #c08ba0;
    --primary-light: #e8c5d4;
    /* ... */
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Future Enhancements

- Add Romanian language option
- Integrate online booking system
- Add real photos to gallery
- Connect Google Maps API
- Add social media feed integration
- Implement contact form

## License

© 2024 Salon Serendipity. All rights reserved.
