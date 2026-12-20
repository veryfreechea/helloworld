# Changelog

This file lists every change made to the project, from the first commit to the
latest. Entries are in order, oldest first. Each entry shows the commit and
what was asked for and what was added.

The game is now **Lensfire**. It was called **Skibidi Survivor** until the
rename in entry 23. It is a single-file pixel-art survival game in the
style of Survivor.io, with Skibidi Toilet characters. The game lives in
`index.html`. It is a fan game; Skibidi Toilet is a series by DaFuq!?Boom!.

---

## 1. `e6b3acc` Initial commit

- Started the repository with a `LICENSE`, a `README.md` and `.gitignore`.

## 2. `f185de8` Replace the Streamlit inventory app with a Skibidi Pac-Man game

- Removed the old Streamlit inventory app.
- Added the first browser game: a Pac-Man style maze game with Skibidi Toilet
  characters, playable in the browser.

## 3. `482bc5f` Make the game work better on iOS

- Fixed touch input and screen sizing so the game works on iPhone and iPad.
- Added controls that work with a finger drag instead of a mouse.

## 4. `34431a6` Replace the maze with the Skibidi Survivor arena game

- Replaced the Pac-Man maze with a Survivor.io style arena game.
- The player is a Cameraman of The Alliance in a closed arena.
- Skibidi Toilets come at the player. The player shoots by themselves; the
  player only moves to dodge and kite enemies.
- Toilets drop toilet-paper rolls when they die. Picking them up gives XP.
- XP levels the player up. Each level up gives a choice of upgrade cards.
- Added a health bar, XP bar, HP text, wave timer and kill count.
- Enemies get stronger over time and with the player's level.
- Added a start screen, a game over screen and a saved best survival time.
- Added small WebAudio sound effects made in code (no audio files).

## 5. `f518745` Add weapons, ultimates, enemy types, sprites and level breaks

- Added more weapons and the first ultimate forms. A weapon at max level can
  become a stronger ultimate form.
- Added more enemy types, each with its own sprite and behaviour, and bosses.
- Added new pixel sprites for the player, enemies, weapons and projectiles.
- Added a short break after a level up: enemies are pushed back, bullets are
  cleared and the timer stops for about 2 seconds.

## 6. `90fae9a` Add more weapons and passives, slow progress, cap ultimates at one

- Added more weapons and passive upgrades.
- Made levelling slower so a run lasts longer.
- Limited the player to one ultimate at a time at first.
- Added the Overclock system: weapons at max level can go past max level when no
  ultimate slot is free.
- Made enemies scale up as the run goes on.

## 7. `ef0f06d` Add a wave system and extra ultimate slots

- Added waves. Each wave has a fixed number of toilets; clear the whole wave to
  start the next one. Every 5th wave is a boss wave.
- Made each wave bigger than the last. A concurrency cap keeps too many enemies
  from piling up at once.
- Added extra ultimate slots: the player starts with 1 slot and earns more at
  higher levels. An extra slot screen lets the player convert an overclocked
  weapon or skip.
- The HUD shows the wave number and the number of enemies left.

## 8. `7f0b925` Make extra ultimate slots harder, buff weak weapons, match lore

- Extra ultimate slots now come every 9 levels after the first ultimate.
- Buffed weak weapons so every weapon is usable.
- Renamed weapons, ultimates, passives and enemies to match Skibidi Toilet
  lore (The Alliance: Cameramen, Speakermen, TV Men; G-Toilet, Chief Scientist
  Toilet, Astro Trooper, Overloaded Core Toilet and so on).
- Added descriptions and names in the README.

## 9. `80df3c5` Redraw all weapon, projectile and enemy sprites for the new names

- Redrew all weapon, projectile and enemy sprites to match the new lore names.
- Added unique details: a scientist coat and glasses, a visor and cannon, core
  glow, shoulder cannons on G-Toilet 2.0 and 3.0, and more.

## 10. `a88831b` Remove the on-screen arrow keys and fill the whole screen

- Removed the on-screen arrow pad.
- The game canvas now fills the whole screen, and the HUD and overlays sit on
  top of the game.
