# My Portfolio Website

A modern, professional, and fully responsive portfolio website with all the features you need to showcase your work and connect with your audience.

## Features

✨ **About Section** - Describe what you do and highlight your skills
📚 **Resources** - Showcase your offerings (tutorials, templates, guides, etc.)
🔗 **Social Media Links** - Direct connections to all your social media profiles
📧 **Email Subscription** - Build your mailing list with a newsletter signup
📞 **Contact Section** - Multiple ways for visitors to reach you

## Files Included

- `index.html` - Main portfolio page structure
- `styles.css` - Complete styling and responsive design
- `script.js` - Interactive features and form handling
- `README.md` - This file with instructions

## How to Customize

### 1. Update Your About Section
Open `index.html` and find the "About Me" section. Update:
- The description of what you do
- Your skills list

### 2. Add Your Social Media Links
Find the "Connect With Me" section and replace:
- `@yourhandle` with your Twitter handle
- `yourprofile` with your LinkedIn profile ID
- `yourprofile` with your GitHub username
- `@yourhandle` with your Instagram handle
- `@yourchannel` with your YouTube channel
- `yourprofile` with your Facebook profile

### 3. Update Contact Information
In the "Get In Touch" section, update:
- Email: Change `your@email.com` to your actual email
- Phone: Change `+1 (234) 567-890` to your phone number
- Location: Update your city and country

### 4. Customize Resources Section
Replace the resource cards with your actual offerings (blog, tutorials, downloads, etc.)

### 5. Email Subscription Handling
The subscription form currently shows an alert. To make it functional:
- Set up a backend service (Firebase, Mailchimp, etc.)
- Update the `subscribeForm` event listener in `script.js`

### 6. Contact Form Submission
The contact form is set up for client-side validation. To make it send emails:
- Set up a backend service (EmailJS, FormSubmit, etc.)
- Update the `contactForm` event listener in `script.js`

## How to Use

### Option 1: Direct File Access
1. Simply open `index.html` in your web browser
2. The website is fully functional locally

### Option 2: Live Server (Recommended)
1. Install VS Code extension "Live Server" by Ritwick Dey
2. Right-click on `index.html` and select "Open with Live Server"
3. This will auto-refresh as you make changes

### Option 3: Deploy Online
1. Upload all files to a web hosting service (Netlify, GitHub Pages, Vercel, etc.)
2. Your portfolio will be live on the internet

## Customizing Styles

### Colors
Open `styles.css` and look for these color variables:
- `#667eea` - Primary color (purple)
- `#764ba2` - Secondary color (darker purple)
- `#2c3e50` - Dark text color
- `#3498db` - Accent color (blue)
- `#f39c12` - Button color (orange)

Replace these hex codes with your preferred colors.

### Fonts
The website uses 'Segoe UI' as the main font. To change it:
1. Find `font-family: 'Segoe UI'` in `styles.css`
2. Replace with your preferred font

### Images & Icons
- Icons are from Font Awesome (already included via CDN)
- To add profile photos, insert `<img>` tags in the HTML
- Remember to replace icon placeholders as needed

## Responsive Design

The website is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones

CSS media queries in `styles.css` handle the responsive adjustments.

## Browser Compatibility

Works on:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Features Explained

### Smooth Scrolling
Navigation links smoothly scroll to sections.

### Form Validation
Both subscription and contact forms validate input before submission.

### Lazy Loading Animation
Resource cards animate in as you scroll.

### Active Navigation
The navbar highlights which section you're currently viewing.

### Social Media Hover Effects
Social icons scale up when you hover over them.

## Tips for Success

1. **Keep it Updated** - Regularly update your resources and contact information
2. **Professional Content** - Use clear, professional language and images
3. **Test Thoroughly** - Check all forms and links before launching
4. **Mobile First** - Test on phones to ensure responsive design works
5. **SEO** - Add relevant keywords and meta descriptions
6. **Analytics** - Consider adding Google Analytics to track visitors

## Next Steps

1. **Customize the content** with your information
2. **Test the website** locally in your browser
3. **Deploy to the web** using a hosting service
4. **Share your portfolio** on social media and email
5. **Maintain regularly** with fresh content and updates

## Support

For questions or issues:
1. Check that all files are in the same directory
2. Clear your browser cache if changes don't appear
3. Ensure JavaScript is enabled in your browser
4. Test in different browsers for compatibility

---

Created with ❤️ | Ready to showcase your amazing work!
