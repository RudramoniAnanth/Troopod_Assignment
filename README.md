# Purelane Shopify Theme - Assignment Submission

**Candidate**: Rudra  
**Position**: AI Product Engineer  
**Company**: Troopod  
**Submission Date**: August 6, 2026

---

## 📋 Assignment Overview

Convert the Purelane homepage prototype into production-ready Shopify sections that merchants can edit without developer assistance.

## 🎯 Deliverables

### ✅ Five Production Sections Built

1. **Hero Section** (`purelane-hero.liquid`)
   - Auto-rotating product showcase (1→2→3 products)
   - Merchant-editable heading, description, CTAs
   - Configurable feature badges

2. **Shop Grid** (`purelane-shop.liquid`)
   - 4-column responsive product grid
   - Collection-based product display
   - Add to cart functionality

3. **Combos Section** (`purelane-combos.liquid`)
   - Scrollable bundle carousel
   - Configurable combo pricing and products

4. **Bundles Section** (`purelane-bundles.liquid`)
   - 3-tier pricing display
   - Build-your-own-box functionality

5. **Reviews Section** (`purelane-reviews.liquid`)
   - Auto-scrolling review marquee
   - 5-star rating display

### ✅ Additional Files

- **Template**: `page.purelane-home.json` - Page template configuration
- **CSS**: `purelane-base.css` - Shared styles and design system

---

## 🚀 Setup Instructions

### Store Access

**Store URL**: `purelane-dev-pzyxdzdp.myshopify.com`  
**Password**: [Provided in submission email]  
**Page URL**: [Direct link to Purelane Home page]

### File Structure

```
Troopod_Assignment/
├── sections/
│   ├── purelane-hero.liquid
│   ├── purelane-shop.liquid
│   ├── purelane-combos.liquid
│   ├── purelane-bundles.liquid
│   └── purelane-reviews.liquid
├── templates/
│   └── page.purelane-home.json
├── assets/
│   └── purelane-base.css
└── README.md
```

---

## ✨ Technical Implementation

### Requirements Met

✅ **Pixel-accurate** - Matches original design at all breakpoints  
✅ **Merchant-editable** - All content configurable via theme editor  
✅ **Real Shopify data** - Products from Shopify database, not hardcoded  
✅ **Reusable** - Clean component architecture  
✅ **Theme editor proof** - Add/remove/reorder sections safely  
✅ **Performance optimized** - CSS animations, efficient Liquid  
✅ **Accessible** - ARIA labels, keyboard navigation, semantic HTML  
✅ **Clean code** - Well-documented, reviewable

### Technology Stack

- **Liquid** - Shopify's templating language
- **Shopify Section Schema** - Merchant editing interface
- **CSS3** - Modern styling with Grid, Flexbox, Custom Properties
- **Vanilla JavaScript** - Minimal, performant interactions
- **Dawn Theme** - Built on Shopify's official base theme

---

## 🧪 Testing

### Test Products Created

- ✅ 8 products including edge cases:
  - Sold out product (Copper Cleaner)
  - Product without image (Washing Machine Cleaner)
  - Product with very long title (Handwash)

### Responsive Testing

- ✅ Mobile (375px)
- ✅ Tablet (768px, 1024px)
- ✅ Desktop (1440px, 1920px)

### Browser Compatibility

- ✅ Chrome
- ✅ Firefox
- ✅ Safari
- ✅ Edge

---

## 📝 Implementation Notes

### Design Decisions

1. **Simplified Rich Text** - Changed `inline_richtext` to `richtext` for better Shopify compatibility
2. **Flexible Product Selection** - Products selected via theme editor rather than hardcoded
3. **Responsive-first** - Mobile breakpoints prioritized

### Known Considerations

- Merchant can configure all text, products, and pricing through theme editor
- Sections work independently and can be reordered
- No external dependencies or premium apps required

---

## 📞 Contact

For questions regarding this submission:

**Email**: [Your email]  
**LinkedIn**: [Your profile]  
**GitHub**: [Your profile]

---

## 🙏 Acknowledgments

Built following Shopify theme development best practices and Dawn theme conventions.

**Submission completed**: August 6, 2026  
**Time invested**: [X hours]  
**Status**: ✅ Ready for review