- Move by dragging anywhere on the screen.
- The game resizes when the phone turns or the window changes size.

## 11. `911b1c6` Pixel font, title card, settings panel, wave heal and HP regen

Asked for:
- Gain 10 HP at the end of every wave.
- Start with 1 HP regeneration per second.
- A cool title card with only "press to start" (no long text block).
- Replace the bottom controls text with a pixel-icon settings button.
- Make all text in the game pixel-themed.
- Add many settings with simple controls at the top.

Added:
- **Wave heal**: clearing a wave heals 10 HP (up to max HP) and shows
  "WAVE n CLEAR! +10 HP".
- **HP regeneration**: the player starts with 1 HP per second. Repair Crew
  cards add more.
- **Title card**: the start screen shows a big pixel "SKIBIDI" (pink) and
  "SURVIVOR" (yellow) logo with a chunky outline and shadow, and a blinking
  "TAP TO START". The old long start text is gone.
- **Pixel fonts**: Press Start 2P for the title and headings, and Silkscreen for
  all other text, card text, bars and floating canvas text. Both fonts are free
  under the SIL Open Font License. The font files are in the repo
  (`pixel-title.woff2`, `pixel-text.woff2`, `pixel-text-bold.woff2`).
- **Settings button**: a pixel gear button in the bottom right corner replaces
  the bottom hint text. The icon was drawn from pixel blocks.
- **Settings panel**: opens over the game and freezes it while open. Settings
  are saved in the browser. Escape or Enter closes it.
- Settings at this point: quick toggles (sound, vibrate, shake, scanlines);
  sliders and choices for volume, particles, zoom, drag size, difficulty;
  toggles for floating text, ground grid, auto-pause; buttons for fullscreen,
  reset best and reset defaults. Vibration on damage was added.

## 12. `ca1ce6a` Split settings into simple and advanced

- Renamed the panel headers to **SIMPLE SETTINGS** at the top and **ADVANCED
  SETTINGS** at the bottom.
- Put the advanced rows in their own bordered box to show the split.

## 13. `3ec2420` Centre the gear icon and add UPGRADE PAUSE

- Tried to fix the off-centre gear icon and removed a stray white pixel.
- Added an **UPGRADE PAUSE** setting for the 2 second freeze after picking a
  level up card. It was off by default: when off, the game goes straight back
  to play with a 0.4 second shield.

## 14. `1cc3115` Draw the gear on a centred canvas with a new shaded sprite

- The old gear used CSS `box-shadow` pixels anchored at the top left, so it was
  off centre on iPhone vertical screens.
- The gear is now a 16x16 pixel canvas sprite, scaled to 32px with sharp pixels
  and placed in the exact centre of the square with `left: 50%; top: 50%;
  transform: translate(-50%, -50%)`. It stays centred at any screen size.
- New gear art: four teeth, a clean 4x4 centre hole and three shading tones
  (bright top left, steel body, dark bottom right).

## 15. `d12accd` Embed the pixel fonts inside `index.html`

- The fonts were loaded from separate `.woff2` files next to `index.html`.
  When the game ran as one HTML file (opened from Files, sent to a phone, or
  served without the other files), the browser could not load them.
- The three fonts are now embedded inside `index.html` as data in the CSS, so
  the game is one self-contained file again. The embedded data matches the
  original files byte for byte. The `.woff2` files were kept in the repo for a
  while after this change, then removed later (see entry 22).

## 16. `6f43c41` Scale all UI text and panels with the screen

- Added a `--ui` scale value set from the screen size:
  - Phones (portrait and landscape): 1.0 (same size as before).
  - iPad landscape (1024x768): 1.23.
  - Laptop (1280x720): 1.33.
  - Desktop (1440x900): 1.58.
  - Desktop (1920x1080): 2.0.
  - 1440p and bigger: capped at 2.2.
- Every HUD label and value, bar, title, card, button, gear button and settings
  panel row and slider now uses this scale.
- The HUD and bars sit in a centred column on wide screens instead of
  stretching across the whole width.
- The title card outline and shadow scale with the title font.
- Added a small hover highlight for mouse users on desktop.

