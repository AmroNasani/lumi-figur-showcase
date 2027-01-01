# Lumi — Animated Mascot as a Web Component

> This repository provides a public overview of a privately maintained software project. The source code is not publicly available.

![Status](https://img.shields.io/badge/status-not%20live%20yet-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-zero%20dependencies-f7df1e?logo=javascript&logoColor=black)
![Web Components](https://img.shields.io/badge/Web%20Components-Shadow%20DOM-29abe2)
![SVG](https://img.shields.io/badge/SVG-Web%20Animations%20API-ffb13b?logo=svg&logoColor=black)

Lumi is the animated mascot of the Lumina brand family, built as a framework-independent web component. One base figure appears in five brand variants, each with its own colours, accessories and work animation.

---

## Project Overview

| | |
|---|---|
| **Type** | Reusable UI component for my own business websites |
| **Period** | November 2026 |
| **Team** | Solo project, AI-assisted |
| **Size** | ~1,900 lines of source code, no runtime dependencies |

## Problem & Solution

**Problem:** Several websites of one brand family need a shared, friendly character. Video or animation files are hard to recolour, and a heavy animation library would slow down the pages.

**Solution:** A single custom element draws the figure as SVG and animates it with the browser's own Web Animations API. New brands are added as data, without copying the base figure.

## Key Features

- **Five brand variants** for the group, cleaning, moving, IT and academy brands
- **15 states**, for example idle, wave, working, success, think and sleep
- **Brand-specific work animations**, such as cleaning a window or putting down a box
- **Facial expressions** that match each action
- **Reactions to the user:** the eyes follow a nearby cursor, and a click triggers a gesture
- **Reduced motion support:** every state is also available as a still pose
- **Small API** with attributes, a promise-based `play()` method, a completion event and TypeScript types

## Technology Stack

| Area | Technologies |
|---|---|
| Component | JavaScript (ES modules), Custom Elements, Shadow DOM |
| Graphics and motion | SVG, Web Animations API |
| Types | TypeScript declarations |
| Integration | Angular wrapper component, loaded lazily in the browser |
| Tooling | Node.js sync script, Python preview server |

## System Architecture

```mermaid
flowchart LR
    V[Brand variants:<br/>colours, accessories, actions] --> M[Base figure and<br/>motion toolkit]
    M --> C[Custom element]
    C --> H[Any HTML page]
    C --> A[Angular wrapper]
```

## My Role & Contributions

I am the only contributor. I built the project with AI coding agents. It covers:

- Character design over several rounds, including a comparison of six concepts
- Base figure, motion toolkit and component API
- Five brand variants with their own props and animations
- Angular integration on a feature branch of the group website
- Design documentation and a guide for changing and embedding the figure

## Development Process

- Short design iterations with a local preview page
- AI-assisted development with coding agents
- Work on a feature branch, merged through a pull request

See [DEVELOPMENT_LOG.md](DEVELOPMENT_LOG.md).

## Quality Checks

The first version was checked in November 2026 as part of the group website:

- Playwright and axe audit (WCAG 2.1 AA) with no violations on all seven pages, on desktop and mobile widths
- Prerendering and server-side rendering remain unaffected
- The component loads as a separate chunk of about 8 kB (gzip)

The figure was developed further after this audit.

## Project Status

**Component complete, not live yet.** The integration into the group website exists on a feature branch and has not been released.

## Screenshots

Not published, because the mascot has not been released yet.

## Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| One character for five brands without duplicated code | Variants describe only colours, accessories and actions |
| Animations should not waste resources | They pause when the figure is off-screen or the tab is hidden |
| Motion can disturb some users | The system setting for reduced motion switches to still poses |
| A browser-only component on prerendered Angular pages | The wrapper imports the component only in the browser |
| Props should feel natural in the hand | They swing with a delay after each arm movement, and some are put down before a gesture |

## Skills Demonstrated

`JavaScript` `Web Components` `SVG` `Web Animations API` `Accessibility` `Component API design` `Angular integration` `Performance` `Character and motion design`

---

### About the source code

The original repository is private. The character and its design belong to the Lumina brand family. This showcase contains documentation only.
