# Models

| File | What it is | Used by the game? |
| --- | --- | --- |
| `survivor.gltf.json` | The player character, game-ready: the animated Meshy GLB converted to glTF JSON with its data embedded. Same mesh, texture, skeleton and animations. | Yes. `index.html` loads it at start-up; if it's missing, the game uses a built-in placeholder. |
| `source/survivor_animated_mixamo.glb` | Original export: `Meshy_AI_survivor_barehands_character_20261202_animated_mixamo_All_animation.glb`. Textured mesh, 44-bone Mixamo rig (`mixamorig:*`), 7 animations. | Source for `survivor.gltf.json` |
| `source/survivor_static_textured.glb` | Original export: `Meshy_AI_survivor_barehands_character_20261202_texture.glb`. The same textured mesh with no rig or animations. | Reference only |

## The survivor at a glance

- Height 1.7 m, feet at the origin, facing +Z (matches the Style Sheet's technical rules).
- Animations, all in place except one:

| Animation | Length | In game |
| --- | --- | --- |
| `Running` | 0.63 s | Normal movement |
| `run_fast_7_inplace` | 0.87 s | Sprint |
| `Walking` | 1.03 s | Crouch walk; a frame at 0.1 s is the stand-in idle |
| `Run_03` | 0.80 s | Not used |
| `walking_2_inplace` | 1.17 s | Not used |
| `Injured_Walk` | 8.67 s | Not used |
| `Injured_Walk_Backward` | 1.63 s | Not used: has root motion (moves 1.2 m back) |

- Still missing (see the Animation List doc): idle, jump, melee swing or chop, crouch, gather. Tools attach to `mixamorig:RightHand`.

## Why `.gltf.json`

The Claude artifact host couldn't serve `.glb`, so the build loads the glTF JSON form. GitHub Pages serves `.glb` fine, so a later build can switch back to `source/survivor_animated_mixamo.glb` (change the `ImportMeshAsync` call in `index.html`) and save about 1.4 MB of download.
