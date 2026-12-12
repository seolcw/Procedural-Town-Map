# Procedural Town Map

A Unity practice project that generates a small 2D town on a 30 x 30 grid. A cat wanders along the generated roads, and the player walks them with a stick that points at the mouse. Made as a study for a cat-catching game.

Unity 6 (6000.0.56f1), C#

## How the map is built

1. **Place buildings.** Random house blocks, then single houses, then parks and playgrounds. A spot is skipped if it is already taken.
2. **Lay roads.** Empty cells around every house and park become road.
3. **Join the roads.** BFS groups the roads into separate islands. The closest cells of two islands are found by Manhattan distance and joined with an L-shaped road, until one network is left.
4. **Pick the road tile.** Each road cell counts its connected neighbors to choose a straight, corner, T, crossroad or dead-end tile and its rotation.

## Code

| Script | What it does |
|---|---|
| [MapGenerator](Assets/Scripts/MapGenerator.cs) | All of the steps above |
| [CatAI](Assets/Scripts/CatAI.cs) | Coroutine that picks a random neighboring road cell and only turns back at a dead end |
| [PlayerController](Assets/Scripts/PlayerController.cs) | Keyboard movement, limited to road cells |
| [CatStickController](Assets/Scripts/CatStickController.cs) | Keeps the stick beside the player, pointing at the mouse |
| [Cell](Assets/Scripts/Cell.cs), [HouseBlock](Assets/Scripts/HouseBlock.cs), [DecoBlock](Assets/Scripts/DecoBlock.cs) | Grid cell and block data |

## About this repository

This repository holds the C# scripts only. The art came from third-party packs (City Pack, Free Japanese City Game Assets) and is not included, so the project does not run as is.

The code is under the [MIT License](LICENSE).
