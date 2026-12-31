# Town loadouts

I use this [Town](https://www.roblox.com/games/4991214437/town) loadout when I want to keep moving in armor. I settled on New Steel after trying heavier sets. All three weapons have flash hiders to keep muzzle flash down.

## All-purpose · v1.1.1

### Before you start

**Required for this preset:** Extra Weapons for the listed restricted items. The original setup assumes access to all gamepasses; other gamepass requirements have not been independently checked.

**Verification status:** v1.1.1 documents the author's in-game observations. The combined saved spawn commands and final slot order still need a fresh respawn check.

### Apply the preset

Paste each command separately in chat. The first sets your spawn equipment and the second sets your armor. To try one weapon without changing the saved setup, use its `!s` command below.

```text
!sts g36c+flashh+fold+coy mp5k+flashh+fold+ref+ex unica+flashh+jg riot ban med wrench def nv laptop
```

```text
!sta new
```

**New Steel** provides 45 head and 45 chest armor. To try the changes without saving, enter `!sa new` and `!s laptop` separately.

### Hotbar

| Slot | Item | When to use it |
| --- | --- | --- |
| 1 | G36C | Default rifle for most distances |
| 2 | MP5K | Close quarters, with or without the shield |
| 3 | UNICA 6 | Scoped shots and opposing shields |
| 4 | Riot Shield | Press **Z** while holding the MP5K to use it |
| 5 | Bandage | Heal quickly when limbs are intact |
| 6 | Medkit | Repair crippled limbs |
| 7 | Wrench | Restore damaged or broken armor |
| 8 | Defibrillator | Revive a teammate |
| 9 | [Laptop](https://roblox-town.fandom.com/wiki/Laptop_(Drones)) | Scout with a drone |

**NVG:** Available in the in-game inventory; does not occupy a hotbar slot. Slot 0 remains free.

**Utility weight** totals 12.5 lbs, including NVG. Bandage, medkit, wrench, defibrillator and NVG weigh 1.5 lbs each; the laptop weighs 5 lbs. This subtotal excludes weapons, the shield and armor.

### Verify the preset

- Respawn in game and compare the inventory, armor, attachments and hotbar with the list above.
- Check the NVG is in the inventory and slot 0 remains free.
- If an item is unavailable or the hotbar differs, check gamepass access and whether the game has updated. Record the difference instead of assuming the preset still works unchanged.

See the [full retest checklist](weapon-testing.md#retest-after-a-balance-update).

### Individual weapon commands

**G36C** · Flash Hider, Folding Grip, Coyote Sight

```text
!s g36c+flashh+fold+coy
```

**MP5K** · Flash Hider, Folding Grip, Reflex Sight, Extended Stock

```text
!s mp5k+flashh+fold+ref+ex
```

**UNICA 6** · Flash Hider, JGM4 4× Sight

```text
!s unica+flashh+jg
```

See [testing notes](weapon-testing.md) for the choices behind this build and [version history](CHANGELOG.md) for changes.

## License

Original documentation, including this README, guides and diagrams, is licensed under [CC BY-SA 4.0](LICENSE). Credit [DTA-Projects](https://github.com/DTA-Projects/town-loadouts), link to the license, indicate changes and share adaptations under the same or a compatible license.

These terms do not cover third-party game content, artwork or trademarks.
