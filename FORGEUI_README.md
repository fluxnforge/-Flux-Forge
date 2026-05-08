# 🧱 ForgeUI — Conversion-Focused Web Component Library

> **The design system behind every Flux & Forge website. Now documented.**

ForgeUI is the internal component library and design system used by **Flux & Forge** to build high-performance, conversion-optimised websites for clients. Every component is crafted with one goal: turning visitors into leads, and leads into revenue.

[![Built by Flux & Forge](https://img.shields.io/badge/Built%20by-Flux%20%26%20Forge-6366f1?style=flat-square)](https://fluxandforge.agency)
[![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20Tailwind%20%2F%20JS-22d3ee?style=flat-square)]()
[![Components](https://img.shields.io/badge/Components-60%2B-8b5cf6?style=flat-square)]()
[![Dark Mode](https://img.shields.io/badge/Dark%20Mode-Native-10b981?style=flat-square)]()

---

## 🚀 Why ForgeUI Exists

Generic UI kits are built for developers. ForgeUI is built for **conversion**.

Every pattern, spacing decision, and colour choice in this library has been A/B tested across real client websites. We don't ship components that look good — we ship components that **perform**.

- Sub-2s page load on all components
- WCAG AA accessibility baked in
- Mobile-first, tested across 12 device breakpoints
- Dark tech aesthetic with Indigo/Cyan accent system
- CRO-informed layout patterns (hero, CTA placement, social proof positioning)

---

## ✨ Component Categories

### 🎯 Conversion Components
| Component | Purpose |
|---|---|
| `HeroBanner` | Above-the-fold hero with animated CTA and trust signals |
| `CTAStrip` | High-contrast call-to-action bars for mid-page conversion |
| `LeadForm` | Multi-step form with progressive disclosure and validation |
| `PricingCard` | Comparison-ready pricing with highlight and urgency states |
| `TestimonialCarousel` | Social proof block with star ratings and avatar system |
| `StatsCounter` | Animated number counters for social proof sections |

### 🧩 Layout Components
| Component | Purpose |
|---|---|
| `StickyNav` | Scroll-aware navbar with blur backdrop and mobile menu |
| `ServiceGrid` | 2–4 column service cards with icon, copy, and CTA |
| `StepsSection` | Numbered how-it-works process layout |
| `FAQAccordion` | Animated accordion with accessible ARIA attributes |
| `FooterFull` | Multi-column footer with sitemap and social links |

### 🎨 Primitive Components
| Component | Purpose |
|---|---|
| `GlowCard` | Card with gradient border hover effect |
| `BadgePill` | Label/status badges with colour variants |
| `BtnPrimary` | Animated CTA button with shimmer beam effect |
| `BtnOutline` | Secondary action button with hover glow |
| `GradientText` | Multi-stop gradient text utility |
| `MeshBackground` | Radial gradient mesh background with noise texture |

### 📊 Data Display
| Component | Purpose |
|---|---|
| `MetricCard` | KPI card with value, label, and trend indicator |
| `BarChart` | Lightweight CSS bar chart for dashboards |
| `ProgressRing` | SVG circular progress indicator |
| `LiveBadge` | Animated "live" or "online" status indicator |

---

## 🎨 Design Tokens

```css
/* ── Colour Palette ── */
--color-dark:     #050811;   /* Page background */
--color-card:     #0c1322;   /* Card / surface background */
--color-border:   #1a2540;   /* Default border */

--color-cyan:     #22d3ee;   /* Primary accent */
--color-indigo:   #6366f1;   /* Secondary accent */
--color-violet:   #8b5cf6;   /* Tertiary accent */

--color-success:  #10b981;
--color-warning:  #f59e0b;
--color-error:    #ef4444;

/* ── Typography ── */
--font-display:   'Syne', sans-serif;     /* Headlines, CTAs */
--font-body:      'DM Sans', sans-serif;  /* Body, UI text */

--text-xs:    0.75rem;    /* 12px */
--text-sm:    0.875rem;   /* 14px */
--text-base:  1rem;       /* 16px */
--text-lg:    1.125rem;   /* 18px */
--text-xl:    1.25rem;    /* 20px */
--text-2xl:   1.5rem;     /* 24px */
--text-4xl:   2.25rem;    /* 36px */
--text-5xl:   3rem;       /* 48px */
--text-7xl:   4.5rem;     /* 72px */

/* ── Spacing (8px base grid) ── */
--space-1:  4px;
--space-2:  8px;
--space-3:  12px;
--space-4:  16px;
--space-6:  24px;
--space-8:  32px;
--space-12: 48px;
--space-16: 64px;
--space-24: 96px;

/* ── Border Radius ── */
--radius-sm:  8px;
--radius-md:  12px;
--radius-lg:  16px;
--radius-xl:  20px;
--radius-2xl: 24px;
--radius-full: 9999px;
```

---

## 🛠 Usage Example

```html
<!-- GlowCard Component -->
<div class="glow-card rounded-2xl p-8">
  <div class="service-icon mb-6" style="background: linear-gradient(135deg, rgba(99,102,241,0.2), rgba(99,102,241,0.05)); border: 1px solid rgba(99,102,241,0.25);">
    <!-- SVG Icon -->
  </div>
  <h3 class="font-display text-xl font-700 text-white mb-3">Service Title</h3>
  <p class="text-slate-400 mb-6 leading-relaxed">Description copy goes here.</p>
</div>

<!-- Animated CTA Button -->
<button class="btn-primary px-7 py-3.5 rounded-xl text-base">
  Get Started →
</button>

<!-- Gradient Text -->
<span class="gradient-text">Highlighted Text</span>
```

---

## 📐 Layout Principles

**1. Visual Hierarchy**
Every page section has a single primary action. Never two competing CTAs at the same weight.

**2. Scannable Copy**
Bold headers every 2–3 lines. Bullet points over dense paragraphs. Users scan before they read.

**3. Trust Stacking**
Social proof (stats → logos → testimonials) precedes any hard ask (form, pricing, CTA).

**4. Breathing Room**
Section padding: `py-24` minimum. Cards never feel cramped. White space is conversion space.

**5. Mobile Parity**
Every component ships with a tested mobile breakpoint. Nothing collapses — it adapts.

---

## 📦 File Structure

```
forgeui/
├── tokens/
│   ├── colors.css
│   ├── typography.css
│   └── spacing.css
├── components/
│   ├── conversion/
│   │   ├── hero-banner.html
│   │   ├── cta-strip.html
│   │   ├── lead-form.html
│   │   └── testimonial-carousel.html
│   ├── layout/
│   │   ├── sticky-nav.html
│   │   ├── service-grid.html
│   │   ├── steps-section.html
│   │   └── faq-accordion.html
│   └── primitives/
│       ├── glow-card.html
│       ├── btn-primary.html
│       ├── gradient-text.html
│       └── mesh-background.html
├── templates/
│   ├── landing-page.html
│   ├── service-page.html
│   └── thank-you.html
└── docs/
    └── component-guide.md
```

---

## 🧪 Performance Standards

Every ForgeUI component must pass these benchmarks before it ships:

- ✅ Lighthouse Performance score ≥ 90
- ✅ Lighthouse Accessibility score ≥ 95
- ✅ First Contentful Paint < 1.2s
- ✅ Cumulative Layout Shift < 0.1
- ✅ No render-blocking resources
- ✅ Passes WCAG 2.1 AA contrast ratios

---

## 🤝 Built Into Every Flux & Forge Site

ForgeUI powers every website we deliver. When you work with us, you get the full component library, design tokens, and performance standards baked into your project from day one.

**[→ Start Your Web Project](https://fluxandforge.agency#contact)**

---

*Built with ❤️ by Husen Vohra & Ayushi Varshney · Flux & Forge Agency*
