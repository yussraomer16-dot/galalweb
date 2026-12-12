# Galal Ismail Shipping Co. Ltd.

Corporate and operational showcase website for **Galal Ismail Shipping Co. Ltd.**, an integrated logistics, customs clearance, inland transportation, and warehousing company operating out of Port Sudan since 1978.

## Pages & Features

- **Home (`/`)**
  - Full-bleed Port Sudan terminal hero with a transparent top navigation bar that transitions to a frosted light header on scroll.
  - Company overview, core services triad, warehouse capability proof with count-up figures (`1978`, `20+` years), humanitarian partner roster (`WFP`, `UNICEF`, `UNDP`, `UNESCO`, `UNFPA`, `IOM`, `UNWOMEN`), and key operating principles.
- **About Us (`/about`)**
  - Company history rooted in Port Sudan (established in 1978, incorporated in 2017) with an **Identity Evolution (`1978 — PRESENT`)** display comparing the original maritime crest and the current Galal Innovated Services logo.
  - Vision, mission, company values (`Trust`, `Performance`, `Innovation`, `Teamwork`), and digital coordination overview.
- **Services (`/services`)**
  - **Connected Logistics Journey**: Scroll-driven desktop storytelling sequence powered by GSAP `ScrollTrigger` (with a responsive card layout on mobile and `prefers-reduced-motion` viewports) walking through port arrival, customs clearance, transport planning, GPS tracking, and final delivery.
  - **Core Services Explorer**: Interactive 3-step route board (`Customs clearance`, `Transportation services`, `Warehouse management`) supporting keyboard arrow navigation, button controls, and mobile step switching.
  - **Specialist & Additional Services**: Project support, freight forwarding consultation, cold-chain coordination, humanitarian logistics, warehousing solutions, and advisory services.
- **Our Experience (`/experience`)**
  - Animated operational metrics (`1978`, `20+`, `400+`, `650+`), systems & technology overview (Galal Transportation System, GPS monitoring, temperature & humidity sensors, live boards & automated milestone updates), and humanitarian logistics track record.
- **Contact (`/contact`)**
  - Direct email contact (`info@galalismail.com`), Port Sudan office address, and Google Maps location link.

## Tech Stack

- **Framework**: [Next.js 16.5](https://nextjs.org/) (App Router, Node.js server)
- **UI Library**: [React 19](https://react.dev/) & [TypeScript 5.7](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/postcss`) paired with custom design tokens and responsive layout rules in `app/globals.css`
- **Typography**: `Geist` and `Geist Mono` loaded via `next/font/google`
- **Animation**: [GSAP 3.15](https://gsap.com/) (`gsap` + `ScrollTrigger` with `gsap.matchMedia()`) and a custom `IntersectionObserver` / `requestAnimationFrame` counter (`AnimatedNumber`)
- **Icons & Media**: [Lucide React](https://lucide.dev/) icons and `next/image`

## Project Structure

```text
.
├── app/
│   ├── about/page.tsx        # Company story, logo evolution, vision, mission & values
│   ├── contact/page.tsx      # Contact details, Google Maps link & email inquiry
│   ├── experience/page.tsx   # Proof stats, capabilities, systems & humanitarian work
│   ├── services/page.tsx     # Logistics journey, core service board & specialist support
│   ├── globals.css           # Theme tokens, layout styles & responsive breakpoints
│   ├── layout.tsx            # Root layout, metadata, Geist fonts & viewport config
│   └── page.tsx              # Home page
├── components/
│   ├── animated-number.tsx           # Reduced-motion-safe viewport count-up numbers
│   ├── core-services-experience.tsx  # Interactive 3-handoff core services selector
│   ├── services-journey.tsx          # GSAP ScrollTrigger shipment timeline
│   └── site-shell.tsx                # Shared header (with active route & scroll state), footer & bands
├── lib/
│   └── utils.ts              # Class name utility helper
├── public/                   # Photography, brand marks & logo history assets
├── next.config.mjs           # Next.js configuration and security headers
├── postcss.config.mjs        # PostCSS / Tailwind CSS v4 plugin config
└── package.json              # Scripts and dependencies
```

## Getting Started

Install dependencies and start the development server on port `3000`:

```bash
bun install
npm run dev
```

Other available commands:

```bash
# Typecheck TypeScript
npx tsc --noEmit

# Build for production
npm run build

# Start production server
npm run start
```

The SEO metadata defaults to `https://galalismail.com`. If the production domain changes, set `SITE_URL` to the public origin before building.
