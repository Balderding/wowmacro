# WoW Forever Macro Studio

![WoW Forever Macro Studio](screenshot.png)

An offline, self-contained HTML macro builder for **World of Warcraft: Forever** — a 1.12-era classic server. Open the file in any browser, pick your class and spec, build macros from ability palettes and ready-made templates, then copy them straight into the game.

**No internet required.** Everything (abilities, templates, conditionals) is bundled in the single HTML file.

## How to use

1. Open `wow-macro-studio.html` in any modern browser.
2. Pick your **class** and **spec**.
3. Click abilities to add them, or choose a **template** (stealth openers, mouseover casts, help/harm, etc.).
4. Add **conditionals** (`[help]`, `[harm]`, `[stealth]`, `[mod:shift]`, …) as needed.
5. Keep an eye on the **255-character** counter — that's the in-game macro limit.
6. Hit **Copy** and paste into WoW's macro UI (`/macro`).

## Features

- **9 classic classes:** Warrior, Paladin, Hunter, Rogue, Priest, Mage, Warlock, Shaman, Druid.
- **Classic (1.12) ability palettes** grouped by spec.
- **16 templates** for common macro patterns.
- **Conditional reference** for everything a 1.12-era client supports.
- **Live checks:** character counter, placeholder detection, and warnings for common mistakes (multiple conditions on one line, stealth on the same press, over-length macros).
- **Save & export:** your macro library persists in the browser (localStorage); export the current macro as `.txt` or the whole library as `.json`.

## Good to know

- The palette is a curated list of abilities worth macro-ing — not every spell. If one is missing, just type its exact name into the macro.
- Forever runs a 1.12-era client, so retail-era macro features (`@focus`, `[known:]`, `[channeling]`, `/cancelaura`, `/dismount`) are **not** available.
- A few entries are tagged **verify** — double-check them against your spellbook.

## Sources

- Macro syntax: Blizzard's official guides — [Macros: Essential Information](https://us.forums.blizzard.com/en/wow/t/macros-essential-information/21139) and [Useful Macro Templates](https://us.forums.blizzard.com/en/wow/t/useful-macro-templates/42937) (us.forums.blizzard.com).
- Class abilities: Blizzard's official *World of Warcraft: Forever* class deep dives.

---

*This is a fan-made tool. Not affiliated with Blizzard Entertainment. World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc.*