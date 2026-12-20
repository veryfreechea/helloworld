# 📷 Lensfire

A small pixel-art survival game in the style of Survivor.io, with Skibidi Toilet
characters. It is one HTML file with no build step and no libraries. The pixel
fonts are embedded inside the HTML file, so it works as one file in any folder.
It is a fan game. Skibidi Toilet is a series by DaFuq!?Boom!.

The fonts are Press Start 2P by CodeMan38 and Silkscreen by Jason Kottke. Both
are free under the SIL Open Font License.

### Play

Open `index.html` in a browser. That is all.

- You are a Cameraman of The Alliance in a closed arena. Skibidi Toilets come
  in waves. The Alliance is the Cameramen, the Speakermen and the TV Men.
- You shoot at the toilets by yourself. Just move to dodge and kite them. The
  AUTO-AIM setting picks the target: nearest, weakest or boss first.
- You start with 1 HP regeneration per second. Repair Crew cards add more.
- When you clear a wave, you gain 10 HP.
- Each wave has a set number of toilets. Clear the whole wave to start the next
  one. The top bar shows the wave number, the enemies left, the time and your
  level.
- Every wave is bigger than the last. Only a set number of enemies can be on
  the field at once, so they do not pile up in one big blob.
- In AUTO mode the map changes every 10 waves. The wave message says NEW MAP
  when the map changes.
- Toilets drop toilet-paper rolls when they die. Pick them up to gain XP.
- Level up is slow at first, then slower each time. You get a card choice on
  each level up. After you pick a card, the game goes straight back to the
  action with a very short 0.4 second shield.
- Enemies grow as you level up and as time passes. They get more HP, more
  damage and more speed. The higher your level, the faster they grow.

### Weapons and ultimates

The weapons come from The Alliance in the series. You start with the Camera
Blaster (a Cameraman camera shot). You can hold up to 6 weapons at once. Every
weapon has 5 normal levels.

You start with **1 ultimate slot**. When a weapon reaches level 5 and you have
a free slot, its next card is an ULTIMATE. That card changes the weapon into a
much stronger form. When all slots are full, other weapons at level 5 get
OVERCLOCK cards instead, which raise them to level 6, 7 and 8.

**Extra ultimate slots are hard to get.** The first ultimate starts a timer.
Gaps grow: you gain the next extra slot **10 levels** after the first ultimate,
then **5**, then **4**, then **3**, and **3 levels** for every slot after that.
On that level up, a special screen asks you to pick:

- CONVERT an overclocked weapon into its ultimate form, or
- SKIP. The slot stays free. Then you pick a normal card, and any level 5
  weapon can become ultimate as usual. An overclocked weapon can be converted
  on a later slot level.

| Weapon | Ultimate | What it does | Lore |
| --- | --- | --- | --- |
| Camera Blaster | Titan Railgun | 3 homing rail bolts that pierce every enemy | Cameraman camera shots. The railgun is Titan Cameraman's weapon |
| Knife Launcher | Spear Launcher | Huge blast of energized plasma spears | Titan Speakerman launches knives and spears |
| Camera Laser | Disintegrator Beam | Wide laser that hits every enemy in a line | Camera lens laser. The disintegrator beam is Titan TV Man's |
| Plunger Orbit | Spiked Plunger Vortex | Giant ring of 8 spinning plungers | Plungerman's plungers and his spiked plunger |
| Plunger Boomerang | Spiked Plunger Cyclone | Twin giant cyclones that fly out and back | Plungerman throws his plungers |
| Rocket Launcher | Core Meltdown | Massive core blast | Cameramen use rocket launchers. The Titans run on energy cores |
| Soundwave Blaster | Titan Sonic Boom | Sound chain that stuns | Speakerman soundwave attacks |
| Core Flame | Titan Inferno | Wide burning cone of blue core flame | Titan Cameraman's blue core flame |
| Camera Flash | Death Screen | Huge blast around you, plus stun | Camera flashlights. The death screen is Titan TV Man's |
| Shoulder CCTV | Twin Shoulder Cannons | CCTVs orbit you and shoot for you | Titan Cameraman's twin shoulder CCTVs and shoulder cannons |
| Acid Sprayer | Acid Flood | Giant lasting acid pool | Titan Cameraman's Acid Sprayer |
| TV Static | Hypnosis Screen | Huge ring that slows enemies for a long time | TV Men screens, and Titan TV Man's hypnosis screen |

Sprites match the lore: a blue lens on the Cameraman's camera head, steel
knives and red plasma spears, a blue camera laser, spiked plungers, grey
rockets, blue core flame, a TV death screen, orbiting shoulder CCTVs and
cannons, and a TV static ring. Every weapon and every passive card shows its
own 12x12 pixel icon on the level-up card. Each icon uses the same shapes and
colours as the thing you see in the game: the blue camera blast bolt, the
steel knife, the blue laser beam, the red plunger (in a dashed orbit ring, or
with a return arrow for the boomerang), the grey rocket with red nose, two
soundwave rings linked by a bolt, the blue flame cone, the white flash burst,
the grey shoulder CCTV, the green acid puddle and the broken static ring. The
Footage Recording icon is the toilet paper roll that drops in game, and the
Circular Lens icon is the camera lens.

The Cameraman is a slim 14x22 pixel sprite. He has two walk frames (one foot
down, the other lifted) with a small body bob, and he stands still when idle.
Game pixels stay crisp; on big screens they are a little smaller so you see
more of the arena.

