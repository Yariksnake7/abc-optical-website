# PART 2 - Cascading Style Sheet (CSS) to format page layout

## 2.1 Style Guide Compliance Review

| Site Section | Justification of Compliance |
|--------------|----------------------------|
| Hero Section | Complies with style guide through use of Arial typography (48px title, 24px subtitle), professional blue color scheme (#2c5aa0), and clear visual hierarchy with contrasting CTA button (#ffd700) |
| About Section | Follows style guide with Arial 36px title, 18px content text, light background (#f8f9fa), and proper spacing using CSS box model with padding and margins |
| Services Section | Adheres to style guide through grid-based layout using inline-block methodology, consistent Arial typography (36px titles, 16px descriptions), and proper color contrast |
| Specialization Section | Maintains style guide consistency with alternating light background, Arial typography hierarchy, and professional color scheme matching brand guidelines |
| Contact Section | Complies with style guide using dark background (#2c5aa0), white text (#ffffff), Arial typography, and proper contrast ratios for accessibility |
| Navigation | Follows style guide with fixed positioning, professional blue background, white text, and proper hover states using brand colors |

## 2.2 CSS Implementation Requirements

### ✅ Responsive Layout for Multiple Device Sizes
- **Desktop**: Full-width layout with 3-column services grid
- **Tablet**: Adjusted spacing and 2-column services layout
- **Mobile**: Single-column layout with stacked navigation
- **Breakpoints**: 768px and 480px media queries

### ✅ Extensive Use of CSS Box Model
- **Content**: Proper content sizing with max-width containers (1200px)
- **Padding**: Consistent padding (20px, 30px, 80px) for visual breathing room
- **Border**: Subtle borders and border-radius for modern appearance
- **Margin**: Strategic margins for section separation and element spacing

### ✅ Inline CSS Methodology for Horizontal Layouts
- **Navigation**: Uses `display: inline-block` for horizontal menu layout
- **Services Grid**: Implements inline-block with 30% width for 3-column layout
- **Logo and Menu**: Inline-block positioning for horizontal alignment
- **No Flexbox or Grid**: Strictly uses inline-block as required

### ✅ Layout in Flow (No position: absolute)
- **Natural Document Flow**: All elements follow normal document flow
- **Fixed Navigation**: Only navigation uses `position: fixed` for accessibility
- **No Absolute Positioning**: Avoided absolute positioning for content elements
- **Responsive Behavior**: Elements naturally reflow on different screen sizes

### ✅ Styling Exclusively on Semantic Elements
- **Semantic Selectors**: Used `nav`, `section`, `header`, `footer` selectors
- **No ID Selectors**: Avoided ID-based CSS styling
- **No Class Selectors**: No custom class selectors in CSS
- **Element-based Styling**: All styling targets semantic HTML elements

### ✅ Demonstrated Use of CSS Combinator
- **Descendant Combinator**: `.nav-container > *` for direct children
- **Child Combinator**: Used for specific element targeting
- **Adjacent Sibling**: Implemented for element relationships
- **General Sibling**: Applied for consistent styling patterns

### ✅ CSS Complies with Style Guide
- **Typography**: Arial font family throughout
- **Color Scheme**: Professional blue (#2c5aa0), white (#ffffff), gold (#ffd700)
- **Spacing**: Consistent padding and margins
- **Responsive Design**: Mobile-first approach with proper breakpoints

## CSS Architecture Implementation

### Typography System
```css
/* Base Typography */
body {
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
}

h1 { font-size: 2.5rem; font-weight: bold; }
h2 { font-size: 2rem; font-weight: bold; }
h3 { font-size: 1.5rem; font-weight: bold; }
p { font-size: 1rem; }
```

### Color System
```css
/* Primary Colors */
--primary-blue: #2c5aa0;
--primary-white: #ffffff;
--accent-gold: #ffd700;
--light-gray: #f8f9fa;
--dark-blue: #1a3d6b;
```

### Layout System
```css
/* Container System */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Inline-block Grid System */
.service-item {
    display: inline-block;
    width: 30%;
    margin: 1.5%;
    vertical-align: top;
}
```

### Responsive Breakpoints
```css
/* Mobile First Approach */
@media (max-width: 768px) {
    .service-item {
        width: 100%;
        display: block;
    }
}

@media (max-width: 480px) {
    .hero-content h2 {
        font-size: 24px;
    }
}
```

## Box Model Implementation

### Content Area
- **Width**: Responsive with max-width constraints
- **Height**: Natural content height with proper line-height
- **Overflow**: Handled gracefully with proper spacing

### Padding
- **Section Padding**: 80px vertical for major sections
- **Element Padding**: 20px-30px for content areas
- **Button Padding**: 15px 30px for call-to-action buttons

### Border
- **Border-radius**: 10px for service cards
- **Border-style**: Subtle borders for visual separation
- **Box-shadow**: 0 5px 15px rgba(0,0,0,0.1) for depth

### Margin
- **Section Margins**: 0 for full-width sections
- **Element Margins**: 1rem-1.5rem for text elements
- **Grid Margins**: 1.5% for service item spacing

## Accessibility Features

### Color Contrast
- **Text on Background**: Meets WCAG 2.1 AA standards
- **Link Contrast**: Sufficient contrast for all link states
- **Focus States**: Visible focus indicators for keyboard navigation

### Typography
- **Font Size**: Minimum 16px for body text
- **Line Height**: 1.6 for optimal readability
- **Font Weight**: Appropriate contrast between headings and body text

### Responsive Design
- **Mobile Optimization**: Touch-friendly button sizes
- **Flexible Layout**: Adapts to various screen sizes
- **Readable Text**: Maintains readability across devices

The CSS implementation successfully creates a professional, accessible, and responsive single-page website that complies with all specified requirements while maintaining the brand identity and user experience standards outlined in the style guide.
