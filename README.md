# Cyberpunk 2077 — Weapons & Cyberware Data

JSON/CSV data tables for Cyberpunk 2077 2.0 and Phantom Liberty: iconic weapons, cyberware slots and tiers, operating systems.

## Data Files

| File | Description |
|------|-------------|
| `weapons.json` | All iconic weapons with damage, stats, and locations |
| `cyberware.json` | Cyberware slots, tiers, and effects |

## Quick Links

- **[Cyberpunk 2077 Guide](https://cyberpunk2077guide.com)** — Full walkthroughs, build guides, boss strategies, and mission tips

## Usage

```python
import json
with open('weapons.json') as f:
    weapons = json.load(f)
smgs = [w for w in weapons if w['type'] == 'SMG']
best_sm = max(smgs, key=lambda w: w['dps'])
print(f"Best SMG: {best_sm['name']} (DPS: {best_sm['dps']})")
```

---

*For the full Cyberpunk 2077 experience, visit **[Cyberpunk 2077 Guide](https://cyberpunk2077guide.com)** — comprehensive builds, walkthroughs, and boss strategies.*
