# Changelog

## v0.5.1 · walk and run

- W now walks (2 m/s) with the walk animation. Before, normal movement was a jog that showed a slowed-down run.
- Hold Shift to run (5.5 m/s, uses stamina) with the run animation.
- Crouch walk is slower than walking (1.4 m/s).

## v0.5 · new main character

- New player model: `Main_Character_Male_Animations.glb`, now `models/survivor.glb` (loaded straight from the `.glb`, which GitHub Pages can serve).
- Real animations instead of stand-ins: idle, walk, run (normal speed and sprint), jump and an overhead melee strike.
- Root motion is stripped from the clips at load, so the game still controls movement and the feet don't drift.
- The jump pose follows the physics (crouched takeoff, tucked at the top, legs down for landing). Walking off a ledge plays the falling half.
- Swings play the strike on the upper body only, so the legs keep walking during a swing. The hit lands on the downstroke.
- Held tools are counter-scaled for the new rig (it's in centimetres), so the club, hatchet and torch show at the right size.
- Crouch still uses the walk clip with a forward lean; the gather bend and torch pose are unchanged.

## v0.4 · the Haven (first GitHub build)

- Moved the game from a Claude artifact to this repo, published on GitHub Pages.
- Version number and a bug report link on the title screen.
- Third-person follow camera, gathering, crafting at the workbench and campfire, food buffs, building (floor, wall, door, roof, stash box) and day/night.
- Added the Meshy survivor model (`models/survivor.gltf.json`) and its original GLB exports in `models/source/`. The game now uses the real character instead of the placeholder.
