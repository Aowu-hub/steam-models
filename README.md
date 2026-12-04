# 🗃️ steam-models

3D models (.glb) for **STEAM Playground** — loaded by the app's ThreeKit (`K.models.load('kind/name')`) from GitHub Pages, with jsDelivr as the backup.

© STEAM Playground, all rights reserved — except the models marked CC0 below, which keep their own CC0 licence (thank you!).
Models made with AI tools (Meshy · Tripo) follow those tools' terms for the account that made them.
Please don't re-host these files; this repo is written ONLY by the private `aowu-hub/steam-source` CI (`tools/models/models.mjs`), never by hand.

| Model | Size | Triangles | Licence | Credit |
|---|---|---|---|---|
| `props/barrel` | 27 KB | 207 | CC0 | Kay Lousberg (KayKit Dungeon Remastered) · github.com/KayKit-Game-Assets/KayKit-Dungeon-Remastered-1.0 |
| `props/chest` | 47 KB | 728 | CC0 | Kay Lousberg (KayKit Dungeon Remastered) · github.com/KayKit-Game-Assets/KayKit-Dungeon-Remastered-1.0 |

- `manifest.json` = name → hashed file · bytes · sha384 · triangles · licence. A hashed file never changes; the build keeps the previous set one more round.
- Gate: only .glb / .png / .json / .md · ≤ 2 MB per model (VRM ≤ 6 MB) · metadata stripped · WebP textures ≤ 1024 px · meshopt compression.
