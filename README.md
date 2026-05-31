# Psychi Ky's Portal 🌊✨

A beautiful, elegant tarot commission website with blog, booking system, video gallery, and subscription features.

## 🎨 Project Vision

An iridescent, Venusian-energy website featuring:
- Dreamy wave/fog background (iridescent blue and pink)
- Professional tarot reading commission platform
- Interactive blog with video and image content
- Client booking and subscription system
- Multiple payment options

## 📋 Project Details

**Launch Target:** January 2027  
**Budget:** Under $250/year  
**Timeline:** ~7-8 months for development

## 🎯 Core Features

### 1. Homepage & Branding
- Animated iridescent blue/pink wave background
- Beautiful hero section showcasing tarot services
- Navigation menu
- Footer with contact info

### 2. Service Offerings
- Display standard tarot reading packages
- Special offering packages with pricing
- Service descriptions and details
- "Book Now" CTAs

### 3. Booking System
- Client selects service
- Date/time picker for availability
- Client information form
- Multiple payment options:
  - Credit/Debit Card (Stripe)
  - Apple Pay (Stripe)
  - PayPal
  - Cash App

### 4. Blog & Content Hub
- Blog posts (bi-weekly minimum, up to weekly)
- Embedded YouTube videos
- Private/unlisted videos hosted on site (link-only access)
- Image gallery within posts
- Daily "sticky note" posts (small sidebar widget)

### 5. Client Accounts
- Account creation and login
- Email subscription to blog posts
- Booking history/management
- Saved preferences

### 6. Admin Dashboard
- Create/edit blog posts
- Manage service offerings
- View/manage bookings
- Email subscription management

## 🛠 Recommended Tech Stack

### Frontend
- **Framework:** Next.js (React)
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion (for wave background)
- **Deployment:** Vercel (free tier)

### Backend
- **Runtime:** Node.js
- **Framework:** Next.js API Routes (or Express.js)
- **Database:** PostgreSQL (free tier on Railway or Supabase)

### CMS & Content
- **Blog Management:** Strapi (self-hosted on free tier) or Sanity.io
- **Video Hosting:** YouTube (embedded) + Cloudinary (private videos)

### Payments
- **Stripe:** Credit/Debit/Apple Pay
- **PayPal:** Checkout integration
- **Cash App:** Manual processing or API integration

### Email
- **Newsletter:** Mailchimp or SendGrid (free tier)

### Hosting & Infrastructure
- **Frontend Hosting:** Vercel (free)
- **Backend/Database:** Railway or Supabase (free tier with paid add-ons if needed)
- **Domain:** Namecheap (~$12/year)

## 📁 Project Structure

```
Psychi-Ky-s-Portal/
├── frontend/                 # Next.js frontend
│   ├── app/
│   ├── components/
│   ├── public/
│   └── styles/
├── backend/                  # Node.js backend (if separated)
├── database/                 # Database schemas & migrations
├── docs/
│   ├── PROJECT_SPEC.md      # Detailed project specification
│   ├── DEVELOPER_BRIEF.md   # For developer onboarding
│   └── DESIGN_SYSTEM.md     # Design tokens & branding
└── README.md
```

## 💰 Budget Breakdown

- Domain: ~$12/year
- Hosting/Vercel: ~$20/month (can start free)
- Database: Free tier initially
- Email service: Free tier
- CDN/Media: Free tier initially
- **Total Year 1:** ~$250-300

## 👥 Team Requirements

- **Frontend Developer:** React/Next.js experience
- **Backend Developer:** Node.js/Database experience
- **You:** Content creation, design direction, project management

## 📅 Development Phases

**Phase 1 (Months 1-2):** Planning, design mockups, tech setup  
**Phase 2 (Months 2-4):** Homepage, branding, basic structure  
**Phase 3 (Months 4-6):** Booking system, payments integration  
**Phase 4 (Months 6-7):** Blog system, email subscriptions  
**Phase 5 (Month 7-8):** Testing, refinement, launch prep  

## 📚 Documentation

This repository includes comprehensive documentation:

- **[PROJECT_SPEC.md](./docs/PROJECT_SPEC.md)** — Detailed specifications for all features
- **[DEVELOPER_BRIEF.md](./docs/DEVELOPER_BRIEF.md)** — Technical guide for developers
- **[DESIGN_SYSTEM.md](./docs/DESIGN_SYSTEM.md)** — Design tokens, colors, typography, and component styles

## 🚀 Getting Started

1. ✅ Set up GitHub repository 
2. 📐 Review documentation and design system
3. 🎨 Create detailed design mockups
4. 💻 Set up development environment
5. 👥 Recruit developer(s)
6. 🔨 Begin Phase 1 development

## 💬 Next Steps

For developers looking to join this project:
- Review the [DEVELOPER_BRIEF.md](./docs/DEVELOPER_BRIEF.md) for complete technical requirements
- Check the [DESIGN_SYSTEM.md](./docs/DESIGN_SYSTEM.md) for design and branding guidelines
- Reference [PROJECT_SPEC.md](./docs/PROJECT_SPEC.md) for detailed feature specifications

---

**Created:** May 31, 2026  
**Status:** Pre-development planning  
**Repository Owner:** Psychi Ky (@1004ky)
