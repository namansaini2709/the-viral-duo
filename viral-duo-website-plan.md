# 🎬 THE VIRAL DUO — Website Master Plan

> A high-end, cinematic marketing agency website built to make people stop scrolling and start calling.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | Next.js 14 (App Router) |
| Animation | Framer Motion + GSAP (ScrollTrigger) |
| 3D / Particles | Three.js |
| Styling | Tailwind CSS + CSS custom properties |
| Contact / Booking | Cal.com embed + Resend API |
| Hosting | Vercel |

---

## Design Language

**Colors**
- Primary: Deep black (`#080808`)
- Text: Off-white / cream (`#F5F0E8`)
- Accent: Warm red (REC light) — used sparingly for cursor, highlights
- Secondary accent: Instagram gradient — used only on the logo dot

**Typography**
- Display / Headings: Space Grotesk Bold or DM Sans Bold (free, high-end feel)
- Body: Clean sans-serif — Inter or DM Sans Regular
- Polaroid captions: A handwritten-style font (e.g. Caveat or Patrick Hand)

**Motion Principles**
- Everything either *builds* (particles, counters, reel turning) or *reveals* (polaroids expanding, cards flipping)
- Nothing just fades in — every animation should feel like it has physical weight
- No hard cuts between sections — every transition bleeds with opacity + transform sequences

**Textures**
- Subtle CSS film grain noise overlay across the entire site
- Gives it the editorial, printed, high-end feel without heavy assets

---

## Global Elements (Active Site-Wide)

### Custom Cursor
- Replaces the default cursor with a camera shutter SVG or a pulsing red **REC** dot
- On hover over links and buttons: cursor morphs or scales up
- Active from the moment the loader finishes

### Scroll Progress Bar
- A thin line fixed at the top of the viewport
- Fills left to right as the user scrolls
- Color shifts to match the current section's accent

### Film Grain Overlay
- A looping CSS noise texture at very low opacity over the entire page
- Adds tactile quality without hurting performance

---

## Section 1 — Loading Screen

> The very first thing anyone sees. Has to be flawless.

**Sequence:**
1. Camera SVG (or lightweight 3D model) floats in from off-screen following a **bezier curve paper airplane path**
2. It glides to the exact center of the screen, pauses for one beat
3. Fires a **camera flash** — full white burst fills the screen
4. White **particles explode outward** from the flash
5. Particles reverse direction — they pull inward and physically condense
6. Particles **form the letters VIRAL DUO**, the text locking into place
7. The **dot on the i** renders as the Instagram logo — crisp, recognisable
8. Around the Instagram dot: floating micro UI elements animate in
   - A tiny heart counter ticking up
   - A comment bubble appearing
   - A small views number incrementing
   - All styled like a real Instagram reel overlay
9. Once text settles, the rest of the hero fades in smoothly underneath

**Tech:** Three.js for particles · GSAP for the camera bezier path · Framer Motion for fade-in sequence

**Note:** Loader fires only on first visit. A `sessionStorage` flag prevents it repeating on navigation.

---

## Section 2 — Hero

> Full viewport. Bold. The agency's first real impression.

- **Background:** Deep black with the subtle film grain texture active
- **VIRAL DUO** text — large, particle-formed, now locked in place
- **Tagline** beneath it *(placeholder — client to write final copy):*
  > *"We don't post content. We engineer virality."*
- Looping **background video reel** at low opacity and blur — actual content they've produced, gives immediate proof of work without demanding attention
- Single CTA button: **"See Our Work"** — smooth-scrolls to the Movie Reel section on click
- Custom cursor active from this point

---

## Section 3 — About (Shrink Transition)

> The scroll storytelling moment. The hero doesn't disappear — it becomes part of the narrative.

**Scroll behaviour:**
- As user scrolls down, the hero viewport **scales down** using GSAP ScrollTrigger pinning
- It shrinks into a small card/window that sits centred on screen — like peering at their world through a frame
- The shrunken card shows the **Viral Duo logo**

**Content:**
- About text fades in around the card — who they are, what they do, what makes them different (3–4 sentences, punchy)
- Below the about text: **three animated stat cards** tick up when they enter the viewport

| Stat | Value |
|---|---|
| Views Generated | 50M+ |
| Reels Produced | 120+ |
| Brands Grown | 30+ |

*(Placeholder numbers — replace with real figures)*

**Tech:** GSAP ScrollTrigger pin + scale · Framer Motion for counter animation (Intersection Observer trigger)

---

## Section 4 — Services

> Keeps momentum going before the big movie reel section.

**Cards (4–5 services):**
- Short-Form Content (Reels, TikToks, Shorts)
- Brand Strategy & Identity
- Growth & Account Management
- Influencer Coordination
- Paid Ads & Boosting *(confirm if applicable)*

**Interaction:**
- Each card has a **front face** (icon + title)
- On hover: the card **peels or flips** using CSS 3D perspective transforms, revealing a short description on the back
- Smooth, weighted — not gimmicky

**Between Services and Movie Reel — Marquee Ticker:**
- A diagonal or curved continuous scroll strip
- Text: *Content Strategy • Viral Reels • Brand Identity • Growth Hacking • Short Form • Engagement •*
- White text on black (or vice versa depending on section background)
- Runs on loop, never stops

