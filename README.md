<div align="center">
  <img src="./moxie/logo.svg" alt="MOXIE Logo" width="210" />

  <h1>MOXIE — Culture-First Creative Agency Experience</h1>

  <p>
    <strong>An interactive creative agency showcase powered by GSAP Inertia physics, kinetic campaign cards, elastic cursor interactions, hand-drawn SVG transitions, and Lenis smooth scrolling at 60 FPS.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/moxie/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fmoxie-5B2EFF?style=for-the-badge&labelColor=0E0D14" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/moxie">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fmoxie-D9FF66?style=for-the-badge&labelColor=0E0D14" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-15-0E0D14?style=for-the-badge&logo=nextdotjs&logoColor=F7F5F0" alt="Next.js 15" />
    <img src="https://img.shields.io/badge/React-19-0E0D14?style=for-the-badge&logo=react&logoColor=D9FF66" alt="React 19" />
    <img src="https://img.shields.io/badge/GSAP-Inertia%20Physics-5B2EFF?style=for-the-badge&logo=greensock&logoColor=F7F5F0" alt="GSAP Inertia" />
    <img src="https://img.shields.io/badge/Lenis-Smooth%20Scroll-0F6E56?style=for-the-badge&logoColor=F7F5F0" alt="Lenis" />
    <img src="https://img.shields.io/badge/Performance-60%20FPS-D9FF66?style=for-the-badge&labelColor=0E0D14" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/moxie/">
    <img src="./moxie/moxie-preview.gif" alt="MOXIE smooth animated walkthrough preview" width="100%" />
  </a>
  <br />
  <sub><em>Live preview recorded at 60 FPS — <a href="https://annorisfdez.github.io/moxie/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**MOXIE** is a culture-first creative agency web experience built with **Next.js 15**, **React 19**, **GSAP Inertia**, and **Lenis**. It turns a traditional agency portfolio into a playful, responsive, physics-driven experience featuring velocity-reactive campaign cards, an elastic cursor bubble, an interactive showreel, hand-drawn SVG curtain transitions, and an adaptive navigation bar that shifts seamlessly between light and dark sections.

---

## What Problem It Solves

Most agency websites and digital portfolios look flat, static, and interchangeable—struggling to capture attention or communicate a distinct brand voice. **MOXIE** solves this by pairing **bold editorial art direction** with **tactile 60 FPS motion physics** and **clear content hierarchy**, making brand storytelling memorable without sacrificing responsiveness or loading speed.

---

## Who It's For

- **Creative agencies and branding studios** looking for an expressive, high-impact portfolio and showreel experience.
- **Small and medium businesses** that want a modern, memorable digital storefront to stand out from template websites.
- **Frontend developers and motion designers** studying practical **GSAP Inertia**, **Lenis smooth scroll**, and **SVG transition** patterns in **Next.js 15**.

---

## Key Features

