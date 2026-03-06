# Trailbound Brand Guidelines

> *Restore a forgotten world. One cozy room at a time.*

---

## Table of Contents

1. [Brand Identity](#brand-identity)
2. [Voice & Tone](#voice--tone)
3. [Color Palette](#color-palette)
4. [Typography](#typography)
5. [UI Components](#ui-components)
6. [Iconography & Illustration](#iconography--illustration)
7. [Layout & Spacing](#layout--spacing)
8. [Motion & Animation](#motion--animation)
9. [Do's & Don'ts](#dos--donts)

---

## Brand Identity

### Mission
Trailbound is a **cozy Discord-based life simulation game** built around the joy of restoring a forgotten world — one room, one adventure, one community at a time. The brand should feel warm, whimsical, and welcoming to everyone.

### Brand Personality
- **Cozy** — Soft edges, warm colors, no harsh contrasts
- **Whimsical** — Fantasy-inspired, full of wonder and discovery
- **Friendly** — Approachable, never intimidating or overly technical
- **Community-first** — Social, inclusive, and playful
- **Anime-inspired** — Chibi/kawaii art direction with a light fantasy world feel

---

## Voice & Tone

### Writing Principles
- Use **short, warm, action-oriented phrases**
- Speak to the player directly ("your room", "your adventure")
- Use **present tense** to make things feel alive and immediate
- Avoid corporate or dry language — keep it lighthearted

### Examples

| ❌ Don't | ✅ Do |
|----------|-------|
| "Access the housing feature" | "Decorate Your Own Space" |
| "Explore available regions" | "Venture into the Canvas" |
| "User onboarding is available" | "Get personalized onboarding from our Team" |
| "Feature in development" | "Coming Soon ✨" |

### Tagline
> **"Restore a forgotten world. One cozy room at a time."**

---

## Color Palette

### Primary Colors

| Name | Hex | Usage |
|------|-----|-------|
| **Trailbound Orange** | `#E07324` | Primary CTA buttons, active states, highlights |
| **Trailbound Navy** | `#2D4178` | Text strokes, deep accents, dark backgrounds |
| **Trailbound Dark** | `#212C3C` | Body text, headings on light backgrounds |

### Secondary Colors

| Name | Hex | Usage |
|------|-----|-------|
| **Sky Blue** | `#DFF0FF` | Light accents, info badges, subtle highlights |
| **Cream White** | `#FFF7E6` | Card backgrounds, content areas |
| **Community Blue** | `#4A6CF7` | Secondary CTAs, "Play with Community" buttons |
| **Earth Tan** | `#EAD1B8` | Soft backgrounds, warm neutral fills |
| **Forest Green** | `#39A75F` | "Live" status badges, success states |

### Extended Palette (Design Tokens)

```
--primary-blue:         #2D4178   /* Deep navy */
--primary-orange-dark:  #B04F15   /* Dark orange hover */
--primary-brown:        #6C5548   /* Warm brown text */
--primary-earth-1:      #FFF7E6   /* Lightest cream */
--primary-earth-2:      #EAD1B8   /* Mid earth tone */
--primary-earth-3:      #CEA98E   /* Deep earth */
--primary-gray-4:       #C8CBD9   /* Light gray */
--primary-gray-5:       #4C6279   /* Mid gray text */
--overlay-color:        #00000080 /* Semi-transparent overlay */
```

### Color Usage Rules
- **Orange** is the primary action color — use it for the most important CTA on any screen
- **Cream** (`#FFF7E6`) is the default card/panel background — never use pure white for cards
- **Navy** (`#2D4178`) is used for text strokes on large white display text to create the signature "outlined" look
- Avoid black backgrounds — use deep navy (`#212C3C`) instead

---

## Typography

### Font Family
**Nunito** — the sole typeface for all Trailbound interfaces.

```css
font-family: 'Nunito', sans-serif;
```

Nunito is a rounded sans-serif that embodies the brand's approachable, friendly, and cozy character. Never substitute with another font.

### Type Scale

| Role | Size | Weight | Notes |
|------|------|--------|-------|
| Display Hero | 40px | 800 (Extra Bold) | White fill + 6px navy stroke |
| Section Heading | 32px | 800 | White fill + 4px navy stroke |
| Card Heading | 22px | 700 | Dark navy `#212C3C`, no stroke |
| Body | 16px | 400 | Dark navy `#212C3C` |
| Body Bold | 16px | 700 | Used for button labels and emphasis |
| Caption / Meta | 14px | 400 | Gray `#4C6279` |

### Signature Text Effect
The most distinctive typographic element: **large white text with a thick navy outline stroke**. This creates a bold, game-like, comic/manga-inspired look.

```css
/* Hero Display Text */
color: #FFFFFF;
-webkit-text-stroke: 6px #2D4178;
font-weight: 800;
font-size: 40px;
letter-spacing: -0.44px;
```

Use this effect on section titles that appear over illustrated backgrounds. **Do not** use it on text within card components or over light backgrounds.

---

## UI Components

### Buttons

#### Primary CTA (Orange)
```css
background: #E07324;
color: #FFFFFF;
border-radius: 12px;
padding: 10px 24px;
font-weight: 700;
font-size: 16px;
border: none;
```
**Usage:** Main action — "Play on Discord", "See Full Features", "Play Now"

#### Secondary CTA (Blue)
```css
background: #4A6CF7;
color: #FFFFFF;
border-radius: 12px;
padding: 10px 24px;
font-weight: 700;
font-size: 16px;
border: none;
```
**Usage:** Alternative actions — "Play with our Community"

#### Ghost / Outline Button
```css
background: #FFFFFF;
color: #4A6CF7;
border-radius: 12px;
padding: 10px 24px;
font-weight: 700;
border: 1.5px solid #4A6CF7;
```
**Usage:** Low-priority actions, secondary links

---

### Cards & Panels

```css
background: #FFF7E6;      /* Warm cream */
border-radius: 16px;
padding: 32px;
border: none;
```

Cards use warm cream backgrounds — never plain white or gray. Corners are generously rounded (`16px`) to stay consistent with the cozy, soft aesthetic.

---

### Navigation

#### Top Navbar
- Fully transparent background — floats over illustrated art
- Nav links: white, bold, no underline
- No background blur or borders
- Logo: white wordmark with sparkle icon

#### Side Section Navigator (Scroll Indicator)
```
◆ ─ [ Trailer     ]
◆ ─ [ Housing     ]   ← active state: orange background
◆ ─ [ Features    ]
◆ ─ [ Roadmap     ]
```
- Pills with `border-radius: 999px` (fully rounded)
- Inactive: cream `#FFF7E6` background, brown text `#6C5548`
- **Active**: orange `#E07324` background, white text
- Connected by a vertical line with diamond `◆` bullet points

---

### Status Badges

| Badge | Color | Usage |
|-------|-------|-------|
| `Live` | Blue `#4A6CF7` bg, white text | Feature currently available |
| `Soon` | Tan/muted bg, gray text | Upcoming feature |
| `Community Pick` | Orange `#E07324` bg, white text | Voted by the community |
| `Early Access` | Orange `#E07324` bg, white text | Beta / early release |

Badge style:
```css
border-radius: 999px;
padding: 2px 10px;
font-size: 12px;
font-weight: 700;
```

---

### Roadmap List Items

Completed items use a filled blue circle checkmark `✅`. Upcoming items use a locked padlock `🔒` icon. Both paired with the feature name (bold), release window (gray caption), and status badge on the right.

---

## Iconography & Illustration

### Illustration Style
All illustration work follows a **2D isometric / chibi anime** art direction:
- **Floating islands** as the primary world metaphor
- Soft, painterly sky backgrounds with clouds, stars, and cosmic light trails
- Warm, saturated palettes — teal water, green grass, pastel clouds, sandy cliffs
- Characters are **chibi-proportioned** with expressive faces
- Environments use **isometric perspective** (not flat, not 3D)

### Mascot Characters
Trailbound features cute animal mascots (fox/cat-like creatures with accessories). These appear as:
- Floating companion alongside CTAs
- Animated corner elements
- Emotive icons within the UI

### Icon Style
- Rounded, simple, friendly
- No sharp corners or thin strokes
- Consistent with the overall cozy aesthetic
- Game inventory-style icons for items (card packs, furniture, pets)

---

## Layout & Spacing

### Spacing Scale
Based on an 8px base unit:

```
4px   — micro gap (badge padding)
8px   — small (button padding)
12px  — compact (inline elements)
16px  — base (standard gap)
24px  — medium (section padding)
32px  — large (card padding)
48px  — XL (section spacing)
```

### Layout Principles
- **Full-bleed illustrated backgrounds** — the world art spans edge to edge
- Content panels are **centered, max-width constrained** (approx. 800–1000px)
- The UI floats *on top of* the world, not separate from it
- Left-side vertical scroll navigator anchors orientation on long pages
- Floating sticky CTA ("Play Now on Discord") anchors to bottom-right corner

### Breakpoints
Follow standard responsive breakpoints. At mobile widths, the side navigator collapses and the illustrated background simplifies.

---

## Motion & Animation

### Principles
- Animations should feel **gentle and magical** — never abrupt or mechanical
- Use **parallax scrolling** on illustrated backgrounds to create depth as users scroll
- Character mascots can have subtle **idle animations** (floating, blinking)

### Recommended Easing
```css
/* Cozy ease — smooth in and out */
transition-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);
transition-duration: 300ms;
```

### Animation Use Cases
| Element | Animation |
|---------|-----------|
| Background world | Parallax scroll (slow, layered) |
| CTA buttons | Gentle scale on hover (`scale: 1.03`) |
| Section nav pills | Smooth background color transition |
| Mascot characters | Gentle float / bounce loop |
| Card appearance | Fade-in + slight upward slide |

---

## Do's & Don'ts

### ✅ Do
- Use **Nunito** exclusively for all text
- Apply the **navy outline stroke** effect on large hero text over illustrated backgrounds
- Use **warm cream** (`#FFF7E6`) as the card/panel background
- Keep buttons **rounded** (12–16px radius minimum)
- Let **illustrated art** be the page background — don't cover it with solid panels
- Use **orange** for the single most important CTA per section
- Write copy in a **warm, direct, second-person voice**

### ❌ Don't
- Don't use pure black (`#000000`) anywhere — use dark navy `#212C3C` instead
- Don't use pure white card backgrounds — always use cream `#FFF7E6`
- Don't use sharp corners (`border-radius: 0`) on interactive elements
- Don't use multiple competing CTA colors in the same section
- Don't use formal or corporate language in copy
- Don't use fonts other than Nunito
- Don't place text directly over detailed illustration without the navy stroke or a subtle overlay
- Don't use the outlined text effect on small body copy — only for display headings (32px+)

---

## Quick Reference Card

```
Font:        Nunito (all weights)
Hero Text:   40px / 800 / white + 6px #2D4178 stroke
Card BG:     #FFF7E6
Primary CTA: #E07324 (Orange)
Secondary:   #4A6CF7 (Blue)
Dark Text:   #212C3C
Border Rad:  12–16px (buttons/cards), 999px (pills/badges)
Spacing:     8px base unit
```

---

*Trailbound Brand Guidelines — based on trailbound.tatsu.moe*
*Last updated: March 2026*