### Passive upgrades

Alliance gear and upgrades: Core Overcharge (damage), Quick Servos (attack
speed), Jetpack Boost (move speed), Magnetic Pull (pickup range), Metal Plates
(max HP), Circular Lens (crit chance), Footage Recording (bonus XP), Repair
Crew (health regen), Backup Unit (saves you from death once), Core Armor
(damage reduction), Focused Laser (crit damage), Core Overload (more damage,
less max HP) and Field Repair (heal).

### Enemies

- Normal Skibidi Toilet: the basic infantry of the toilet army. White, with a
  red flush handle.
- Fast Skibidi Toilet: small, green, and quick, like the fast rocket toilets.
- Large Skibidi Toilet: grey and armoured, with red eyes. Slow and tough.
- Chief Scientist Toilet: purple. The toilet inventor. Splits into 2 Parasitic
  Skibidi Toilets when it dies.
- Parasitic Skibidi Toilet: tiny purple toilets made by the Chief Scientist.
- Astro Trooper: orange Astro Toilet. Keeps its distance and fires plasma.
- Laser Sniper Toilet: dark violet. It keeps a mid distance and fires fast
  pink bolts.
- Overloaded Core Toilet: yellow. Its core blows up near you.
- Medic Toilet: white with a red cross. Heals other toilets near it every few
  seconds.
- G-Toilet: the boss, on every 5th wave. A boss wave has fewer normal toilets.
  G-Toilet 2.0 fires bullet rings. G-Toilet 3.0 also calls Parasitic Toilets.

All enemies are a little faster than before, but each one is slower than the
Cameraman, so you can outrun them easily. Every toilet has a 20x20 pixel
sprite (the Parasitic Toilet is 14x14, the bosses are 24x24) drawn a little
bigger on screen. Each sprite clearly shows the toilet: a short narrow tank
with a lid and flush lever on top, the man's head in the middle, and a wide
porcelain bowl below it with a rolled rim, a seat shadow and a pedestal base.
Wave, boss and ultimate messages are bigger and have a dark outline so they
are easy to read.

Each enemy has its own sprite: rocket pods on the Fast Skibidi Toilet, armor
plates and red eyes on the Large Skibidi Toilet, glasses and a lab coat on the
Chief Scientist Toilet, a visor and side cannon on the Astro Trooper, a glowing
core on the Overloaded Core Toilet, a red cross on the Medic Toilet, pink eyes
on the Laser Sniper Toilet, and shoulder laser cannons on G-Toilet 2.0 and
3.0. The Parasitic Skibidi Toilet has its own small sprite.

### Settings

Tap the pixel gear button in the bottom right corner to open the settings. The
game freezes while the settings are open. Your settings are saved in the
browser.

Simple settings at the top:

- SOUND: turn all sound on or off.
- VIBRATE: phone vibration when you take damage.
- SHAKE: screen shake on big hits. Off by default.
- DAMAGE NUMBERS: the "-N" numbers that show next to toilets you hit, and
  the red "-10" when you get hurt.

Advanced settings at the bottom:

- VOLUME: sound level from 0% to 100%.
- PARTICLES: OFF, LOW or FULL for hit and death sparks.
- ZOOM: FAR, NORMAL or CLOSE game view.
- MAP: AUTO (a new map every 10 waves), BUNKER, SEWER, TV, STAGE or ROOF. Each
  map has big features on the floor itself, not only on the walls. BUNKER has
  crossed hazard walkways, crates, vents and a floor hatch. SEWER has a
  winding green canal with stepping stones, moss and drain pipes. TV has
  colour bars, monitors, cables and a round camera track. STAGE has a red
  carpet, speaker cabinets, cables and confetti. ROOF has solar panels, a
  stairwell, painted arrows and big puddles. The wave message also shows the
  map name. Maps are looks only and do not block movement.
- DRAG SIZE: how far you drag for full move speed. Default is 40 px.
- DIFFICULTY: EASY, NORMAL or HARD enemy HP and damage.
- EPILEPTIC MODE: turns off flashing effects: the white hit flash on toilets,
  the blink of an exploding toilet, and your blink while shielded. Off by
  default.
- AUTO-AIM: NEAREST, WEAKEST (lowest HP) or BOSS for what your weapons shoot.
- FLOATING TEXT: wave, boss and ultimate messages above the player.
- GROUND GRID: the tile grid and small floor details. Off gives a plain
  floor, but the map scene and the centre emblem still show.
- FULLSCREEN: enter or exit full screen.
- RESET BEST: clear your saved best time.
- RESET DEFAULTS: put every setting back to normal.

### Controls

The game fills the whole screen. The HUD sits on top of the game. The text and
panels scale with the screen: they keep the phone size on phones and grow on
tablets and landscape desktop screens.

- Move: drag anywhere on the screen. On a keyboard, use the arrow keys or WASD.
- Level up cards: press `1`, `2`, `3`, `4` or tap a card.
- `Esc` or `Enter` closes the settings.
- `M` turns sound on and off.
- `Space`, `Enter`, or a tap starts and restarts the run.

Your health bar is at the top. When it runs out, the run ends. The game over
screen shows the wave you reached. Your best survival time is saved in the
browser.

### On iPhone and iPad

Open `index.html` in Safari, then tap the game to start. Drag anywhere on the
screen to move. There are no on-screen arrow keys.

To play full screen, tap Share and pick "Add to Home Screen".