- **Kinetic Motion Cards (`MotionCards`):** Captures live pointer velocity (`speedX`, `speedY`) and applies **GSAP Inertia** momentum with natural spring snapback.
- **Elastic Cursor Bubble:** Uses `gsap.quickTo` interpolation so the floating cursor badge follows pointer movement smoothly with elastic easing.
- **Hand-Drawn SVG Transition Scribble:** Full-viewport SVG stroke animation creating playful, organic transitions between states.
- **Interactive Showreel & Kinetic Typography:** High-contrast hero messaging with expressive typography, animated stickers, and an interactive reel section.
- **Adaptive Light/Dark Navigation:** Header automatically switches styling based on the underlying section contrast (hero, content, services, and footer).
- **Smooth 60 FPS Scrolling:** Integrated **Lenis** inertial scroll loop tuned for both desktop trackpads and mobile touch screens.
- **Zero-Tracker Static Deployment:** Fast, lightweight static output deployed directly to GitHub Pages with no backend or external analytics scripts.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router & static export) |
| **UI Library** | React 19 |
| **Motion & Physics** | GSAP 3 (`InertiaPlugin`, `quickTo`, elastic easing) |
| **Smooth Scrolling** | Lenis Smooth Scroll |
| **Visuals & Transitions** | Custom SVG paths, stickers, and kinetic typography |
| **Hosting** | GitHub Pages (zero-backend static deployment) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/moxie/](https://annorisfdez.github.io/moxie/)**

**What to try:**
1. Sweep your pointer across the **hero section** to watch the elastic cursor bubble respond in real time.
2. Hover and flick across the **campaign cards (`MotionCards`)** to feel pointer-velocity inertia and spring snapback.
3. Scroll down through the **editorial typography, brand/social service cards, and footer** to see the adaptive navbar and interactive stickers react to movement.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/moxie.git
cd moxie
npx serve .
```

### Option 2 — Run the Next.js development environment (when working with full source)

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser to inspect and iterate on the experience locally.

---

## Key Screenshots

### Live Website Walkthrough

| Desktop Hero (`1440×900`) | Kinetic Typography & Stickers |
| :---: | :---: |
| <img src="./moxie/screenshots/01-hero.png" alt="MOXIE Live Hero" width="420" /> | <img src="./moxie/screenshots/02-typography.png" alt="MOXIE Kinetic Typography" width="420" /> |

| Showreel 2026 Section | Interactive Violet Footer |
| :---: | :---: |
| <img src="./moxie/screenshots/03-showreel.png" alt="MOXIE Showreel 2026" width="420" /> | <img src="./moxie/screenshots/04-footer.png" alt="MOXIE Interactive Footer" width="420" /> |

<div align="center">
  <p><strong>Mobile View (<code>390×844</code>)</strong></p>
  <img src="./moxie/screenshots/05-mobile.png" alt="MOXIE Mobile Hero" width="280" />
</div>

### Campaign Artwork & Showreel Assets

| Editorial Hero (`moxie/hero-campaign.png`) | Showreel Cover (`moxie/showreel-cover.png`) |
| :---: | :---: |
| <img src="./moxie/hero-campaign.png" alt="MOXIE Editorial Campaign Hero" width="400" /> | <img src="./moxie/showreel-cover.png" alt="MOXIE 2026 Showreel Cover" width="400" /> |

### Kinetic Campaign Cards (`MotionCards`)

| Velvet Soda — Sip Loud (`motion1.png`) | Kinetix — Street Pulse (`motion2.png`) | Nova Audio — Sound in Color (`motion3.png`) | Culture Activation NYC (`motion4.png`) |
| :---: | :---: | :---: | :---: |
| <img src="./moxie/motion1.png" alt="Velvet Soda — Sip Loud" width="190" /> | <img src="./moxie/motion2.png" alt="Kinetix — Street Pulse" width="190" /> | <img src="./moxie/motion3.png" alt="Nova Audio — Sound in Color" width="190" /> | <img src="./moxie/motion4.png" alt="Culture Activation NYC" width="190" /> |

---

## What I Learned Building It

- **Physics tuning for natural feel:** Dialing in **GSAP Inertia** velocity multipliers, rotation damping, and snapback easing so cards feel genuinely weighted without jittering.
- **Scroll & UI synchronization:** Coordinating **Lenis** inertial scrolling with an adaptive navbar that toggles light/dark styles cleanly across contrasting sections.
- **GPU-friendly SVG animation:** Animating full-screen SVG stroke curtains and floating stickers while staying locked at **60 FPS**.
- **Clean static delivery:** Packaging a rich Next.js 15 motion experience for reliable, zero-backend GitHub Pages hosting and smooth subpath asset loading.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with smooth desktop and mobile performance, zero trackers, and zero backend dependencies.

**Planned improvements:**
- Dedicated interactive **case-study detail pages** for each featured campaign.
- Optional **subtle sound toggle** for micro-interactions and card snaps.
- Enhanced **`prefers-reduced-motion` accessibility presets** and full keyboard navigation support.
- Expanded **mobile touch gestures** for flicking campaign cards.
