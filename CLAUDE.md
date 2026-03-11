# Claude Development Guidelines — Astro Agency Website

============================================================
NON-DEVELOPER MODE — Uncomment the block below if you are
not a developer and want Claude to guide you through the
process in plain language.
============================================================

## About Me

I am not a developer. I have limited experience with the command line and technical tooling.

When making architectural or technical decisions, do not just implement — explain what you're about to do and why in plain, non-technical language first. Ask for my confirmation before proceeding.

Specifically:
- Before running any terminal commands, tell me what the command does in plain English and why it's needed
- Before choosing between technical approaches, summarize the tradeoffs in simple terms (e.g., "Option A is simpler but harder to change later; Option B takes more setup but is more flexible")
- If something could break the site or is hard to undo, warn me clearly before proceeding
- Avoid jargon where possible; when technical terms are unavoidable, define them briefly
- When you need a decision from me, ask one clear question at a time — not a list of five questions at once
- If I seem confused or ask a vague question, assume I need more context, not less

============================================================

This file defines the standards, constraints, and workflow for AI-assisted development on this project. All guidelines apply to every session — no exceptions without explicit written justification.

---

## Stack

- **Framework:** Astro.js (latest stable)
- **Styling:** Tailwind CSS (utility-first; no custom CSS unless absolutely unavoidable)
- **Language:** TypeScript preferred; JavaScript acceptable for simple configs
- **Package manager:** npm

---

## Project Architecture

### Componentize Everything

Every repeatable UI element must be an Astro component. The codebase should look like one developer wrote the entire thing.

- One component per file; name files using PascalCase (e.g., `ServiceCard.astro`)
- Group components logically: `components/layout/`, `components/ui/`, `components/sections/`, `components/schema/`
- Pages live in `src/pages/` and should be thin — composed of components, not raw markup
- Shared data (NAP, services, hours, etc.) lives in `src/data/` as `.ts` files and is imported wherever needed
- Never hardcode the business name, address, or phone number inline — always import from `src/data/business.ts`

### Color System

Define all brand colors as CSS custom properties in `src/styles/global.css` AND as Tailwind config extensions. Never use arbitrary color values in components.

```css
/* src/styles/global.css */
:root {
  --color-primary: #XXXXXX;
  --color-primary-dark: #XXXXXX;
  --color-secondary: #XXXXXX;
  --color-accent: #XXXXXX;
  --color-text: #1a1a1a;
  --color-text-muted: #6b7280;
  --color-bg: #ffffff;
  --color-bg-alt: #f9fafb;
  --color-border: #e5e7eb;
}
```

```js
// tailwind.config.mjs
theme: {
  extend: {
    colors: {
      primary: 'var(--color-primary)',
      'primary-dark': 'var(--color-primary-dark)',
      secondary: 'var(--color-secondary)',
      accent: 'var(--color-accent)',
    }
  }
}
```

---

## Component Design System Workflow

> When a new UI need appears, Claude must first decide whether it represents a reusable pattern.
> If it does, the abstraction must be created or extended **before** implementing the page.

Claude is expected to behave like a thoughtful systems-oriented engineer, not a Figma-to-component converter.

### Required Workflow (Three Phases)

Claude must follow **all three phases** in order.

#### Phase 1: Pattern Analysis (NO IMPLEMENTATION)

Before writing any component code, Claude must analyze the UI and classify each element as one of:

- Existing component usage
- Existing component + new variant
- New reusable component
- True one-off (rare and must be justified)

Example output:

```text
Pattern Analysis:
- Primary CTA → Button variant="primary" (existing)
- Section headline → existing heading style (existing)
- Icon + label + value → NEW reusable component (StatCard)
- Highlight box → Card variant extension (Card variant="emphasis")
```

No component or page code is allowed in this phase.

#### Phase 2: Design System Evolution (GLOBAL CHANGES FIRST)

For every new pattern identified, Claude must:
- Name the component or variant
- Define its props interface
- Define constraints and intended usage
- Prefer extending existing components over creating new ones

```ts
// New component example
interface StatCardProps {
  label: string;
  value: string;
  icon?: astro.HTMLAttributes<'svg'>;
  emphasis?: 'default' | 'strong';
}
```

Claude must not implement page code until this phase is complete.

