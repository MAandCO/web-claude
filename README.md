# MA & CO Accountants - UAE Pension Tax Landing Page

A premium, modern, responsive landing page built with Astro for MA & CO Accountants, targeting UK individuals who have relocated to the UAE and need specialist tax support for pension withdrawals.

## Features

- **Premium Design**: Clean, professional aesthetic with refined typography and spacing
- **SEO Optimized**: Complete meta tags, structured data, sitemap, and semantic HTML
- **Responsive**: Mobile-first design that works across all devices
- **Performance**: Static-first Astro build with zero JavaScript by default
- **Accessibility**: Semantic markup with proper heading hierarchy and ARIA labels

## Tech Stack

- **Astro** - Static-first framework with zero JS by default
- **React** - Interactive components via Astro islands
- **Tailwind CSS v4** - Modern utility-first CSS
- **Geist Sans** - Premium typography
- **TypeScript** - Type-safe API routes

## Project Structure

```
src/
├── components/
│   ├── SEOHead.astro          # Reusable SEO component
│   ├── Header.astro           # Fixed navigation header
│   ├── Footer.astro           # Site footer
│   ├── Hero.astro             # Hero section with CTAs
│   ├── ProblemSection.astro   # Why order matters
│   ├── ProcessSection.astro   # 3-step process
│   ├── WhoSection.astro       # Target audience
│   ├── ServicesSection.astro  # What we help with
│   ├── WhyPlanningSection.astro # Why careful planning matters
│   ├── WhyUsSection.astro     # Why choose MA & CO
│   └── CTASection.astro       # Final call-to-action
├── layouts/
│   └── BaseLayout.astro       # Base HTML layout
├── pages/
│   ├── index.astro            # Main landing page
│   ├── privacy.astro          # Privacy policy
│   ├── terms.astro            # Terms of service
│   └── robots.txt.ts          # Dynamic robots.txt
└── styles/
    └── globals.css            # Global styles and fonts
```

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
cd ma-co-uae-pension
npm install
```

### Development

```bash
npm run dev
```

The site will be available at `http://localhost:4321/`

### Production Build

```bash
npm run build
```

The built files will be in the `dist/` directory, ready for deployment.

### Preview Production Build

```bash
npm run preview
```

## Deployment

This site is static and can be deployed to any static hosting provider:

- **Vercel**: Connect your repository and deploy
- **Netlify**: Drag and drop the `dist/` folder
- **Digital Ocean App Platform**: Static site deployment
- **AWS S3 + CloudFront**: For CDN-backed hosting

## SEO Configuration

The site includes comprehensive SEO:

- Unique title and meta description per page
- Open Graph tags for social sharing
- Twitter Card support
- JSON-LD structured data for ProfessionalService
- Automatic sitemap generation via `@astrojs/sitemap`
- Dynamic robots.txt
- Canonical URLs

Update the `site` URL in `astro.config.mjs` to match your production domain.

## Customization

### Brand Colors

Edit the Tailwind classes throughout the components. The current palette uses:
- `zinc-900` for primary text and buttons
- `zinc-600` for secondary text
- `zinc-100/50` for subtle backgrounds

### Content

All copy is written in full within the component files. Edit the text directly in each `.astro` component.

### Contact Links

Update the email and phone number in:
- `Header.astro` - Navigation CTA
- `CTASection.astro` - Contact CTAs
- `Footer.astro` - Contact information
- `index.astro` - Structured data

## Performance

The site is engineered for performance:

- Zero JavaScript shipped by default (Astro islands only where needed)
- Optimized font loading with preconnect
- Minimal CSS via Tailwind's tree-shaking
- Static HTML generation for instant page loads

## License

Proprietary - MA & CO Accountants
