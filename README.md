# Byte – A Rust Chess Engine Without Piece-Square Evaluation

**Byte** is an actively developed chess engine written in Rust.  
It’s my personal project to both:

1. Learn how to code in Rust.  
2. Explore how strong a chess engine can be **without** structural evaluation features like piece-square tables, instead focusing on dynamic positional factors like mobility and activity.

Currently, I estimate the engine’s strength to be between **2250-2300 Elo** (as of version 2.1).

---

## Getting Started

**Download & Run**

- **Option 1:** Download the `.exe` file from the [latest release](https://github.com/hmeshy/ByteChess/releases/latest) and run it directly. (Note that currently only a Windows executable is attached)
- **Option 2:** Clone the repository and run:

```bash
cargo run --release
```
## Playing Strength Over Time

| Version | Approximate Elo |
|---|---:|
| v1.1 | 1620 |
| v1.2 | 1765 |
| v2.0 | 2065 |
| v2.1 | 2250 |

Version 2.1 achieved a measured improvement of **186.8 ± 34.2 Elo** over v2.0 across 338 games. Absolute playing strength is estimated through matches against established rated chess engines, while relative improvements are measured through head-to-head testing between versions.

Detailed benchmark results and game records can be found on the [Releases](https://github.com/hmeshy/ByteChess/releases) page.

## Features

### **Move Generation**
- Bitboards
- Magic Bitboards
- Position History & State Tracking

### **Search**
- Negamax with Alpha-Beta Pruning
- Zobrist Hash Tables
- Quiescence Search
- Principal Variation Search
- History Heuristic
- Null Move Pruning
- Late Move Reduction (LMR)
- Aspiration Windows
- Move Ordering via:
  - MVV-LVA
  - Killer Heuristic

### **Evaluation**
- Piece Values
- Mobility
- Basic Pawn Structure
- Basic King Safety
- Tuned Parameters via Texel's Tuning Method

---

## Notes
- No piece-square tables are used in evaluation by design.
- Development is ongoing, with regular improvements to speed, evaluation, and search.

