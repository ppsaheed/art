# SPEC-1-ChaithraArt Website

## Background

ChaithraArt (domain: chaithraart.com) wants a single-page marketing site modeled on the provided screenshots of an Arabic calligraphy academy landing page. The goal is a visually rich, bold hero, three highlighted program cards, a "what's included" list, and prominent CTAs that use WhatsApp deep links. The design must be structurally similar but use completely alternative content focused on ChaithraArt's calligraphy teaching and services.

Provided contact & business info (to use on the site):
- Tag line: "We are the bridge that passes tradition from one generation to the next."
- Address: Chaithra, Kodimaram, Kondotty, Malapuram, Kerala, India 673638
- Phone: +917907557157
- Email: artchaithra@gmail.com
- WhatsApp CTAs:
  - "Get Unlimited Access": `https://api.whatsapp.com/send?phone=917907557157&text=i'm%interested`
  - "Learn More": `https://api.whatsapp.com/send?phone=917907557157&text=Learn%more`

Assumptions:
1. This will be a static site hosted on GitHub Pages (single-page HTML/CSS/JS). No server-side components required for MVP.
2. Primary CTA flows go to WhatsApp; no payment or membership system is part of MVP (but can be added later).
3. We'll provide accessible, responsive layouts with mobile-first CSS and an easy-to-maintain folder structure.

---

## Requirements (MoSCoW prioritized)

### Must have
- Single-page responsive website matching structure of the reference: hero, CTA, "What's Included" features, 3 program cards, footer with contact.
- Use provided domain and contact data.
- Two primary CTAs using the provided WhatsApp links.
- Clean, semantic HTML, modern CSS (vanilla or Tailwind). No build step required for GitHub Pages unless user prefers.
- Images and assets replaced with original or free-to-use Arabic calligraphy imagery (no reuse of the screenshots).
- SEO-friendly meta tags and Open Graph tags pointing to chaithraart.com.

### Should have
- Smooth scroll to sections, simple CSS animations for hero and cards.
- Responsive grid for the three program cards with accessible buttons and contrast.
- Lightweight image optimization (webp fallback) and preconnect for Google Fonts.

### Could have
- Modal contact form that sends an email via Formspree (optional).
- Google Analytics or Plausible integration (privacy-friendly) after launch.

### Won't have (for MVP)
- Membership portal, video streaming, paid gating, or heavy backend logic.

---

### Next step & questions (I suggest + assumptions)
I suggest building an MVP static site using a single HTML file + CSS (Tailwind CDN optional) and a small JS file for interactions. This keeps deployment to GitHub Pages trivial.

**Two quick questions to confirm before I generate the implementable code:**
1. Do you prefer a dark-themed hero like the reference (black background with bold yellow headings) or a lighter theme (ivory/paper texture) for ChaithraArt? *Suggested: dark hero for dramatic calligraphy presentation.*
2. Should the "three program cards" represent (A) Courses (Kids / Beginners / Advanced), (B) Services (Custom Commissions / Prints / Workshops), or (C) Mix of both? *Suggested: (A) — three courses: Naskh Fundamentals (Kids), Thuluth Mastery (Adults), Digital Calligraphy Pack.*

Please confirm or correct these two choices and I will produce the next section (Method: full architecture, file layout, HTML/CSS/JS and PlantUML for components) that will be directly implementable to deploy as a GitHub Pages site.

---

## Method

### Technical approach (MVP - static GitHub Pages site)
- **Stack:** Static HTML5 + Tailwind CSS (CDN) + small Vanilla JS (ES6) for interactions. No build tools required. Deploy to **GitHub Pages** using the `gh-pages` branch or `main` with `github.io` settings.
- **Why:** Fast to develop, easy to deploy, small maintenance surface, and aligns with requirement that MVP be directly implementable by contractors.

