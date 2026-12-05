# Models

| File | What it is | Used by the game? |
| --- | --- | --- |
| `survivor.glb` | The player character: `Main_Character_Male_Animations.glb` (Blender export). Textured PBR mesh (35.7k vertices), 65-bone Mixamo rig (`mixamorig:*`), 12 animations. | Yes. `index.html` loads it at start-up. If that fails it tries `survivor.gltf.json` (used by the Claude archive copies, which can't serve `.glb`), then the built-in placeholder. |
| `source/survivor_animated_mixamo.glb` | Previous character (Meshy survivor, v0.4). | No, kept for reference |
| `source/survivor_static_textured.glb` | Previous character, static textured mesh. | No, kept for reference |

## The character at a glance

- About 1.8 m tall, feet at the origin, facing +Z. The rig is in centimetres (armature scale 0.01), so anything parented to a bone has to undo that scale (see `grip` in `index.html`).
- The clip names from the Blender export are generic, so the game maps them by what they do (`CLIP` in `index.html`):

| Clip | Length | What it is | In game |
| --- | --- | --- | --- |
| `idle` | 7.33 s | Idle | Standing still |
| `NlaTrack` | 2.17 s | Jump in place | Jump and fall, driven by vertical speed |
| `NlaTrack.001` | 1.03 s | Walk (root motion 1.7 m) | Slow walking, crouch walk (with a lean) |
| `NlaTrack.002` | 0.73 s | Run (root motion 3.2 m) | Normal movement and sprint (played faster) |
| `NlaTrack.003` | 3.00 s | Three-hit melee combo | Not used yet |
| `NlaTrack.004` | 1.50 s | Single overhead strike | Swing, upper body only |
| `NlaTrack.005` / `.006` | 0.67 s | Strafe run, each side | Not used yet |
| `NlaTrack.007` / `.008` | 1.03 s | Strafe walk, each side | Not used yet |
| `NlaTrack.009` / `.010` | 0.93 s | Turn in place | Not used yet |

- Most clips carry root motion on `mixamorig:Hips`. The game flattens the horizontal part at load (and caps the jump's baked rise) because the simulation moves the player.
- Still missing (see the Animation List doc): crouch idle and crouch walk, gather/chop/mine, eat, build, craft, block, dodge, hit reaction, death. Tools attach to `mixamorig:RightHand`.
