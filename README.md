# Refit Inspector — a mod for [Starsector](https://fractalsoftworks.com/)

**English** · [Русский](README.ru.md)

![Refit Inspector button in Starsector’s Refit screen](assets/banner.png)

**See what changes your stats, right in Refit.** Refit Inspector shows detailed stats for ships, weapons, ship modules, fighter wings, and your fleet. See the base value, which bonuses and penalties apply, and how the final value is calculated. Click a modifier to see what it does and, when available, where it comes from.

**Game version:** Starsector 0.98.5a-RC10 and RC9 · **Languages:** English and Russian · To add another language, enter your translation in a new column in Languages/strings.csv.

## What you can inspect

- **Ships and weapons:** Select a weapon mount on the ship diagram or in the list. See how skills, hullmods, and other modifiers affect range, damage, flux cost, and more.
- **Ship modules and fighter wings:** Inspect individual modules, fighter loadouts, and flight deck stats.
- **Fleet stats:** See what contributes to maximum burn, sensor strength and profile, ECM, navigation, and raid strength.
- **Inactive modifiers:** A crossed-out row shows a modifier that doesn’t apply to the current calculation. Click it to see why.
- **Combat estimates:** Check how supported effects change your stats in specific combat conditions. These estimates are separate from your current refit values.

The inspector reads the current loadout and fleet from the game, including content from enabled mods. Some scripted effects that only run in combat cannot be broken down in Refit.

## Installation

1. Download the Refit Inspector ZIP from **Releases → Assets**.
2. Extract the `refitinspector` folder into Starsector’s `mods` folder. You should have `mods/refitinspector/mod_info.json`.
3. Enable **Refit Inspector** in the Starsector launcher.
4. Open **Refit**, select a ship, and click **Refit Inspector**. Its button is next to the `?` button, or below LunaLib’s **Additional Options** when that menu is present.

The inspector is read-only. You can switch the interface language and font size from its toolbar; these preferences are stored separately from your campaign saves.

## Screenshots

**Weapon breakdown:** A 15% bonus from Gunnery Implants takes this Pulse Laser’s range from 600 to 690.

![Pulse Laser range breakdown showing a 15% bonus from Gunnery Implants](assets/weapon-breakdown.png)

**Why a bonus doesn’t apply:** On this Lasher, the Integrated Point Defense AI S-mod makes the Light Needler a point-defense weapon. Ballistic Rangefinder’s +100 range bonus no longer applies. Clicking the crossed-out bonus opens this explanation:

![Source details explaining why the crossed-out Ballistic Rangefinder bonus does not apply to the Light Needler](assets/inactive-modifier-details.png)

<details>
<summary>See the crossed-out bonus in the range breakdown</summary>

The elite Point Defense skill still adds +200 to the base range of 700, for a final range of 900.

![Light Needler range breakdown with the Ballistic Rangefinder bonus crossed out](assets/inactive-modifier.png)

</details>

<details>
<summary>Skill details and fleet stats</summary>

**Skill details:** Click the active Gunnery Implants bonus to see its source and open the skill in the Codex.

![Gunnery Implants source details with a link to the Codex](assets/modifier-details.png)

**Fleet stats:** See what contributes to the current fleet values. Conditional combat estimates are shown separately below the relevant stats.

![Fleet stats showing maximum burn, ECM contributions, and a conditional combat estimate](assets/fleet-stats.png)

</details>
