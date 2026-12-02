# Lost in the Lab: handoff for the Unity port

This file briefs a new Claude session working in the Unity project. The WebXR prototype it describes is finished
enough to be the reference for how everything should feel. Its full source is one file:
https://github.com/ande55/lost-in-the-lab/blob/main/index.html (live at https://ande55.github.io/lost-in-the-lab/).
When this document and that source disagree, the source wins.

## The game

A VR game for Quest 3. A professor has been shrunk to about 4 cm (roach size) in a 1990s school science classroom.
The switch that broke off the shrinking machine is on top of the tall cabinets; the player has to get up there.
Tone: between cosy-comedic and tense survival, with a 90s feel. The full game will add many puzzles and enemies;
the prototype proves the play space and core mechanics.

## Who does what

- The user owns art direction, models, story, gameplay ideas and all headset testing. They have used Unity before.
- Claude writes all game code and helps flesh out design.
- Claude cannot wear the headset. Comfort, scale and feel are the user's call; ask for headset notes, do not guess.

## Design rules the user has set

- **Grounded climbing.** Only things a 4 cm person could really climb: hanging cables, tacky spills, peeling tape,
  cloth (curtains, lab coats, backpack). No climbing arbitrary surfaces. The hand shows a cue when it can grip.
- **The grapple's limited reach is liked.** Keep it at 30 m (player scale).
- **Falls can kill.** The wingsuit and rope exist to make height survivable.
- **Desks are not in rows.** Project groups (a six-desk volcano table), pairs and loose singles at odd angles,
  chairs clear of desks.
- **Sunlight must not glare.** Shafts and window brightness were toned down twice.
- **Day length:** 20 minutes per full cycle.
- Useful items need a visible highlight until real models make them readable.

## Scale and units

The prototype builds the room at real size and multiplies by 40, so "player metres" below are real metres x 40.
In Unity, prefer the opposite: keep the room at real scale and scale the XR rig to 1/40 (rig scale 0.025),
then convert the numbers below by dividing distances and speeds by 40. Check near-clip and physics settings at that scale.

| Thing | Value (player scale) |
|---|---|
| Room | 14 m x 8 m x 3.2 m real (560 x 320 x 128 player metres) |
| Player body | 0.5 m wide, standing height from headset |
| Walk / sprint | 5 / 9 m/s |
| Jump speed / gravity | 7 m/s / 20 m/s2 |
| Step-up height | 0.5 m |

## Mechanics to port (all working in the prototype)

**Locomotion.** Left stick walks relative to head yaw, click to sprint. Right stick snap-turns 30 degrees about the head.
A or X jumps. A puddle slows walking to 45%.

**Climbing.** Grip near a climbable surface (within 0.4 m) latches; the body moves opposite to the hand. Only the head
collides while climbing. Letting go with the head above a ledge (within 2 m sideways) steps the player onto it;
otherwise they keep the fling velocity (capped at 9 m/s). Holding grip while airborne near a climbable catches it.

**Grapple.** Crafted. Trigger fires along the controller; range 30 m; reels the chest to the hook at 16 m/s. Within 6 m
of the top of the hooked object the player hauls themselves onto it. An aim line turns green on a valid target.

**Rappel.** If the grapple hooks something at the player's feet (within 6 m, not above chest), it ties off instead.
The hook slides to the nearest lip. The rope takes up slack while walking, holds when taut, bends over the edge the
player went over, and pays out to 34 m. In the air: stick back lowers at 7 m/s, forward climbs (only after the stick
has been centred once), centred holds. No fall damage while roped.

**Fall damage.** Landing slower than 13 m/s is free; 24 m/s or more is fatal; linear in between. Health regenerates
6 per second after 5 seconds. Death returns the player to the last place they stood for over a second.

**Wingsuit.** Crafted. While falling, arms spread wider than 1.1 m glides at 12 m/s forward and 3 m/s sink; the height
difference between hands banks the turn. A desk fan on the tall cabinets makes a wind zone that carries a glider level.

**Backpack.** Releasing a held item over either shoulder stows it. Gripping there empty-handed takes one out, or
shows a small tray to choose from when the pack holds several.

**Crafting.** Hold one part in each hand and bring them within 0.6 m.

| Result | Parts | Where the parts are |
|---|---|---|
| Grapple | Paperclip + string | Floor by the start; on the lab table (climb the hot-plate cable) |
| Spear | Toothpick + pin | Both on the floor between the lab tables |
| Wingsuit | Glove scrap + toothpick bundle | Island counter (climb the tacky spill); a student desk (climb the backpack) |

Planned, not built: shard blade, thimble helmet, match torch, parachute, battery zapper, jetpack.

**Spear.** A held item. A forward thrust of the tip faster than 1.5 m/s into the roach is a hit.

**Roach.** About 2.3 m long at player scale. Walks a loop of the lab-end floor at 3.4 m/s in stop-start bursts.
Sees the player within 18 m with line of sight, hears within 6 m, only at floor level. Chases at 7.2 m/s, bites for
20 health with a knockback every 1.8 s, runs under furniture. If the player climbs it waits underneath for 5 s.
At night it sees 50% further and runs 20% faster. Three spear hits kill it; each hit makes it flee for 3.5 s;
a new one appears after 60 s.

**Day and night.** Dawn, day, pink-purple dusk, moonlit night. Light shafts and striped pools from the window blinds.
At night: a terrarium heat lamp, one live CRT, an exit sign and blinking alarm and computer lights.

## The room

Long classroom. Chalkboard, teacher's desk and student desks at one end; lab tables, an island counter, an L-shaped
corner desk with double sink, stacked boxes, a fire extinguisher and tall glass cabinets at the other. One long wall
has five windows with blinds and floor-length curtains; the opposite wall has a counter with CRT computers, a
skeleton, the door, an eyewash station and lab coats on hooks. Planets hang from the ceiling.

The intended route: floor -> lab table (cable) -> island counter (spill) -> student desk (backpack, then grapple) ->
stacked boxes -> fire extinguisher -> top of the tall cabinets -> switch at the far end -> glide down.

## Art

- The user bought **Dekogon "School VOL.3 - Science Lab"** from the Unity Asset Store and imported it into this
  project. Build the classroom from its pieces using the layout above.
- `Assets/Other Items GLB format` holds extra Quixel Megascans items as GLB files, to use alongside the pack.
- At 4 cm, ordinary textures blur. What worked in the prototype: small repeating surface swatches in real-world units,
  a finer close-range layer, slow colour variation to hide the repeat, and real geometry for small things
  (drawer gaps, handles, hinges, bevels). Expect to add detail textures to hero surfaces.
- Keep purchased assets out of any public repository. Use a private repo for this project.

## First steps in Unity

1. Read the Unity CLI's own guide (`unity skill show`) before relying on it; it is new.
2. Check the project state: Unity 6.3 LTS, VR template (URP, XR Interaction Toolkit, OpenXR). The user saw
   "invalid signature" warnings on Unity Registry packages in the Package Manager; investigate before removing anything.
3. Switch the platform to Android and set up Quest support (OpenXR Meta Quest feature, Oculus Touch profile,
   IL2CPP, ARM64, Vulkan, ASTC, linear colour).
4. Put the project under Git with a Unity `.gitignore`, in a private repo.
5. Build the room from the Dekogon pack, then port the player rig: walking, climbing and grapple first.
6. Get a build onto the Quest and have the user compare its feel with the web version before porting the rest.