## 17. `0772a73` Stop floating text from overlapping and remove noisy messages

- New floating messages are placed above messages still on screen with a gap,
  so they never overlap.
- The same message refreshes instead of adding a copy.
- At most 5 messages show at once. The oldest small message is removed first to
  make room, so wave messages stay.
- Removed: "GO!" after a card pick, weapon pickup names, weapon level up and
  "OVERCLOCK LV n", "SLOT SAVED!" and "ULTIMATE SLOT SAVED!".
- Kept: "WAVE n", "WAVE n - BOSS!", "WAVE n CLEAR! +10 HP", boss names, "BOSS
  FLUSHED!", "ULTIMATE: name!", "ULTIMATE SLOT +1!", "SECOND WIND!", and the red
  "-10" when the player gets hurt.

## 18. `93ed9cf` Turn shake off by default, remove scanlines and pause, add settings

- **SHAKE** now defaults to off.
- **DRAG SIZE** default lowered from 46 px to 40 px.
- **Removed scanlines**: the scanline overlay and its setting are gone.
- **Removed all pause features**: the P / Escape pause, the PAUSED screen,
  AUTO-PAUSE, UPGRADE PAUSE, and the "LEVEL CLEAR! TAKE A BREATH" break screen
  with its countdown, push-back and Space-to-skip. After a card pick the game
  goes straight back to play with a short 0.4 second shield. (The game still
  freezes while the settings panel is open, because that is a menu.)
- **New settings**:
  - **DAMAGE NUMBERS** (simple toggle): the "-N" numbers for damage.
  - **AUTO-AIM** (advanced choice): NEAREST, WEAKEST (lowest HP) or BOSS. It
    changes which enemy weapons target. BOSS only picks bosses inside the
    weapon's range.
  - **SHOW FPS** (advanced toggle): shows a frame rate counter in the top HUD.
- Simple settings: SOUND, VIBRATE, SHAKE, DAMAGE NUMBERS.
- Advanced settings: VOLUME, PARTICLES, ZOOM, DRAG SIZE, DIFFICULTY, AUTO-AIM,
  FLOATING TEXT, GROUND GRID, SHOW FPS, FULLSCREEN, RESET BEST, RESET DEFAULTS.

## 19. `c679051` Sprite-only hit flash, EPILEPTIC MODE and enemy damage numbers

- **Hit flash fix**: the flash used to paint every cell in the sprite box,
  including the empty cells, so the whole hitbox box flashed. Now only real
  sprite pixels flash (white, with dark outline pixels turning grey).
- **EPILEPTIC MODE**: new advanced toggle, off by default. When on it turns off
  the hit flash on toilets, the blink of an exploding toilet, and the player's
  blink while shielded.
- **Damage numbers on toilets**: the damage dealt now pops up next to the toilet
  that was hit, for example "-7", and follows the hit.
  - Fast repeat hits on the same toilet add up into one number for a moment.
  - Critical hits show the full doubled damage.
  - Numbers from toilets at the same spot stack so they do not overlap.
  - Each number drifts up and fades away. The count is capped at 24.
  - The DAMAGE NUMBERS setting controls these numbers and the red number when
    the player gets hurt.
  - Numbers are orange with a dark outline for readability.

## 20. `1a1abb4` Redraw the Cameraman (main character) sprite

- Replaced the old 12x12 sprite (an oval face with a glowing bar on top) with an
  18x18 pixel character that is clearly a Cameraman:
  - **Camera head**: boxy grey CCTV camera with a dark outline, a top knob, a
    red REC light, button details, and a round lens with dark glass and a cyan
    glow in the centre.
  - **Body**: skin-tone neck, blue suit with a light left side and dark right
    side, white shirt, red tie down the middle, skin-tone hands, a dark belt
    with a light buckle, dark trousers and grey shoes.
  - The sprite is 36x36 px on screen, and the shadow sits under the feet.

## 21. Adding this changelog

- Added `CHANGELOG.md` with this full history. It is a repo and is not
  part of the game.

## 22. Removing the separate font files

