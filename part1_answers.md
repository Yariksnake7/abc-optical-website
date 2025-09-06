# PART 1 - Identifying the page content and designing the HTML page structure

## Task 1: Identify the HTML page requirements

### 1.1 Key goals behind developing the site for this client:

1. **Professional Online Presence**: Establish a credible digital presence for ABC Optical to compete in the modern healthcare market and build trust with potential customers.

2. **Service Showcase**: Effectively communicate the comprehensive range of optical services, particularly highlighting their specialization in children's eye care, which is their unique selling proposition.

3. **Local Market Penetration**: Target Brisbane-based customers and increase local market visibility through online presence, especially targeting families in the metropolitan area.

4. **Appointment Generation**: Drive customer engagement and encourage appointment bookings through clear call-to-action elements and easy access to contact information.

5. **Trust Building**: Demonstrate professionalism and expertise to build confidence in potential customers, especially parents seeking specialized eye care for children.

6. **Accessibility and Convenience**: Provide easy access to essential information like location, hours, contact details, and services, making it convenient for busy families to access healthcare information.

### 1.2 Target audience demographic for visitors of the site:

1. **Primary Demographics**:
   - Parents with children aged 0-18 years seeking specialized pediatric eye care
   - Adults aged 25-65 requiring routine eye examinations and eyewear
   - Brisbane metropolitan area residents and surrounding suburbs
   - Health-conscious individuals prioritizing preventive care

2. **Secondary Demographics**:
   - Elderly patients (65+) requiring specialized services like diabetic eye exams and macular degeneration testing
   - Industrial workers needing safety spectacles for mining and industrial work
   - Contact lens wearers seeking professional fitting services
   - Health fund members seeking bulk-billed services

3. **Psychographic Characteristics**:
   - Quality-focused consumers willing to invest in professional healthcare services
   - Busy professionals and parents seeking convenient, reliable healthcare providers
   - Health-conscious individuals prioritizing preventive care and early detection
   - Customers who value specialized expertise, particularly in pediatric care

4. **Behavioral Patterns**:
   - Mobile-first users researching local healthcare services
   - Customers comparing multiple providers before making decisions
   - Health fund members seeking bulk-billed services
   - Users who prefer comprehensive information before making appointments

### 1.3 Legislative and organizational requirements:

| LEGAL OBLIGATION | ACTIONS REQUIRED | SOURCE |
|------------------|------------------|---------|
| Privacy Legislation (Privacy Act 1988) | - Implement comprehensive privacy policy<br>- Secure data collection forms<br>- Obtain explicit consent for data processing<br>- Implement secure data storage protocols | legislation.gov.au/Details/C2018C00034 |
| Australian Consumer Law | - Clear pricing information for services<br>- Accurate service descriptions<br>- Transparent terms and conditions<br>- Honest advertising practices | accc.gov.au/consumers/consumer-rights-guarantees |
| Web Content Accessibility Guidelines (WCAG 2.1) | - Alt text for all images<br>- Keyboard navigation support<br>- Color contrast compliance (4.5:1 ratio)<br>- Screen reader compatibility<br>- Semantic HTML structure | w3.org/WAI/WCAG21/quickref/ |
| Health Practitioner Regulation | - Display professional qualifications<br>- Clear service scope limitations<br>- Appropriate medical disclaimers<br>- Compliance with AHPRA guidelines | ahpra.gov.au/About-AHPRA/What-We-Do |

## Task 2: Prepare site environment

### 1.4 Folder Structure:
```
abc-optical-website/
├── index.html (root folder)
├── css/
│   └── styles.css
├── images/
│   ├── hero-bg.jpg
│   ├── logo.png
│   └── service-icons/
└── js/
    └── script.js
```

### 1.5 Naming Convention:
- All filenames are lowercase with hyphens for separation
- Descriptive names that clearly indicate content purpose
- No spaces in filenames
- Consistent file extensions (.html, .css, .js, .jpg, .png)

## Task 3: Page layout sections design considerations

### 1.7 Wireframe Layout:

**Desktop Layout:**
```
┌─────────────────────────────────────────┐
│              Navigation                 │
├─────────────────────────────────────────┤
│              Hero Section               │
│         (Full viewport height)          │
├─────────────────────────────────────────┤
│              About Section              │
│         (Light background)              │
├─────────────────────────────────────────┤
│            Services Section             │
│        (3-column grid layout)           │
├─────────────────────────────────────────┤
│         Specialization Section          │
│         (Light background)              │
├─────────────────────────────────────────┤
│            Contact Section              │
│         (Dark background)               │
├─────────────────────────────────────────┤
│              Footer                     │
└─────────────────────────────────────────┘
```

