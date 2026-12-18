# Atlas Aquarellae — Interactive Watercolor Skill Tree

An interactive, self-pedagogy roadmap for learning watercolor painting—tailored for artists who already draw in pencil and charcoal, with a balanced foundation leading toward **landscapes** and **urban ink-and-wash sketching**.

Built as two standalone, zero-dependency HTML apps that **share saved progress automatically via `localStorage`** (with JSON export/import).

## Two Views

- **[`index.html`](index.html) — Illuminated Star Atlas (Skyrim-style)**
  Warm cold-press parchment aesthetic with 6 constellations (51 skills, 90 perk ranks), pigment wash blooms, engraved emblems, smooth pan/zoom, and prerequisite-chain tracing.
- **[`tech-tree.html`](tech-tree.html) — 4X Era & Dependency Tech Tree**
  Left-to-right 8-era chart (inspired by *Civilization*) where every dependency arrow flows strictly forward. Toggle between **By Track** (*Core Keystone Backbone*, *Urban Ink & Wash*, *Landscape*, *Electives*) and **By Discipline** to see what's foundational (`Gates N`), where major choices sit (`⑂ Branch Points`), and what's optional.

## Features

- **51 skills across 6 domains** (4 core foundations + 2 mastery disciplines) with 90 total perk ranks.
- **Pencil & charcoal transfer notes** inside every skill node explaining what carries over and what to invert (like painting light-to-dark).
- **Practice drills** with persistent checkboxes, **mastery criteria**, clickable prerequisite/unlock navigation, and **field notes**.
- **Curated YouTube demonstrations** (37 verified videos with inline thumbnail previews across all 19 skills of Eras I–III).
- **Local persistence & portability** via browser `localStorage` plus JSON export/import.

## Running Locally

Open `index.html` or `tech-tree.html` directly in any browser.

For guaranteed inline YouTube embed playback (YouTube sometimes blocks inline iframes on `file://` URLs), serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/tech-tree.html` or `http://localhost:8000/index.html`.
