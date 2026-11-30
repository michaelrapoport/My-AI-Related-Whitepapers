![My-AI-Related-Whitepapers banner](assets/banner.png)

# My-AI-Related-Whitepapers

**A curated static research portal and Python publishing pipeline hosting 70+ technical whitepapers across AI control, neuromorphic hardware, bio-hybrid systems, and physics-informed machine learning.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![HTML](https://img.shields.io/badge/Format-Static%20HTML-e34f26)](index.html) [![Python](https://img.shields.io/badge/Tooling-Python%203-3776ab)](tools/update_whitepapers.py) [![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa)](https://github.com/sponsors/michaelrapoport)

Live portal: **[https://michaelrapoport.github.io/My-AI-Related-Whitepapers/](https://michaelrapoport.github.io/My-AI-Related-Whitepapers/)**

## What Makes It Different

- **Self-contained HTML publication library:** Hosts 70+ standalone `.html` whitepaper pages indexed cleanly from a responsive card portal (`index.html`).
- **Seven-domain research taxonomy:** Organizes papers across AI Control & Signal Systems, AI Hardware/Edge & Infrastructure, Autonomous & Robotic Systems, Bio/Medical & Environmental AI, Generative AI & Knowledge Systems, Neural/Neuromorphic & Cognitive Systems, and Physics-Informed & Scientific ML.
- **Automated portal generator (`tools/update_whitepapers.py`):** Uses Python's standard library (`html.parser`, `re`, `pathlib`, `unicodedata`) to extract titles, abstracts, and HTML bodies, classify topics, and regenerate paper pages, `index.html`, and `README.md`.

## Key Capabilities

- Browse categorized whitepapers online via GitHub Pages or locally from `index.html` with zero build dependencies.
- Explore specialized topics including Physics-Informed Neural Networks (PINNs), memristive neuromorphic controllers, adaptive hydraulic/fluidic governors, neural decoding, and regulatory compliance wrappers.
- Regenerate the static index and paper catalog cleanly via `tools/update_whitepapers.py`.

## Tech Stack

- **Portal & Papers:** Static HTML5 + CSS Grid (`index.html` and 70+ paper `.html` files)
- **Catalog Tooling:** Python 3 standard library (`tools/update_whitepapers.py`)
- **Hosting:** GitHub Pages (`michaelrapoport.github.io/My-AI-Related-Whitepapers/`)

## Quick Start

Open `index.html` directly in any web browser, or serve the directory locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` (or browse the live GitHub Pages site).

## Modes & Variants

- **Static Web Portal (`index.html`):** Zero-dependency browsing across 7 research categories.
- **Catalog Builder (`tools/update_whitepapers.py`):** CLI script (`argparse`) for scanning source documents and rebuilding HTML papers, `index.html`, and `README.md`.

## Support

- **GitHub Sponsors:** https://github.com/sponsors/michaelrapoport
- **Buy Me a Coffee:** https://www.buymeacoffee.com/michaelrapoport
- **Ko-fi:** https://ko-fi.com/michaelrapoport
- **Crypto:**
  - **USDT:** `TRcCpEQnsUTQWg4axgpqmEkkh99uSP8rdC`
  - **FARTCOIN:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **USDC:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **ETC:** `0xdfd9ACEF59E0A7ed2F9911BdEEe59301Fae5e79c`

## Author & License

- **Author:** **Michael Rapoport** — michaelrapoport@gmail.com · https://github.com/michaelrapoport
- **License:** MIT License — see [LICENSE](LICENSE) for full text.