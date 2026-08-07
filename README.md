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
| `include/fh_missions.nvgt` | — | Mission objectives layered on top of the match: rescue, lockdown, research |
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

`data/` is the sound set from the python client, unchanged. `weapons/*.json` are
the server's weapon definitions, unchanged, so balance edits there carry over.
`default_keyconfig.json` is the client's, unchanged: NVGT's `get_key_code`
happens to accept exactly the key names that file already uses.

## What is implemented

Movement as described in the gameplay documentation: turning with A and D rather
than strafing, sprinting, the snap modifier, strafing with Q and E, climbing,
pitch for shooting from high ground, footsteps that follow the tile you are on,
wall bumps, falling damage, swimming and drowning, the sonar, zone names, the
location template, and the radar.

Combat: three weapon slots, the default knife, revolver and MP7 loadout, firing
and dry firing, reloads timed to the reload sound, recoil, and bullets that stop
at the first zombie or wall along their path.

Matches: the round curves, health and damage curves from the server, hell hound
rounds every third round with the same one in four chance, wall buys, doors that
cost points and open new parts of the map, barricaded windows that zombies climb
through and you pay to repair, the power switch, perk machines for Juggernog,
Quick Revive, Speed Cola and Double Tap Root Beer, and the max ammo, double
points, instakill, nuke and carpenter powerups.

Grenades, with the pin pulled the moment you select one from the inventory.

The four characters — Tank Dempsey, Nikolai Belinski, Doctor Edward Richtofen and
Takeo Masaki — each with their own voice set. One is dealt to you at random when a
match starts, as in the original, or you can pick from the options screen, where
choosing plays a line so you can hear who you are getting.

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

Interface: the main menu, options, an overall volume plus a trim per sound
category, key
rebinding, the location template editor, the pause menu, and the message buffers
with relative or absolute timestamps.

Missions: three objective modes on top of the ordinary match — rescue, lockdown
and research — unlocked once a hundred zombies have been killed across normal
offline play. See [Missions](#missions).

## Deliberate differences from the original

Every one of these is commented at the point where it happens.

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
They unlock once you have killed a hundred zombies across normal offline matches
(**Play offline** or **Choose a map**, tracked as `lifetime_kills` in
`options.json`); until then, **Missions** on the main menu just reports how many
more kills are needed. Once unlocked it lists every map whose head declares a
`<mission/>`.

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

`mission_rescue_test.nvgt` frees every survivor on the rescue map and confirms
they can all be led to extraction. `mission_research_test.nvgt` confirms the
specimen survives a lethal hit, floors at its capture threshold, can be subdued
and then reaches containment. `mission_lockdown_test.nvgt` checks both ends of
the lockdown map: a zombie placed inside an engaged zone breaches it
immediately, and a zone genuinely never breached completes once its timer runs
out — the second half waits out the real timer, so this one is the slowest of
the three at around ninety seconds.

They print to standard output. `character_test`, `shooting_test`,
`pathfinding_test`, `mission_rescue_test` and `mission_research_test` are quick;
`simulation_test` and `sandbox_test` are soak tests and take a couple of minutes
each; `mission_lockdown_test` sits in between, at around a minute and a half.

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