**Mobile Layout:**
```
┌─────────────────┐
│   Navigation    │
│   (Stacked)     │
├─────────────────┤
│  Hero Section   │
│  (Centered)     │
├─────────────────┤
│  About Section  │
├─────────────────┤
│ Services Section│
│ (Single column) │
├─────────────────┤
│Specialization   │
├─────────────────┤
│ Contact Section │
├─────────────────┤
│    Footer       │
└─────────────────┘
```

### 1.8 Typography, Iconography and Color Scheme:

| Site Section | Typography | Iconography / Images | Color Scheme |
|--------------|------------|---------------------|--------------|
| Navigation | Title: Arial 24px Bold<br>Links: Arial 16px | Company Logo | Background: #2c5aa0<br>Text: #ffffff<br>Hover: #ffd700 |
| Hero Section | Title: Arial 48px Bold<br>Subtitle: Arial 24px<br>CTA: Arial 18px Bold | Hero Background Image<br>Eye Care Icons | Background: #2c5aa0 (gradient)<br>Text: #ffffff<br>CTA: #ffd700 |
| About Section | Title: Arial 36px Bold<br>Content: Arial 18px | Professional Icons | Background: #f8f9fa<br>Text: #333333<br>Title: #2c5aa0 |
| Services Section | Title: Arial 36px Bold<br>Service: Arial 24px Bold<br>Description: Arial 16px | Service Icons<br>Medical Symbols | Background: #ffffff<br>Cards: #f8f9fa<br>Title: #2c5aa0 |
| Specialization Section | Title: Arial 36px Bold<br>Subtitle: Arial 24px Bold<br>Content: Arial 18px | Professional Icons | Background: #f8f9fa<br>Text: #333333<br>Title: #2c5aa0 |
| Contact Section | Title: Arial 36px Bold<br>Info: Arial 18px | Location Icons<br>Phone Icons | Background: #2c5aa0<br>Text: #ffffff<br>Accent: #ffd700 |
| Footer | Copyright: Arial 14px | Social Media Icons | Background: #1a3d6b<br>Text: #ffffff |

### 1.9 Markup Language Evaluation:

| SELECTION CRITERIA | HTML5 | XHTML | XML |
|-------------------|-------|-------|-----|
| Browser Compatibility | Excellent - Universal support | Good - Modern browsers | Limited - Requires parsing |
| Ease of Development | High - Flexible syntax | Medium - Strict rules | Low - Complex structure |
| SEO Optimization | Excellent - Semantic elements | Good - Clean structure | Poor - Not designed for web |
| Mobile Responsiveness | Excellent - Built-in features | Good - Clean markup | Poor - No responsive features |
| Future-Proofing | Excellent - Living standard | Limited - Deprecated | Good - Extensible |

**Justification for HTML5 Selection:**
HTML5 is the most appropriate choice because it provides excellent browser compatibility, built-in semantic elements for better SEO, native responsive design features, and is actively maintained as a living standard. It offers the perfect balance of flexibility and structure needed for a modern single-page website, with excellent support for accessibility features and mobile responsiveness.

## Task 4: Create HTML page layout sections

### 1.10 HTML Structure Implementation:

The HTML page has been created using HTML5 semantic elements with the following structure:

✅ **Semantic elements only for layout structure** - Used `<nav>`, `<section>`, `<header>`, `<footer>` elements
✅ **Sections with ID attributes as targets** - Each section has unique IDs for navigation targeting
✅ **Menu items with href attributes targeting internal sections** - Navigation links use anchor links (#home, #about, etc.)
✅ **Alternating background sections** - Hero (image), About (light), Services (white), Specialization (light), Contact (dark)
✅ **Content delivered one screen at a time** - Each section is designed to fill viewport height
✅ **Correct indentation and formatting** - Consistent 4-space indentation throughout

**Section Breakdown:**
1. **Navigation** - Fixed header with logo and navigation menu
2. **Hero Section** - Full viewport height with call-to-action
3. **About Section** - Company information and mission
4. **Services Section** - Grid layout of all offered services
5. **Specialization Section** - Key differentiators and expertise
6. **Contact Section** - Location, hours, and contact information
7. **Footer** - Copyright and additional information

The implementation follows modern web standards and accessibility guidelines while maintaining the single-page brochure website format as required.
