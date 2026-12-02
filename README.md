# Refit Inspector

**English** · [Русский](README.ru.md)

![Refit Inspector button in Starsector’s Refit screen](assets/banner.png)

**See what changes your stats, right in Refit.** Refit Inspector shows detailed stats for ships, weapons, ship modules, fighter wings, and your fleet. See the base value, which bonuses and penalties apply, and how the final value is calculated. Click a modifier to see what it does and, when available, where it comes from.

**Game version:** Starsector 0.98.5a-RC9 · **Languages:** English and Russian · **LunaLib:** Optional

## What you can inspect

- **Ships and weapons:** Select a weapon mount on the ship diagram or in the list. See how skills, hullmods, and other modifiers affect range, damage, flux cost, and more.
- **Ship modules and fighter wings:** Inspect individual modules, fighter loadouts, and flight deck stats.
- **Fleet stats:** See what contributes to maximum burn, sensor strength and profile, ECM, navigation, and raid strength.
- **Combat estimates:** Check how supported effects change your stats in specific combat conditions. These estimates are separate from your current refit values. Click a crossed-out modifier to see why it does not apply.

The inspector reads the current loadout and fleet from the game, including content from enabled mods. Some scripted effects that only run in combat cannot be broken down in Refit.

## Installation

1. Download the Refit Inspector ZIP from **Releases → Assets**.
2. Extract the `refitinspector` folder into Starsector’s `mods` folder. You should have `mods/refitinspector/mod_info.json`.
3. Enable **Refit Inspector** in the Starsector launcher.
4. Open **Refit**, select a ship, and click **Refit Inspector**. Its button is next to the `?` button, or below LunaLib’s **Additional Options** when that menu is present.

If you’re upgrading from 0.4.30 or earlier, remove the old `weaponinsight` folder from `mods` and enable the new entry in the launcher. Your language and font size preferences carry over. If you customized `Languages/strings.csv`, keep a copy before removing the old folder.

The inspector is read-only. You can switch the interface language and font size from its toolbar; these preferences are stored separately from your campaign saves.

## Screenshots

**Weapon breakdown:** A 15% bonus from Gunnery Implants takes this Pulse Laser’s range from 600 to 690.

![Pulse Laser range breakdown showing a 15% bonus from Gunnery Implants](assets/weapon-breakdown.png)

<details>
<summary>Modifier details and fleet stats</summary>

**Modifier details:** Click the range bonus to see where it comes from and open the skill in the Codex.

![Gunnery Implants source details with a link to the Codex](assets/modifier-details.png)

**Fleet stats:** See what contributes to the current fleet values. Conditional combat estimates are shown separately below the relevant stats.

![Fleet stats showing maximum burn, ECM contributions, and a conditional combat estimate](assets/fleet-stats.png)

</details>
