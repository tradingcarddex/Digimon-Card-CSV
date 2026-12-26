# Digimon Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Digimon Card Game set (**103 sets**, **9,415 cards**).

**Browse the full [Digimon Card Database](https://digimon.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Digimon Card Game set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://digimon.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Digimon-Card-CSV/main/sets/Digimon-Release-Special-Booster-1-0.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Digimon-Card-CSV/main/sets/Digimon-Release-Special-Booster-1-0.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Digimon-Card-CSV/main/sets/Digimon-Release-Special-Booster-1-0.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Digimon-Card-CSV/main/sets/Digimon-Release-Special-Booster-1-0.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Digimon Card Database](https://digimon.tradingcarddex.com/database) covers every Digimon Card Game set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Digimon Card Database](https://digimon.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Digimon Card CSV Index

**Total: 103 sets (9,415 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Across Time](https://digimon.tradingcarddex.com/sets/across-time-card-list) | 192 | [`sets/Digimon-Across-Time.csv`](sets/Digimon-Across-Time.csv) |
| [Across Time Pre-Release Cards](https://digimon.tradingcarddex.com/sets/across-time-pre-release-cards-card-list) | 57 | [`sets/Digimon-Across-Time-Pre-Release-Cards.csv`](sets/Digimon-Across-Time-Pre-Release-Cards.csv) |
| [Advanced Booster Digimon Generation](https://digimon.tradingcarddex.com/sets/advanced-booster-digimon-generation-card-list) | 290 | [`sets/Digimon-Advanced-Booster-Digimon-Generation.csv`](sets/Digimon-Advanced-Booster-Digimon-Generation.csv) |
| [Alternative Being Booster](https://digimon.tradingcarddex.com/sets/alternative-being-booster-card-list) | 114 | [`sets/Digimon-Alternative-Being-Booster.csv`](sets/Digimon-Alternative-Being-Booster.csv) |
| [Animal Colosseum](https://digimon.tradingcarddex.com/sets/animal-colosseum-card-list) | 113 | [`sets/Digimon-Animal-Colosseum.csv`](sets/Digimon-Animal-Colosseum.csv) |
| [Battle of Omni](https://digimon.tradingcarddex.com/sets/battle-of-omni-card-list) | 185 | [`sets/Digimon-Battle-of-Omni.csv`](sets/Digimon-Battle-of-Omni.csv) |
| [Battle of Omni Pre-Release Cards](https://digimon.tradingcarddex.com/sets/battle-of-omni-pre-release-cards-card-list) | 57 | [`sets/Digimon-Battle-of-Omni-Pre-Release-Cards.csv`](sets/Digimon-Battle-of-Omni-Pre-Release-Cards.csv) |
| [Beginning Observer](https://digimon.tradingcarddex.com/sets/beginning-observer-card-list) | 152 | [`sets/Digimon-Beginning-Observer.csv`](sets/Digimon-Beginning-Observer.csv) |
| [Beginning Observer Pre-Release Cards](https://digimon.tradingcarddex.com/sets/beginning-observer-pre-release-cards-card-list) | 49 | [`sets/Digimon-Beginning-Observer-Pre-Release-Cards.csv`](sets/Digimon-Beginning-Observer-Pre-Release-Cards.csv) |
| [Blast Ace](https://digimon.tradingcarddex.com/sets/blast-ace-card-list) | 165 | [`sets/Digimon-Blast-Ace.csv`](sets/Digimon-Blast-Ace.csv) |
| [Blast Ace Pre-Release Cards](https://digimon.tradingcarddex.com/sets/blast-ace-pre-release-cards-card-list) | 49 | [`sets/Digimon-Blast-Ace-Pre-Release-Cards.csv`](sets/Digimon-Blast-Ace-Pre-Release-Cards.csv) |
| [Chain of Liberation](https://digimon.tradingcarddex.com/sets/chain-of-liberation-card-list) | 159 | [`sets/Digimon-Chain-of-Liberation.csv`](sets/Digimon-Chain-of-Liberation.csv) |
| [Chivalrous XIII](https://digimon.tradingcarddex.com/sets/chivalrous-xiii-card-list) | 163 | [`sets/Digimon-Chivalrous-XIII.csv`](sets/Digimon-Chivalrous-XIII.csv) |
| [Classic Collection](https://digimon.tradingcarddex.com/sets/classic-collection-card-list) | 129 | [`sets/Digimon-Classic-Collection.csv`](sets/Digimon-Classic-Collection.csv) |
| [Cyber Eden](https://digimon.tradingcarddex.com/sets/cyber-eden-card-list) | 145 | [`sets/Digimon-Cyber-Eden.csv`](sets/Digimon-Cyber-Eden.csv) |
| [Cyber Eden Release Event Cards](https://digimon.tradingcarddex.com/sets/cyber-eden-release-event-cards-card-list) | 49 | [`sets/Digimon-Cyber-Eden-Release-Event-Cards.csv`](sets/Digimon-Cyber-Eden-Release-Event-Cards.csv) |
| [Dawn of Liberator](https://digimon.tradingcarddex.com/sets/dawn-of-liberator-card-list) | 162 | [`sets/Digimon-Dawn-of-Liberator.csv`](sets/Digimon-Dawn-of-Liberator.csv) |
| [Digimon Demo Deck Exclusive Cards](https://digimon.tradingcarddex.com/sets/digimon-demo-deck-exclusive-cards-card-list) | 50 | [`sets/Digimon-Digimon-Demo-Deck-Exclusive-Cards.csv`](sets/Digimon-Digimon-Demo-Deck-Exclusive-Cards.csv) |
| [Digimon LIBERATOR](https://digimon.tradingcarddex.com/sets/digimon-liberator-card-list) | 156 | [`sets/Digimon-Digimon-LIBERATOR.csv`](sets/Digimon-Digimon-LIBERATOR.csv) |
| [Digimon Promotion Cards](https://digimon.tradingcarddex.com/sets/digimon-promotion-cards-card-list) | 496 | [`sets/Digimon-Digimon-Promotion-Cards.csv`](sets/Digimon-Digimon-Promotion-Cards.csv) |
| [Digital Hazard](https://digimon.tradingcarddex.com/sets/digital-hazard-card-list) | 130 | [`sets/Digimon-Digital-Hazard.csv`](sets/Digimon-Digital-Hazard.csv) |
| [Digital World Shambala](https://digimon.tradingcarddex.com/sets/digital-world-shambala-card-list) | 151 | [`sets/Digimon-Digital-World-Shambala.csv`](sets/Digimon-Digital-World-Shambala.csv) |
| [Dimensional Phase](https://digimon.tradingcarddex.com/sets/dimensional-phase-card-list) | 255 | [`sets/Digimon-Dimensional-Phase.csv`](sets/Digimon-Dimensional-Phase.csv) |
| [Dimensional Phase Pre-Release Cards](https://digimon.tradingcarddex.com/sets/dimensional-phase-pre-release-cards-card-list) | 57 | [`sets/Digimon-Dimensional-Phase-Pre-Release-Cards.csv`](sets/Digimon-Dimensional-Phase-Pre-Release-Cards.csv) |
| [Double Diamond](https://digimon.tradingcarddex.com/sets/double-diamond-card-list) | 182 | [`sets/Digimon-Double-Diamond.csv`](sets/Digimon-Double-Diamond.csv) |
| [Double Diamond Pre-Release Cards](https://digimon.tradingcarddex.com/sets/double-diamond-pre-release-cards-card-list) | 57 | [`sets/Digimon-Double-Diamond-Pre-Release-Cards.csv`](sets/Digimon-Double-Diamond-Pre-Release-Cards.csv) |
| [Draconic Roar](https://digimon.tradingcarddex.com/sets/draconic-roar-card-list) | 112 | [`sets/Digimon-Draconic-Roar.csv`](sets/Digimon-Draconic-Roar.csv) |
| [Dual Revolution](https://digimon.tradingcarddex.com/sets/dual-revolution-card-list) | 143 | [`sets/Digimon-Dual-Revolution.csv`](sets/Digimon-Dual-Revolution.csv) |
| [Dual Revolution Release Event Cards](https://digimon.tradingcarddex.com/sets/dual-revolution-release-event-cards-card-list) | 2 | [`sets/Digimon-Dual-Revolution-Release-Event-Cards.csv`](sets/Digimon-Dual-Revolution-Release-Event-Cards.csv) |
| [Exceed Apocalypse](https://digimon.tradingcarddex.com/sets/exceed-apocalypse-card-list) | 179 | [`sets/Digimon-Exceed-Apocalypse.csv`](sets/Digimon-Exceed-Apocalypse.csv) |
| [Exceed Apocalypse Pre-Release Cards](https://digimon.tradingcarddex.com/sets/exceed-apocalypse-pre-release-cards-card-list) | 59 | [`sets/Digimon-Exceed-Apocalypse-Pre-Release-Cards.csv`](sets/Digimon-Exceed-Apocalypse-Pre-Release-Cards.csv) |
| [Great Legend](https://digimon.tradingcarddex.com/sets/great-legend-card-list) | 172 | [`sets/Digimon-Great-Legend.csv`](sets/Digimon-Great-Legend.csv) |
| [Great Legend Pre-Release Cards](https://digimon.tradingcarddex.com/sets/great-legend-pre-release-cards-card-list) | 57 | [`sets/Digimon-Great-Legend-Pre-Release-Cards.csv`](sets/Digimon-Great-Legend-Pre-Release-Cards.csv) |
| [Hackers' Slumber](https://digimon.tradingcarddex.com/sets/hackers-slumber-card-list) | 123 | [`sets/Digimon-Hackers-Slumber.csv`](sets/Digimon-Hackers-Slumber.csv) |
| [Hackers' Slumber Release Event Cards](https://digimon.tradingcarddex.com/sets/hackers-slumber-release-event-cards-card-list) | 50 | [`sets/Digimon-Hackers-Slumber-Release-Event-Cards.csv`](sets/Digimon-Hackers-Slumber-Release-Event-Cards.csv) |
| [Ignition of X](https://digimon.tradingcarddex.com/sets/ignition-of-x-card-list) | 137 | [`sets/Digimon-Ignition-of-X.csv`](sets/Digimon-Ignition-of-X.csv) |
| [Infernal Ascension](https://digimon.tradingcarddex.com/sets/infernal-ascension-card-list) | 112 | [`sets/Digimon-Infernal-Ascension.csv`](sets/Digimon-Infernal-Ascension.csv) |
| [Limited Card Pack -Another Knight-](https://digimon.tradingcarddex.com/sets/limited-card-pack-another-knight--card-list) | 10 | [`sets/Digimon-Limited-Card-Pack-Another-Knight.csv`](sets/Digimon-Limited-Card-Pack-Another-Knight.csv) |
| [Limited Card Pack -Billion Bullet-](https://digimon.tradingcarddex.com/sets/limited-card-pack-billion-bullet--card-list) | 34 | [`sets/Digimon-Limited-Card-Pack-Billion-Bullet.csv`](sets/Digimon-Limited-Card-Pack-Billion-Bullet.csv) |
| [Limited Card Pack -Distancia Cero-](https://digimon.tradingcarddex.com/sets/limited-card-pack-distancia-cero-card-list) | 33 | [`sets/Digimon-Limited-Card-Pack-Distancia-Cero.csv`](sets/Digimon-Limited-Card-Pack-Distancia-Cero.csv) |
| [Limited Card Pack -Final Crest-](https://digimon.tradingcarddex.com/sets/limited-card-pack-final-crest-card-list) | 34 | [`sets/Digimon-Limited-Card-Pack-Final-Crest.csv`](sets/Digimon-Limited-Card-Pack-Final-Crest.csv) |
| [New Awakening](https://digimon.tradingcarddex.com/sets/new-awakening-card-list) | 197 | [`sets/Digimon-New-Awakening.csv`](sets/Digimon-New-Awakening.csv) |
| [New Awakening Pre-Release Cards](https://digimon.tradingcarddex.com/sets/new-awakening-pre-release-cards-card-list) | 59 | [`sets/Digimon-New-Awakening-Pre-Release-Cards.csv`](sets/Digimon-New-Awakening-Pre-Release-Cards.csv) |
| [Next Adventure](https://digimon.tradingcarddex.com/sets/next-adventure-card-list) | 208 | [`sets/Digimon-Next-Adventure.csv`](sets/Digimon-Next-Adventure.csv) |
| [Next Adventure Pre-Release Cards](https://digimon.tradingcarddex.com/sets/next-adventure-pre-release-cards-card-list) | 57 | [`sets/Digimon-Next-Adventure-Pre-Release-Cards.csv`](sets/Digimon-Next-Adventure-Pre-Release-Cards.csv) |
| [Release Special Booster 1.0](https://digimon.tradingcarddex.com/sets/release-special-booster-1-0-card-list) | 401 | [`sets/Digimon-Release-Special-Booster-1-0.csv`](sets/Digimon-Release-Special-Booster-1-0.csv) |
| [Release Special Booster 1.5](https://digimon.tradingcarddex.com/sets/release-special-booster-1-5-card-list) | 190 | [`sets/Digimon-Release-Special-Booster-1-5.csv`](sets/Digimon-Release-Special-Booster-1-5.csv) |
| [Release Special Booster 2.0](https://digimon.tradingcarddex.com/sets/release-special-booster-2-0-card-list) | 222 | [`sets/Digimon-Release-Special-Booster-2-0.csv`](sets/Digimon-Release-Special-Booster-2-0.csv) |
| [Release Special Booster 2.0 Celebration Event Cards](https://digimon.tradingcarddex.com/sets/release-special-booster-2-0-celebration-event-cards-card-list) | 69 | [`sets/Digimon-Release-Special-Booster-2-0-Celebration-Event-Cards.csv`](sets/Digimon-Release-Special-Booster-2-0-Celebration-Event-Cards.csv) |
| [Release Special Booster 2.5](https://digimon.tradingcarddex.com/sets/release-special-booster-2-5-card-list) | 240 | [`sets/Digimon-Release-Special-Booster-2-5.csv`](sets/Digimon-Release-Special-Booster-2-5.csv) |
| [Release Special Booster 2.5 Celebration Event Cards](https://digimon.tradingcarddex.com/sets/release-special-booster-2-5-celebration-event-cards-card-list) | 79 | [`sets/Digimon-Release-Special-Booster-2-5-Celebration-Event-Cards.csv`](sets/Digimon-Release-Special-Booster-2-5-Celebration-Event-Cards.csv) |
| [Resurgence Booster](https://digimon.tradingcarddex.com/sets/resurgence-booster-card-list) | 141 | [`sets/Digimon-Resurgence-Booster.csv`](sets/Digimon-Resurgence-Booster.csv) |
| [Revision Pack Cards](https://digimon.tradingcarddex.com/sets/revision-pack-cards-card-list) | 54 | [`sets/Digimon-Revision-Pack-Cards.csv`](sets/Digimon-Revision-Pack-Cards.csv) |
| [Secret Crisis](https://digimon.tradingcarddex.com/sets/secret-crisis-card-list) | 162 | [`sets/Digimon-Secret-Crisis.csv`](sets/Digimon-Secret-Crisis.csv) |
| [Secret Crisis Pre-Release Cards](https://digimon.tradingcarddex.com/sets/secret-crisis-pre-release-cards-card-list) | 51 | [`sets/Digimon-Secret-Crisis-Pre-Release-Cards.csv`](sets/Digimon-Secret-Crisis-Pre-Release-Cards.csv) |
| [Sinister Order](https://digimon.tradingcarddex.com/sets/sinister-order-card-list) | 141 | [`sets/Digimon-Sinister-Order.csv`](sets/Digimon-Sinister-Order.csv) |
| [Special Limited Set](https://digimon.tradingcarddex.com/sets/special-limited-set-card-list) | 37 | [`sets/Digimon-Special-Limited-Set.csv`](sets/Digimon-Special-Limited-Set.csv) |
| [Starter Deck 01: Gaia Red](https://digimon.tradingcarddex.com/sets/starter-deck-01-gaia-red-card-list) | 46 | [`sets/Digimon-Starter-Deck-01-Gaia-Red.csv`](sets/Digimon-Starter-Deck-01-Gaia-Red.csv) |
| [Starter Deck 02: Cocytus Blue](https://digimon.tradingcarddex.com/sets/starter-deck-02-cocytus-blue-card-list) | 31 | [`sets/Digimon-Starter-Deck-02-Cocytus-Blue.csv`](sets/Digimon-Starter-Deck-02-Cocytus-Blue.csv) |
| [Starter Deck 03: Heaven's Yellow](https://digimon.tradingcarddex.com/sets/starter-deck-03-heaven-s-yellow-card-list) | 35 | [`sets/Digimon-Starter-Deck-03-Heavens-Yellow.csv`](sets/Digimon-Starter-Deck-03-Heavens-Yellow.csv) |
| [Starter Deck 04: Giga Green](https://digimon.tradingcarddex.com/sets/starter-deck-04-giga-green-card-list) | 27 | [`sets/Digimon-Starter-Deck-04-Giga-Green.csv`](sets/Digimon-Starter-Deck-04-Giga-Green.csv) |
| [Starter Deck 05: Machine Black](https://digimon.tradingcarddex.com/sets/starter-deck-05-machine-black-card-list) | 20 | [`sets/Digimon-Starter-Deck-05-Machine-Black.csv`](sets/Digimon-Starter-Deck-05-Machine-Black.csv) |
| [Starter Deck 06: Venomous Violet](https://digimon.tradingcarddex.com/sets/starter-deck-06-venomous-violet-card-list) | 22 | [`sets/Digimon-Starter-Deck-06-Venomous-Violet.csv`](sets/Digimon-Starter-Deck-06-Venomous-Violet.csv) |
| [Starter Deck 07: Gallantmon](https://digimon.tradingcarddex.com/sets/starter-deck-07-gallantmon-card-list) | 30 | [`sets/Digimon-Starter-Deck-07-Gallantmon.csv`](sets/Digimon-Starter-Deck-07-Gallantmon.csv) |
| [Starter Deck 08: Ulforce Veedramon](https://digimon.tradingcarddex.com/sets/starter-deck-08-ulforce-veedramon-card-list) | 26 | [`sets/Digimon-Starter-Deck-08-Ulforce-Veedramon.csv`](sets/Digimon-Starter-Deck-08-Ulforce-Veedramon.csv) |
| [Starter Deck 09: Ultimate Ancient Dragon](https://digimon.tradingcarddex.com/sets/starter-deck-09-ultimate-ancient-dragon-card-list) | 29 | [`sets/Digimon-Starter-Deck-09-Ultimate-Ancient-Dragon.csv`](sets/Digimon-Starter-Deck-09-Ultimate-Ancient-Dragon.csv) |
| [Starter Deck 10: Parallel World Tactician](https://digimon.tradingcarddex.com/sets/starter-deck-10-parallel-world-tactician-card-list) | 25 | [`sets/Digimon-Starter-Deck-10-Parallel-World-Tactician.csv`](sets/Digimon-Starter-Deck-10-Parallel-World-Tactician.csv) |
| [Starter Deck 12: Jesmon](https://digimon.tradingcarddex.com/sets/starter-deck-12-jesmon-card-list) | 26 | [`sets/Digimon-Starter-Deck-12-Jesmon.csv`](sets/Digimon-Starter-Deck-12-Jesmon.csv) |
| [Starter Deck 13: Ragnaloardmon](https://digimon.tradingcarddex.com/sets/starter-deck-13-ragnaloardmon-card-list) | 22 | [`sets/Digimon-Starter-Deck-13-Ragnaloardmon.csv`](sets/Digimon-Starter-Deck-13-Ragnaloardmon.csv) |
| [Starter Deck 14: Beelzemon Advanced Deck Set](https://digimon.tradingcarddex.com/sets/starter-deck-14-beelzemon-advanced-deck-set-card-list) | 33 | [`sets/Digimon-Starter-Deck-14-Beelzemon-Advanced-Deck-Set.csv`](sets/Digimon-Starter-Deck-14-Beelzemon-Advanced-Deck-Set.csv) |
| [Starter Deck 14: Beelzemon Advanced Deck Set Pre-Release Cards](https://digimon.tradingcarddex.com/sets/starter-deck-14-beelzemon-advanced-deck-set-pre-release-cards-card-list) | 17 | [`sets/Digimon-Starter-Deck-14-Beelzemon-Advanced-Deck-Set-Pre-Release-Cards.csv`](sets/Digimon-Starter-Deck-14-Beelzemon-Advanced-Deck-Set-Pre-Release-Cards.csv) |
| [Starter Deck 15: Dragon of Courage](https://digimon.tradingcarddex.com/sets/starter-deck-15-dragon-of-courage-card-list) | 19 | [`sets/Digimon-Starter-Deck-15-Dragon-of-Courage.csv`](sets/Digimon-Starter-Deck-15-Dragon-of-Courage.csv) |
| [Starter Deck 15: Dragon of Courage Pre-Release Cards](https://digimon.tradingcarddex.com/sets/starter-deck-15-dragon-of-courage-pre-release-cards-card-list) | 15 | [`sets/Digimon-Starter-Deck-15-Dragon-of-Courage-Pre-Release-Cards.csv`](sets/Digimon-Starter-Deck-15-Dragon-of-Courage-Pre-Release-Cards.csv) |
| [Starter Deck 16: Wolf of Friendship](https://digimon.tradingcarddex.com/sets/starter-deck-16-wolf-of-friendship-card-list) | 20 | [`sets/Digimon-Starter-Deck-16-Wolf-of-Friendship.csv`](sets/Digimon-Starter-Deck-16-Wolf-of-Friendship.csv) |
| [Starter Deck 16: Wolf of Friendship Pre-Release Cards](https://digimon.tradingcarddex.com/sets/starter-deck-16-wolf-of-friendship-pre-release-cards-card-list) | 15 | [`sets/Digimon-Starter-Deck-16-Wolf-of-Friendship-Pre-Release-Cards.csv`](sets/Digimon-Starter-Deck-16-Wolf-of-Friendship-Pre-Release-Cards.csv) |
| [Starter Deck 17: Double Typhoon Advanced Deck Set](https://digimon.tradingcarddex.com/sets/starter-deck-17-double-typhoon-advanced-deck-set-card-list) | 38 | [`sets/Digimon-Starter-Deck-17-Double-Typhoon-Advanced-Deck-Set.csv`](sets/Digimon-Starter-Deck-17-Double-Typhoon-Advanced-Deck-Set.csv) |
| [Starter Deck 17: Double Typhoon Advanced Deck Set Pre-Release Cards](https://digimon.tradingcarddex.com/sets/starter-deck-17-double-typhoon-advanced-deck-set-pre-release-cards-card-list) | 14 | [`sets/Digimon-Starter-Deck-17-Double-Typhoon-Advanced-Deck-Set-Pre-Release-Cards.csv`](sets/Digimon-Starter-Deck-17-Double-Typhoon-Advanced-Deck-Set-Pre-Release-Cards.csv) |
| [Starter Deck 18: Guardian Vortex](https://digimon.tradingcarddex.com/sets/starter-deck-18-guardian-vortex-card-list) | 20 | [`sets/Digimon-Starter-Deck-18-Guardian-Vortex.csv`](sets/Digimon-Starter-Deck-18-Guardian-Vortex.csv) |
| [Starter Deck 19: Fable Waltz](https://digimon.tradingcarddex.com/sets/starter-deck-19-fable-waltz-card-list) | 16 | [`sets/Digimon-Starter-Deck-19-Fable-Waltz.csv`](sets/Digimon-Starter-Deck-19-Fable-Waltz.csv) |
| [Starter Deck 20: Protector of Light](https://digimon.tradingcarddex.com/sets/starter-deck-20-protector-of-light-card-list) | 22 | [`sets/Digimon-Starter-Deck-20-Protector-of-Light.csv`](sets/Digimon-Starter-Deck-20-Protector-of-Light.csv) |
| [Starter Deck 20: Protector of Light Release Event Cards](https://digimon.tradingcarddex.com/sets/starter-deck-20-protector-of-light-release-event-cards-card-list) | 12 | [`sets/Digimon-Starter-Deck-20-Protector-of-Light-Release-Event-Cards.csv`](sets/Digimon-Starter-Deck-20-Protector-of-Light-Release-Event-Cards.csv) |
| [Starter Deck 21: Hero of Hope](https://digimon.tradingcarddex.com/sets/starter-deck-21-hero-of-hope-card-list) | 22 | [`sets/Digimon-Starter-Deck-21-Hero-of-Hope.csv`](sets/Digimon-Starter-Deck-21-Hero-of-Hope.csv) |
| [Starter Deck 21: Hero of Hope Release Event Cards](https://digimon.tradingcarddex.com/sets/starter-deck-21-hero-of-hope-release-event-cards-card-list) | 11 | [`sets/Digimon-Starter-Deck-21-Hero-of-Hope-Release-Event-Cards.csv`](sets/Digimon-Starter-Deck-21-Hero-of-Hope-Release-Event-Cards.csv) |
| [Starter Deck 22: Amethyst Mandala Advanced Deck Set](https://digimon.tradingcarddex.com/sets/starter-deck-22-amethyst-mandala-advanced-deck-set-card-list) | 2 | [`sets/Digimon-Starter-Deck-22-Amethyst-Mandala-Advanced-Deck-Set.csv`](sets/Digimon-Starter-Deck-22-Amethyst-Mandala-Advanced-Deck-Set.csv) |
| [Starter Deck 22: Amethyst Mandala Advanced Deck Set Release Event Cards](https://digimon.tradingcarddex.com/sets/starter-deck-22-amethyst-mandala-advanced-deck-set-release-event-cards-card-list) | 5 | [`sets/Digimon-Starter-Deck-22-Amethyst-Mandala-Advanced-Deck-Set-Release-Event-Cards.csv`](sets/Digimon-Starter-Deck-22-Amethyst-Mandala-Advanced-Deck-Set-Release-Event-Cards.csv) |
| [Starter Deck 23: Beatbreak](https://digimon.tradingcarddex.com/sets/starter-deck-23-beatbreak-card-list) | 22 | [`sets/Digimon-Starter-Deck-23-Beatbreak.csv`](sets/Digimon-Starter-Deck-23-Beatbreak.csv) |
| [Starter Deck 23: Beatbreak Release Event Cards](https://digimon.tradingcarddex.com/sets/starter-deck-23-beatbreak-release-event-cards-card-list) | 12 | [`sets/Digimon-Starter-Deck-23-Beatbreak-Release-Event-Cards.csv`](sets/Digimon-Starter-Deck-23-Beatbreak-Release-Event-Cards.csv) |
| [Starter Deck 24: Data Squad](https://digimon.tradingcarddex.com/sets/starter-deck-24-data-squad-card-list) | 16 | [`sets/Digimon-Starter-Deck-24-Data-Squad.csv`](sets/Digimon-Starter-Deck-24-Data-Squad.csv) |
| [Starter Deck 24: Data Squad Release Event Cards](https://digimon.tradingcarddex.com/sets/starter-deck-24-data-squad-release-event-cards-card-list) | 12 | [`sets/Digimon-Starter-Deck-24-Data-Squad-Release-Event-Cards.csv`](sets/Digimon-Starter-Deck-24-Data-Squad-Release-Event-Cards.csv) |
| [Starter Deck 25: Rubeusdramon](https://digimon.tradingcarddex.com/sets/starter-deck-25-rubeusdramon-card-list) | 18 | [`sets/Digimon-Starter-Deck-25-Rubeusdramon.csv`](sets/Digimon-Starter-Deck-25-Rubeusdramon.csv) |
| [Starter Deck 26: Yukinamon](https://digimon.tradingcarddex.com/sets/starter-deck-26-yukinamon-card-list) | 18 | [`sets/Digimon-Starter-Deck-26-Yukinamon.csv`](sets/Digimon-Starter-Deck-26-Yukinamon.csv) |
| [Time Stranger](https://digimon.tradingcarddex.com/sets/time-stranger-card-list) | 138 | [`sets/Digimon-Time-Stranger.csv`](sets/Digimon-Time-Stranger.csv) |
| [Time Stranger Release Event Cards](https://digimon.tradingcarddex.com/sets/time-stranger-release-event-cards-card-list) | 48 | [`sets/Digimon-Time-Stranger-Release-Event-Cards.csv`](sets/Digimon-Time-Stranger-Release-Event-Cards.csv) |
| [Timeless Bonds](https://digimon.tradingcarddex.com/sets/timeless-bonds-card-list) | 137 | [`sets/Digimon-Timeless-Bonds.csv`](sets/Digimon-Timeless-Bonds.csv) |
| [Versus Monsters](https://digimon.tradingcarddex.com/sets/versus-monsters-card-list) | 149 | [`sets/Digimon-Versus-Monsters.csv`](sets/Digimon-Versus-Monsters.csv) |
| [Versus Royal Knights](https://digimon.tradingcarddex.com/sets/versus-royal-knights-card-list) | 170 | [`sets/Digimon-Versus-Royal-Knights.csv`](sets/Digimon-Versus-Royal-Knights.csv) |
| [Versus Royal Knights Pre-Release Cards](https://digimon.tradingcarddex.com/sets/versus-royal-knights-pre-release-cards-card-list) | 57 | [`sets/Digimon-Versus-Royal-Knights-Pre-Release-Cards.csv`](sets/Digimon-Versus-Royal-Knights-Pre-Release-Cards.csv) |
| [World Convergence](https://digimon.tradingcarddex.com/sets/world-convergence-card-list) | 154 | [`sets/Digimon-World-Convergence.csv`](sets/Digimon-World-Convergence.csv) |
| [World Convergence Release Event Cards](https://digimon.tradingcarddex.com/sets/world-convergence-release-event-cards-card-list) | 51 | [`sets/Digimon-World-Convergence-Release-Event-Cards.csv`](sets/Digimon-World-Convergence-Release-Event-Cards.csv) |
| [X Record](https://digimon.tradingcarddex.com/sets/x-record-card-list) | 166 | [`sets/Digimon-X-Record.csv`](sets/Digimon-X-Record.csv) |
| [X Record Pre-Release Cards](https://digimon.tradingcarddex.com/sets/x-record-pre-release-cards-card-list) | 59 | [`sets/Digimon-X-Record-Pre-Release-Cards.csv`](sets/Digimon-X-Record-Pre-Release-Cards.csv) |
| [Xros Encounter](https://digimon.tradingcarddex.com/sets/xros-encounter-card-list) | 182 | [`sets/Digimon-Xros-Encounter.csv`](sets/Digimon-Xros-Encounter.csv) |
| [Xros Encounter Pre-Release Cards](https://digimon.tradingcarddex.com/sets/xros-encounter-pre-release-cards-card-list) | 57 | [`sets/Digimon-Xros-Encounter-Pre-Release-Cards.csv`](sets/Digimon-Xros-Encounter-Pre-Release-Cards.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
