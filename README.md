# Jay Coffee - Premium Coffee Cafe Website

A beautiful, modern, and responsive website for a coffee cafe featuring multiple pages with stunning design and interactive elements.

## 🌟 Features

### Pages
- **Home Page** - Attractive hero banner, featured products, and about preview
- **Products Page** - Comprehensive menu with interactive tabs (Coffee, Tea, Food, Desserts)
- **About Us Page** - Company story, mission, values, team, and awards
- **Contact Page** - Contact form, map, FAQ, and social media links

### Design Features
- ✨ Modern and responsive design
- 🎨 Beautiful color scheme with coffee-themed colors
- 📱 Mobile-friendly navigation with hamburger menu
- 🌊 Smooth animations and transitions
- ☕ Coffee-themed icons and visual elements
- 🎯 Interactive elements and hover effects

### Technical Features
- 🚀 Fast loading and optimized performance
- 📧 Contact form with validation
- 📧 Newsletter subscription
- 🗺️ Map integration (placeholder for Google Maps)
- 📱 Touch-friendly mobile interface
- ⌨️ Keyboard navigation support
- 🔍 SEO-friendly structure

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server setup required - runs directly in the browser

### Installation & Running

1. **Download/Clone the project**
   ```bash
   # If you have the files locally, just navigate to the folder
   cd Jay-Coffee
   ```

2. **Open the website**
   - Simply open `index.html` in your web browser
   - Or use a local server for the best experience:
   
   **Using Python:**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```
   
   **Using Node.js:**
   ```bash
   # Install a simple server globally
   npm install -g live-server
   
   # Run the server
   live-server
   ```

3. **Access the website**
   - If using a local server: `http://localhost:8000`
   - If opening directly: The file will open in your default browser

## 📁 File Structure

```
Jay-Coffee/
├── index.html          # Home page
├── products.html       # Products/Menu page
├── about.html          # About Us page
├── contact.html        # Contact page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎨 Customization

### Colors
The website uses a coffee-themed color palette:
- Primary Brown: `#8B4513`
- Secondary Brown: `#D2691E`
- Light Brown: `#CD853F`
- Dark Background: `#2c2c2c`

### Content
- **Text Content**: Edit the HTML files to change text, prices, and descriptions
- **Images**: Replace placeholder elements with actual images
- **Contact Information**: Update phone numbers, emails, and addresses in `contact.html`
- **Social Media**: Update social media links in the footer

### Styling
- **CSS Variables**: Add CSS custom properties for easy color management
- **Fonts**: Currently uses Google Fonts (Poppins) - can be changed in the HTML head
- **Animations**: Modify animation durations and effects in `styles.css`

## 🔧 Adding Real Features

### Google Maps Integration
Replace the map placeholder in `contact.html` with actual Google Maps:

```html
<!-- Replace the map-placeholder div with: -->
<iframe 
    src="https://www.google.com/maps/embed?pb=YOUR_MAP_EMBED_URL"
    width="100%" 
    height="300" 
    style="border:0;" 
    allowfullscreen="" 
    loading="lazy">
</iframe>
```

### Form Submission
The contact form currently shows a success message. To make it functional:

1. **Using a form service** (recommended for beginners):
   - Sign up for Formspree, Netlify Forms, or similar
   - Update the form action URL

2. **Using a backend server**:
   - Set up a server (Node.js, PHP, Python, etc.)
   - Update the form to submit to your server endpoint

### Real Images
Replace the icon-based placeholders with real images:

```html
<!-- Replace icon elements with: -->
<img src="path/to/your/image.jpg" alt="Description" class="product-image">
```

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 🎯 Performance Tips

1. **Optimize Images**: Use WebP format and appropriate sizes
2. **Minify CSS/JS**: For production, minify the files
3. **Use CDN**: Consider using CDN for external libraries
4. **Lazy Loading**: Images are already set up for lazy loading

## 🚀 Deployment

### Free Hosting Options
- **GitHub Pages**: Upload to a GitHub repository
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your repository
- **Firebase Hosting**: Google's hosting service

### Steps for GitHub Pages:
1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://username.github.io/repository-name`

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Share your customizations

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ☕ About Jay Coffee

Jay Coffee is a fictional coffee cafe created for this website demonstration. The design showcases modern web development practices and can be easily customized for any real coffee business.

---

**Enjoy your coffee! ☕**

For any questions or support, feel free to reach out! 