- Deleted `pixel-title.woff2`, `pixel-text.woff2` and `pixel-text-bold.woff2`
  from the repo. The game no longer uses them because all three fonts are
  embedded inside `index.html`.
- Updated the README and this changelog to match.

## 23. Renamed the game to Lensfire

- Renamed **Skibidi Survivor** to **Lensfire** everywhere in the game and repo:
  browser tab title, iPhone home screen name, default title text, README
  heading and this changelog.
- New start screen title card: one line reading **LENS** (pink) + **FIRE**
  (yellow) in the pixel title font, still with a blinking "TAP TO START".
- Renamed the saved data keys to `lensfire_best`, `lensfire_settings` and
  `lensfire_muted`. The game reads the old `skibidi_survivor_*` keys once as a
  fallback, so your saved best time and settings carry over.
- The Skibidi Toilet names inside the game (toilets, weapons, lore text) stay
  the same, because those are the characters of the fan game.

## 24. Map themes (the plain grid is gone)

- Added five arena maps. Each map has its own floor pattern, colours, center
  emblem and wall details:
  - **BUNKER**: dark steel plates with rivets, small vents, a camera lens ring
    in the middle and yellow hazard blocks on the top and bottom walls.
  - **SEWER**: green tiles with mossy puddles that glint, drain grates, a round
    manhole cover with cross bars in the middle, and slime dripping from the
    top wall.
  - **TV STUDIO**: purple checkerboard floor, tape crosses on the floor, a TV
    test card with pink, yellow and blue rings in the middle, and blinking
    studio lights on the top wall.
  - **SPEAKER STAGE**: warm wooden planks with seams, joints and knots, a big
    speaker grille with sound waves in the middle, and speaker dots on the
    walls.
  - **ROOFTOP**: grey concrete with puddles and cracks, a yellow helipad ring
    with a big "H" in the middle, and railing posts along all four walls.
- New **MAP** setting in ADVANCED SETTINGS: AUTO, BUNKER, SEWER, TV, STAGE or
  ROOF. It sits on its own line in the panel so all six buttons fit on phones.
- **AUTO** is the default and picks the next map on every wave (bunker, sewer,
  tv, stage, roof, then back to bunker). A fixed map stays for the whole run.
- Picking a map in the settings changes the floor right away. RESET DEFAULTS
  puts it back to AUTO.
- Maps are looks only: they do not block movement or change the arena size.
  The GROUND GRID setting still turns the whole floor map on and off.
- Updated the README settings list.

## 25. Slim Cameraman walk cycle, smaller pixels and richer maps

- Redrew the Cameraman as a slimmer 14x22 pixel sprite (was 18x18) so he no
  longer looks wide. Same look: grey camera head, blue lens, red REC light,
  blue suit, white shirt, red tie and belt buckle.
- Added a walking animation: two walk frames (one foot down, the other
  lifted) with a small body bob. He stands still when idle and animates when
  moving in any direction.
- Made the pixels a bit smaller on large screens: the view is now 640 units
  wide (was 480) and the zoom cap is 2.0 (was 2.5). Phones keep the same
  view, and pixels stay crisp.
- Fixed the MAP setting: the map now updates right away when you press DONE,
  and the drawing code picks the map for the current wave every frame, so it
  cannot show an old map again.
- Added much more detail to all five maps:
  - **BUNKER**: steel plate shine lines, corner rivets, vents, floor hazard
    marks, two dashed cable conduits, a 12-tick lens emblem, and yellow/dark
    hazard blocks along all four walls.
  - **SEWER**: puddles with ripple rings, grates with bolts and frames, moss
    clusters, brick walls, a pipe with joints and animated slime drips, and a
    riveted manhole emblem with a green glow ring.
  - **TV STUDIO**: static noise specks, tape crosses with bright centres, a
    film-strip wall with blinking lights and a red **ON AIR** sign, and a test
    card emblem with coloured rings and ticks.
  - **SPEAKER STAGE**: plank highlight seams, nails and grain dashes, a grille
    emblem with mesh dots, bolts and sound waves, and blinking bulbs along all
    four walls.
  - **ROOFTOP**: corner roof vents, two glass skylights, panel seams, rails
    with posts, blinking red corner beacons, and a dashed-ring helipad emblem.
