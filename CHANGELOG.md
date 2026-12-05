# Changelog

## v0.7.1 · map

- M opens a map of the area you're in: shaded terrain, water, roads, the A–F × 1–6 grid, POIs (orange when they have loot this run), exits (hidden ones once found), ladders, your dropped bag and you. At the Haven it shows the base site, defense ring, stations and what you've built. Mute moved to N.

## v0.7 · the Forest

- Travel to the Forest from the extraction pad; random entry (south road, west trail, north service road, east ridge path).
- Layout from the Level Design Tracker paper map: creek from C1 to D6 (wadeable, slows you), road bridge (C4), giant fallen tree (C2, walkable), gravel ford stepping stones (C3), footbridge (D5), logging road with the tower spur, side trails, meadow, steep ravine along the east edge (F1–F2, fall damage), dense woods.
- 6 POI slots (Hunter's cabin, Ranger lookout tower with a ladder to the platform, Abandoned campsite, Crashed medevac helicopter with its tail rotor up high, Moonshine still, Old sawmill); 3 active per run with themed crates.
- Exits: East road checkpoint and Logging truck landing (15 s), hidden Thicket deer trail (8 s).
- Resources: choppable trees near paths and POIs, fiber, berries, mushrooms, a few creek rocks; 9 cluster spots (deadfall wood stands, fiber patches, game-trail snares), 6 filled per run.
- Lucky cache (1 in 8): hollow log, ravine floor, or creek-mouth rocks.
- New items: animal hide, bone, raw meat, wild herbs, hardwood, copper wire, honey, feathers, empty jar, venison, old-growth heartwood; campfire recipe for roasted meat.
- Quarry fix: clay, sand, pallets and shrubs can now be picked (node lookup bug).

## v0.6 · the Quarry (first low-risk area)

- Travel from the Haven's extraction pad to the Quarry; a random entry point each run (south haul road, west track, north ridge trail, east rail spur).
- Layout from the Level Design Tracker paper map: terraced open pit with sheer bench walls, flooded pit lake with a sunken excavator, haul road, rim road, switchback ramp to the pit floor, west-rim ladder, conveyor up to the rock crusher, rail spur and boxcar, boundary hills.
- 6 POI slots (Foreman's office, Collapsed mine entrance, Workers' trailer camp, Pit equipment yard, Explosives magazine, Rock crusher plant); 3 active per run with at least one in the pit; active slots have a crate with themed loot.
- Iron and copper ore nodes only in the pit (3–4 of 6 per run, need the stone pickaxe); stone outcrops, clay banks and sand piles (6 of 9 per run); loose rocks; pallets and dead shrubs for a little wood.
- Lucky cache (1 in 8 runs) at one of three spots.
- Exits: Main gate checkpoint and Truck loading bay (15 s), hidden Drainage culvert (8 s, shown once found). HUD lists exits with distance and direction.
- Swimming (slow, no fighting), steep walls you slide down, fall damage, blackout with a bag drop you recover next visit.
- 15 new items with icons from the icon set: scrap metal, clay, sand, rubber, tin can, glass bottle, ration chits, iron ore, flint, matches, coal, copper ore, bearings, first aid kit, gold nugget.
- No enemies yet, so active POIs have loot but no defenders; POI variant dressing and event spots are not in yet.

## v0.5.3 · jump fix

- Jump pose is sampled straight onto the bones each frame instead of through a paused animation group; added a short landing dip on touchdown.

## v0.5.2 · speeds and crouch key

- Walk 4 m/s (walk clip), run 7.75 m/s with Shift (run clip, stamina), crouch 2 m/s.
- Left Ctrl toggles crouch (C still works). Leaving the page mid-game asks first (Ctrl+W guard).

## v0.5.1 · walk and run

- W walks (2 m/s) with the walk animation; hold Shift to run with the run animation; crouch is slower than walking. (Speeds changed again in v0.5.2.)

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
