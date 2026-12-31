# Key Copier EU

**Key Copier EU** is an extended Flipper Zero key bitting measurement tool based on [KeyCopier by zinongli](https://github.com/zinongli/KeyCopier) and [KeyCopier-Italia by Maranello89](https://github.com/Maranello89/KeyCopier-Italia). It renders true-to-scale key outlines on the 128x64 Flipper Zero screen so you can place a physical key directly on the display and record its bitting pattern.

## European (DACH and EU) Key Profiles

- **ABUS:** ABUS C83 (5-Pin, Silca AB1), ABUS Pfaffenhain (6-Pin, Silca AB6), ABUS 65/40 (4-Pin, Silca AB2), ABUS 85/40 (5-Pin, Silca AB3)
- **BKS:** BKS 88 (5-Pin, Silca BK1 / BK15)
- **BASI:** BASI AS / CO (5-Pin, Silca BAI23 / BAI1)
- **Winkhaus:** Winkhaus AZ (5-Pin, Silca TO30), Winkhaus Std (6-Pin, Silca TO124RX)
- **DOM:** DOM RN (5-Pin, Silca DM119)
- **CES:** CES Std (5-Pin, Silca CE2)
- **EVVA:** EVVA S-Profil (5-Pin, Silca EV1 / EV10)
- **Burg-Waechter:** Burg BUR1 (5-Pin, Silca BUR1)
- **CISA:** CISA 3-Pin, 4-Pin, and 5-Pin (experimental 110-degree V-cut display)

All 23 original US, padlock, automotive, and motorcycle profiles (Kwikset, Schlage, Arrow, Master Lock, American, Yale, Sargent, National, Corbin, Lockwood, Russwin, Weiser, Ford, Chevrolet, Dodge, Kawasaki, Suzuki, Yamaha, Best SFIC, RV) remain fully intact.

## How to Use

1. Open **Select Key Format**, choose the manufacturer, and pick your key profile.
2. Place your physical key directly on top of the Flipper Zero screen and align the shoulder (or tip stop) with the outline.
3. Use Left/Right to select each pin and Up/Down to adjust its depth until the outline matches your key.
4. Use **Save** and **Load** to store and reopen measurements as `.keycopy` files.

## Disclaimer and Credits

Use only with keys and locks you own or are authorized to work with. European profile measurements are derived from public trade catalog data and standard DIN/EU pin-tumbler reference values for visual reference on the Flipper Zero LCD.

Based on **KeyCopier** by [zinongli](https://github.com/zinongli/KeyCopier) and **KeyCopier-Italia** by [Maranello89](https://github.com/Maranello89/KeyCopier-Italia). Released under the MIT license.
