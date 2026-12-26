# Customization & Deployment Guide

This repository powers the public landing page shown at **`https://github.com/Lucky-chelani`** (`Lucky-chelani/Lucky-chelani`).

## How the Animations Work Safely on GitHub

GitHub strips `<script>` tags and inline HTML `<style>` animations inside `README.md`, **but preserves animations inside self-hosted `.svg` files loaded via `<img>`**. Every visual block here lives in `assets/` as a standalone, zero-dependency SVG:

| File | Purpose | Animation Techniques Used |
| :--- | :--- | :--- |
| `assets/hero-banner.svg` | Welcome hero, role carousel, focus meters & builder telemetry | CSS `@keyframes` (pulsing availability beacon, 4-role 12s carousel, floating code card, blinking cursor) + SMIL `<animate>` (shimmer bar & progress meters) |
| `assets/tech-stack.svg` | 4-pillar engineering stack diagram | Animated `stroke-dashoffset` circuit pipes & pulsing center hub |
| `assets/projects-showcase.svg` | System architecture blueprints for flagship projects | Animated pipeline flow connectors & glowing status nodes |
| `assets/journey-timeline.svg` | 2023–2026 engineering timeline | Traveling energy comet (`<animate>`) + expanding milestone pulse rings |
| `assets/footer-wave.svg` | Animated multi-layer footer wave | Seamless 600px periodic horizontal wave loop (`translateX`) |

All SVGs respect `@media (prefers-reduced-motion: reduce)` and use self-contained dark glass cards (`#090D16`–`#0F172A`) so they look sharp in both **GitHub Light Mode** and **GitHub Dark Mode**.

## Recommended 6 Pinned Repositories

Your profile currently has no pinned repositories (`pinnedItems: []`). Pinning these 6 repositories on `github.com/Lucky-chelani` will align your repo grid directly with this landing page:

1. **`indian_input_formatter`** — Published Flutter/Dart package on `pub.dev`
2. **`scribble`** — Real-time multiplayer Flutter + Socket.IO + MongoDB game
3. **`farmer_ai`** — AI & voice-assisted smart agriculture Flutter app
4. **`test`** *(or rename to `Trovia` if you update deployment remotes)* — Live React 19 + Firebase + Razorpay platform
5. **`TrustFiRemote`** — Web3 TypeScript + Solidity trust-scoring dApp
6. **`FlimX`** *(or `Veerangana` / `JGS`)* — Native Kotlin + Jetpack Compose Android app

> Tip: Adding short descriptions and GitHub topics (like `flutter`, `kotlin`, `jetpack-compose`, `typescript`, `nodejs`, `solidity`) to your repositories helps new visitors filter your work immediately.
