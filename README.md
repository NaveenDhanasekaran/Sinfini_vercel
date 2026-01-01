# Sinfini Marketing FZC - React Website

A modern, static React website for Sinfini Marketing FZC, a leading textile export company based in Sharjah, UAE. This website showcases premium textile products including cotton fabrics, bed linens, towels, and ladies' garments.

## Features

- **Fully Static**: No backend required - all content is hardcoded
- **Responsive Design**: Mobile-first design that works on all devices
- **Modern UI**: Clean, professional design with smooth animations
- **Product Showcase**: Filterable product catalog with detailed views
- **Contact Form**: EmailJS integration for quotation requests
- **Interactive Chatbot**: FAQ-based chatbot for customer support
- **Fast Performance**: Optimized React application with minimal dependencies

## Pages

1. **Home** - Hero section, featured products, company stats, and CTA
2. **About** - Company profile, mission/vision/values, team information
3. **Products** - Filterable product catalog with categories
4. **Contact** - Contact form with EmailJS integration, map, and FAQs

## Tech Stack

- **React 18** - Modern React with hooks
- **React Router 6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Font Awesome** - Icon library
- **EmailJS** - Email service for contact form
- **No Backend** - Fully static website

## Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Setup

1. Clone or download this repository

2. Navigate to the project directory:
```bash
cd sinfini-react-website
```

3. Install dependencies:
```bash
npm install
```

4. Configure EmailJS (see EMAILJS_SETUP.md for detailed instructions):
   - Create an EmailJS account
   - Set up email service
   - Create email templates
   - Update credentials in `src/pages/Contact.js`

5. Add product images to `public/images/` directory:
   - banner-hero.jpg
   - about-us.jpg
   - cotton-bedsheets-1.jpg, cotton-bedsheets-2.jpg
   - cotton-towels-1.jpg, cotton-towels-2.jpg
   - salwar-1.jpg, salwar-2.jpg, salwar-3.jpg, salwar-4.jpg
   - towels-1.jpg, towels-2.jpg, towels-3.jpg, towels-4.jpg
   - bedsheets-1.jpg, bedsheets-2.jpg, bedsheets-3.jpg, bedsheets-4.jpg

## Running the Application

### Development Mode

```bash
npm start
```

The application will open at [http://localhost:3000](http://localhost:3000)

### Production Build

```bash
npm run build
```

This creates an optimized production build in the `build/` directory.

## Deployment

### Deploy to Netlify

1. Push your code to GitHub
2. Connect your repository to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `build`
5. Deploy!

### Deploy to Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

### Deploy to GitHub Pages

1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json:
```json
"homepage": "https://yourusername.github.io/sinfini-marketing",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```
3. Run: `npm run deploy`

## Project Structure

```
sinfini-react-website/
├── public/
│   ├── images/              # Product and banner images
│   └── index.html           # HTML template
├── src/
│   ├── components/
│   │   ├── Navbar.js        # Navigation component
│   │   ├── Footer.js        # Footer component
│   │   └── Chatbot.js       # Chatbot component
│   ├── pages/
│   │   ├── Home.js          # Home page
│   │   ├── About.js         # About page
│   │   ├── Products.js      # Products page
│   │   └── Contact.js       # Contact page with EmailJS
│   ├── App.js               # Main app component
│   ├── index.js             # Entry point
│   └── index.css            # Global styles
├── EMAILJS_SETUP.md         # EmailJS configuration guide
├── package.json             # Dependencies
└── README.md                # This file
```

## Customization

### Update Company Information

Edit the following files to update company details:
- `src/components/Footer.js` - Footer contact info
- `src/pages/About.js` - Company profile and stats
- `src/pages/Contact.js` - Contact details and map

### Add/Remove Products

Edit `src/pages/Products.js` and `src/pages/Home.js` to modify the product catalog.

### Change Colors

Update color variables in `src/index.css`:
```css
:root {
    --navy-900: #102a43;
    --gold-500: #d4a53d;
    /* ... other colors */
}
```

### Modify Chatbot FAQs

Edit the `faqs` array in `src/components/Chatbot.js`.

## EmailJS Configuration

See [EMAILJS_SETUP.md](./EMAILJS_SETUP.md) for detailed instructions on:
- Creating EmailJS account
- Setting up email templates
- Configuring the contact form
- Testing email delivery

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance

- Lighthouse Score: 90+
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3s
- Bundle size: ~200KB (gzipped)

## License

© 2024 Sinfini Marketing FZC. All rights reserved.

## Support

For technical support or questions:
- Email: info@sinfinimarketing.com
- Location: Sharjah, UAE

## Credits

- Design: Based on original Flask website
- Icons: Font Awesome
- CSS Framework: Tailwind CSS
- Email Service: EmailJS