- Updated the README map description.

## 26. Big detailed scenes inside every map

- Added large features on the arena floor itself, not just on the walls:
  - **BUNKER**: crossed yellow hazard walkways, four big floor vents, cargo
    crates with straps, a floor hatch with a ladder, painted floor text
    (B-07, ARMORY, EXIT) and two dashed cable conduits.
  - **SEWER**: a winding green canal that flows across the whole arena with
    moving ripples, stepping stones, two big drain pipes, and big moss
    patches.
  - **TV STUDIO**: painted TV colour bars top and bottom, a round camera
    dolly track around the center, coloured cables, six floor monitors with
    colour bars and animated static, soft spotlight pools and STUDIO 7 text.
  - **SPEAKER STAGE**: a red carpet runner with gold edges and diamonds,
    four speaker cabinets with cones, amber and grey cables, confetti, warm
    spotlight pools and LIVE text.
  - **ROOFTOP**: two rows of solar panels, a roof access stairwell with
    hazard stripes, yellow chevrons that point to the helipad, and big
    rain puddles with moving glints.
- The wave message now shows the map name (for example "WAVE 2 - SEWER"),
  so a map change is easy to see.
- All floor features are flat decals: they never block movement.
- Updated the README map description.

## 27. Map every 10 waves, new enemy art, card icons, faster enemies and a cleaner top bar

- AUTO map mode now changes the map every 10 waves instead of every wave.
  The wave message says NEW MAP when the map changes.
- Top bar now shows only four stats: WAVE, ENEMIES, TIME and LEVEL. The wave
  number and the enemies left are now separate numbers. The KILLS stat and
  the SHOW FPS setting were removed.
- Enemies are a little faster, and the Cameraman is faster too (116 speed),
  so the Cameraman can outrun every enemy easily.
- Added two new enemies: the Medic Toilet (heals nearby toilets) and the
  Laser Sniper Toilet (keeps a mid distance and fires fast pink bolts).
- Redrew every enemy sprite on a 16x16 grid (12x12 for the Parasitic Toilet)
  with an outline, shaded tank, face and bowl highlights. Redrew the boss
  sprites too.
- Added 12x12 pixel icons for all 12 weapons and all 13 passives. Level-up
  cards now show the icon for the card.
- Improved the knife, camera blast, shoulder dart, railgun bolt and plunger
  sprites with dark outlines and highlights.
- Made pixel text easier to read: larger HUD labels and values, larger card
  text and settings text, bigger wave and damage text on the canvas, and a
  dark outline on floating text.

## 28. Fix the map shifting off screen on first load

- Fixed the map looking misaligned or off screen when the HTML is opened for
  the first time. The game now checks the window size every frame and
  re-centres the camera on the player after any size change (first layout,
  phone rotation, address bar). The camera also re-centres itself in every
  draw, so a map can never use an old camera position.
- Fixed the level-up card icons sitting at the top-left corner of the screen.
  The full-screen canvas style now applies only to the game canvas, so card
  icons stay inside their cards.

## 29. Fix the blank map on the very first open

- The first frame is now drawn straight away at boot. Before, the map waited
  for the browser's animation callback. Some browsers and file previews skip
  or pause that callback on the first open, which left a blank map until the
  file was closed and opened again.
- Added a timer fallback: if animation frames stall for more than 70 ms, the
  game runs a frame itself every 100 ms. The loop also restarts on show,
  focus and visibility changes.
- GROUND GRID OFF now only hides the tile grid and small tile details. The
  map scene and the centre emblem always draw, so an old saved setting can
  no longer leave the map blank except for the borders.
- The view size now comes from the real canvas box first, not only the
  window size. It is checked every frame so the map always fits the screen.

## 30. Clearer toilet sprites and accurate card icons

- Redrew every enemy sprite so it reads as a toilet, not a man in a chef
  uniform. Each one now has a short narrow tank with a lid and flush lever,
  the head in the middle, and a wide bowl with a bright rolled rim, a seat
  shadow and a pedestal base.
