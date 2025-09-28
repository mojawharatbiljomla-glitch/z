# Design Guidelines for "مجوهرات بالجملة" (Wholesale Jewelry E-commerce)

## Design Approach
**Reference-Based Approach**: Drawing inspiration from premium e-commerce platforms like Shopify and Etsy, with luxury jewelry marketplace aesthetics. The design should convey elegance, trust, and wholesale professionalism.

## Core Design Principles
- **Elegance First**: Sophisticated, luxurious feel appropriate for jewelry
- **Cultural Sensitivity**: Right-to-left (RTL) layout support for Arabic content
- **Wholesale Focus**: Clear pricing, bulk-friendly interface
- **Trust Building**: Professional appearance to establish credibility

## Color Palette
**Light Mode:**
- Primary: 280 15% 15% (Deep charcoal)
- Secondary: 45 25% 85% (Warm cream)
- Accent: 280 60% 65% (Elegant purple)
- Background: 0 0% 98% (Pure white)

**Dark Mode:**
- Primary: 280 25% 85% (Light lavender)
- Secondary: 45 15% 20% (Dark warm brown)
- Accent: 280 50% 70% (Soft purple)
- Background: 0 0% 8% (Rich black)

## Typography
- **Primary Font**: Tajawal (Arabic) / Inter (Latin) via Google Fonts
- **Display**: Bold weights for headers and prices
- **Body**: Regular weight for descriptions
- **Arabic Support**: Ensure proper Arabic typography rendering

## Layout System
**Spacing**: Tailwind units of 2, 4, 6, and 8 (p-2, m-4, gap-6, h-8)
- Generous whitespace for luxury feel
- Consistent 4-unit grid system
- Comfortable touch targets (minimum 44px)

## Component Library

### Header
- Clean navigation bar with 11 product categories
- Prominent search bar
- User account and cart icons
- Dark/light mode toggle

### Product Cards
- Square aspect ratio product images
- Clear pricing with Arabic numerals
- "إضافة إلى السلة" button prominence
- Expandable detail banner with X close button
- Subtle hover states

### Trust Indicators
Professional icons below products:
- "توصيل لجميع المدن" (Delivery icon)
- "سلعة مضمونة" (Shield/guarantee icon)
- "الدفع عند الاستلام" (Cash on delivery icon)

### Shopping Cart
- Clear minimum order messaging (300 درهم)
- Automatic shipping calculation display
- Progress indicator for free shipping threshold

### Footer
- Four-column layout: policies, about, social, contact
- Professional social media icons
- Copyright in Arabic

### Admin Dashboard
- Clean data tables
- Intuitive product management
- Order status workflows
- Content management for footer sections

## Images
**Product Images**: High-quality jewelry photography with consistent lighting and neutral backgrounds. Images should be 400x400px minimum, showcasing jewelry detail and craftsmanship.

**Hero Section**: Not required - focus on immediate product catalog display instead of large banner imagery.

**Trust Icons**: Simple, professional SVG icons for delivery, guarantee, and payment messaging.

## Animations
Minimal and purposeful:
- Subtle hover states on product cards
- Smooth dark/light mode transitions
- Cart item addition feedback
- Banner expand/collapse animations

## Accessibility & RTL Considerations
- Full RTL layout support for Arabic content
- High contrast ratios in both color modes
- Keyboard navigation support
- Screen reader friendly structure
- Consistent dark mode across all form inputs

This design creates a trustworthy, elegant wholesale jewelry platform that balances luxury aesthetics with functional e-commerce requirements.