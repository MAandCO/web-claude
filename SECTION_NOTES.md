# MA & CO Accountants - UAE Pension Tax Landing Page

## Section Structure & Rationale

### 1. Hero Section
**Purpose**: Immediate specialist positioning with clear value proposition
- Headline addresses the exact situation: "Moved to the UAE and planning to draw from your UK pension?"
- Subheadline establishes the three key elements: UAE TRC, HMRC NT code, pension withdrawal readiness
- Two CTAs: Primary (Book a Consultation) and Secondary (Get the Checklist)
- Generous spacing and premium typography create high-trust first impression

### 2. Problem Section - "Why the order matters"
**Purpose**: Educate and create urgency without fear-mongering
- Explains that moving to UAE is not enough on its own
- Highlights risks of getting the sequence wrong (delay, tax exposure, HMRC questions)
- Positions MA & CO as the solution with a step-by-step approach
- Written in plain English, no jargon

### 3. Process Section - "The 3-step process"
**Purpose**: Show clear, organised methodology
- Step 1: Review residency and relocation facts (assessment phase)
- Step 2: Organise UAE TRC and supporting evidence (documentation phase)
- Step 3: Progress HMRC NT code and coordination (execution phase)
- Card-based layout with numbered badges for visual hierarchy
- Each step has clear description of what happens

### 4. Who This Is For Section
**Purpose**: Qualify the audience and create resonance
- 6 bullet points with checkmark icons
- Covers: moved to UAE, planning withdrawal, need TRC help, want simplicity, higher-value case, want to avoid surprises
- Helps visitors self-identify as the right client type
- Builds confidence that MA & CO understands their situation

### 5. Services Section - "What we help with"
**Purpose**: Detail the specific deliverables
- 6 service cards covering the full engagement:
  - Reviewing relocation facts
  - Identifying missing evidence
  - UAE TRC document checklist support
  - HMRC NT code support
  - Practical coordination before withdrawals
  - Clear next-step planning
- Shows comprehensive support without overpromising

### 6. Why Careful Planning Matters Section
**Purpose**: Reassure and reinforce the value proposition
- Explains consequences of getting order wrong (delay, confusion, tax exposure)
- Emphasises that HMRC looks at full picture, not just TRC
- Positions careful planning as risk mitigation
- Calm, professional tone without alarmism

### 7. Why Choose MA & CO Section
**Purpose**: Differentiate from generic accountants
- 5 key differentiators:
  - Clear step-by-step handling
  - Practical communication (plain English)
  - Organised document flow
  - Careful handling of sensitive cases
  - Commercial awareness without overpromising
- Addresses higher-value client concerns about discretion and professionalism

### 8. Final CTA Section
**Purpose**: Clear, confident call-to-action
- Headline: "Get your UAE move and pension tax steps mapped out"
- Two options: Book your first review OR Request the checklist
- Email links with pre-filled subject lines for easy contact
- Short, clean, no pressure

## Design Decisions

### Typography
- **Geist Sans**: Premium, modern typeface (not Inter - avoids generic AI look)
- Headlines: `text-4xl md:text-5xl lg:text-6xl tracking-tighter leading-none`
- Body: `text-lg text-zinc-600 leading-relaxed` for readability
- Proper hierarchy with one H1 per page

### Color Palette
- **Primary**: `zinc-900` (near-black) for headings and primary buttons
- **Secondary**: `zinc-600` for body text
- **Accent**: None needed - monochrome palette conveys professionalism
- **Backgrounds**: White, `zinc-50` for section alternation
- Saturation kept below 80% per taste-skill rules

### Layout
- **Max-width**: `max-w-7xl` for content container
- **Section spacing**: `py-20 lg:py-32` for generous breathing room
- **Grid**: 1-column on mobile, 2-3 columns on desktop for cards
- **Hero**: Full viewport height (`min-h-[100dvh]`) for impact
- **Navigation**: Fixed header with backdrop blur for scroll visibility

### Components
- **Cards**: White background, subtle shadow (`shadow-sm`), thin border (`border-zinc-100`)
- **Buttons**: Rounded corners (`rounded-lg`), proper padding (`px-8 py-4`)
- **Icons**: Simple checkmarks in circles for list items
- **Numbers**: Badge-style for process steps (1, 2, 3)

### SEO
- **Title**: "UAE Pension Tax Support | MA & CO Accountants"
- **Meta description**: Clear, includes primary keywords, under 160 chars
- **Structured data**: ProfessionalService schema with relevant knowledge areas
- **Semantic HTML**: Proper heading hierarchy (H1 > H2 > H3)
- **Internal links**: Navigation links to sections with anchor IDs
- **Canonical URL**: Set to production domain
- **Sitemap**: Auto-generated via `@astrojs/sitemap`
- **Robots.txt**: Dynamic, generated at build time

### Mobile Responsiveness
- All sections use responsive classes (`md:`, `lg:` breakpoints)
- Grid collapses to single column on mobile
- Typography scales down appropriately
- Touch-friendly button sizes (minimum 44px height)
- Navigation remains functional on all screen sizes

### Performance
- Zero JavaScript shipped by default (pure Astro components)
- Font loading optimized with preconnect hints
- Minimal CSS via Tailwind tree-shaking
- Static HTML generation for instant page loads
- No images to optimize (text-only design)

## Why This Structure Works

1. **Follows the user journey**: Problem → Process → Fit → Services → Trust → Action
2. **Builds trust progressively**: Each section adds credibility without hard selling
3. **Addresses objections**: Explains why order matters, what could go wrong, why MA & CO
4. **Qualifies visitors**: Clear about who this is for, filters out wrong fit
5. **Reduces friction**: Two CTAs give options (consultation vs. checklist)
6. **Premium feel**: Generous spacing, refined typography, no clutter
7. **Compliance-safe**: No bold tax-free promises, careful language throughout
8. **Commercial awareness**: Speaks to higher-value clients who value organisation and discretion

## Next Steps

1. **Add real contact details**: Update email, phone, and address throughout
2. **Create checklist PDF**: For the "Get the Checklist" CTA
3. **Set up form handling**: Add Turso database for contact form submissions
4. **Add analytics**: Google Analytics or Plausible for tracking
5. **Deploy**: Push to Vercel/Netlify with custom domain
6. **Test**: Verify all links, forms, and mobile responsiveness
7. **SEO audit**: Run through Google's Mobile-Friendly Test and Lighthouse
