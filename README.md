# SULAMates — National Museum of Malaysia Visitor Guide

An interactive, mobile friendly indoor wayfinding guide for Muzium Negara (the National Museum of Malaysia), created for the SULAM WIX2001 project at Universiti Malaya.

**Live visitor guide:** https://25061839.github.io/sula-mates-national-museum-map/

## What it does

- Provides Bahasa Melayu, English, and Simplified Chinese interfaces.
- Lets visitors browse the Central Hall and Galleries A–D.
- Offers an illustrated 3D gallery view and a schematic floor plan.
- Places numbered exhibit and facility markers on the maps; selecting a marker opens its information.
- Supports exhibit search, visited-item tracking, and route finding between locations.
- Is a static website: it runs in a modern browser without a server-side application or build step.

## Project files

- `index.html` — application markup, styles, gallery data, exhibit content, map rendering, search, and route logic.
- `a.webp`, `b.webp`, `c.webp`, `d.webp` — gallery illustrations used by the 3D view.
- `dewan.webp` — Central Hall illustration.

The image files must remain beside `index.html`; the page references them using relative paths.

## Run locally

Open `index.html` in a modern browser. For consistent browser behavior, serve this directory with any simple static HTTP server and open its local URL. No package installation or compilation is required.

## Publish with GitHub Pages

The live version is served from the repository's `main` branch, from the repository root. Keep `index.html` and all five `.webp` illustrations at that root so the relative image references resolve correctly. After committing changes, GitHub Pages publishes the updated static site.

## Notes

The 3D views are illustrative AI generated drawings based on official floor plans and are intended for orientation only. Marker positions are approximate; visitors should follow museum signage and staff guidance.
