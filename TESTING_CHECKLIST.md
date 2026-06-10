# Mom's Chili Oil Website - Testing Checklist

## Pre-Deployment Testing (Local)
Run this locally before deploying to catch any issues.

### Navigation & Links
- [ ] Logo in top-left clicks to home
- [ ] All navigation menu items work (Gallery, Reviews, About, Contact)
- [ ] Navigation items scroll to correct sections
- [ ] Mobile hamburger menu works (if applicable)

### Hero Section
- [ ] Custom SVG chili jar displays correctly
- [ ] Text is readable with proper contrast
- [ ] "Discover More" button works and scrolls to contact
- [ ] Animation runs smoothly on load

### Gallery Section
- [ ] All 6 product images load correctly
- [ ] Images are high quality and not pixelated
- [ ] Hover effects work (overlay appears with icon)
- [ ] Captions display correctly under images
- [ ] Gallery is responsive on mobile

### About Us Section
- [ ] "Crafted with Passion" heading is centered
- [ ] Body text is centered and readable
- [ ] All 4 feature cards display correctly
- [ ] Feature icons (leaf, sparkles, zap, package) render properly
- [ ] Cards are centered and evenly spaced
- [ ] Hover effects work on cards

### Tips & Benefits Section
- [ ] Section title displays with gradient
- [ ] All 3 cards (Storage Tips, Freshness Guide, Health Benefits) appear
- [ ] Lucide icons display correctly (thermometer, check-circle, heart)
- [ ] All list items show with proper icons (wind, snowflake, droplet, zap, flame, utensils, trending-down)
- [ ] No emoji characters visible
- [ ] Text is readable and well-formatted

### Testimonials Section
- [ ] Default testimonials display correctly
- [ ] Star rating system works (hover fills stars)
- [ ] Form fields are functional
- [ ] Can submit a review
- [ ] New review appears at top of list
- [ ] Success message displays after submission

### Contact Section
- [ ] Contact information displays (email, phone, location)
- [ ] Contact icons display correctly
- [ ] Email address is clickable and correct: `ThatChiliXO@icloud.com`
- [ ] Phone number is clickable: `(619) 889-2905`
- [ ] Contact form fields work
- [ ] Form validates required fields
- [ ] Submit button works
- [ ] Success message appears after submission

### Footer
- [ ] Logo displays
- [ ] Copyright text: "© 2026 Mom's Chili Oil. All rights reserved."
- [ ] Location text: "Established 2026 • Crafted with love from San Jose, CA"
- [ ] Email icon button displays with correct styling
- [ ] Phone icon button displays with correct styling
- [ ] Email icon opens email client with business email
- [ ] Phone icon initiates call on mobile/dials on desktop

### Mobile Responsiveness
- [ ] Test on iPhone (375px width)
- [ ] Test on iPad (768px width)
- [ ] Test on Android phones
- [ ] All text is readable without zooming
- [ ] Images scale properly
- [ ] Forms are usable on touch devices
- [ ] Navigation is accessible on mobile

### Performance
- [ ] Page loads in under 3 seconds
- [ ] No broken image links (check browser console)
- [ ] No console errors (F12 → Console tab)
- [ ] Lucide icons load correctly
- [ ] Google Fonts load correctly
- [ ] Images are optimized (not too large)

### Browser Compatibility
- [ ] Chrome/Chromium (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

### Accessibility
- [ ] Tab navigation works through all interactive elements
- [ ] Form labels are visible
- [ ] Color contrast is sufficient
- [ ] No text is too small to read
- [ ] Images have alt text (if applicable)

---

## Post-Deployment Testing (Live Server)

### Domain & HTTPS
- [ ] Site loads at custom domain (e.g., momschiloil.com)
- [ ] URL shows 🔒 Secure badge
- [ ] Both http:// and https:// work
- [ ] No mixed content warnings

### Performance on Live Server
- [ ] Page loads quickly from live server
- [ ] All images load from live server
- [ ] CSS and JavaScript execute properly
- [ ] No 404 errors in browser console

### Email Functionality
- [ ] Clicking email icon opens email client
- [ ] Business email pre-filled as recipient
- [ ] Subject line pre-filled
- [ ] Contact form submissions work

### SEO
- [ ] Meta description visible in search results
- [ ] Page title displays in browser tab
- [ ] robots.txt is accessible (`/robots.txt`)
- [ ] sitemap.xml is accessible (`/sitemap.xml`)

### Analytics (If Installed)
- [ ] Google Analytics tracking fires
- [ ] Events are recorded
- [ ] No tracking errors in console

---

## Quick Test Command
Open browser console (F12) and paste:
```javascript
console.log('Testing site...');
if(document.querySelectorAll('[data-lucide]').length > 0) {
    console.log('✅ Lucide icons found');
} else {
    console.log('❌ Lucide icons missing');
}
console.log('✅ Testing complete');
```

---

## Common Issues & Fixes

### Images Not Loading
- **Cause**: Image paths incorrect
- **Fix**: Ensure images/ folder uploaded with index.html

### Lucide Icons Not Showing
- **Cause**: CDN blocked or script not loading
- **Fix**: Check network tab in browser console

### Email Link Not Working
- **Cause**: mailto: protocol not recognized
- **Fix**: Ensure email client is set as default

### Slow Page Load
- **Cause**: Images too large
- **Fix**: Optimize images or use Netlify image optimization

---

## Sign-Off
When all checks pass, your site is ready for launch! 🚀
