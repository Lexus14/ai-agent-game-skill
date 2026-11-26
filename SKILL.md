---
name: "ai-agent-game-skill"
description: "Paket 71 skill agent untuk game development (di luar Roblox): Godot, Unity, Unreal, web engines (Three.js, Phaser, PixiJS), engine lain (Bevy, Defold, Love2D, Pygame, Ebitengine), disiplin game dev (game AI, level design, audio, shader, save system, dll), genre (RPG, FPS, platformer, roguelike, dll), dan workflow rilis (Steam, itch.io, game jam). Pintu masuk: baca SKILL.md sub-skill yang relevan di paket ini."
---

# AI Agent Game Skill — Paket 71 Skill Game Development

Satu paket berisi 71 skill game development non-Roblox, terorganisir per kategori. Setiap sub-folder adalah skill mandiri dengan `SKILL.md`-nya sendiri. Skill Roblox terpisah di repo `agent-skill-game-roblox`.

## Kategori

| Folder | Isi |
|---|---|
| `godot/` (16) | GDScript, C#, nodes/scenes, physics, tilemap, shaders, multiplayer, export, UI, animasi, audio, resources, signals, movement 2D, 3D essentials, headless testing |
| `unity/` (9) | C# scripting, physics, animation, input system, NavMesh, ScriptableObjects, tilemap 2D, build pipeline, build size |
| `unreal/` (6) | Blueprints, C++ gameplay, behavior trees, Niagara, enhanced input, packaging |
| `web-engines/` (6) | Three.js (scene, materials/lighting, glTF), Phaser (core, arcade physics), PixiJS rendering |
| `other-engines/` (4) | Bevy ECS, Defold, Love2D, Pygame |
| `ebitengine/` (1) | Ebitengine game (Go) |
| `disciplines/` (15) | Game AI, behavior trees/utility AI, level design, game feel, camera, input, audio design, dialogue, save systems, shader programming, procedural generation, physics tuning, performance optimization, game UI/UX, create game assets |
| `genres/` (9) | RPG, FPS shooter, platformer, puzzle, roguelike, survival crafting, tower defense, card game, visual novel |
| `workflows/` (5) | Prototype fast, game jam, game docs, Steam publish, itch publish |

## Cara pakai

1. Tentukan kategori dan sub-skill yang cocok dengan permintaan user.
2. Baca `SKILL.md` di folder sub-skill itu dan ikuti instruksinya. Path di dalam sub-skill relatif terhadap folder sub-skill tersebut.

## Cara install

- **Sebagai satu paket:** salin folder ini ke `~/workspace/custom-skills/ai-agent-game-skill/`.
- **Sebagai skill terpisah:** salin masing-masing sub-folder skill ke `~/workspace/custom-skills/`.

Sumber: gamedev-skills/awesome-gamedev-agent-skills (folder skills/, di luar roblox-*).
