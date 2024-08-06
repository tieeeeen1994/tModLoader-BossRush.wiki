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

```

WIP

## When to add the Bosses

WIP
