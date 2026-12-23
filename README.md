# Combat XP Boost for Unciv — Gods & Kings

An extension mod for **Civ V - Gods & Kings**.

## Effects

- **+100% XP gained from combat** for all military units (double normal combat XP). This applies to human and AI civilizations.
- **Removes the practical barbarian XP limit** by raising `maxXPfromBarbarians` from 30 to 999,999 XP per unit. Units can continue earning XP from barbarian combat instead of stopping after roughly two promotions.

The mod does not change technology costs, unit strength, promotion requirements, or other game rules.

## Installation

1. In Unciv, open **Mods → Download mod from URL**.
2. Enter this branch URL:
   `https://github.com/VladShubnikov/Unciv-Era-Based-Science-Costs/tree/combat-xp-mod`
3. Enable **Combat XP Boost** alongside **Civ V - Gods & Kings** and any other compatible extension mods.
4. Start a new game to test the settings.

## Notes

- The XP bonus affects both the player and AI equally.
- The barbarian XP cap is a separate game constant in `ModOptions.json`; it is set to a very high value rather than mathematically unlimited.
- This mod is independent of the Era-Based Science Costs mod. The two can be enabled together.
