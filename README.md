# Nerds Room (Student Tech & Venture Launchpad)

An interactive, highly animated, and playful landing page and customized sandbox showcase built for the **Nerds Room** student-led tech and entrepreneurship community. It translates the community's design rules, characters, color swatches, and slide specifications into a delightful, high-performance React experience utilizing modern **Tailwind CSS v4** and **motion** (formerly Framer Motion) for fluid responsive interactions.

---

## 🎨 Visual System & Brand Guidelines

Adhering strictly to the **Nerds Room Identity guidelines**, this application centers around a modern typography pairing and custom-crafted color scheme:
- **Primary Font**: *Plus Jakarta Sans* (Swiss/Modern legibility)
- **Display Font**: *Space Grotesk* (Tech-forward statement headers)
- **Mono Font**: *JetBrains Mono* (Code syntax highlights and telemetry labels)

### Color Swatches Map:
* **Navy Blue (`#073F90`)**: Core brand structure anchors, borders, and main buttons.
* **Lime Green (`#B2E800`)**: Double-circle glasses frames, high-energy accents, and success panels.
* **Coral Orange (`#FF9367`)**: Custom character badges and highlight triggers.
* **Periwinkle Blue (`#89AEFF`)**: Glowing backdrops, sliders, and progress indicators.
* **Cyan (`#0ABAB5`)** & **Sky Blue (`#65D6FF`)**: Auxiliary action items and sandbox focal states.
* **Cream (`#FFFFF6`)**: The overall page backdrop, presenting a soft, eye-safe high-contrast interface.

---

## 🚀 App Walkthrough & Core View Modes

The platform features a seamless top navigation slider allowing users to toggle between two distinct layout modes:

### 1. View Mode A: Ad Presentation Slides (The Slide Deck)
An interactive slideshow consisting of **4 highly graphical slide cards**:
* **Manifesto (Slide 01)**: The core mission statement of empowering innovators from tier-2 and tier-3 cities. It includes a **dynamic tagline cycler** showcasing community statements like *"not the usual nerds"*, *"Not bookworms. Builders."*, and *"Weirdly Wired for Wonder"*.
* **Meet the Nerds (Slide 02)**: An interactive directory where users can inspect character guidelines, bio metrics, preferred action tracks (e.g. *sprints*, *code validation*), and trigger live emotional postures!
* **Shapes Sandbox (Slide 03 - Slide 13 Specs)**: A beautiful geometric canvas showcasing the brand elements (arches, horseshoes, semi-circles, and wedges). Users can **drag shapes, paint them with color palette brushes**, and **double-click to rotate them by 45°**!
* **Community Sprints (Slide 04)**: Live schedules of events (Ideacons, Hackathons, Designathons, and Workshops) where users can click to reserve a mock place.

### 2. View Mode B: App Sandbox Hub (The Real Dashboard)
A complete interactive profile dashboard for **Pratiksha Patil** featuring customized character sandbox exercises:
* **Interactive Nerd Identity Card**: Customizer allowing users to type their candidate name, select an active guild archetype, and dynamically recolor glasses frames using color palettes.
* **Neo's Proposal Launcher**: Draft a start-up vision, set pitch strength sliders, and trigger a physical rocket launch animation that trajectories based on score milestones!
* **Hex's Bracket Bender**: A mini-compiled simulation terminal challenging the student to identify missing code brackets (`{}` or `/>`) to pass rendering tests.
* **Pixel's Layout Harmony Ratio**: Slide offset layout systems and balance symmetry curves matching Slide 13 rules exactly.
* **Seek's Spotlight Search**: A dark-sky night zone where users hover an interactive magnifying glass flashlight to search and uncover hidden glowing facts about the student network.

---

## 🛠️ Tech Stack & Key Files

This project is configured as a React Single Page Application (SPA):
* **React 19 & Vite 6**: Core lightweight bundler configuration.
* **Motion (`motion/react`)**: Powering hardware-accelerated responsive transitions, sliding animations, drag-and-drop physics, and character emotion states.
* **Lucide React**: Clean unified icon assets.
* `/src/types.ts`: Global shared data schemas for character models, active guilds, interactive shapes, and slide systems.
* `/src/App.tsx`: Main application viewport containing the global layout header, footer, view states, and slide triggers.
* `/src/components/NerdCartoon.tsx`: The primary vector illustration component drawing custom svg bodies and pupil eyeball cursors that track the user's mouse position in real-time.
* `/src/components/InteractiveShapes.tsx`: Grid sandbox area housing custom brand SVG shapes with drag triggers, color brushes, and rotation multipliers.
* `/src/components/LiveAdSlides.tsx` & `NormalAppFront.tsx`: Module-separated views rendering layout-pure components without file bulk.

---

## ⚙️ Local Development Setup

To run this application locally, ensure you have **Node.js** installed, then execute:

```bash
# Install dependencies
npm install

# Start the local development server (accessible on HTTP Port 3000)
npm run dev

# Compile full production builds
npm run build
```
