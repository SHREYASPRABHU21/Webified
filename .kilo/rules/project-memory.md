# Webified (webified.in) — Permanent Architecture & Design Rules

## 1. Directory Contract (NEVER VIOLATE)
- `src/app/(agency)/page.tsx` = Main Webified Agency Homepage (`/`).
- `src/app/(agency)/templates/page.tsx` = Miniature Interactive Template Showroom (`/templates`).
- `src/app/(agency)/solutions/page.tsx` = RAG, AI Agents & Digital Invitations Showcase (`/solutions`).
- `src/app/(standalone)/templates/<category>/<slug>/page.tsx` = Full-screen shareable templates (`/templates/<category>/<slug>`).
- `src/app/(standalone)/demos/<client-slug>/page.tsx` = Full-screen client pitches (`/demos/<client-slug>`).
- `src/app/(standalone)/events/<event-slug>/page.tsx` = One-page event microsites (`/events/<event-slug>`).
- `src/app/(standalone)/i/<invite-slug>/page.tsx` = Live shareable guest RSVP invitations (`/i/<invite-slug>`).

## 2. Isolation & Production Handover Rules
- NEVER put niche client colors, dark backgrounds, or client display fonts in `src/app/globals.css`. Keep `globals.css` strictly for neutral Tailwind + Webified main site tokens.
- Every `(standalone)` page must load its own fonts via `next/font/google` and apply its own background, text, and accent classes on its root wrapper—and keep helper components inside its own `./components/` subfolder so any accepted demo can be extracted into a standalone Cloudflare Pages repo cleanly.
- NEVER modify an existing folder inside `(standalone)` unless the user explicitly names that exact folder.