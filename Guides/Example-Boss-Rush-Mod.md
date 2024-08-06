# Example Boss Rush Mod

I made this mod to showcase a playable experience with the Boss Rush API. It is a proof of concept that the API is usable and can be implemented in a mod.

I also made it so that those interested will have a reference on how to use the API. Check out the [source code](https://github.com/tieeeeen1994/tModLoader-BossRush/tree/main/ExampleBossRush) here.

## Features

It adds a consumable item called the **Lunar Acorn** ![Lunar Acorn](https://github.com/tieeeeen1994/tModLoader-BossRush/blob/main/ExampleBossRush/Textures/BossRushItem.png?raw=true) that will start the boss rush event when used. The event only contains vanilla bosses, but they are buffed to be more challenging. This will serve as the final challenge for the player after beating Moon Lord.

| Result | Recipe | Tooltip |
| :----: | :----: | :------ |
| ![Lunar Acorn](https://github.com/tieeeeen1994/tModLoader-BossRush/blob/main/ExampleBossRush/Textures/BossRushItem.png?raw=true)<br>2 Lunar Acorns | ![Acorn](https://terraria.wiki.gg/images/4/41/Acorn_%28old%29.png)<br>20 Acorns<br>+<br>![Celestial Sigil](https://terraria.wiki.gg/images/0/0c/Celestial_Sigil.png)<br>1 Celestial Sigil | Initiates the Boss Rush Event.<br>'Thou hast created the nut of Cthulhu.' |

## Boss Rush Event

Bosses spawned in Boss Rush Event will have their stats buffed and some will have additional attacks. The expected power from the player is to use end-game gear, so the bosses are balanced around them. The order of bosses is as follows.

1. King Slime
2. Eye of Cthulhu
3. Deerclops
4. Eater of Worlds *or* Brain of Cthulhu
5. Queen Bee
6. Skeletron
7. Wall of Flesh
8. Queen Slime
9. The Twins *or* The Destroyer *or* Skeletron Prime
10. Plantera
11. Golem
12. Duke Fishron
13. Empress of Light
14. Lunatic Cultist
15. Solar Pillar *or* Vortex Pillar *or* Nebula Pillar *or* Stardust Pillar
16. Moon Lord

Those specified with an `or` will still spawn the bosses. After defeating the chosen boss, the event will then spawn the other remaning items in the same `or` group. This is to create randomness in the order of spawning.

For example, after defeating Deerclops, either Eater of Worlds or Brain of Cthulhu will spawn. Let's say Brain of Cthulhu spawned. After defeating Brain of Cthulhu, the event will then spawn Eater of Worlds next.

## Boss Changes

WIP. Example Boss Rush Mod is still being actively balanced. Stay tuned!
