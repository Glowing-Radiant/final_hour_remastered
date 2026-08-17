# Final Hour, ported to NVGT

An audio first person shooter in the mould of Call of Duty Zombies, ported from
the python client and typescript server in the sibling directories to
[NVGT](https://nvgt.dev).

This is the **offline single player game**. Networked play is the next stage and
the code is arranged for it; see [Going online](#going-online).

## Running it

```bash
nvgt -I include final_hour.nvgt
```

To build a distributable copy:

```bash
nvgt -c -I include final_hour.nvgt
```

That produces `final_hour.zip` containing the executable, the `lib` folder, and
the game's data: `data/`, `maps/`, `weapons/` and `default_keyconfig.json`. Those
travel with it because of the `#pragma asset` lines at the top of
`final_hour.nvgt`, and `.nvgtrc` sets the product name, version and bundle
identifier. Without the pragmas you get an executable that builds cleanly and
then refuses to start, because it has no sounds.

Note that the asset pragmas resolve relative to the script carrying them, so only
the main script can declare them.

To confirm a copy is complete, run it with `--check`:

```bash
final_hour.exe --check
```

It reports on its own installation and exits — every kind of file it needs, a
sound actually loaded and played, the weapon definitions, the key bindings, that
its user directory is writable, and a short match on every playable map. It works
on a source checkout too:

```bash
nvgt -I include final_hour.nvgt -- --check
```

NVGT 0.90 or newer is required.

## Where files live

Two places, and the game never addresses a file relatively, so it works whatever
directory it is started from.

**Shipped with the game**, read only: `data/`, `maps/`, `weapons/`,
`default_keyconfig.json`. Running from source this is the directory holding
`final_hour.nvgt`; compiled, it is the directory holding the executable.

**Belonging to the player**, in their profile — `%APPDATA%\LowerElements\Final
Hour` on Windows, the equivalent elsewhere: `options.json`, `keyconfig.json`, and
exported message logs. Keeping these out of the install directory means the game
works from a read only location such as Program Files. If no profile directory can
be created, they fall back to the install directory so a portable copy on a memory
stick still works.

`include/fh_paths.nvgt` resolves both.

## Where everything came from

The original splits into a python client that owns presentation (audio, speech,
input, message buffers) and a typescript server that owns the rules (health,
damage, rounds, spawning). Offline both halves run in this one process, but the
split is preserved in the layout: `fh_game` is the authoritative simulation and
nothing else decides whether a bullet hit something.

| File | Ported from | What it does |
| --- | --- | --- |
| `include/fh_math.nvgt` | `client/libs/movement.py`, `server/libs/movement.ts` | Coordinates, bearings, distances, compass names |
| `include/fh_xml.nvgt` | — | A forgiving XML reader; NVGT has no XML parser and maps are XML |
| `include/fh_map.nvgt` | `client/libs/world_map.py`, `server/libs/world_map/` | Tiles, zones, reverb, ambience, spawns |
| `include/fh_map_loader.nvgt` | `server/libs/world_map/`, `map_schema.xsd` | Builds a map from XML |
| `include/fh_objects.nvgt` | `server/libs/objects/`, `server/libs/world_map/elements/` | Doors, wall buys, windows, perk machines, the power switch |
| `include/fh_audio.nvgt` | `client/libs/audio_manager.py`, `client/libs/audio/` | Category mixers, 3D sound, random sound variants, reverb |
| `include/fh_camera.nvgt` | `client/libs/camera.py` | Listener, zone announcements, ambience regions, sonar |
| `include/fh_entity.nvgt` | `client/libs/objects/*.py`, `server/libs/objects/*.ts` | Movement, footsteps, falling, health, death, revive, perks |
| `include/fh_weapons.nvgt` | `server/libs/weapon.ts`, `client/libs/weapons/weapon.py` | Weapon data, firing, reloading, recoil |
| `include/fh_astar.nvgt` | `client/libs/astar.py`, `server/libs/astar/` | Pathfinding |
| `include/fh_zombie.nvgt` | `server/libs/objects/zomby.ts`, `hellhound.ts` | Zombie and hell hound behaviour |
| `include/fh_grenade.nvgt` | `server/libs/items/grenade.ts`, `objects/grenade.ts` | Frag grenades |
| `include/fh_character.nvgt` | `server/libs/character.ts` | The four characters and their voices |
| `include/fh_game.nvgt` | `server/libs/zomby_game.ts`, `game_mode.ts`, `powerups/` | The match: rounds, spawning, powerups, shot resolution |
| `include/fh_survivor.nvgt` | — | A rescue mission's caged, then following, survivor |
| `include/fh_bot.nvgt` | — | A computer teammate: an fh_player that plays itself |
| `include/fh_missions.nvgt` | — | Mission objectives layered on top of the match: rescue, lockdown, research |
| `include/fh_items.nvgt` | — | The strategic items, and the loot that puts them on the map |
| `include/fh_buffer.nvgt` | `client/libs/buffer.py` | The message history |
| `include/fh_keys.nvgt` | `client/libs/keyconfig.py` | Key bindings |
| `include/fh_options.nvgt` | `client/libs/options.py` | Preferences |
| `include/fh_paths.nvgt` | — | Where the shipped files and the player's files live |
| `include/fh_selfcheck.nvgt` | — | The `--check` installation report |
| `include/fh_gameplay.nvgt` | `client/libs/gameplay.py` | The keyboard, and what it does |
| `final_hour.nvgt` | `client/libs/menus.py`, `game.py` | Startup, menus, the game loop |

### A note on the sound set's levels

Measured across all 1116 files, the 95th percentile peak per group spans about
sixteen decibels. Bullet impacts peak at **+6.0 dBFS** and weapon impacts at
**+4.6** - over full scale, so those clip on their own at unity, in the original
game as much as here. Walls, footsteps, interface sounds and shell casings sit at
about 0. At the other end, character voices are at -8.8, reloads -8.0, weapon fire
-7.1, and menus, doors and the sonar -9 to -10. Six percent of the files peak at or
beyond full scale; the median peaks at -9.4 with a fifteen decibel crest factor.

**No makeup gain is applied.** An earlier version of this port tried to even the
groups out, on the assumption that the game was too quiet. It was not - the report
came from a system whose output was set to 20 percent - and pushing every group up
to a decibel below full scale removed the headroom the set needs for the many sounds
that overlap during a round. It clipped, most obviously on the player's own weapon,
which plays unspatialised and therefore puts the same full scale signal in both
channels with no panning to spread it.

The figures are recorded here because the inconsistency is real and worth knowing
about. If it ever wants addressing, the honest fix is to trim the groups that
exceed full scale rather than to amplify the rest.

`data/` is the sound set from the python client, unchanged apart from the
thirty-odd files added for the strategic items and the target lock tone; those are
listed under [Licence](#licence). `weapons/*.json` are the server's weapon
definitions, unchanged, so balance edits there carry over.
`default_keyconfig.json` is the client's, unchanged: NVGT's `get_key_code`
happens to accept exactly the key names that file already uses.

## What is implemented

Movement as described in the gameplay documentation: turning with A and D rather
than strafing, sprinting, the snap modifier, strafing with Q and E, climbing,
pitch for shooting from high ground, footsteps that follow the tile you are on,
wall bumps, falling damage, swimming and drowning, the sonar, zone names, the
location template, and the radar.

Combat: three weapon slots, firing and dry firing, reloads timed to the reload
sound, recoil, and bullets that stop at the first zombie or wall along their path.
What is in those three slots depends on who you are playing as.

Bodies that are hit hard enough get thrown. See
[Knockback](#knockback-hitting-things-hard-enough-to-move-them).

Matches: the round curves, health and damage curves from the server, hell hound
rounds every third round with the same one in four chance, wall buys, doors that
cost points and open new parts of the map, barricaded windows that zombies climb
through and you pay to repair, the power switch, perk machines for Juggernog,
Quick Revive, Speed Cola and Double Tap Root Beer, and the max ammo, double
points, instakill, nuke and carpenter powerups.

Grenades, with the pin pulled the moment you commit to one.

A tick in your ear while your line of fire is on a zombie, faster and higher the
closer it is, and off from the options screen. See
[The target lock tone](#the-target-lock-tone).

Tab and shift with tab walk through everything you are carrying without stopping,
so grenades and items are not something you have to open a menu for. See
[Reaching what you carry](#reaching-what-you-carry).

Things worth having lying on the map, calling out to be collected, and eight
strategic items to do something with once they are yours. See
[Loot and strategic items](#loot-and-strategic-items).

The four characters — Tank Dempsey, Nikolai Belinski, Doctor Edward Richtofen and
Takeo Masaki — each with their own voice set and their own weapons. One is dealt to
you at random when a match starts, as in the original, or you can pick from the
options screen, where choosing plays a line so you can hear who you are getting.

They are not decoration. A character speaks up when they kill something, when they
go down, when they are revived, when a magazine runs dry, when they buy something,
and when they cannot afford it — and the out-of-ammunition line in particular is
usually how you find out, before you have thought to check. Two rules keep them
from becoming noise: one voice at a time, so a new line stops whatever they were
part way through saying, and a single cooldown shared across every category, so a
kill remark will not tread on the heels of an empty magazine. Dying and being
revived bypass the cooldown; kill lines get a longer one, and only about a third of
kills draw a remark at all.

`data/characters/<name>/box_move` holds lines about the mystery box moving. There is
no mystery box in this port, because the documented map syntax has no element for
one, so nothing fires those yet.

Every weapon in the sound set is obtainable. See
[The armoury](#the-armoury).

Up to three computer teammates, who fight for themselves, go down, and have to be
picked back up. See [Computer teammates](#computer-teammates).

Interface: the main menu, options, an overall volume plus a trim per sound
category, key
rebinding, the location template editor, the pause menu, and the message buffers
with relative or absolute timestamps.

Missions: three objective modes on top of the ordinary match — rescue, lockdown
and research. See [Missions](#missions).

## Knockback: hitting things hard enough to move them

New to this port. In the original a zombie that is shot stands exactly where it
stood and loses some health, and the only thing you hear is the weapon's impact
sound. Here a hit that is heavy for the thing it lands on takes it off its feet
and throws it back along the line of the shot.

**What decides it.** The impulse is the damage divided by the zombie's full
health, and health is the only number in the game that grows with the round: 150
hit points at round one, nine hundred and fifty by round ten, several thousand by
round thirty. So the same magnum that throws a round one shambler six tiles down
a corridor will not shift a round ten one at all, and none of this has to know
what a round is. Hellhounds carry a mass multiplier on top, because a hound is a
great deal more animal than a zombie is man.

That makes knockback an early and mid game phenomenon, which is the intent. Early
on you can physically clear a doorway; by round fifteen only a grenade going off
beside something will rock it; late on the horde is a wall you have to shoot
through, exactly as it always was.

Distance grows with the square root of the excess impulse, so an absurdly
overpowered hit does not fire bodies out of the map. Eight tiles is the ceiling.

**What you hear.** All of it, positionally, and none of it from new sound files —
the whole thing is built from the sounds the game already ships, played at
pitches that give them a different meaning:

- The grunt as it leaves its feet, from where it was standing.
- A tumble on every tile it crosses, which is that tile's own footstep pitched
  down far enough to read as weight rather than a step. A body thrown across
  gravel does not sound like one thrown across a wooden floor, and the flight
  decelerates, so the direction of travel is legible by ear.
- Whatever it stops against. A wall gets the sound walking into that wall would
  make, so you can tell what it hit; another body gets the sound of walking into
  a person, and the two of them share out what was left of the flight, which is
  how a shotgun clears a doorway. Either way the body takes damage for the rest
  of the distance it did not get to travel.
- Thrown over an edge, it falls, through the same falling code that gives the
  player the drop sounds and the tumbling facing — and it lands hard, at ten
  points a tile.
- Winded groaning from ground level while it is down, so you can hear both where
  it landed and that it has not finished with you.
- The shuffle of it getting back up.

**While it is down** a zombie has no target, does not path, does not attack and
does not cry on its own schedule, which is the whole tactical point of throwing
one. It lies there for a second or so plus a quarter second for every tile it
travelled, longer if it is badly hurt, and then gets up and comes back. More fire
into a body already on the floor keeps it there rather than launching it again,
so an automatic weapon pins rather than producing thirteen grunts a second.

If it was already dead when the round arrived, the corpse flies anyway — that is
most of the drama — and it does not get up. Its removal grace starts when it
comes to rest rather than when it died, so a body thrown across a room does not
vanish in mid air.

**What throws things.** Any bullet or melee hit, at the damage it rolled;
grenades, radially outward from the blast, at a force well above their damage
number because the two are measured against different things; and a hellhound's
death explosion, which throws everything else in range without hurting it. A
captured research specimen is the one exception: it is docile and following you,
and knocking it across the room would stand a mission up for no reason.

`tests/knockback_test.nvgt` covers all of this.

## The armoury

`data/weapons/` ships sounds for twenty weapons and `weapons/` ships statistics
for the same twenty, but until recently only nine of them existed as far as a
match was concerned: three in the starting loadout and six on the walls of the
maps. The other eleven were complete, balanced, fully voiced dead data.

All twenty are now gettable. Ten are somebody's starting kit and twelve are for
sale somewhere, and `tests/loadout_test.nvgt` walks the whole library and fails
if any entry is neither.

**Each character brings their own three weapons**, in the order the slots expect:
melee, sidearm, primary. They are meant to play differently rather than to rank
against one another, so each is strong somewhere and thin somewhere else.

| | Melee | Sidearm | Primary | How it plays |
| --- | --- | --- | --- | --- |
| Tank Dempsey | knife | M1911 | MP7 | standard issue, and the yardstick the other three are balanced against |
| Nikolai Belinski | knife | .357 magnum revolver | SKS | slower, and hits harder for it |
| Doctor Edward Richtofen | knife | silenced Beretta | MG34 | a belt fed machine gun and almost nothing to fall back on |
| Takeo Masaki | sword | Desert Eagle | hunting rifle | patient and lethal at range, with a sword for whatever gets close |

Richtofen empties a seventy five round belt in under four seconds and has a five
shot sidearm doing three hundred a round to fall back on. Takeo fires three
quarters of a round a second and cannot defend himself at a distance between
shots, which is why he is the one carrying a sword. The character menu says all
of this before you choose.

The remaining ten are wall buys. The compound sells every weapon that is not in
somebody's kit, so it is the map to play if you want to see the whole armoury;
the harbour and the outpost carry a subset each, chosen to suit the ground.

| Weapon | Where | Cost |
| --- | --- | --- |
| M1911 | all three maps | 500 |
| MP7 | all three maps | 1000 |
| UTR45 | compound south room, harbour depot | 1200 |
| M16 | compound utility room | 1300 |
| Shotgun | compound south room | 1500 |
| P90 | compound south room, harbour depot | 1750 |
| Bolt action rifle | compound catwalk, outpost lookout deck | 1800 |
| Dragunov | compound utility room, outpost lookout deck | 2000 |
| Kar98k | compound utility room, outpost ground floor | 2200 |
| AK47 | compound catwalk, harbour office | 2500 |
| M60 | compound utility room, harbour office | 3000 |
| M2 | compound utility room | 4000 |

The expensive ones sit behind the doors you have to buy, so the order you can
reach them in is still the order the map decides.

## Computer teammates

New to this port. The original is co-operative for up to four people over a
network; offline it has always been one person alone. **Options, computer
teammates** fills one, two or three of the other chairs. None is the default, and
leaves the game exactly as it was.

**A teammate is a player.** `fh_bot` derives from `fh_player` rather than from
`fh_entity`, and that one decision is what the rest rests on: a teammate has
health, three weapon slots, perks, points, a character, a way of dying and a way
of being picked back up, all of which `fh_player` already was. Zombies, weapons,
perks, falling and the knockback system therefore work on a teammate without
knowing bots exist - `fh_game` keeps one array of combatants, and everything that
used to say "the player" now says "somebody". The only thing that had to change
in `fh_player` is the handful of places that talk to the screen reader, start the
local heartbeat, or announce the bleed-out clock, since all three belong to the
person holding the keyboard; they are guarded by `is_local`.

**Nobody in a match is the same character as anybody else.** The four names are
shuffled, you are dealt first - taking whoever you asked for - and the teammates
take from what is left. Since a character is now also a weapon set, the number of
teammates you choose is also how many of the other three armouries turn up.

**You hear them, you do not read them.** Everything a teammate does happens out
in the world on the players' mixer: their footsteps, their gunfire, their weapon
changes, their character's voice when they kill something or go down. None of it
is spoken to you. What the game does tell you is the part you cannot work out by
ear - that someone is down, and that someone has been picked up. Your status key
reads the squad out: health, kills, and how far off each of them is.

**What they do.** Shoot the nearest zombie they can see within twenty two tiles,
closing the distance if the shot is at the ragged edge of the weapon's reach and
standing still to fire once it is not; fall back through primary, sidearm and
melee as magazines empty and things get close; and otherwise keep within a few
tiles of you. Every shot carries seven degrees of error, because a bot faces
exactly what it is shooting at, and four perfect marksmen turn a round into a
formality. They do not buy weapons, open doors or throw grenades - a teammate
fights with what their character came with. Their reserve ammunition refills
itself after nine seconds of being empty, which is the one thing they are given
that you have to pay for; the reason is that a bot with no way to buy more is
useful for four rounds and then furniture.

**Going down.** With teammates in the match, going down is not dying. You lie
there emitting a beacon until somebody reaches you. Picking someone up takes just
under four seconds - half that with Speed Cola - and you have to stay with them
for all of it, so reviving in the open with a round still coming is a decision
rather than a keypress. Walking away drops it. Teammates will come for you from
anywhere on the map, and they come before they do anything else, because a
teammate that walks past a bleeding player to shoot something is not a teammate.

The match ends when everyone is down at the same moment. Anyone still on the
floor when a round ends gets up with it, so nobody is lost for good.

**Solo is untouched.** With no teammates the match is solo, and dying ends it at
once unless Quick Revive can pick you back up, exactly as before.
`tests/bot_test.nvgt` checks both halves of that.

## The target lock tone

New to this port. While your line of fire is on a zombie you hear a short tick,
repeating faster and at a higher pitch the closer the thing is; you get a two note
rise when you come onto one and a two note fall when you come off. **Target lock
tone** in the options turns it off, and toggling it plays the cue you just chose so
the decision is not made blind.

The point of it is that it can never lie to you. Both the tone and the bullet ask
`fh_game::line_of_fire` the same question, so if it is ticking, a shot fired at
that moment lands; if it is silent, it does not. It respects everything a bullet
respects — the weapon in your hands and its range, walls, your pitch, and which of
two zombies in a row is actually in front. Switch from an MP7 to a knife and things
across the room stop registering, because the knife would not reach them.

`tests/lockon_test.nvgt` is entirely about that promise, and its last check fires
a real round to confirm the thing the tone would have been ticking about is the
thing the round arrives at.

The tick is a generated 55 millisecond blip rather than a recording, for the same
reason the sonar cues are what they are: this is a heads up display element, not
something happening in the world, and it needs to sit under a field of zombies
without competing with any of them. It is traced on its own 70 millisecond clock
rather than every frame, since walking a line of cells is not free.

## Reaching what you carry

The three weapon slots have always had their own number keys. Everything else —
grenades, and now the items — was reachable only by opening the inventory, which
means standing still with a menu open while a round comes at you.

**Tab** moves forward through a single ring and **shift with tab** moves back:
your weapons in slot order, then your grenades, then each item you are carrying.
Shift rather than a second binding because shift with tab is not something a key
configuration file can name, which is the same arrangement the radar and the
message buffers already use.

Landing on a weapon draws it, and reads out its magazine and reserve rather than
just its name. Landing on anything else only *chooses* it — **U** is what commits.
That split is deliberate: everything reachable this way is irreversible in one way
or another, and pulling a grenade pin should never be something you did by pressing
tab one time too many. The ring is rebuilt each time it is walked, so an item you
just used up or a weapon you just bought off a wall is in the right place at once.

The inventory menu still works, still lists everything, and now uses an item if you
choose one there.

## Loot and strategic items

New to this port. The original has grenades and nothing else you carry, and nothing
at all lying on the ground.

### Finding it

Loot appears two ways. About one zombie in twenty leaves something where it fell,
and a supply drop lands somewhere on the map every fifty five to a hundred and five
seconds regardless, so a cautious player who is not killing much still finds things.
Maps say where supply drops belong with `<lootSpawn/>`; a map that does not gets a
walkable spot six to sixteen tiles from the player instead.

Each drop loops a beacon, and the beacon's **pitch** says which of the eight items
it is — they are spaced eight percent apart across the set, far enough to name by
ear. Over its last thirty seconds the beacon fades, which is the only warning you
get that walking over there is about to have been a wasted trip; after two and a
half minutes it is gone. At most four are on the ground at once, so a long match
never becomes a field of beacons.

Walking onto one picks it up. There is no key for this on purpose: you found it by
ear and crossed a room full of zombies to get to it, and that was the interaction.

### Using it

You may carry three of any one thing. Tab to it, press **U**.

Two of them happen at once and are gone. The rest run for a while and then wear
off, with a sound to tell you; using a second of something already running renews
its clock rather than stacking the effect, which is the sane reading of two gas
masks. **Match statistics** reads out what is running and how long each has left.

| Item | What it does | What it costs you |
| --- | --- | --- |
| First aid kit | Back to full health, instantly | Nothing; it is the safe one |
| Grenade pouch | Two more frags, instantly | Nothing |
| Running shoes, 45 s | A step takes 70% as long | Nothing but the forty five seconds |
| Gas mask, 60 s | 45% of all incoming damage never lands | A low pass filter across everything outside your own body — you can hear that something is there, not where |
| Camouflage fatigues, 40 s | Zombies score you at a fifth of your usual appeal and mostly go for somebody, or something, else | Anything already on top of you still swings |
| Wind up chattering teeth | Dropped at your feet; the horde comes for the noise until they break it | It is dropped **at your feet**, so the first thing you must do is leave |
| Rabbit's foot, 60 s | Kills are four times as likely to drop a powerup | Does nothing whatever to help you fight |
| Demonic scroll, 30 s | An aura four tiles across that nothing can walk into; bodies caught inside are shouldered back out of it, struggling audibly | Thirty seconds, and it is the rarest drop |

### How they are wired in

The interesting part is what is *not* here. `fh_items.nvgt` never reaches into the
damage calculation, the movement clock or the zombie's target scoring. Instead
`fh_player` carries four plain numbers — `damage_resistance`, `speed_factor`,
`target_appeal` and `luck` — and an item sets one of them; the code that already
cared about damage, movement, targeting or powerup drops reads it and behaves
accordingly. Nothing in the damage path knows what a gas mask is.

Two items cannot be expressed that way, and each got the smallest thing that would
work:

- **The scroll's aura** is one number on `fh_game` and one question,
  `inside_aura`, that a zombie asks before each step. A body trying to get in
  loses the step and leans on it; one already inside is walked back out a tile at a
  time. Either way the step is spent, so the aura slows a horde down as well as
  holding it off.
- **The noisemaker** is a `map_window` subclass with the map painting taken out.
  Zombies already know how to notice a nearby, weak, breakable thing, walk to it
  and hit it until it stops, which is exactly what should happen to a wind up toy
  in a room full of zombies — so rather than teach the AI a third kind of target,
  the toy is one of the kind it already understands. All `fh_zombie` gained is one
  term in its window scoring, `appeal_bonus`, which is zero for every barricade in
  the game and large for a chattering toy within fourteen tiles. Dropping one, and
  putting the fatigues on, both make every zombie within twenty two tiles choose a
  target again, or neither would do anything for the thirteen seconds until the
  next scheduled retarget.

The gas mask's muffle is a real `audio_low_pass_filter` inserted into the effects
chain of the players, zombies, world and ambience mixers, and deliberately not the
interface or your own body: the mask is over your ears, not over the game. The
cutoff is 900 Hz, which is low enough to matter, because most of what tells you a
zombie is behind you rather than in front of you lives above it. The filter comes
back out when the mask wears off, when the match ends, and when you leave.

`tests/items_test.nvgt` covers all of it, and two checks go past the bookkeeping to
the consequence: the mask by taking a hundred points of damage and counting what
actually landed (fifty five), and the scroll by putting a zombie two tiles away and
watching where it ends up (four tiles away, and still alive, because an aura is not
a weapon).

## Deliberate differences from the original

Every one of these is commented at the point where it happens.

- **Zombies get thrown by hits heavy enough to move them.** Nothing in the
  original moves a body except its own feet. See
  [Knockback](#knockback-hitting-things-hard-enough-to-move-them).
- **Characters carry different weapons.** The original starts everybody with the
  same knife, revolver and MP7 whoever they are, which makes the choice of
  character purely a matter of whose voice you want in your ear. See
  [The armoury](#the-armoury).
- **There are computer teammates, and going down is not dying.** The original has
  neither offline: it is one person, and dying ends the match. Both rules now hold
  at once. See [Computer teammates](#computer-teammates).

- **`calculate_angle` is corrected.** The original computes `270 - atan2(dy, dx)`,
  which maps east to 270 and north to 180, while its own special case for a zero
  x delta returns 0 for north. The two branches contradict each other, so
  everything built on it — the direction a zombie faces, the direction the radar
  reports — was wrong. The bearing here is `atan2(dx, dy)`, the exact inverse of
  the movement function.
- **Bullets sample every half tile instead of every tile.** The original steps a
  whole tile between checks, which on a diagonal steps over cells the shot passes
  through and loses the hit. Range still counts in tiles, so no weapon's reach
  changes.
- **Pathfinding is its own A\*, and it is resumable.** NVGT ships a pathfinder,
  but its callback returns a traversal cost with no way to mark a cell
  impassable: a cost of zero is treated as free and even a very large cost is
  crossed when nothing cheaper exists, so zombies walked through walls. And
  because AngelScript manages on the order of a million simple operations a
  second, a search that expands a few thousand nodes costs tens of milliseconds —
  audible as a stutter. The match gives pathfinding a fixed node allowance per
  frame and searches are advanced in slices, so cost is spread out. The original
  dealt with the same problem with a 50 millisecond timeout on the client and an
  asynchronous search on the server.
- **A blocked goal is nudged toward the searcher.** The original nudges in a fixed
  order — east, west, north, south — so a window in a west facing wall puts the
  goal inside the building the zombie is trying to break into, the search fails,
  and the zombie ignores the window. Here the nudge picks whichever open
  neighbour is closest to the zombie, which is the side it can actually reach.
- **Tiles are rasterised into a grid at load.** The original walks its whole
  platform list for every tile lookup and takes the last box that matches. Same
  last-one-wins semantics, constant time instead of linear, which matters because
  pathfinding and bullets ask constantly. Maps too large to rasterise fall back to
  the original scan.
- **Listener pitch is limited to 85 degrees.** Looking straight up or down would
  leave the listener's forward vector parallel to world up and the spatialiser
  could not tell left from right. Aiming still uses the true pitch.
- **Reverb is approximate.** The maps carry OpenAL EFX parameters; NVGT's nearest
  equivalent is a freeverb node, so the reverb elements are mapped onto it rather
  than translated exactly.
- **Options are stored in plain JSON.** The original keeps an encrypted settings
  blob, which offline protects nothing and makes the file harder to inspect or
  reset.
- **Overall volume can be pushed above unity.** Every mixer in the chain sits at
  unity, so at 100 percent the game is exactly as loud as its sound files were
  mastered. The volume screen has an overall control on top of the per category
  trims, running to 200 percent for anyone whose output is quiet for reasons outside
  the game. NVGT has no limiter node and a fair number of these files already peak at
  or above full scale, so anything above unity will clip; hence unity as the default.
- **Two weapon sound folders were misnamed.** `weapons/sks/inpact` is a misspelling
  of `impact`, so the SKS had no bullet impact sound at all, and `weapons/kar98k/FIRE`
  and `IMPACT` were upper case, which happens to work on Windows and would not on
  Linux or macOS. Both renamed in this port's copy of the data.
- **Sounds hold full volume out to two and a half tiles.** With the minimum
  distance at one tile, something two tiles away is already 6 dB down and four tiles
  away 12, which is far too steep for a game spent tracking things across a room.
  `SOUND_MIN_DISTANCE` in `fh_audio.nvgt` is the single value to change if the world
  wants to sound nearer or further away.
- **A character can speak in their first five seconds.** The original's vocal
  cooldown timer starts at zero elapsed, so a freshly created character is unable to
  say anything until five seconds have passed. It goes unnoticed there because
  characters are created when a player joins and the match starts later; here a
  match can hand out a kill immediately. The cooldown starts already spent.
- **Dying is not cut off.** Going down is what ends a solo match, so anything that
  tidies up on the way out will silence the death line — the one line you are most
  likely to want to hear. Ending a match deliberately leaves the character talking;
  leaving it stops them.
- **`no_money` fires wherever you cannot afford something.** The original only wires
  it to wall buys, because that path lives in the event handler while doors, perk
  machines, the power switch and window repairs live in the map objects. It is
  plainly meant for all of them.
- **A zombie that cannot reach the player stops asking for a while.** Penned in
  behind a barricade, the search for a route to the player fails only after
  spending the pathfinder's whole per frame allowance, and it was being repeated
  every 1.2 seconds per zombie. It now waits six seconds before asking again and
  gets on with the barricade in the meantime.
- **A zombie within swinging distance of a live target does not re-target.** It
  used to look for something new every 1.2 seconds even while mid attack, which
  threw away a full search each time and interrupted the attack for nothing.
- **Sound lengths are measured once, at startup.** Reload times come from the
  length of the reload sounds, which means reading those files. Doing that the
  first time a weapon is drawn — six files in as many milliseconds, with the map's
  ambience and a field of zombies already mixing — took the process down about
  twice in every ten starts. They are now all read at startup, while nothing is
  playing, and cached. `fh_sound::destroy` likewise stops and releases a sound
  rather than closing it by hand, for the same reason: one shots are released
  every frame.

## The maps

Choose one from **Choose a map** on the main menu; the choice is remembered.

`main.map` from the original server is the lobby: a hub with no zombie spawns,
wall buys or barricades, so it cannot be played as a zombies match. It still
loads — the loader and the tests both read it — but it does not appear in the
menu, because it has no `<public/>` element and nowhere for zombies to come from.

**`maps/offline.map`** — the compound. The standard game, exercising the whole
feature set: a two room building in a walled yard, seven barricaded windows, a
door that opens the utility room, six wall buys, four perk machines, the power
switch, a climbable catwalk, a pond you can drown in, reverb and ambience.

**`maps/sandbox.map`** — the field. A map to be watched rather than survived. You
start forty tiles south of a barn standing alone in open grass, and every zombie
spawns inside it. The barn is sealed: the only ways out are twelve boarded
windows they have to break, and four doors that are shut until you choose to open
one, which costs nothing. So a round begins with you stood safely in the grass
listening to them work, and you can hear which wall they are on, hear a barricade
give way, then hear them cross the field.

It asks for a calm game through its head element — at most four zombies out at a
time, one every two seconds — and holds a water tower east of the barn to shoot
down from, a pond, and patches of sand, snow, gravel and dirt so you can hear the
ground change under you as you cross it.

Hold shift with the radar key for a sweep of the whole map rather than five tiles,
which is how you time something coming towards you: call a distance, wait, call it
again.

**`maps/harbor.map`** — the harbor. A single storey depot at the water's edge,
windows on both the water side and the yard side, a door to an office holding the
power switch and two perk machines, and open water down the whole west side, so a
window broken on that side means fighting with a drowning risk right behind you.

**`maps/outpost.map`** — the outpost. A single square tower standing alone in open
ground: a sealed, barricaded ground floor, and a ladder up through a hole in its
ceiling to a lookout deck on the roof, open on every side, where the tower's own
walls no longer stand between you and whatever is crossing the ground below —
including a wall buy for the sniper rifle it is built for. Step off the edge and you
fall, the same as anywhere else.

Anything the documented map syntax allows will load, including the camelCase
spellings and the `decayTime` and `hp` attribute names the shipped maps actually
use, which the documentation writes as `decay_time` and `health`.

Three additions to the syntax, all backwards compatible:

- `<zombieSpawn active="false"/>` starts a spawn switched off, so a door's
  `activates` class can bring it online. Without this, zombies spawn behind
  locked doors and mill about where the player cannot reach them.
- `<head><rounds sounds="1"/></head>` chooses which set of round announcement
  stings under `data/rounds/` a map uses.
- `<head><spawning max="4" interval="2000"/></head>` overrides how many zombies a
  map allows out at once and how long it waits between them, instead of the
  default twenty four arriving as fast as the spawns can produce them. This is
  what makes a map you can stand and study.

- `<lootSpawn bounds=".."/>` names an area where the match's periodic supply drops
  may land. A map with none of these still gets drops — `fh_items` finds a walkable
  spot a walk away from the player instead — so this is about putting loot
  somewhere worth going rather than merely somewhere reachable. The compound's five
  are all out in the open yard, up the ladder, or behind the 750 point door.

Three further additions, for missions (see below), equally backwards compatible
since an old loader ignores elements it does not recognise:

- `<head><mission type="rescue"/></head>` (or `lockdown`, or `research`) marks a
  map as mission-only, which is both what hides it from **Choose a map** and which
  kind of mission `missions_menu()` builds for it.
- `<survivor position="x y z" name="Alex"/>` places one of a rescue mission's caged
  survivors.
- `<missionZone bounds=".." name=".."/>` (or `position=".."` for a point) is one
  generic element reused for every named marker a mission needs to look up by
  name: a rescue's `extraction` zone, a lockdown's `lockdown` zone and its
  `console`, and a research mission's `specimen` pen and `containment` pad.

## Missions

Three objective modes, layered on top of the ordinary zombies match rather than
replacing it: the round curve, spawns and hell hounds all keep running underneath.
**Missions** on the main menu lists every map whose head declares a `<mission/>`.

- **Rescue** (`maps/mission_rescue.map`) — free every caged survivor by standing
  next to them and pressing the interact key, then lead them to the extraction
  zone. A freed survivor follows you on its own, the same way a zombie paths to
  its target, and gets ordinary footstep audio for free; while still caged it
  loops the game's player-beacon sound so you can find it by ear, an asset that
  otherwise goes unused offline.
- **Lockdown** (`maps/mission_lockdown.map`) — reach the console and press interact
  to engage the lockdown, then hold the zone: it fails the instant any zombie sets
  foot inside it, and completes once the timer runs out unbreached.
- **Research** (`maps/mission_research.map`) — wear the specimen down without
  killing it (gunfire floors its health at a threshold rather than ever finishing
  it off), then interact at close range to subdue it once it is weak enough, and
  lead it to the containment pad exactly as you would a rescued survivor.

## Tests

```bash
nvgt -I include tests/simulation_test.nvgt
```

`simulation_test.nvgt` loads the compound, checks the geometry, interacts with
every object in it, arms and throws a grenade, then plays the game for a hundred
seconds with an automatic player and reports rounds, kills, broken windows and the
live sound count.

`sandbox_test.nvgt` measures the zombies on the field map. It never fires a shot.
It reports how long each barricade takes to give way, how long each zombie takes
to get out of the barn, and how fast it crosses the open ground once it does —
then opens a barn door, boards the windows back up, and measures the same thing
again with a walking route available. Current figures:

| | sealed barn | south door open |
| --- | --- | --- |
| out of the barn after | 14 to 40 s | 1.5 to 6 s |
| crossing open ground | 3.31 steps/s, 3.74 tiles/s | 3.40 steps/s, 3.40 tiles/s |

A zombie is meant to take one step every 260 to 360 ms — about 3.23 steps a second
— so travel speed is right. It covers slightly more than a tile per step when its
route runs diagonally. For comparison the player walks at 3.7 tiles a second and
sprints at 5.43, so a zombie is a shade slower than you walking and cannot catch
you sprinting.

Note that a zombie's speed averaged over its whole life is far lower, around 1.2
steps a second, because most of that life is spent stood still: first hitting a
barricade, then hitting you. Only the open ground figure describes how fast it
travels.

`volume_test.nvgt` checks the mixer arithmetic in both directions and that master
amplifies above unity. It is instant.

`character_test.nvgt` checks all four voice sets are complete, then drives a match
and makes every trigger fire in turn, confirming a line actually starts each time —
and that the cooldown and the one-voice-at-a-time rule both hold. It takes about
fifteen seconds.

`shooting_test.nvgt` sweeps hit detection across angles and distances.
`pathfinding_test.nvgt` times reachable, unreachable and long routes.

`items_test.nvgt` walks the whole item system: the catalogue, what the bag will
hold, a drop being walked onto and picked up with no key pressed, each item setting
the one number it is supposed to set and putting it back when it wears off, a
hundred points of damage arriving through a gas mask as fifty five, a zombie caught
inside the demonic scroll's aura being shouldered back out of it, and a zombie
beside a wind up noisemaker going for the toy instead of the person — then hitting
it until it breaks and losing interest once it has. It takes about fifteen seconds.

`lockon_test.nvgt` is about one promise: that the target lock tone never tells you
something a shot would not. It checks that the line of fire finds what is in front
of you and nothing that is off to the side, behind you, past the weapon's range,
below your pitch or through a wall, that the nearer of two in a row is the one that
is locked, and finally fires a real round to confirm the thing the tone would have
been ticking about is the thing the round arrives at. It is instant.

`loadout_test.nvgt` checks that every weapon definition has the sounds it will
ask for, that all four character kits name real weapons and start with a melee
one, that no two kits are the same, that starting as somebody actually puts their
kit in your hands, and - the check that matters most - that every weapon in the
library is either somebody's starting kit or on sale on some map's wall. It loads
every map to find out, and takes a few seconds.

`bot_test.nvgt` deals in three computer teammates and checks the claim `fh_bot`
rests on: that a teammate is a player. Three turn up, none of them is anybody
else's character, each holds their own character's kit, they shoot zombies and
their shots are counted to them rather than against your accuracy, a zombie
standing on one hits it, and all three can go down without the match ending. Then
the revive: interacting starts a pickup, walking away drops it, staying with them
finishes it, and a teammate will come and pick *you* up. Finally that everyone
being down at once ends the match, and that a match with no teammates still ends
the moment you die. It waits out real revive timers, so it takes about a minute.

`knockback_test.nvgt` throws bodies about. It scans the map for a direction with
room to be thrown along and a direction with a wall close by, rather than
assuming either, then checks that a round one zombie is thrown by a magnum's
worth of force and a round fifteen one is not, that a grenade still rocks the
round fifteen one, that a thrown body travels along the line of the shot and
comes to rest somewhere it could stand, that a wall costs it health and does not
swallow it, that a live one gets back up and a corpse does not, and finally that
firing the weapon does all of this without anything having to be told to. It
waits out real get-up timers, so it takes about half a minute.

`mission_rescue_test.nvgt` frees every survivor on the rescue map and confirms
they can all be led to extraction. `mission_research_test.nvgt` confirms the
specimen survives a lethal hit, floors at its capture threshold, can be subdued
and then reaches containment. `mission_lockdown_test.nvgt` checks both ends of
the lockdown map: a zombie placed inside an engaged zone breaches it
immediately, and a zone genuinely never breached completes once its timer runs
out — the second half waits out the real timer, so this one is the slowest of
the three at around ninety seconds.

They print to standard output. `character_test`, `shooting_test`,
`pathfinding_test`, `loadout_test`, `mission_rescue_test` and
`mission_research_test` are quick; `simulation_test` and `sandbox_test` are soak
tests and take a couple of minutes each; `knockback_test`, `bot_test` and
`mission_lockdown_test` sit in between, at around half a minute, a minute, and a
minute and a half respectively.

Note that `simulation_test` pins itself to Dempsey rather than taking whoever it
is dealt. Rates of fire across the four characters now run from three quarters of
a round a second to twenty, so an unpinned soak test reports a different accuracy
every run for no reason worth reading.

## Going online

`fh_game` is the seam. It owns the map, the player, the zombies and the round
state, and everything else asks it questions rather than working things out for
itself. Online, the same questions are answered by a remote server instead.

The original protocol is a channel and event message stream —
`client/libs/consts.py` lists the channels, `server/libs/event_handeler.ts`
handles them — and NVGT has the networking primitives to speak it. The work is:

1. A network client that connects, authenticates and pumps channel/event messages.
2. A variant of `fh_game` whose state is applied from incoming events rather than
   simulated, and whose `fire`, `reload` and `interact` send commands instead of
   resolving them.
3. Remote entities: other players and server driven zombies as `fh_entity`
   subclasses positioned by `move` events, with player beacons and the typing
   indicators the options screen already describes.
4. The pieces that only mean something with company: chat and map chat, the
   who-is-online list, teammate coordinates on alt with the number keys, reviving
   a downed team mate, and voice chat.

## Licence

The port itself — everything in `include/`, `tests/`, `final_hour.nvgt`, the maps
written for it and this README — is released into the public domain under the
Unlicense. See `LICENSE`.

That dedication covers the work that is mine to give away, and it is worth being
plain about what that leaves out, because a repository that ships a whole game's
audio cannot honestly claim all of it:

- **`data/`, `weapons/*.json` and `default_keyconfig.json`** come from
  final-hour-client-public and final-hour-server-public. They are the original
  game's assets, carried over so the port sounds and plays like the thing it is a
  port of. Whatever terms they arrived under still apply; the Unlicense here does
  not relicense them.
- **The sounds added for the items and the lock tone** were drawn from existing
  sound libraries rather than recorded for this project, and are used here on the
  same footing as the rest of the sound set:

  | Used for | Taken from |
  | --- | --- |
  | Gas mask on, off and breathing; rabbit's foot | *tk sounds* |
  | Loot beacon, pickup, boots, medical kit, whistle, bell, grenade pouch, break | *Survive the Wild* |
  | Demonic scroll's aura loop, the four struggle bumps, its casting and dispel | *A Hero's Call* |
  | The chattering teeth | a cartoon sound effects library |

  The three `data/ui/lock/` tones are the exception: they are generated sine
  blips with an envelope on them, made for this port, and carry no history.

If you intend to distribute a build rather than play one, the assets are the part
to check, not the code.
