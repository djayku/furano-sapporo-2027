# Furano & Sapporo 2027 — Family Travel Companion PWA

Interactive offline-first travel companion & itinerary planner for Jay, Nikki & kids (Matthew, Zane, Alicia).

- **Dates:** 27 March – 4 April 2027 (9 Days)
- **Live URL:** [https://djayku.github.io/furano-sapporo-2027/](https://djayku.github.io/furano-sapporo-2027/)
- **PWA Capabilities:** Full offline support via Service Worker, home-screen installable, live JST clock, currency converter (JPY/HKD), weather history normals.

## Key Highlights & Features

1. **Straight-to-Furano Layout:** 5 consecutive nights in Furano (acclimatisation, 3 ski days with Pandaruman kids ski lessons, Biei onsen & Blue Pond), followed by 2 nights in central Sapporo.
2. **Dedicated Wife Non-Ski Tracks:** Tailored non-ski alternatives for Nikki (Mori no Tokei cafe, Ningle Terrace crafts, Campana Rokkatei, Prince hotel hot springs & pottery).
3. **Interactive Itinerary Planner:**
   - Inline content editing with real-time localStorage autosave.
   - Reactions & voting system (`⭐ Must Go`, `👍 Fun`, `🤔 Discuss`, `❌ Skip`).
   - Wishlist & day notes to brainstorm and collaborate.
   - Zero-backend URL state sharing via hash serialization.
4. **Verified Sapporo Minivan & Transit Guardrails:**
   - Complete parking verification for 7-seater minivans (Toyota Noah 90 / Honda Freed class).
   - Clear warnings on 1.55m mechanical parking tower traps in downtown Sapporo.
   - Real parking clearance notes and validated alternatives across all stops (Mitsui Outlet, Shiroi Koibito Park, Odori Underground, JR Tower T38).

## Tech Stack
- Vanilla HTML5 / Modern CSS (Custom properties, fluid typography, dark mode auto-inversion)
- Offline Service Worker (`sw.js`) with cache-first assets and atomic logging
- Standalone reactive state store (`scripts/itinerary-store.js`)