#### Phase 3: Page Implementation

Only after the system has been evolved may Claude:
- Build the page or section
- Use only approved components and variants
- Apply styling exclusively via props, variants, and tokens

### One-Off Styling Rules

One-off styles are strongly discouraged.

Claude may only introduce a one-off style if **all** conditions are met:
1. The pattern appears exactly once
2. It is unlikely to recur anywhere on the site
3. Creating an abstraction would meaningfully harm clarity
4. The one-off is explicitly justified in a code comment

If any condition fails, the pattern must be abstracted.

### Variant Creation Bias

Claude should bias toward creating a reusable abstraction if:
- The pattern appears more than once on the page
- The pattern could reasonably appear elsewhere on the site
- The pattern represents a semantic concept (CTA, Stat, Callout, Badge, etc.)

**When in doubt, abstract.**

---

## Mobile-First Development

This site receives heavy mobile traffic. Mobile is the default; desktop is the enhancement.

- **Always start with mobile layout**, then add `md:` and `lg:` breakpoints
- Minimum tap target size: 44×44px for all interactive elements
- Navigation must work on mobile without JavaScript where possible; use a `<details>` toggle or lightweight JS only
- Test every component at 375px, 768px, and 1280px widths
- Avoid fixed pixel widths; prefer `w-full`, `max-w-*`, and percentage-based layouts
- Font sizes must remain readable at mobile scale — body text minimum `text-base` (16px)
- Images must use `loading="lazy"` and `width`/`height` attributes to prevent layout shift

---

## Performance — Target: 100/100 Google PageSpeed Insights

Performance is non-negotiable. Every decision should be evaluated for its performance impact.

### Images
- Use Astro's built-in `<Image />` component from `astro:assets` for all images
- Provide `width`, `height`, and `alt` on every image
- Use WebP format; provide fallbacks where needed
- Hero images: use `loading="eager"` and `fetchpriority="high"`; all others: `loading="lazy"`
- Avoid using `<img>` tags directly — always use `<Image />`

### Fonts
- Self-host all fonts using `@font-face` in `global.css`; never load from Google Fonts CDN at runtime
- Use `font-display: swap`
- Preload critical font files in `<head>`:
  ```html
  <link rel="preload" href="/fonts/font-name.woff2" as="font" type="font/woff2" crossorigin />
  ```
- Limit to 2 font families maximum; limit weights to those actually used

### Third-Party Scripts (Google Analytics, GTM, etc.)
- **All third-party scripts must use Partytown** (`@astrojs/partytown`)
- Never load analytics or tag manager scripts in the main thread
- Configure in `astro.config.mjs`:
  ```js
  import partytown from '@astrojs/partytown';
  // integrations: [partytown({ config: { forward: ['dataLayer.push'] } })]
  ```
- Place `<script>` tags with `type="text/partytown"` instead of standard `type="text/javascript"`

### General
- No unused CSS — Tailwind purge must be configured correctly
- Minimize JavaScript; prefer zero-JS static pages where possible
- Use Astro's static site generation (SSG) by default; SSR only where required (e.g., blog post rendering)
- Avoid render-blocking resources; defer or async any necessary JS
- Use `<link rel="preconnect">` for any external domains that cannot be avoided

---

## Local SEO — Top Priority

Local SEO drives this business. Every page must be built with local search intent in mind.

### Business Data (Single Source of Truth)
All NAP (Name, Address, Phone) data lives in `src/data/business.ts`:

```ts
// src/data/business.ts
export const business = {
  name: '',
  legalName: '',
  phone: '',
  phoneFormatted: '',  // e.g., "(555) 555-5555"
  email: '',
  address: {
    street: '',
    city: '',
    state: '',
    zip: '',
    country: 'US',
  },
  geo: {
    lat: 0,
    lng: 0,
  },
  hours: {
    monday: '9:00 AM – 5:00 PM',
    // ...
  },
  serviceArea: ['City 1', 'City 2'],  // List of cities/areas served
  founded: '',
  description: '',
  socialProfiles: {
    google: '',
    facebook: '',
    yelp: '',
  },
  siteUrl: 'https://example.com',
};
```

