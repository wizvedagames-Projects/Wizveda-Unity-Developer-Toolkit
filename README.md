# Wizveda Unity Developer Toolkit

**Unity 6 · C# · MIT · 0.1.0-preview.1**

Build a small survival encounter with a reusable enemy pool, timed waves and a target. Use individual components independently in your own scenes.

This is an initial preview. Unity compilation and device testing are pending. The demo uses built-in primitives and requires no commercial game assets.

## Try it in an empty scene

1. Extract the source outside your Unity project. In Unity 6 open **Window → Package Manager**, use **+ → Install package from disk** and choose the root `package.json`.
2. Once the package is published at the repository root, you can also install by Git URL with Git installed.

   ```text
   https://github.com/wizvedagames-Projects/Wizveda-Unity-Developer-Toolkit.git
   ```

3. Open an empty 3D scene without a camera or lights. Select **Tools → Wizveda → Create Wave Demo**. Choose a landscape Game view and press Play.
4. Watch spheres approach the central cylinder from eight directions. They disappear on arrival and return from the pool. Move Goal in the Scene view during play to redirect the enemies. Keep it within sight.
5. Set the pool capacity to 1 before starting to see spawns wait for the previous sphere. Exit Play Mode before editing the scene permanently.

## Components

| Component | Purpose |
| --- | --- |
| PrefabPool | Reuse a bounded number of instances |
| WaveSpawner | Rotate through spawn points in timed groups |
| SeekTarget | Detect a nearby target and approach it directly |
| FrameBudget | Request a frame rate and measure achieved FPS |
| ProgressStore | Save versioned local level and coin data |
| PanelFade | Fade a CanvasGroup while gameplay is paused |
| GameAudio | Control looped music and one-shot effects |
| ToolkitMenu | Create spawn rings, snap objects and build the demo |

[Integration and testing](Documentation~/Guide.md) · [Contributing](CONTRIBUTING.md) · [Changes](CHANGELOG.md) · [Roadmap](ROADMAP.md)

Maintained by Wizveda Technologies Pvt Ltd. See the repository LICENSE for MIT terms.