### File structure (exact, ready to implement)
```
chaithraart-website/
├── index.html             # single-page site
├── assets/
│   ├── css/
│   │   └── styles.css     # small custom styles (overrides & animations)
│   ├── img/
│   │   ├── hero-bg.webp
│   │   ├── logo.svg
│   │   ├── program-naskh.jpg
│   │   ├── program-thuluth.jpg
│   │   └── program-digital.jpg
│   └── fonts/
│       └── (optional local fonts)
├── scripts/
│   └── main.js           # small scroll + CTA handlers
├── CNAME                 # contains domain: chaithraart.com
└── README.md
```

### Content mapping (what goes where)
- `index.html`: semantic sections — `<header>`, `<main>` (hero, features, programs grid, whats-included), `<footer>`.
- CTAs: two buttons in hero and each program card:
  - Primary CTA (hero): **Get Unlimited Access** -> `https://api.whatsapp.com/send?phone=917907557157&text=i'm%interested`
  - Secondary CTA (cards): **Learn More** -> `https://api.whatsapp.com/send?phone=917907557157&text=Learn%more`

### Accessibility & SEO
- Proper heading structure (`<h1>` for tagline; `<h2>` for sections).
- `alt` text for images (program images describe target audience).
- Meta tags: title, description, Open Graph (og:title, og:description, og:image), canonical set to `https://chaithraart.com`.
- Use `rel="preconnect"` and Google Fonts (or local fonts if privacy preferred).

### Visual system & theme
- **Theme choice:** Dark hero (confirmed). Colors:
  - Background: `#000` / near-black
  - Accent yellow: `#f5c400` (for highlighted words and CTA backgrounds)
  - Body text: off-white `#f7f7f7`
  - Card backgrounds: deep jewel tones (maroon, emerald, navy) — to echo reference while keeping unique visuals.
- **Typography:** Elegant serif for headings (Playfair Display or "Cormorant Garamond"), readable sans-serif for body (Inter or Poppins). Use Google Fonts via CDN.
- **Imagery:** Arabic calligraphy texture as hero background (subtle, low-contrast watermark). Program cards use three distinct calligraphy photos/illustrations.

### Interaction & responsiveness
- Mobile-first CSS: stacked layout on mobile; 3-column grid on large screens using CSS grid.
- Smooth scroll for internal anchor links.
- Cards elevate on hover via transform `translateY(-6px)` and soft shadow.
- Buttons open WhatsApp links in a new tab.

### Performance
- Use `webp` images where possible; include `width`/`height` attributes to prevent layout shift.
- Minimal JS (defer) — only for scroll and minor toggles.
- Use `prefetch`/`preconnect` for fonts and Google analytics only if added.

### PlantUML diagrams
- **Component diagram** showing site sections and CTA flows.

```plantuml
@startuml
package "GitHub Pages (Static)" {
  [index.html] --> [assets/css/styles.css]
  [index.html] --> [scripts/main.js]
  [index.html] --> [assets/img/*]
}

[Hero Section] --|> [index.html]
[Programs Grid] --|> [index.html]
[WhatsApp CTA] ..> [External: WhatsApp API]
[Footer] --|> [index.html]

External "WhatsApp API" as WA
index.html --> WA : opens deep link
@enduml
```

- **Layout sequence (simple flow)**

```plantuml
@startuml
actor Visitor
Visitor -> Hero: Arrives
Hero -> Visitor: sees CTA
Visitor -> WhatsApp: clicks "Get Unlimited Access"
Visitor -> Programs Grid: scrolls
Visitor -> Program Card: clicks "Learn More" -> WhatsApp
@enduml
```

### Data & privacy considerations
- No personal data collected on-site in MVP. All contact happens by redirecting users to WhatsApp.
- Add a privacy policy page later if analytics or forms are introduced.

### Deliverables of this Method stage
1. Exact file layout (above) ready for implementation.
2. Visual system + color palette and typographic choices.
3. PlantUML diagrams for architecture and flows.
4. Precise WhatsApp deep links and contact details embedded into CTAs.

---

If this Method section looks good, I will generate the **Implementation** section next which will include: full `index.html`, `styles.css`, `main.js`, `CNAME`, and instructions to deploy to GitHub Pages. (No further confirmation required; I'll produce ready-to-paste files.)

