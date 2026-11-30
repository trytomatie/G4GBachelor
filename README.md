<p align="center"><img src="docs/banner.png" width="600" alt="Gone 4 Good"></p>

<p align="center"><b>A co-op zombie horde shooter that quietly adapts its difficulty to each player.</b><br>
Bachelor thesis project · Unity 6 · Netcode for GameObjects</p>

---

## What is it?

Gone 4 Good is a cooperative first-person horde shooter in the spirit of Left 4 Dead. You and your friends fight
your way through hordes of zombies, pick up weapons and med packs, and revive each other when someone goes down.

I built it for my bachelor thesis, **"Dynamic Difficulty Adjustment in Cooperative Survival Shooters"**
(Hochschule Ansbach, 2025). The question behind it: how do you keep a co-op game fun when the players in one
group have very different skill levels? Gone 4 Good answers that by giving **every player their own difficulty**,
inside the same match.

## How the difficulty adjustment works

**1. Get to know the player.** Before the real game starts, each player plays through a short onboarding:

- a **player-type questionnaire** based on the Bartle taxonomy (competitive, casual, team player, explorer)
- three **skill tests**: a hostage situation that measures accuracy and headshots, a reaction test, and a
  survival test against a horde

The results are combined into a starting difficulty level from 1 (easiest) to 7 (hardest).

**2. Adjust each player separately.** Every player carries their own difficulty level, synced over the network.
It changes how the game treats *that* player, without the others noticing:

| Lever | What it changes |
|---|---|
| Damage taken | how much damage the player receives and how often they can be hit per second |
| Enemy attention | how likely zombies are to pick this player as their target |
| Zombie speed | how fast zombies run once they are chasing this player |
| Aim assist | how forgiving the player's shots are |
| Execute threshold | when weakened zombies die outright from this player's hits |
| Crowding | how closely zombies are allowed to swarm around the player |

The level can go up or down during play.

**3. Pace the match with a director.** Like the AI Director in Left 4 Dead, a director controls the rhythm of the
match in three phases: **build-up**, **peak** and **relax**. It spawns zombies on the NavMesh near the players
but outside their field of view, so hordes never pop in on screen.

**4. Measure everything.** A performance tracker records shots fired, hits, headshots, kills, damage dealt and
taken, times downed and distance moved per player and per section, and saves it as JSON for the evaluation in
the thesis.

## Features

- Online co-op with **Netcode for GameObjects** and **Unity Relay**: no port forwarding, just share a join code
- Melee and ranged zombies, each with their own AI
- Rifles and shotguns, med packs, items and doors
- Down-and-revive system for teammates
- Tutorial level that introduces the controls and the revive mechanic
- Options menu, floating damage numbers, damage indicators

## Tech

Unity 6 · URP · C# · Netcode for GameObjects · Unity Relay · NavMesh AI

The gameplay code is in [`Gone 4 Good/Assets/Scripts`](Gone%204%20Good/Assets/Scripts), the multiplayer and DDA
code mostly in [`Scripts/NewScripts`](Gone%204%20Good/Assets/Scripts/NewScripts), for example
[`DDAData.cs`](Gone%204%20Good/Assets/Scripts/NewScripts/DDAData.cs),
[`Director.cs`](Gone%204%20Good/Assets/Scripts/NewScripts/Director.cs) and
[`PerformanceEvaluationHandler.cs`](Gone%204%20Good/Assets/Scripts/NewScripts/PerformanceEvaluationHandler.cs).

Third-party packages (effects, sound and art assets) are under `Gone 4 Good/Assets/3dPartyAssets` and belong to
their respective authors.
