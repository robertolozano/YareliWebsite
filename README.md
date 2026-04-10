# Yareli Lozano Portfolio Website

A clean, modern portfolio website for Yareli Lozano - Nutrition and Digital Marketing Professional.

## Features

- **Fully Responsive** - Works on desktop, tablet, and mobile devices
- **Smooth Animations** - Fade-in and slide animations for engaging user experience
- **Fast Loading** - No external dependencies, pure HTML & CSS
- **Modern Design** - Clean, professional aesthetic
- **SEO Optimized** - Proper meta tags and semantic HTML

## File Structure

```
YareliWebsite/
├── index.html      # Main HTML file
├── styles.css      # All styling and animations
└── README.md       # This file
```

## Sections

1. **Hero Section** - Introduction and profile image
2. **Portfolio Intro** - "A glimpse of my work"
3. **Project Grid** - Showcases 6 projects:
   - Google Digital Marketing & E-Commerce
   - Team Davis Good Food Gardens
   - NUT10 Social Media Intern
   - Dietetic Intern
   - UC Davis Unmasked
   - Sports Nutrition
4. **CTA Section** - "Let's create together" with email button
5. **Footer** - Social links and copyright

## How to Use

### Local Development

1. Open `index.html` in your web browser
2. That's it! No build process or dependencies needed

### Deployment Options

#### Option 1: GitHub Pages (FREE)

1. Create a GitHub account at https://github.com
2. Create a new repository named `yourname.github.io`
3. Upload `index.html` and `styles.css` to the repository
4. Go to Settings > Pages > Enable GitHub Pages
5. Your site will be live at `https://yourname.github.io`

#### Option 2: Netlify (FREE)

1. Go to https://www.netlify.com
2. Sign up for a free account
3. Drag and drop your folder to deploy
4. Your site will be live instantly with a custom URL

#### Option 3: Vercel (FREE)

1. Go to https://vercel.com
2. Sign up for a free account
3. Import your project
4. Deploy with one click

#### Option 4: Any Web Host

Simply upload `index.html` and `styles.css` to your web hosting via FTP.

## Customization

### Changing Colors

Edit `styles.css` and modify these main colors:
- Primary accent: `#00f0a0` (green/teal)
- Background dark: `#000` (black)
- Background light: `#f7f8f9` (off-white)
- Text: `#000` (black) and `#555` (gray)

### Changing Content

Edit `index.html` to update:
- Text content in each section
- Project titles and descriptions
- Contact email
- Social links

### Changing Images

Replace the image URLs in `index.html` with your own:
- Download images you want to use
- Upload to an image host (Imgur, Cloudinary, etc.) OR
- Place images in an `images/` folder and update paths to `images/yourimage.jpg`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance

- **Size**: ~5KB HTML + ~5KB CSS = 10KB total
- **Load Time**: < 1 second
- **No external dependencies**
- **Images**: Hosted on Squarespace CDN (fast)

## SEO Tips

To improve search engine visibility:

1. Add more meta tags in `<head>`:
```html
<meta name="description" content="Your description here">
<meta name="keywords" content="nutrition, digital marketing, portfolio">
<meta name="author" content="Yareli Lozano">
```

2. Add Open Graph tags for social media:
```html
<meta property="og:title" content="Yareli Lozano Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="URL to preview image">
```

3. Submit your sitemap to Google Search Console

## Image Optimization

The current images are hosted on Squarespace CDN. If you want to host them yourself:

1. Download each image from the URLs in `index.html`
2. Compress images using tools like:
   - TinyPNG (https://tinypng.com)
   - Squoosh (https://squoosh.app)
3. Save to `images/` folder
4. Update paths in HTML

## Future Enhancements

Consider adding:
- Contact form
- Blog section
- Project detail pages
- Testimonials section
- Dark mode toggle
- Analytics (Google Analytics or Plausible)

## Support

For questions or issues, contact: ysarailozano@gmail.com

## License

© 2024 Yareli Lozano. All rights reserved.

---

Built with ❤️ by Claude Code
No frameworks, no dependencies, just clean HTML & CSS
