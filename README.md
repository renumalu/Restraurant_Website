# Spice Garden Restaurant Website

A beautiful, responsive restaurant website showcasing an authentic Indian, Chinese, and continental food restaurant with online table booking functionality.

## 🌟 Features

### 1. **Navigation Bar**
- Smooth scrolling navigation with links to all sections
- Hover effects for better user interactivity
- Easy access to Home, Menu, Gallery, and Contact sections

### 2. **Restaurant Home Section**
- Eye-catching header with restaurant name and tagline
- Main restaurant image with hover animation
- Welcome message describing the restaurant

### 3. **Menu System**
- Comprehensive food menu organized by categories:
  - **Vegetarian**: Paneer Butter Masala, Paneer Tikka, Masala Dosa, etc.
  - **Non-Vegetarian**: Chicken Biryani, Chicken 65, Butter Chicken, etc.
  - **Fast Food**: Pizza, Burgers, Noodles, French Fries
  - **Beverages**: Juices and drinks
  - **Desserts**: Ice Cream, Gulab Jamun
- Pricing displayed in Indian Rupees (₹)
- Interactive table with hover effects

### 4. **Why Choose Us Section**
- List of restaurant features and benefits
- Today's special dishes displayed in ordered list

### 5. **Food Gallery**
- Beautiful food image gallery with hover zoom effects
- Multiple food item images:
  - Paneer dishes
  - Biryani
  - Dosa
  - Pizza
  - Burgers
  - North & South Indian meals
  - Drinks and desserts

### 6. **Audio Player**
- Restaurant background music player
- Full audio controls (play, pause, volume)

### 7. **Video Player**
- Promotional video section
- Restaurant showcase video with standard video controls

### 8. **Online Table Booking Form**
- User-friendly form with fields for:
  - Full name
  - Email address
  - Phone number
  - Number of guests (1-20)
  - Booking date
  - Special requests/message
- Form submission via email (FormSubmit service)
- Success message confirmation
- Hidden spam protection and auto-reply configuration

### 9. **Customer Reviews Section**
- 5-star ratings display
- Customer testimonials from satisfied customers
- Review cards with hover animation effects

### 10. **Contact & Operating Hours Section**
- Location information
- Phone number and email
- Operating hours detail:
  - Monday-Friday: 11:00 AM - 11:00 PM
  - Saturday-Sunday: 10:00 AM - 12:00 AM
  - Closed on Tuesdays
- Contact information cards with hover effects

### 11. **Footer**
- About section with restaurant history
- Quick links to main sections
- Social media references
- Copyright information

## 📁 File Structure

```
restaurant_website/
│
├── index.html          # Main HTML file with all page content
├── style.css           # Styling and layout (CSS)
├── README.md           # This documentation file
│
├── audio/
│   └── music.mp3       # Background restaurant music
│
├── image/              # Food and restaurant images
│   ├── restaurant.jpg   # Main restaurant photo
│   ├── panner.jpg       # Paneer dish
│   ├── biriyani.jpg     # Biryani
│   ├── dosa.jpg         # Dosa
│   ├── pizza.jpg        # Pizza
│   ├── burger.jpg       # Burger
│   ├── northmeal.jpg    # North Indian meal
│   ├── southmeal.jpg    # South Indian meal
│   ├── juice.jpg        # Fresh juice
│   └── dessert.jpg      # Dessert
│
└── video/
    └── restaurant.mp4   # Promotional video
```

## 🎨 Design Features

- **Color Scheme**: Dark red (#8B0000), gold accents, cream/peach background
- **Responsive Layout**: Flexbox and CSS Grid for modern responsive design
- **Interactive Elements**: 
  - Hover animations on images (zoom effect)
  - Smooth scrolling navigation
  - Button hover effects with shadow
  - Form input focus effects
  - Table row highlighting

- **Typography**: Arial font family for clean, modern look
- **Accessibility**: Alt text for all images, semantic HTML

## ⚙️ How to Use

### Opening the Website
1. Extract all files to a folder
2. Open `index.html` in a web browser
3. All sections will be immediately accessible

### Navigation
- Click logo area or "Home" to return to top
- Use navigation bar to jump to specific sections
- Smooth scrolling provides smooth transitions

### Booking a Table
1. Scroll to "Reserve Your Table" section
2. Fill in all required fields:
   - Name (required)
   - Email (required)
   - Phone (required)
   - Number of guests
   - Date
   - Special requests (optional)
3. Click "Book Now" button
4. Receive email confirmation at the provided email address

### Media Playback
- **Audio**: Click play button to hear restaurant music
- **Video**: Click play button to watch promotional video

## 📋 Requirements

### Software
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server or backend setup required
- Static HTML/CSS website

### Files
- All image files must be present in `/image` folder
- Audio file (music.mp3) in `/audio` folder
- Video file (restaurant.mp4) in `/video` folder

### Email Configuration
- Form submissions are handled by FormSubmit service
- Currently configured to send to: crrenuka28@gmail.com
- To change email, update the form action attribute in index.html

## 🔧 Customization

### Change Restaurant Email
Edit index.html, find this line:
```html
<form action="https://formsubmit.co/crrenuka28@gmail.com" method="POST">
```
Replace `crrenuka28@gmail.com` with your email address.

### Update Contact Information
Find the contact section and update:
- Location address
- Phone number
- Operating hours

### Modify Colors
Edit style.css and change:
- `darkred` - main accent color
- `gold` - highlight color
- Background colors for sections

### Add/Remove Menu Items
Edit the menu table in index.html to add or remove food items.

## ✅ Feature Testing Checklist

- [x] Navigation bar links to all sections correctly
- [x] Smooth scrolling works
- [x] Menu table displays correctly with all items and prices
- [x] Food gallery images load and show hover effects
- [x] Audio player controls work
- [x] Video player controls work
- [x] Table booking form accepts input
- [x] Form submission sends email
- [x] Reviews section displays properly
- [x] Contact information is visible
- [x] Footer displays with links
- [x] All hover effects work
- [x] Page is responsive to different screen sizes
- [x] All images have alt text for accessibility

## 📞 Contact Information

**Spice Garden Restaurant**
- 📍 123 Food Street, Restaurant Lane, Downtown, City - 400001
- 📞 Phone: +91 9940211156
- 📧 Email: crrenuka28@gmail.com

## 📅 Operating Hours

| Day | Hours |
|-----|-------|
| Monday - Friday | 11:00 AM - 11:00 PM |
| Saturday - Sunday | 10:00 AM - 12:00 AM |
| Tuesday | Closed |

## 📝 Version

- **Current Version**: 1.0
- **Created**: 2026
- **Last Updated**: February 2026

---

**Designed by**: Student  
**Restaurant Name**: Spice Garden Restaurant  
**Type**: Family Restaurant - Indian, Chinese & Continental Cuisine