- Enlarged the art grid: 20x20 for normal toilets, 14x14 for the Parasitic
  Toilet, 24x24 for the three bosses. Sprites draw about 20-25% bigger.
- Enemy shadows and the boss health bar now follow the real sprite height.
- Redrew all 12 weapon icons from the in-game art: the blue camera blast
  bolt, the steel knife, the blue laser beam with white core, the red plunger
  in a dashed orbit ring, the plunger with a return arrow, the grey rocket
  with red nose and fins, two cyan soundwave rings linked by a bolt, the blue
  flame cone, the white flash burst, the grey shoulder CCTV, the green acid
  puddle and the broken static ring.
- Redrew passive icons that did not match: Footage Recording is now the toilet
  paper roll from the game, Circular Lens is the camera lens, Focused Laser is
  a red reticle, Jetpack Boost shows twin tanks and flames, Metal Plates is a
  steel plate with a plus, and Core Overload is a cracked glowing core.

## 31. Ultimate slot gaps get shorter over time

- Extra ultimate slots now cost fewer levels each time. The gaps are 10
  levels after the first ultimate, then 5, then 4, then 3, and 3 levels for
  every later slot.
- Added `ULT_SLOT_STEPS` and `ultSlotGap()` and a `player.slotStep` counter to
  track which gap comes next. The old fixed 9-level timer is gone.

---

## Current game state (quick reference)

- **Goal**: survive waves of Skibidi Toilets in a closed arena.
- **Lives**: 100 HP. Start with 1 HP regeneration per second. Clearing a wave
  heals 10 HP. When HP hits 0, the run ends (unless a revive is owned).
- **Waves**: each wave has a set number of toilets. Every 5th wave is a boss
  wave. Enemy HP, damage and speed grow with level and time. In AUTO mode the
  map changes every 10 waves.
- **Top bar**: wave number, enemies left, time and level (only these four).
- **Healing cards**: Repair Crew (+regen), Field Repair (heal), Backup Unit
  (revive once), Core Armor (armor), and other passive cards.
- **Controls**: drag anywhere to move (keyboard: arrow keys or WASD). Press
  `1`-`4` or tap a card to choose a level up card. `M` turns sound on and off.
  `Space`, `Enter` or a tap starts and restarts. `Esc` or `Enter` closes the
  settings.
- **Danger**: you cannot pause a run. Settings freeze the game while the panel
  is open.
- **Saving**: settings and the best survival time are saved in the browser.

### Simple settings

| Setting | What it does | Default |
| --- | --- | --- |
| SOUND | Turn all game sound on or off. | ON |
| VIBRATE | Phone buzzes briefly when you take damage (phones that support it). | ON |
| SHAKE | Screen shake on big hits. | OFF |
| DAMAGE NUMBERS | "-N" numbers on hit toilets and the red "-N" when hurt. | ON |

### Advanced settings

| Setting | What it does | Default |
| --- | --- | --- |
| VOLUME | Sound level, 0% to 100%. | 70% |
| PARTICLES | Hit and death sparks: OFF, LOW or FULL. | FULL |
| ZOOM | Game view: FAR, NORMAL or CLOSE. | NORMAL |
| DRAG SIZE | Finger drag distance for full move speed (24-90 px). | 40 px |
| DIFFICULTY | EASY: enemy HP and damage x0.8. HARD: HP x1.25, damage x1.15. | NORMAL |
| EPILEPTIC MODE | Turns off hit flashes, exploding-toilet blink and player shield blink. | OFF |
| AUTO-AIM | Weapons target the NEAREST, WEAKEST or BOSS enemy. | NEAREST |
| FLOATING TEXT | Wave, boss and ultimate messages above the player. | ON |
| GROUND GRID | Tile grid and tile details on the floor (the map scene still shows). | ON |
| FULLSCREEN | Enter or exit full screen. | - |
| RESET BEST | Clear the saved best survival time. | - |
| RESET DEFAULTS | Put every setting back to its default. | - |

### Fonts

- Press Start 2P by CodeMan38 and Silkscreen by Jason Kottke. Both are free
  under the SIL Open Font License. They are embedded in `index.html`.
