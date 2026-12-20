# 🚽 Skibidi Survivor

A small pixel-art survival game in the style of Survivor.io, with Skibidi Toilet
characters. It is one self-contained HTML file with no dependencies and no build
step.

### Play

Open `index.html` in a browser. That is all.

- You are a Cameraman in a closed arena. Skibidi Toilets come in waves.
- You shoot at the nearest toilet by yourself. Just move to dodge and kite them.
- Each wave has a set number of toilets. Clear the whole wave to start the next
  one. The HUD shows the wave number and how many enemies are left.
- Every wave is bigger than the last. Only a set number of enemies can be on
  the field at once, so they do not pile up in one big blob.
- Toilets drop toilet-paper rolls when they die. Pick them up to gain XP.
- Level up is slow at first, then slower each time. You get a card choice on
  each level up, then a short break: enemies are pushed back, bullets are
  cleared, and the timer stops for about 2 seconds.
- Enemies grow as you level up and as time passes. They get more HP, more
  damage and more speed. The higher your level, the faster they grow.

### Weapons and ultimates

You start with the Plunger Pistol. You can hold up to 6 weapons at once. Every
weapon has 5 normal levels.

You start with **1 ultimate slot**. When a weapon reaches level 5 and you have
a free slot, its next card is an ULTIMATE. That card changes the weapon into a
much stronger form. When all slots are full, other weapons at level 5 get
OVERCLOCK cards instead, which raise them to level 6, 7 and 8.

You gain **1 extra ultimate slot at level 8, 16, 24** and so on. On that level
up, a special screen asks you to pick:

- CONVERT an overclocked weapon into its ultimate form, or
- SKIP. The slot stays free. Then you pick a normal card, and any level 5
  weapon can become ultimate as usual. An overclocked weapon can be converted
  on a later slot level.

| Weapon | Ultimate | What it does |
| --- | --- | --- |
| Plunger Pistol | Hyper Plunger | 3 homing rail bolts that pierce every enemy |
| Scatter Plunger | Mega Blaster | Huge piercing pellet blast |
| Toilet Beam | Death Ray | Wide laser that hits every enemy in a line |
| Plunger Orbit | Plunger Vortex | Giant ring of 8 spinning plungers |
| Boomerang Plunger | Plunger Cyclone | Twin giant cyclones that fly out and back |
| Toilet Bomb | Toilet Nuke | Massive nuke explosion |
| Tesla Flush | Toilet Storm | Lightning chain that stuns |
| Gas Flame | Inferno | Wide burning cone |
| Lens Flash | Supernova | Huge blast around you, plus stun |
| CCTV Turret | CCTV Network | Twin rapid-fire turrets that stay in place |
| Toxic Flush | Acid Flood | Giant lasting acid pool |
| Frost Flush | Absolute Zero | Huge ice ring with a long freeze |

### Passive upgrades

Damage, attack speed, move speed, pickup range, max HP, crit chance, crit
damage, bonus XP, health regen, damage reduction, a bigger damage boost at a
cost of max HP, a heal, and a Spare Heart that saves you from death once.

### Enemies

- Basic Toilet: the normal one.
- Fast Toilet: small, green, and quick.
- Splitter Toilet: purple. Splits into 2 mini toilets when it dies.
- Spitter Toilet: orange. Keeps its distance and spits at you.
- Boom Toilet: yellow. Blinks, then explodes near you.
- Tank Toilet: grey and armoured, with red eyes. Slow and tough.
- G-Man Toilet: the boss, on every 5th wave. A boss wave has fewer normal
  toilets. G-Man 2.0 and Super G-Man add bullet rings and helpers.

### Controls

- Move: arrow keys, WASD, the on-screen buttons, or drag on the arena.
- Level up cards: press `1`, `2`, `3`, `4` or tap a card.
- `Space` or a tap skips the break.
- `P` or `Esc` to pause. `M` or the SOUND button turns sound on and off.
- `Space`, `Enter`, or a tap starts and restarts the run.

Your health bar is at the top. When it runs out, the run ends. The game over
screen shows the wave you reached. Your best survival time is saved in the
browser.

### On iPhone and iPad

Open `index.html` in Safari, then tap the game to start. Drag anywhere on the
arena to move, or use the on-screen buttons.

To play full screen, tap Share and pick "Add to Home Screen".
