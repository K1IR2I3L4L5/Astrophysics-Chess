# Astrophysics Chess

![HTML5](https://img.shields.io/badge/HTML5-161616?style=flat-square&logo=html5&logoColor=f6c453)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-161616?style=flat-square&logo=html5&logoColor=5cc8ff)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-161616?style=flat-square&logo=javascript&logoColor=f6c453)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-161616?style=flat-square&logoColor=5cc8ff)
![Offline First](https://img.shields.io/badge/Offline-100%25_Autonomous-161616?style=flat-square&logoColor=b37cff)
![Single File](https://img.shields.io/badge/Architecture-Single_File-161616?style=flat-square&logoColor=dce6f5)

**Astrophysics Chess** (*Орбитальные шахматы*) is a zero-dependency, single-file offline chess game built on procedural **HTML5 Canvas 2D** graphics and **Web Audio API** synthesis. Command the **Yellow System** or the **Blue System** across a deep-space orbital grid where every chess piece is modeled after a real astronomical body with authentic physical telemetry.

---

## Celestial Roster

| Chess Role | Yellow System | Blue System | Movement & Astrophysical Profile |
| :--- | :--- | :--- | :--- |
| **King** | **Sun (G2V)** | **Rigel ($\beta$ Orionis)** | Moves 1 square in any direction; supports castling. Yellow dwarf vs. blue supergiant. |
| **Queen** | **Sagittarius A\*** | **Black Hole M87\*** | Moves any number of squares orthogonally or diagonally. Supermassive black holes with accretion disks. |
| **Rook** | **Jupiter** | **Saturn** | Moves any number of squares along ranks and files. Gas giants with zonal bands and icy ring systems. |
| **Bishop** | **Crab Pulsar (PSR B0531+21)** | **Magnetar SGR 1806-20** | Moves any number of squares diagonally. Rapidly spinning neutron stars emitting relativistic jets. |
| **Knight** | **Halley's Comet (1P/Halley)** | **1I/ʻOumuamua** | Jumps in an L-shape over other bodies. Short-period comet vs. interstellar visitor. |
| **Pawn** | **Europa** | **Titan** | Advances 1 square (2 from start), captures diagonally, and undergoes **Accretion** (promotion) at the far edge. |

---

## Features

### Game Modes & Mechanics
* **Classic Mode:** Full implementation of standard chess rules including short/long castling, *en passant*, check detection (*Gravitational Capture*), checkmate (*Supernova Collapse* with particle explosion), and stalemate (*Orbital Equilibrium*).
* **Astro-Anomalies (Gravitational Lensing):** Every **6 half-moves**, a gravitational lens activates in the central sector (`d4–e5`). Any friendly piece inside the lensing zone can perform a free 1-square shift to an adjacent empty cell before executing its primary move.

### Offline Chess AI
Built-in opponent with three difficulty levels (**Easy**, **Medium**, **Hard**) running completely client-side:
* **Search:** Negamax with Alpha-Beta pruning and **Quiescence Search** to resolve tactical capture sequences without horizon-effect blunders.
* **Move Ordering & Evaluation:** MVV-LVA (Most Valuable Victim – Least Valuable Aggressor) sorting, mirrored Piece-Square Tables (PST), center control bonuses, development heuristics, and a 650 ms search deadline for smooth mobile performance.
* **Anomaly Awareness:** On **Medium** and **Hard**, the AI evaluates central gravitational lens shifts when advantageous.

### Telemetry & Interactive Atlas
* **Live Astronomical Dossier:** Selecting any piece renders an animated preview and displays its real mass, radius, movement rules, and astrophysical background.
* **Built-in Atlas (`? Атлас`):** Two-tab reference modal covering all 12 celestial objects and detailed mode mechanics.
* **Captured Matter & Telemetry Log:** Real-time tracking of captured bodies and algebraic move notation with one-click undo (automatically rolls back 2 half-moves against the AI).

### Cross-Device Controls & Rendering
* **Zero External Assets:** All planets, rings, pulsar jets, black hole event horizons, twinkling starfields, and sound effects are generated procedurally in code—works with Wi-Fi turned off.
* **Dual Input Modes:** Switch seamlessly between **Click-to-Move** and **Drag-and-Drop** (powered by Pointer Events with touch gesture locking for mobile screens).
* **Adaptive Layout:** Responsive viewport (`100dvh` with safe-area support) tailored for desktop monitors, portrait smartphones, and landscape mobile screens, plus manual board flip and auto-flip for local 2-player hotseat matches.

---

## Quick Start

No build tools, package managers, or internet connection required:

```bash
git clone [https://github.com/K1IR2I3L4L5/AstroChess.git](https://github.com/K1IR2I3L4L5/AstroChess.git)
cd AstroChess
```

Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari) on desktop, tablet, or smartphone.

---

## Project Structure

```text
AstroChess/
├── index.html    # Complete self-contained application (HTML + CSS + Canvas Renderer + Sound Engine + Chess AI)
└── README.md     # Project documentation
```

---

## License

MIT License — feel free to use, modify, and distribute.
