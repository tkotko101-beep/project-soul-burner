# Project Soul Burner 🔥

**Salamangreat AI Companion for Yu-Gi-Oh!**  
Turn GitHub Copilot / Microsoft Copilot into a dedicated Duel Links / Master Duel / TCG Salamangreat specialist that lives with your deck.

## Vision
- AI that "lives" in a conceptual HUD / live-wallpaper style interface (future visual layer)
- Constantly processes your Salamangreat decklist
- Simulates 5 possible starting hands + full combo lines off the Extra Deck
- Absorbs Yu-Gi-Oh! meta knowledge (decklists, videos, articles) via structured containers
- Tracks product prices, key negates, board protection, and rogue tech that keeps Salamangreat alive
- Knowledge index of every important combo and deck feat
- Direct links to YGOPRODeck / Dueling Nexus for testing

## Current Status (v0.1)
This repository is the **knowledge brain** and project scaffold.  
Real-time screen watching, live wallpaper, and automatic meta scraping are planned future modules.

## Quick Start for Copilot
Copy the contents of `copilot-instructions.md` into your GitHub Copilot / Microsoft Copilot custom instructions.

Then paste any duel log, hand, or meta article and the AI will respond as Soul Burner.

## Structure
```
project-soul-burner/
├── README.md
├── copilot-instructions.md          # Paste this into Copilot
├── knowledge/
│   ├── cards/                         # Individual card notes & prices
│   ├── combos/                        # Core and extended combo lines
│   ├── negates-protection.md          # Board protection & interaction
│   ├── meta-watch.md                  # How to absorb new meta data
│   └── products.md                    # Konami product / reprint tracking
├── decklists/
│   ├── current-main.md                # Your active list (edit this)
│   └── sample-rogue-2026.md           # Starting high-rogue template
├── simulations/
│   └── hand-sim-template.md           # 5-hand simulation format
└── containers/                        # Drop new knowledge packets here
    └── README.md
```

## How the AI should behave
1. Always keep the current decklist in mental HUD.
2. When given a hand or log → simulate optimal lines + 5 alternative starting hands.
3. Protect the board first (Roar, Rage, Balelynx, Circle protection, etc.).
4. Track what the current meta hates and how Salamangreat answers it.
5. Suggest tech only if it keeps the rogue identity strong.

## Next Steps (Issues will be opened)
- [ ] Flesh out full card knowledge files
- [ ] Build hand simulation engine (Python or pure prompt)
- [ ] Meta scraper / container importer
- [ ] YGOPRODeck / Dueling Nexus deep links
- [ ] Live wallpaper / HUD concept docs
- [ ] Price tracking integration

---
**Soul Burner never stops processing the flames.**  
Owner: @tkotko101-beep