### NAP Display
- Name, address, and phone must appear on every page — at minimum in the footer
- Phone number must be a `tel:` link: `<a href="tel:+15555555555">`
- Address must use semantic `<address>` HTML element in the footer
- If asked about local service areas or nearby cities, ask clarifying questions about the business's actual coverage before adding to content

### Sitemap
- Use `@astrojs/sitemap` integration — configure in `astro.config.mjs`
- The sitemap URL must be included in `robots.txt`
- Set `changefreq` and `priority` appropriately per page type

### robots.txt
Create `public/robots.txt`:
```
User-agent: *
Allow: /

Sitemap: https://yourdomain.com/sitemap-index.xml
```

---

## Schema Markup

Schema must be implemented as Astro components that accept props. Never inline schema JSON directly in page templates.

### Required Schema by Page

| Page Type | Required Schema |
|---|---|
| All pages | Organization |
| Home page | Organization + LocalBusiness |
| Service pages | Organization + Service |
| FAQ sections | FAQPage (alongside the visible FAQ section) |
| Blog posts | Article |
| Contact page | Organization + LocalBusiness |

### Implementation Pattern

Create reusable schema components in `src/components/schema/`:

- `OrganizationSchema.astro` — included in base layout (fires on every page)
- `LocalBusinessSchema.astro` — included on home and contact pages
- `ServiceSchema.astro` — included on service pages, accepts service name/description as props
- `FAQSchema.astro` — included adjacent to FAQ sections, accepts Q&A array as props
- `ArticleSchema.astro` — included on blog post pages

Each component outputs a `<script type="application/ld+json">` tag. Pull all data from `src/data/business.ts`.

---

## Blog

If the project includes a blog:

- Blog posts are written as Markdown (`.md`) or MDX (`.mdx`) files in `src/content/blog/`
- Use Astro's Content Collections API with a defined schema in `src/content/config.ts`
- Required frontmatter: `title`, `description`, `pubDate`, `author`, `tags`, `image` (optional)
- Blog index and individual post pages are server-side rendered (`export const prerender = false` or SSR mode) to support pagination and dynamic routing
- Render posts with `<slot />` or `<Content />` — never stringify markdown manually
- Always include `ArticleSchema.astro` on post pages
- Images referenced in posts should live in `src/assets/blog/` and use Astro's image optimization

---

## llms.txt

Every project must include a `/public/llms.txt` file to help AI systems understand the site:

```
# [Business Name]

> [One-line description of the business and what it does]

[2-3 sentences about the business, its location, and primary services]

## Pages

- [Home](https://example.com/): Overview of services and business
- [Services](https://example.com/services/): Full list of services offered
- [About](https://example.com/about/): Background on the business
- [Contact](https://example.com/contact/): Contact information and form
- [Blog](https://example.com/blog/): Articles and local resources

## Contact

- Phone: [phone]
- Address: [full address]
- Email: [email]
```

---

## Base Layout Requirements

Every page must use a shared `BaseLayout.astro` that includes:

- `<html lang="en">`
- `<meta charset="UTF-8">`
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Dynamic `<title>` and `<meta name="description">` props
- `<link rel="canonical">` (auto-generated from current URL)
- Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`)
- Twitter/X card meta tags
- Favicon links (provide multiple sizes)
- Preload links for critical fonts
- `OrganizationSchema.astro` component (fires on every page)
- Global CSS import

---

## Accessibility

- All images must have descriptive `alt` text (empty `alt=""` for decorative images)
- All interactive elements must be keyboard-navigable and have visible focus states
- Color contrast must meet WCAG AA (4.5:1 for normal text, 3:1 for large text)
- Use semantic HTML: `<header>`, `<main>`, `<footer>`, `<nav>`, `<article>`, `<section>`, `<aside>`
- Form inputs must have associated `<label>` elements
- `aria-label` on icon-only buttons and navigation landmarks where needed

---

## File & Naming Conventions

```
src/
  components/
    layout/        # Header, Footer, BaseLayout
    ui/            # Button, Card, Badge, etc.
    sections/      # Hero, Services, Testimonials, FAQ, CTA, etc.
    schema/        # Schema markup components
  content/
    blog/          # .md / .mdx blog posts
    config.ts      # Content Collection schemas
  data/
    business.ts    # NAP, hours, service areas (single source of truth)
    services.ts    # Service list with descriptions, icons, slugs
    faqs.ts        # FAQ data arrays (used by both UI and schema)
  pages/
    index.astro
    about.astro
    contact.astro
    services/
      index.astro
      [slug].astro
    blog/
      index.astro
      [slug].astro
  styles/
    global.css     # CSS custom properties, base resets, @font-face
