# Adding Boss to Boss Rush Event

This page will show you how to add a boss to the Boss Rush Event powered by the Boss Rush API.

## Introduction

It's important to know how the Boss Rush System Queue works first. The system has a `Queue<BossData>` private field that is used to spawn the bosses in a certain order. Boss Rush System exposes a public method that will be the main interface for adding bosses into the queue.

As an additional note, if there is a need to read the queue into your mod, it is advised to store it into a separate data structure as the bosses are stored. This is to prevent any issues that may arise from direct manipulation of the queue.

## Adding a Boss into the Queue

```csharp
void BossRushSystem.AddBoss(float position, Types.BossData data)
```

The above method is exposed by the Boss Rush System. It is the only way to add a boss into the queue. The method requires two parameters: the position of the boss in the queue and the `BossData` struct that contains all the necessary information to spawn the boss properly.
