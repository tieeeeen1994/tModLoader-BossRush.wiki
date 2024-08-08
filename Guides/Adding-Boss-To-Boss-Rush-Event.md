# Adding Boss to Boss Rush Event

This page will show you how to add a boss to the Boss Rush Event powered by the Boss Rush API.

## Introduction

It's important to know how the Boss Rush System Queue works first. The system has a `Queue<BossData>` private field that is used to spawn the bosses in a certain order. Boss Rush System exposes a public method that will be the main interface for adding bosses into the queue.

As an additional note, if there is a need to read the queue into your mod, it is advised to store it into a separate data structure as the bosses are stored. This is to prevent any issues that may arise from direct manipulation of the queue.

## Adding a Boss into the Queue

```csharp
void BossRushSystem.AddBoss(float position, Types.BossData data)
```

The above method is exposed by the Boss Rush System. It is the only way to add a boss into the queue. The method requires two parameters: the `float` position of the boss in the queue and the `BossData` struct that contains all the necessary information to spawn the boss properly.

Do note that each call of `AddBoss` represents a Boss Rush Stage. You will only call this **once for each stage**. If you want two bosses to spawn at the same time in a stage, then you must call `AddBoss` once; the `BossData` struct parameter containing the necessary information about the two bosses to spawn.

The `float` position parameter indicates the queue position of the stage. The ordering of the stages will be in ascending order; lowest number will be the first. Adding stages with equal positions *is supported*. Those with equal postitions will be randomized within those slots.

```cs
using BossRushAPI.Types;
using Terraria.ID;
using BRS = BossRushAPI.BossRushSystem;

// ...

AddBoss(5, new([NPCID.Retinazer, NPCID.Spazmatism]))
AddBoss(5, new([NPCID.TheDestroyer]))
AddBoss(6, new([NPCID.SkeletronPrime]))
AddBoss(1, new([NPCID.KingSlime]))
```

Consider the code above. Using this code, when the Boss Rush Event is toggled on, King Slime will spawn first as the first stage. Next, either the Twins or the Destroyer will spawn. For example, let's say the Twins spawned first. After defeating the Twins, Destroyer will spawn next. If Destroyer was spawned first instead of Twins, then the Twins will spawn next after the defeat of Destroyer. If they have the same position number, the system will randomize them in any order of spawning until all bosses registered in that position are exhausted, only then will the system proceed to the next position number.

## BossData Struct

The `BossData` struct contains all the necessary information to spawn the boss properly. Within it are more structs. This section will describe them one by one. You only need to pay attention to the constructors.

```csharp
public BossData(
    List<int> types,
    List<int> subTypes = null,
    Rectangle? spawnOffset = null,
    ModifiedAttributes? modifiedAttributes = null,
    SpawnAttributes? spawnAttributes = null,
    TimeContext? timeContext = null,
    PlaceContext? placeContext = null,
    Message? startMessage = null,
    Message? defeatMessage = null
)
```

### `List<int> types`

This is a required parameter. It is a list of NPC IDs that will be the basis of spawning the bosses at the start of the Boss Rush Stage.

Modded content is also supported so long as the type given to this parameter is correct. One may use tModLoader's `ModContent.NPCType<ModNPC>()` to get the NPC ID of a modded NPC.

For example, `[NPCID.Spazmatism, NPCID.Retinazer]` will spawn the Twins. `[NPCID.King]` will spawn King Slime.

For modded content, tModLoader has a [comprehensive guide](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content) on how to get the NPC ID of a modded NPC.

The bosses here are required to be defeated by players to progress to the next Boss Rush Stage.

### `List<int> subTypes = null`

Optional parameter that also represent a list of NPC IDs. These are NPCs that are tracked through a boss rush stage. These NPCs are also required to be defeated to progress to the next Boss Rush Stage. The key differences from the required `types` parameter are as follows.

1. They will not be spawned by the Boss Rush System at the start of the Boss Rush Stage.
2. They will be tracked by the Boss Rush System if they are spawned through boss logic or other phases of the stage.

These are compatible with bosses with *transforming types*, or boss minions. For example, if we use `[NPCID.KingSlime]` for `types` and `[NPCID.BlueSlime]` for `subTypes`, then the system will track all blue slimes that is spawned from King Slime, and King Slime and all blue slimes must be defeated in order to progress to the next stage.

If the parameter is null, then the system will not track any subtypes.

### `Rectangle? spawnOffset = null`

This is an optional parameter that represents the offset of the boss from the *target* player. It is a rectangle because the spawn offset is randomized. It selects a random point within the rectangle to use as a spawn position.

The *target* player will always be the one with the highest `aggro` stat. If there are multiple players with the highest `aggro` stat, then the target will be randomly selected among the players with the highest `aggro` stat.

The basis of the offset is the target player's `Center`. If we have a `new Rectangle(0, 0, 100, 100)`, then it will look like the the image below:

![Spawn Offset Visual](https://github.com/tieeeeen1994/tModLoader-BossRush/blob/main/Others/spawn-offset.png?raw=true)

### `ModifiedAttributes? modifiedAttributes = null`

The `ModifiedAttributes` struct stores the buffs in stats. It contains boosts (or nerfs) for damage, defense and life only.

WIP

## When to add the Bosses

WIP
