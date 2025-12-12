---
name: Camlock Website Content Update
overview: Update the Camlock Secure Technology website with new content, red/black color scheme, updated navigation, services, contact information, and Google Maps integration while maintaining mobile responsiveness.
todos:
  - id: update-color-scheme
    content: Update CSS color variables and theme from blue/teal to red/black throughout styles.css
    status: completed
  - id: update-navigation
    content: Update navigation menu items and add phone quick link in header
    status: completed
  - id: update-hero
    content: Update hero section headline, sub-headline, and CTA button text
    status: completed
  - id: update-about
    content: Rewrite About Us section with Who We Are and Why Choose Us subsections
    status: completed
  - id: update-services
    content: Restructure Services section with emojis and new service descriptions
    status: completed
  - id: update-brands
    content: Update Brands section with correct brand list and prepare for logo images
    status: completed
  - id: update-clients
    content: Update Clients section to use existing images and match new client list
    status: completed
  - id: update-contact
    content: Update Contact section with full address, correct phone numbers, email, and Google Maps embed
    status: completed
  - id: update-footer
    content: Update footer with copyright, quick links, and social media icons
    status: completed
  - id: add-google-maps
    content: Integrate Google Maps iframe for Kaveripattinam address in contact section
    status: completed
---

# Website Content Update Plan

## Overview

Transform the existing dark-themed website to match the new content proposal with a red/black color scheme, updated sections, and enhanced contact information.

## Files to Modify

- `index.html` - Update all content sections, navigation, and structure
- `styles.css` - Change color scheme from blue/teal to red/black, update styling
- `script.js` - Add Google Maps integration and any additional functionality

## Implementation Details

### 1. Color Scheme Update (`styles.css`)

- Replace current blue/teal theme (`--accent: #5b8dff`, `--accent-2: #18d1b5`) with red/white theme
- New color variables:
  - Primary red: `#dc2626` or `#ef4444` (security/alert)
  - Black/dark: `#0a0a0a` or `#1a1a1a`
  - White/light text: `#ffffff` or `#f5f5f5`
- Update gradients, backgrounds, and accent colors throughout

### 2. Navigation Bar (`index.html`)

- Update menu items to: Home | About Us | Services | Brands | Our Clients | Contact
- Add phone number quick link: `+91 80564 12623` in header
- Update logo section (prepare for logo file integration)

### 3. Hero Section (`index.html`)

- Update headline: "Smart Security Solutions for a Safer Tomorrow"
- Update sub-headline: "Expert installation of CCTV, Home Automation, and Gate Security Systems in Krishnagiri & Beyond."
- Change CTA button text to: "Get a Free Quote"
- Update hero card content to match new service descriptions

### 4. About Us Section (`index.html`)

- Add "Who We Are" subsection with provided content
- Add "Why Choose Us" subsection with three points:
  - Expertise: Years of experience
  - Top Brands: Hikvision, CP Plus, eSSL
  - Local Trust: Serving Tamil Nadu
- Update location reference to Kaveripattinam

### 5. Services Section (`index.html`)

- Restructure to match new service list with emojis:
  - 📹 CCTV Surveillance (Hikvision, CP Plus, Dahua, Prama)
  - 🏠 Home Automation
  - 🚪 Gate Automation (Silva Motors, Autozone)
  - 🔐 Fingerprint & Biometric Systems (eSSL)
  - 🛰️ GPS & Telematics
  - 📞 Intercom Systems
- Update service descriptions with provided content
- Add features lists where specified

### 6. Brands Section (`index.html`)

- Update brand list to match proposal:
  - CCTV: Hikvision, CP Plus, Dahua, Prama
  - Biometric: eSSL
  - Gate Motors: Silva Motor, Autozone
  - Telematics: Leading GPS Solutions
- Prepare structure for brand logo images (PNG placeholders)

### 7. Clients Section (`index.html`)

- Update to use existing client images from `assets/clients/`:
  - HP Petrol Bunk (`hp-petrol.jpg` or `hpcl.svg`)
  - State Bank of India (`sbi.jpg` or `sbi.svg`)
  - Indian Bank (`indian-bank.jpg` or `indian-bank.svg`)
  - Paiyer Group (`paiyur-group.jpg`)
- Remove or update Govt Medical College entry (not in new proposal)
- Update client descriptions

### 8. Contact Section (`index.html`)

- Update full address:
  ```
  Camlock Secure Technology
  25, Venkateswara Complex,
  Appasamy Naidu Street,
  Kaveripattinam - 635112,
  Krishnagiri Dist, Tamil Nadu.
  ```

- Update phone numbers:
  - Primary: `+91 80564 12623`
  - Secondary: `+91 63742 72641`
- Update email: `camlocksecuretech@gmail.com`
- Replace map placeholder with Google Maps embed for "Appasamy Naidu Street, Kaveripattinam, 635112"

### 9. Footer Section (`index.html`)

- Update copyright: "© 2024 Camlock Secure Technology. All Rights Reserved."
- Update quick links: Home | Services | Contact
- Add social media icons placeholders: Facebook, Instagram, WhatsApp
- Style social media links appropriately

### 10. JavaScript Updates (`script.js`)

- Add Google Maps iframe/embed functionality
- Ensure contact form phone links use correct numbers
- Update any hardcoded references

### 11. Mobile Responsiveness

- Verify existing responsive breakpoints work with new content
- Ensure phone numbers are clickable on mobile
- Test navigation menu on mobile devices

## Notes

- Logo file integration: Structure will be ready for logo file (user will provide path)
- Brand logos: Prepare image placeholders in Brands section for Hikvision, CP Plus, Dahua, eSSL, Autozone
- Gallery section: Keep existing gallery section as requested
- Client images: Use existing SVG/JPG files from `assets/clients/` directory