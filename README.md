# Guardian NZ - Active Security Solutions

## 📋 Project Description

**Guardian NZ** is a professional website for private security solutions in New Zealand. It functions as a presentation platform and lead capture system for a 24/7 security monitoring company that offers active surveillance services, remote monitoring, and integrated protection solutions.

## 🎯 What It's For

Guardian NZ is a marketing and lead generation website that enables the company to:

- **Present services** of active security and professional monitoring
- **Display clear and transparent pricing plans** for different segments (Homes, Business, Industry)
- **Provide information on legal compliance** - PSPLA (Private Security Personnel and Licensing Authority) requirements in New Zealand
- **Capture contact data** through a functional form with validations
- **Show office locations** in Auckland, Wellington, Queenstown, and Wānaka
- **Build credibility** with information about the company's mission, team, and differentiators
- **Explain operational costs** and legal requirements to operate in NZ

## 🏗️ Project Structure

```
/Users/firp-personal/Downloads/123/
├── index.html          # Main HTML file with complete structure
├── style.css           # Custom stylesheet (450+ lines)
├── img/
│   └── security-guardian.png  # Hero section background image
└── README.md           # This file
```

## 🎨 Website Sections

### 1. **Navbar (Navigation Bar)**

- Logo "🛡️ GUARDIAN"
- Smooth navigation links:
  - **About Us** → About Us section
  - **Services** → Why Choose Guardian
  - **Plans** → Monthly coverage plans
  - **Legal & Privacy** → Legal compliance information
- Responsive design with collapsible menu on mobile

### 2. **Hero Section**

- Background image (security-guardian.png) with gradient overlay
- Main title: "24/7 Active Protection"
- Descriptive subtitle
- CTA (Call-to-Action) button "View Rental Plans"
- Parallax effect on background

### 3. **About Us**

Contains 4 subsections:

- **Our Mission** - Redefine private security in NZ
- **Who We Are** - Multidisciplinary team with international experience
- **What Makes Us Different?** - 3 key differentiators:
  - 🎯 Surveillance with Purpose
  - 🤖 Proprietary Technology
  - 🇳🇿 Local Commitment
- **Our Promise** - Commitment to transparency and no hidden costs

### 4. **Why Choose Guardian? (Services)**

Highlights 3 main features:

- 🤖 Artificial Intelligence - Human and vehicle detection with 95% accuracy
- 🎧 Monitoring Center - Professional 24/7 operators
- 🛠️ All Inclusive - Rental, installation, maintenance with no hidden costs

### 5. **Monthly Coverage Plans**

3 pricing plans with different features:

| Plan                     | Price           | Best For                | Key Features                                                                       |
| ------------------------ | --------------- | ----------------------- | ---------------------------------------------------------------------------------- |
| **Guardian Home**        | $149 NZD/month  | Homes & small offices   | 2x 4K cameras, 24/7 monitoring, Mobile app, 1 deterrent sticker                    |
| **Guardian Business** ⭐ | $299 NZD/month  | Retail & local commerce | 4-6 AI cameras, Bi-directional audio, Priority monitoring, 3 Pro stickers          |
| **Guardian Industrial**  | $600+ NZD/month | Logistics & large areas | Thermal/PTZ cameras, Data flow analysis, Lone Worker Management, Alarm integration |

### 6. **The Deterrent Sticker**

- Explains the importance of "PROTECTED BY GUARDIAN" sticker
- Complies with New Zealand Privacy Act 2020
- Psychological deterrence against intruders
- Visual demonstration of the sticker

### 7. **NZ Legal Compliance**

Information badges:

- Privacy Act 2020
- Health & Safety Act
- PSPLA Licensed

### 8. **Legal Requirements and Operating Costs**

Expandable accordion with 4 sections:

1. **License Costs (PSPLA)**
   - Company Licence: $822 NZD
   - Individual Licence: $680 NZD
   - Certificate of Approval (COA): $227 NZD per person
   - Temporary Certificate: $250 NZD

2. **Requirements and Difficulty**
   - Processing time: ~2 months
   - Fit and Proper Test
   - Training requirements
   - Identification required

3. **Other Costs and Operational Obligations**
   - Privacy Act 2020 compliance
   - Recommended insurance
   - Professional associations (NZSA)

4. **Initial License Investment Summary**
   - Detailed cost table
   - Warning: Fines up to $40,000 NZD for operating without a license

### 9. **Get in Touch (Contact Form)**

Fully functional form with validations:

**Fields:**

- Full Name (required, min. 2 characters)
- Email Address (required, email validation)
- Phone Number (optional, but if provided must be valid)
- Message (required, min. 10 characters)
- Checkbox: "I agree to be contacted"

**Features:**

- ✅ Real-time validation (when leaving each field)
- ✅ Validation on form submission
- ✅ Specific error messages for each field
- ✅ Success message with animation
- ✅ Automatic reset after submission
- ✅ All implemented with vanilla JavaScript (no dependencies)

### 10. **Our Locations (Map)**

- Embedded Google Maps showing Auckland, New Zealand
- 4 informational location cards:
  - 🏢 Auckland - Main Office & Monitoring Center
  - 🏛️ Wellington - Government District Operations
  - 🏔️ Queenstown - South Island Coverage
  - 🏕️ Wānaka - Rural & Tourism Areas