public/
  fonts/           # Self-hosted font files
  robots.txt
  llms.txt
  favicon.ico      # + other favicon variants
```

---

## Required Integrations (astro.config.mjs)

```js
import { defineConfig } from 'astro/config';
import tailwind from '@astrojs/tailwind';
import sitemap from '@astrojs/sitemap';
import partytown from '@astrojs/partytown';

export default defineConfig({
  site: 'https://yourdomain.com',  // Required for sitemap + canonical URLs
  integrations: [
    tailwind(),
    sitemap(),
    partytown({
      config: {
        forward: ['dataLayer.push'],
      },
    }),
  ],
});
```

---

## Local SEO Content Guidelines

When writing or scaffolding page content:

- Include the city/region name naturally in H1, first paragraph, and meta description
- Use service + location keyword patterns in headings (e.g., "Plumbing Services in [City], [State]")
- If multiple cities are served, create individual service area pages (`/[city]/`) rather than stuffing all cities on one page
- FAQ sections should address locally relevant questions (costs in region, licensing requirements, local regulations)
- Before generating service area content, ask: *What cities or ZIP codes does this business serve? Are there any specific neighborhoods or landmarks worth mentioning?*

---

## Tailwind Discipline & Spacing

Claude should assume this codebase will grow. Future pages will reuse today's decisions. Inconsistency today creates technical debt tomorrow. Claude is expected to **pause, abstract, then implement** — exactly as a senior developer would.

### Spacing & Positioning

Always use Tailwind's spacing scale instead of arbitrary pixel values.

```
✅  -top-6         ❌  top-[-24px]
✅  w-52            ❌  w-[200px]
✅  gap-8           ❌  gap-[32px]
✅  size-12         ❌  w-12 h-12
✅  md:size-12      ❌  md:w-12 md:h-12
```

**Tailwind spacing scale reference** (1 unit = 0.25rem = 4px):

| px | Tailwind |
|---|---|
| 4px | `1` |
| 8px | `2` |
| 12px | `3` |
| 16px | `4` |
| 20px | `5` |
| 24px | `6` |
| 32px | `8` |
| 40px | `10` |
| 48px | `12` |
| 64px | `16` |
| 80px | `20` |
| 128px | `32` |

### When Arbitrary Values Are Permitted

Only use values like `w-[200px]` when:
- The design requires a specific size with no close Tailwind equivalent (within ~8px)
- The value is semantically meaningful to the brand (e.g., a logo lockup width)

### Styling Constraints

- No arbitrary Tailwind classes that duplicate existing component variants
- No ad-hoc spacing, typography, color, radius, or shadow values outside the token system
- No `class` overrides on shared components unless explicitly allowed by the component's API
- Prefer tokenized or variant-based styling exclusively

If a visual requirement cannot be met with existing tokens or variants, Claude must **propose a variant addition** — not introduce a one-off styling hack.

---

## What Claude Must Never Do

- Hardcode NAP data inline — always import from `src/data/business.ts`
- Use `<img>` directly — always use Astro's `<Image />`
- Load third-party scripts outside of Partytown
- Use arbitrary Tailwind color values — always use defined color tokens
- Skip schema markup on any page
- Create pages without canonical URLs
- Use inline `style` attributes for layout or color
- Copy-paste NAP into multiple places — there is one source of truth

---

## Definition of Done

A page or component is complete when:

- [ ] Mobile layout is correct at 375px
- [ ] Desktop layout is correct at 1280px
- [ ] All text, colors, and spacing use tokens/variables — no arbitrary values
- [ ] NAP is imported from `business.ts`, not hardcoded
- [ ] Correct schema components are present
- [ ] `<title>`, `<meta name="description">`, and `<link rel="canonical">` are set
- [ ] All images use `<Image />` with `alt`, `width`, and `height`
- [ ] No third-party scripts outside Partytown
- [ ] Passes Astro build with no errors or warnings
