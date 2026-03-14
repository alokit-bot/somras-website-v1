# SOMRAS BAR & KITCHEN — Website PRD

## Business
- **Name:** SOMRAS BAR & KITCHEN
- **Category:** Bar & Grill · Cocktail Bar · Pub
- **Address:** 2331, 17th Cross Rd, 1st Sector, HSR Layout, Bengaluru 560102
- **Phone:** +91 96638 46153
- **Hours:** Daily 12:00 PM – 1:00 AM
- **Google Rating:** 4.8 ⭐ (5,097 reviews)
- **Google Maps CID:** 6276156542877102647

## Problem Statement
Single-page restaurant/bar website with a warm speakeasy energy, deep charcoal background, gold accents, and neon highlights. Mobile-first, fast-loading. Use provided photos.

## Architecture
- **Frontend:** React (CRA + Craco) + Tailwind CSS + lucide-react
- **Backend:** FastAPI (minimal, unused for this page)
- **Database:** MongoDB (unused for this page)
- **Fonts:** Playfair Display (headings) + Manrope (body) via Google Fonts

## What's Been Implemented (v1 — Feb 2026)

### Pages & Sections
1. **Sticky Navbar** — Logo + nav links (Vibe, Menu, Gallery, Visit) + Reserve CTA button. Mobile hamburger overlay with full-screen menu.
2. **Hero** — Full-screen background (bar interior photo), gold-shimmer headline "Nights in HSR, shaken to perfection.", sub-copy, two CTAs (Reserve a Table: tel link, Get Directions: Google Maps). Star rating badge.
3. **What to Expect** — 4 feature cards (Two Spacious Floors, Open-Air Seating, Craft Cocktail Bar, Attentive Service) + large interior photo strip with text overlay.
4. **Menu Highlights** — 5 items (Tequila Sunset, Basha Fish, Jalapeño Cheese Poppers, Chicken Wings, Hakka Noodles). No prices. Badges (Fan Favourite, Must Try, Most Ordered). Quote strip with Sachin's review.
5. **Gallery** — 3-column photo grid with hover zoom + captions. Photos: bar interior, two-floor view, drinks.
6. **Testimonials** — 4 review cards (Pavan, Char Charan, Vivek, Sachin) with gold star ratings and initial avatars.
7. **Plan Your Night** — Hours, phone, address, parking warning + embedded Google Maps iframe (dark-filtered to match theme).
8. **Footer** — SOMRAS logo, tagline, Reserve Now CTA, quick nav links, copyright.

### Design System
- Colors: `gold: #D4AF37`, `gold-bright: #FFBF00`, `charcoal: #0A0A0A`, `charcoal-50: #141414`
- Custom Tailwind config with `font-playfair`, `font-manrope`, `shadow-gold-glow`
- `gold-shimmer` CSS animation on hero headlines
- `fade-in-up` CSS animation for hero entrance
- `FadeIn` React component with IntersectionObserver for scroll-reveal
- Custom scrollbar styled in gold
- Gold text selection highlight

## User Photos
- `8bb0o6af_image.png` → Hero background (indoor bar, glowing shelves)
- `3vv2mzzz_image.png` → What to Expect strip + Gallery photo 2 (two-floor view)
- `wqldc8a0_image.png` → Menu section overlay + Gallery photo 3 + quote strip (beer/drinks)
- `drunvyq1_image.png` → SOMRAS gold ornate logo (navbar + footer)

## Test Results (Iteration 1)
- Frontend: 100% — All 18 test cases passed
- Minor: aria-hidden added to mobile menu (accessibility fix applied)
- Minor: Star icons switched from CSS class to direct fill props (rendering fix applied)

## Prioritized Backlog

### P0 (Critical — Next Sprint)
- Full menu page (separate route /menu) with complete food + drinks menu
- Online reservation form (name, date, time, party size → email notification)

### P1 (High Value)
- Events/DJ nights section (upcoming events calendar)
- Instagram feed integration (live gallery from @somrasbar)
- WhatsApp chat bubble (quick reservation via WhatsApp)
- SEO meta tags (title, description, og:image, schema.org markup)

### P2 (Nice to Have)
- Photo lightbox for gallery
- Scroll-based navbar background transition polish
- Loading skeleton / page preloader with SOMRAS logo
- Swiggy/Zomato order online CTA button
