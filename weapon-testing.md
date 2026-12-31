# All-purpose v1.1.1 testing notes

[Back to the loadout](README.md)

These notes preserve observed in-game results for v1.1.1. The sources below are community references, not independent confirmation of the current game's behavior. A fresh combined-preset respawn test is still pending.

## In-game observations

| Test | Result and decision |
| --- | --- |
| Movement | Retesting showed that Heavy Armor slowed movement. Holding heavy weapons also slowed movement. New Steel was the preferred balance of mobility and protection, with 45 head and 45 chest armor. |
| Inventory | Bandage, medkit, wrench, defibrillator and NVG each weighed 1.5 lbs in game. The laptop weighed 5 lbs. NVG is in the in-game inventory and occupies no hotbar slot; the laptop is on slot 9. |
| Primary rifle | The G36C with a Skeleton Grip felt too aggressive. The MK18 with an Ergo Grip felt controllable. The G36C with a Folding Grip and Coyote Sight won the comparison. |
| Close quarters | The MP5K with a Folding Grip, Reflex Sight and Extended Stock was the preferred setup. It can also pair with the Riot Shield. |
| Scoped weapon | The UNICA 6 with a JGM4 was the preferred alternative to a large sniper. Its faster follow-up shots and shield penetration let it replace both the sniper and Desert Eagle. |

These are observations from play, with no measured movement-speed formula.

## Wiki references

- [Flash Hider](https://roblox-town.fandom.com/wiki/Flash_Hider) conceals muzzle flash. The [Folding Grip](https://roblox-town.fandom.com/wiki/Folding_Grip) reduces recoil on both axes.
- [Riot Shield](https://roblox-town.fandom.com/wiki/Riot_Shield) restricts sprinting while paired with a ranged weapon. Its listed damage reduction is 42. The [UNICA 6](https://roblox-town.fandom.com/wiki/UNICA_6) drops from 52 to 45 base damage, leaving little margin at distance. Actual damage through a shield and armor still needs measurement.
- [Bandages](https://roblox-town.fandom.com/wiki/Bandage) heal faster. A [medkit](https://roblox-town.fandom.com/wiki/Medkit) can restore crippled limbs. The preset uses the in-game weight readings because the wiki lists both as weightless.
- [Armor](https://roblox-town.fandom.com/wiki/Armor) counts toward the weight limit. A wrench can repair it even at zero durability.

## Retest after a balance update

- [ ] Respawn with both saved commands. Check New Steel, all ten items and the installed attachments. Confirm bandage on 5, medkit on 6, laptop on 9 and NVG in the inventory, with slot 0 free.
- [ ] Check muzzle flash from a second player's viewpoint at night.
- [ ] Toggle the shield with the MP5K and check sight visibility, sprinting and weapon switching.
- [ ] Compare UNICA hits against the same shield at close range and beyond 250 studs. Keep armor and hit location constant.
- [ ] Time the same route with and without armor, then repeat with each weapon drawn.

Record the date, game version if visible, setup and observed result before revising the preset.
