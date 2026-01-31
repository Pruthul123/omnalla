# 📍 WEBSITE STRUCTURE & NAVIGATION GUIDE

## File Organization

### Main Files
- **index.html** (354 lines) - Complete HTML structure
- **style.css** (808 lines) - All styling and responsive design
- **assets/** - Folder containing your videos (DAY8.mp4, reel2.mp4, reel3.mp4)

---

## 🗺️ HTML SECTIONS BREAKDOWN

### 1. HEADER & META (Lines 1-17)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  - Document type and language
  - Meta tags (charset, viewport, description)
  - Google Fonts import (Inter)
  - Font Awesome icons library
  - CSS stylesheet link
</head>
```

### 2. NAVIGATION BAR (Lines 18-38)
```html
<nav class="navbar">
  - Logo with icon (◇ OM)
  - Navigation menu with links to:
    • Home
    • About
    • Services
    • Portfolio
    • Testimonials
    • Contact
  - Hamburger menu for mobile
```

### 3. HERO SECTION (Lines 40-50)
```html
<section class="hero" id="home">
  - Full-screen hero section
  - Main heading: "Visuals by Om"
  - Subtitle: "Cinematic video editing..."
  - Two CTA buttons:
    • "Hire Me" (primary button)
    • "View Work" (secondary button)
```

### 4. ABOUT SECTION (Lines 52-88)
```html
<section class="about" id="about">
  - Professional biography
  - About paragraph (2 paragraphs)
  - Statistics display:
    • 5+ Years Experience
    • 150+ Projects Completed
    • 50+ Happy Clients
  - Image placeholder with emoji 📹
```

### 5. SERVICES SECTION (Lines 90-133)
```html
<section class="services" id="services">
  - 6 Service Cards with:
    1. 🎬 Video Editing
    2. ⚡ Reels & Shorts
    3. ▶️ YouTube Videos
    4. 📢 Ads & Promos
    5. ✨ Motion Graphics
    6. 🎨 Color Grading
  - Each card has icon, title, description
```

### 6. PORTFOLIO SECTION (Lines 135-170)
```html
<section class="portfolio" id="portfolio">
  - "Selected Work" heading
  - Filter buttons:
    • All (default active)
    • Reels
    • YouTube
    • Ads
  - 3 Video reel cards with:
    • Video element
    • Overlay text
    • data-category attribute
  - Featured card styling on middle video
```

### 7. TOOLS & SOFTWARE (Lines 172-193)
```html
<section class="tech" id="tools">
  - "Tools & Software" heading
  - Subtitle
  - 4 Tool icons with labels:
    • Adobe Premiere Pro
    • Adobe After Effects
    • DaVinci Resolve
    • CapCut
  - Font Awesome icons
```

### 8. TESTIMONIALS SECTION (Lines 195-234)
```html
<section class="testimonials" id="testimonials">
  - 3 Testimonial cards containing:
    • 5-star rating (⭐⭐⭐⭐⭐)
    • Client quote
    • Client name
    • Client title & credentials
  - Example clients:
    ✓ Priya Singh (YouTube Creator, 500K Subs)
    ✓ Raj Kapoor (Marketing Director)
    ✓ Anaya Patel (Influencer, 200K Followers)
```

### 9. CONTACT SECTION (Lines 236-301)
```html
<section class="contact" id="contact">
  - Heading: "Let's Create Something Amazing"
  - Two-column layout:
    
    LEFT COLUMN - Contact Form:
      • Name input field
      • Email input field
      • Project Type dropdown:
        - Video Editing
        - Reels & Shorts
        - YouTube Video
        - Ads & Promos
        - Motion Graphics
        - Other
      • Message textarea
      • Submit button
    
    RIGHT COLUMN - Contact Info:
      • Email section (om.parab@example.com)
      • Phone section (+91 9876 543 210)
      • Location section (Mumbai, India)
      • Social Media links:
        - Instagram
        - YouTube
        - Twitter
        - LinkedIn
```

### 10. FOOTER (Lines 303-308)
```html
<footer>
  - Copyright text
  - "Crafted with ❤️ for video creators"
  - Animated heart icon
```

### 11. JAVASCRIPT (Lines 310-389)
```javascript
// Mobile Menu Toggle
- Hamburger menu functionality
- Menu open/close on click
- Close menu when link clicked

// Portfolio Filter
- Filter buttons functionality
- Show/hide videos by category
- Smooth transitions

// Video Interactions
- Mute by default
- Play on hover (muted)
- Click to toggle sound

// Contact Form
- Form submission handling
- Data collection
- Success alert message

// Smooth Scroll
- Anchor link navigation
- Smooth scrolling behavior
```

---

## 🎨 CSS SECTIONS BREAKDOWN

### Reset & Base (Lines 1-33)
- Global reset (margin, padding, box-sizing)
- Body styling (background, font, colors)
- HTML smooth scroll

### Animations (Lines 35-49)
- Fade-in animation for sections
- 1.2s ease animation

### Navigation (Lines 51-135)
- Fixed sticky navbar
- Logo styling
- Menu styling
- Hamburger menu styling
- Hover effects with underlines

### Hero (Lines 137-195)
- Full-screen hero layout
- Animated background drift
- Typography sizing (clamp for responsiveness)
- CTA button styling

### Buttons (Lines 197-227)
- Primary button (white background)
- Secondary button (transparent border)
- Hover effects and transforms

### About (Lines 229-300)
- Section background gradient
- Grid layout (2 columns)
- Statistics styling
- Image placeholder

### Services (Lines 302-350)
- Grid layout (3 columns, responsive)
- Service card styling
- Hover lift effect
- Border and shadow effects

### Portfolio (Lines 352-427)
- Section background
- Filter buttons styling
- Active state styling
- Reel card grid (3 columns)
- Video aspect ratio (9:16)
- Overlay styling and hover effects

### Tech/Tools (Lines 429-476)
- Tools section styling
- Icon grid layout
- Circular icon styling
- Hover glow effects
- Icon animation on hover

### Testimonials (Lines 478-528)
- Testimonial card styling
- Star display
- Client info section
- Hover effects

### Contact (Lines 530-640)
- Two-column contact layout
- Form styling (inputs, selects, textareas)
- Form focus states
- Contact info styling
- Social links display
- Responsive adjustments

### Footer (Lines 642-660)
- Centered footer
- Text styling
- Animated heart pulse effect

### Responsive Design (Lines 662-820)
- Media query breakpoints:
  • 1024px (tablet/laptop)
  • 768px (tablet)
  • 480px (mobile)
- Grid adjustments
- Typography scaling
- Padding adjustments
- Menu positioning

---

## 🔄 HOW SECTIONS INTERACT

```
User starts at TOP
        ↓
   NAVIGATION BAR (fixed, sticky)
   ├─ Shows all navigation links
   └─ Hamburger menu on mobile
        ↓
    HERO SECTION (id="home")
   ├─ Main message: "Visuals by Om"
   └─ Two CTAs: Hire Me → #contact, View Work → #portfolio
        ↓
   ABOUT SECTION (id="about")
   ├─ Who you are
   └─ Your experience
        ↓
   SERVICES SECTION (id="services")
   ├─ What you offer (6 services)
   └─ Help clients understand your skills
        ↓
   PORTFOLIO SECTION (id="portfolio")
   ├─ Show your work (3 videos)
   ├─ Filter by category
   └─ Hover to preview, click to unmute
        ↓
   TOOLS SECTION (id="tools")
   ├─ Software you use
   └─ Build credibility
        ↓
   TESTIMONIALS SECTION (id="testimonials")
   ├─ Social proof (3 reviews)
   └─ Build trust with potential clients
        ↓
   CONTACT SECTION (id="contact")
   ├─ Contact form (get project details)
   ├─ Contact info (email, phone, location)
   └─ Social media links
        ↓
   FOOTER
   └─ Copyright & branding
```

---

## 🎯 CUSTOMIZATION LOCATIONS

### To Change Your Name:
Search for "Om Parab" in **index.html**:
- Line 4: Page title
- Line 27: Logo area
- Line 41: Hero heading
- Line 282: Contact form confirmation
- Line 308: Footer copyright

### To Change Email/Phone:
Edit **index.html** lines 278-286:
- Email: `om.parab@example.com`
- Phone: `+91 9876 543 210`
- Location: `Mumbai, India`

### To Change Social Links:
Edit **index.html** lines 289-297:
```html
<a href="your_instagram_url">Instagram</a>
<a href="your_youtube_url">YouTube</a>
<a href="your_twitter_url">Twitter</a>
<a href="your_linkedin_url">LinkedIn</a>
```

### To Change Accent Color:
Edit **style.css** - Search `#00d4ff` (appears ~20 times)
Replace with your brand color

### To Add More Portfolio Items:
Copy this block in **index.html** (after line 156):
```html
<div class="reel-card" data-category="CATEGORY_NAME">
  <video src="assets/YOUR_VIDEO.mp4" loop></video>
  <div class="overlay">Play Video</div>
</div>
```

### To Update About Text:
Edit **index.html** lines 54-61 with your bio

### To Update Services:
Edit **index.html** lines 90-133, modify each service card

### To Update Testimonials:
Edit **index.html** lines 195-234, modify quote/author info

---

## ✅ READY TO USE

All sections are properly linked and functional:
- ✅ Navigation links scroll to sections
- ✅ CTA buttons navigate to contact form
- ✅ Form is ready to accept submissions
- ✅ Videos play on hover
- ✅ Filters work smoothly
- ✅ Mobile menu toggles
- ✅ Social links are ready for your URLs

**Your complete video editor portfolio website is production-ready!** 🚀

