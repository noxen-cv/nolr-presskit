# NOlR: Project Nox — Presskit & Website Portal

Welcome to the official Presskit repository for **NOlR: Project Nox**, a highly stylized 2.5D PC Shooter Platformer built in Unity. This repository hosts all high-resolution branding assets, promotional artwork, game metadata, and the source code for the immersive Presskit Website.

---

## 🎮 Game Profile: NOlR (Project Nox)

*NOlR: Project Nox* is a high-stakes, narrative-driven 2.5D action game that combines Metroidvania progression with a gritty, stylized "Selective Color Noir" aesthetic and realistic combat physics.

### Core Systems & Mechanics
*   **The "Luck" Evasion System:** Traditional health bars are replaced with a simulationist near-miss mechanic. An invisible outer "Near-Miss Zone" capsule collider surrounding the player tracks passing projectiles. Near-misses deplete the player\'s **Luck Meter**.
*   **Strict Lethality:** Once the Luck Meter hits zero, combat is instantly fatal. The game features a skeletal hitbox matrix where 3 hits to body colliders or 1 hit to the head results in immediate death.
*   **Tactical Gameplay:** Players scavenge firearms with finite ammunition from defeated enemies. Survival relies on utilizing key tactical abilities:
    *   **Time Slow:** Drops the physical simulation speed to 30% to dodge incoming fire.
    *   **Radar Pulse:** Drops temporary 2D UI "ghost" sprites to reveal enemies hiding in dark corners.
*   **Inverse Kinematics (IK) Aiming:** Characters use a modular 2D skeletal rig. A procedural aiming system calculates the mouse position in real-time, rotating the weapon arm smoothly while the lower body plays locomotion animations.
*   **Z-Axis Traversal:** Levels feature depth-based traversal, where players move deeper into the 3D background planes via doors. High-speed sequence levels employ a Z-axis parallax treadmill that scrolls textures and obstacles backward while keeping the player stationary to maintain 2D physics stability.

### The "Selective Color Noir" Visual Identity
*   **Custom URP Cel-Shader:** Leverages quantized lighting bands, screen-space stippling/cross-hatching for shadows, and an "Inverted Hull" technique to render bold manga-style ink outlines on 3D geometry.
*   **Monochromatic High Contrast:** The environment is fully desaturated (Saturation -100) using a global URP volume, emphasizing crushed blacks and cold greys.
*   **Neon Red Stencil Masking:** The sole accent color is a vibrant "Neon Red", which bypasses the grayscale post-processing volume via stencil buffers, used to highlight blood, interactive assets, and tactical VFX.

### Story & Progression
*   **Protagonist:** Nox Alviance (21), a former corporate test subject on a rogue mission to dismantle the corrupt Stockfield Pharmaceutical Company.
*   **Allies:** Supported by Claire Cara Amata (the catalyst for his escape) and Carl Anglo Tan (tactical/intel support).
*   **Structure:** A 10-mission campaign moving from a bloody laboratory escape to a corporate skyscraper siege. A dynamic hub world (Carl\'s Bunker) physically degrades as the story progresses.

---

## 📂 Presskit Asset Directory

This repository contains the official visual assets for media, journalists, and content creators. 

*   `assets/logo/Logo.png` — Standard high-resolution brand logo.
*   `assets/logo/Logo-Transparent.png` — Transparent background logo for dark and light media layouts.
*   `assets/illustration/Cover Art.jpeg` — Official campaign cover art featuring Nox.
*   `assets/illustration/Nolr and Claire.jpeg` — Promotional artwork detailing the relationship between Nox and Claire.

---

## 🌐 Presskit Website Plan

We are building a responsive, high-performance landing page to showcase these assets and provide a clean hub for downloading game info.

### 1. Technology Stack
*   **Core:** HTML5, CSS3, JavaScript.
*   **Styling:** Tailwind CSS (Defaulting to the `html-tailwind` stack configuration).
*   **Design Framework:** Built using the priority recommendations from our local `ui-ux-pro-max` design intelligence.

### 2. Design System & Aesthetics
*   **Theme:** Tech Noir / Cyberpunk UI (Dark Mode).
*   **Color Palette:**
    *   **Background:** Deep Charcoal & Crushed Black (`#09090b` / `#18181b`)
    *   **Panels/Cards:** Muted Slate/Zinc (`#27272a` with light borders)
    *   **Accent Color:** Neon Red (`#ef4444` / `#dc2626`) mimicking the stencil masking of the game.
*   **Typography:** Google Fonts: **Noto Sans JP** (300, 400, 700) for a clean, stylized anime/manga look.
*   **Layout Style:** Bento Grid layout for high information density and scannability, incorporating smooth, responsive scale transitions and cursor pointer feedbacks.

### 3. Website Sections
1.  **Header & Navigation:** Sticky, floating blur navbar (`backdrop-blur-md bg-black/80`) with quick links and "Download Assets" CTA.
2.  **Hero Block:** Dark atmospheric visual backdrop featuring the translucent logo, trailer embed placeholder, and release summary (Genre, Platforms, Developer).
3.  **Bento Grid Showcase:**
    *   *System Showcase:* Animated/interactive display of the Luck system and strict lethality.
    *   *Aesthetic Showcase:* Screen-space shader & selective color contrast preview.
    *   *Features Grid:* Breakdown of 360-aiming, Time Slow, and Z-axis depth traversal.
4.  **Media Carousel:** A responsive, light-weight screenshot and artwork viewer with full-screen preview and download links.
5.  **Factsheet Panel:** Table detailing Developer, Release Date, Platforms, Website, and Social links.
6.  **Character Profiles:** Dynamic tab system showing profiles/artwork of Nox, Claire, and Arthur Stockfield.
7.  **Footer & Download CTA:** Prominent ZIP bundle download button for the complete media kit.

---

## 🗺 Development Roadmap

*   [x] **Phase 1: Project Seeding & Strategy** — Map game context, seed media assets, and write project roadmap (This README).
*   [ ] **Phase 2: Establish Design System** — Execute `search.py` with overrides and create `design-system/MASTER.md`.
*   [ ] **Phase 3: Core Layout Development** — Build the HTML structures, integrate Tailwind, and implement the Bento grid.
*   [ ] **Phase 4: Media Gallery & Interactivity** — Add the tab systems, modal screens, and image download actions.
*   [ ] **Phase 5: Performance & UX Polish** — Optimize imagery, verify responsive breakpoints, and perform the UI pre-delivery checks.