- Responsive design (adapts to different screen sizes)

### 11. **Footer**

- Copyright 2026 Guardian Security Solutions NZ
- List of locations

## 🛠️ Technologies Used

### Frontend

- **HTML5** - Semantic site structure
- **CSS3** - Professional and responsive styles
  - CSS variables for brand consistency
  - Linear and radial gradients
  - Animations and transitions
  - Media queries for responsive design
  - Pseudo-elements (::before, ::after)
- **Vanilla JavaScript** - Form validation without dependencies
- **Bootstrap 5.3.0** - CSS framework for grid and components
  - Responsive typography
  - 12-column grid system
  - Pre-styled components

### External APIs and Services

- **Google Maps Embed API** - Interactive map
- **CDN** - Bootstrap CSS and JavaScript from jsdelivr.net

## 🎨 Design System

### Colors (CSS Variables)

```css
--guardian-blue: #0f3460 /* Corporate blue */ --guardian-blue-light: #16488f
  /* Light blue */ --guardian-gold: #f39c12 /* Gold accent */
  --guardian-accent: #e74c3c /* Red accent */ --guardian-dark: #1a1a2e
  /* Dark gray */ --guardian-light: #f8fafb /* Very light gray */
  --text-dark: #2c3e50 /* Dark text */ --text-light: #7f8c8d /* Light text */;
```

### Typography

- Font Stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto", sans-serif`
- Weight system: 300 (light), 500 (medium), 600 (semibold), 700 (bold), 800 (extra bold), 900 (black)

### Effects and Animations

- Smooth transitions: `transition: all 0.3s ease`
- Hover effects: Transform, shadow elevation
- Underline animation on nav links
- Slide-in animation on success messages
- Parallax background on hero section

## 📱 Responsive Design

The site is optimized for:

- **Desktop** (≥1200px) - Full layout with all features
- **Tablet** (768px - 1199px) - Spacing and font size adjustments
- **Mobile** (< 768px) - Collapsible menu, single-column layout, reduced font sizes

## 🔒 Legal Compliance (New Zealand)

### PSPLA (Private Security Personnel and Licensing Authority)

- License required to operate as a security company
- Approval certificates for employees
- "Fit and Proper Test" requirements

### Privacy Act 2020

- Visible signage required (Guardian sticker)
- Clear data handling policies
- Documented customer consent

### Health & Safety Act

- Employee protection
- Emergency protocols

## 💡 Key Features

### 1. Smart Contact Form

```javascript
// Included validations:
- Name: minimum 2 characters
- Email: valid format
- Phone: valid number format (optional)
- Message: minimum 10 characters
- Terms: checkbox required
- Real-time feedback as you type
- Success message with auto-disappear after 5 seconds
```

### 2. Legal Costs Accordion

- Expandable/collapsible
- Detailed and easy-to-navigate information
- Cost summary table
- Highlighted warnings

### 3. Pricing Plans with "Most Popular" Badge

- Highlighted visual for the most popular plan
- Easy feature comparison
- Clear action buttons

### 4. Interactive Map

- Embedded Google Maps
- Responsive on all devices
- Complementary location information

## 🚀 How to Use This Site

### For Administrator/Owner

1. Edit content directly in `index.html`
2. Customize colors in the `:root` section of `style.css`
3. Replace the hero background image by editing the path in `.hero-section`
4. The form captures data but requires a backend to process (currently only validates and shows success message)

### For Visitors

1. Navigate using the top navigation menu
2. Learn about the company in "About Us"
3. Explore pricing plans
4. Understand legal requirements in "Legal Requirements"
5. Contact through the "Get in Touch" form
6. Locate offices in "Our Locations"

## 📝 Implementation Notes

### Contact Form

Currently the form:

- ✅ Validates all fields
- ✅ Shows specific error messages
- ✅ Shows success message
- ✅ Clears the form after submission
- ❌ DOES NOT send data to a server (requires backend implementation)

To make form submission functional, you need to:

1. Create a backend endpoint (Node.js, PHP, Python, etc.)
2. Replace the `submit` event listener with a FETCH/AJAX call
3. Implement server-side validation

### Google Maps

The current map is centered on Auckland. To change the location:

1. Get coordinates from Google Maps
2. Update the `pb=` parameter in the iframe URL

## 📊 Project Statistics

- **HTML Lines**: ~800
- **CSS Lines**: ~550
- **JavaScript Lines**: ~150
- **Images**: 1 (hero background)
- **External dependencies**: 2 (Bootstrap CDN, Google Maps API)
- **Sections**: 11
- **Functional forms**: 1
- **Interactive maps**: 1
- **Expandable accordions**: 1

## 🎯 Conversion Objectives

The site is designed to:

1. **Inform** about services and legal compliance
2. **Convince** with reliability testimonials and differentiators
3. **Convert** through the contact form
4. **Locate** with the office map

## 📞 Next Steps (If Desired)

- [ ] Implement backend to process form
- [ ] Add Google Analytics for tracking
- [ ] Add customer testimonials
- [ ] Add installation gallery
- [ ] Implement live chat
- [ ] Add security blog
- [ ] Integrate with CRM system
- [ ] Add demonstration videos

---

**Version**: 1.0  
**Last Updated**: May 5, 2026  
**Created for**: Guardian NZ - Active Security Solutions