---

## Section 5 — Movie Reel (Projects)

> The showstopper. The section people will screenshot and send to friends.

**Visual design:**
- A large **horizontal film reel** spans the screen
- Physically designed — sprocket holes on top and bottom edges, exact proportions of real 35mm film
- The reel **turns and unwinds** as the user scrolls — sprocket holes animate frame by frame

**Scroll behaviour:**
- User scrolls **vertically** — GSAP maps that to **horizontal reel movement**
- ScrollTrigger pins the section while the reel travels

**Inside the frames:**
- Actual project images or video thumbnails sit inside the film slots
- As each frame reaches **centre screen**, two things happen simultaneously:
  1. The **page background transitions** to a colour/gradient sampled from that image (canvas colour extraction or pre-defined per image)
  2. A small **overlay appears** on the frame: client name · platform · result metric *(e.g. "2.3M views")*

**Final frame:**
- After all project frames: a special closing frame reads **"Your brand could be here"**
- Soft CTA button beneath it

**Tech:** GSAP ScrollTrigger horizontal scroll · Canvas API for colour extraction · CSS for physical reel design and sprocket animation

---

## Section 6 — Clients & Testimonials (Polaroids)

> Social proof, made tactile and human.

**Layout:**
- Polaroid-style cards **scattered** across the section with slight random rotations
- Feels like photos tossed on a table — not a grid
- Uses absolute positioning with seeded random rotation values (consistent across visits, not random on every load)

**Each polaroid contains:**
- A photo: client portrait, campaign shot, or brand logo
- A **handwritten-style font caption** underneath (Caveat or Patrick Hand)

**Hover interaction:**
- Polaroid straightens
- Lifts with a shadow
- Slight cursor-following tilt (CSS + JS `mousemove` tracking)

**Click interaction:**
- Polaroid **expands to a full overlay** using Framer Motion `layoutId` for a seamless expansion animation
- Overlay shows:
  - Full testimonial quote
  - Client name and brand
  - Results achieved
- Click outside or press Escape to close

**Optional:** A soft polaroid camera shutter sound on click — subtle, one sound, on-brand

**Tech:** Framer Motion `layoutId` for expand · CSS 3D transforms for tilt · Custom built (not Framer marketplace)

---

## Section 7 — Contact & Booking

> Where interest converts into a meeting. The energy settles — calm, confident, decisive.

**Layout:**
- Two columns:
  - **Left:** Short contact form
  - **Right:** Embedded Cal.com calendar for booking a discovery call directly

**Form fields:**
- Name
- Brand / Company
- What they need *(dropdown: Content · Strategy · Growth · Ads · Other)*
- Message

**On submit:**
- **Resend API** fires a confirmation email to the person who submitted
- **Second Resend email** notifies the Viral Duo team instantly
- A success animation plays — camera flash, confetti burst, or a "REC" light turning green — staying on brand

**Below the form:**
- Social links: Instagram · LinkedIn · TikTok
- Each icon has a hover animation (scale, colour shift, or a small bounce)

---

## Section 8 — Footer

> Minimal. Confident. The last thing they see before they pick up the phone.

- **VIRAL DUO** wordmark or logo — large, centred
- One line beneath it: *"Built to go viral."* *(or client's preferred sign-off)*
- Copyright line
- The film grain continues in the background
- Optional: a very slow vignette pulse — almost imperceptible, just alive enough to feel intentional

---

## Recommended Build Order

| Step | Task | Why |
|---|---|---|
| 1 | Next.js + Tailwind + Framer Motion + GSAP setup | Foundation |
| 2 | Custom cursor + film grain overlay | Global — test early so it's active during all dev |
| 3 | Loading animation | Most complex — tackle it while fresh |
| 4 | Hero section | Directly follows loader, needed for flow |
| 5 | About shrink transition | Tests GSAP ScrollTrigger setup |
| 6 | Services + marquee ticker | Relatively straightforward, builds confidence |
| 7 | Movie reel section | Second most complex — needs GSAP + canvas |
| 8 | Polaroids | Framer Motion `layoutId` work |
| 9 | Contact + Cal.com + Resend | Backend integration |
| 10 | Footer | Quick |
| 11 | Performance audit | Lighthouse — Three.js and GSAP can tank load time if unoptimised |

---

## Performance Notes

- **Lazy load GSAP** — only import ScrollTrigger where needed, not globally
- **Three.js** — keep the particle count reasonable; the loader plays once and is then destroyed from memory
- **Video background** in hero — use a compressed WebM with an MP4 fallback, autoplay muted
- **Images in reel** — use Next.js `<Image />` with blur placeholder for every frame
- **Fonts** — self-host via `next/font` to avoid Google Fonts network requests

---

## Mobile Considerations

| Desktop | Mobile |
|---|---|
| Particle loader (Three.js) | Simplified text fade-in (performance) |
| Movie reel (horizontal GSAP scroll) | Vertical swipe gallery |
| Polaroids scattered layout | Stacked cards layout |
| Two-column contact form | Single column stack |
| Full custom cursor | Hidden (touch device) |

---

*Plan version 1.0 — The Viral Duo*
