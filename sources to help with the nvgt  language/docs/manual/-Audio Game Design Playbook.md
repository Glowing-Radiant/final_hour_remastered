# Audio Game Design Playbook for NVGT
This chapter is for people who want to build an audio game from nothing and would rather ship a playable idea than get buried under engine details.

It is not a replacement for the API reference. It is the map you read before you enter the dungeon.

The NonVisual Gaming Toolkit already gives you many of the hard parts:

* speech output through `speech.nvgt`
* structured audio UI through `form.nvgt`
* fast list-based menus through `menu.nvgt`
* touch gesture handling through `touch.nvgt`
* sound playback and world-style audio systems through built-in sound APIs and includes such as `sound_pool.nvgt`

This playbook focuses on how to use those pieces to design good games, not just technically valid scripts.

## Who this is for
Read this if:

* you are new to NVGT
* you are new to game design
* you want to make keyboard-first or touch-first audio games
* you want practical rules for speech, sound, menus, play loops, and player guidance

Skip this chapter if you are trying to study engine internals, C++ build steps, or plugin authoring. Those belong elsewhere in the documentation.

## How to read this chapter
This chapter is structured like a game:

* Level 1 teaches how audio games think
* Level 2 helps you choose a game idea small enough to finish
* Level 3 covers the player interface: speech, sound, keyboard, touch
* Level 4 covers the game loop
* Level 5 shows a small playable structure in NVGT
* Level 6 covers content, feedback, difficulty, and pacing
* Level 7 is a launch checklist
* The final section is a cheat sheet you can revisit while building

If you are impatient, read the cheat sheet first and come back later.

## Level 1: Learn to Think Without Screens
An audio game is not a visual game with the graphics removed.

That mistake creates most bad audio games.

In a visual game, the player can often absorb many pieces of information at once: position, health, enemies, terrain, menus, cooldowns, and story text. In an audio game, information arrives over time. The player hears one thing, then another thing, then another thing. That changes everything.

### The core law of audio game design
If the player must hear it, then it competes with every other sound.

That means:

* speech is expensive
* repetition is expensive
* long voice lines are expensive
* simultaneous sounds are expensive
* unclear controls are fatal

Your job is not to maximize output. Your job is to make the next correct action obvious.

### Replace visuals with four pillars
Most audio games are built from four communication channels:

1. `Speech`
Tells the player exact information, names, numbers, story, instructions, and menu labels.

2. `Earcons`
Short interface sounds that mean something immediately:
* move
* confirm
* error
* back
* warning
* reward

3. `World sound`
The sound of the game space itself:
* footsteps
* doors
* water
* wind
* enemy movement
* bullets
* pickups

4. `Control rhythm`
The player learns your game partly through timing:
* how often input is accepted
* how quickly menus respond
* how much delay sits between action and feedback
* whether danger escalates cleanly

If one of these pillars is weak, the player feels lost even if the code is correct.

### What players need in every moment
In almost every scene, the player wants answers to four questions:

* Where am I?
* What can I do?
* What just happened?
* What should I care about right now?

If your game answers those consistently, it feels readable.

If it does not, it feels random.

## Level 2: Pick a Winnable First Project
Beginners usually fail by choosing a project that is too large, not by lacking talent.

Your first NVGT game should fit into one sentence:

* "Move left and right to dodge falling rocks."
* "Listen for a target and press space at the right time."
* "Navigate rooms, collect keys, and avoid one enemy."
* "Choose actions from a menu to survive ten days."

That sentence should define:

* the main verb
* the goal
* the failure state

### Good beginner genres for NVGT
These fit NVGT naturally:

* reaction games
* timing games
* menu RPGs
* simple exploration games
* lane-based action games
* turn-based combat games
* audio puzzle games
* resource management games

### Hard first projects
These are possible, but poor choices for a first game:

* giant online RPGs
* real-time strategy
* sprawling open worlds
* heavily simulated economies
* competitive netcode-heavy action games
* games with dozens of parallel systems

### Scope filter
Before you write code, answer these:

* Can I describe the main loop in one paragraph?
* Can I prototype the core interaction in one file?
* Can I test the game in under two minutes?
* Can the player learn the rules in under one minute?

If any answer is no, shrink the design.

## Level 3: Build the Player's Ears
In NVGT, interface work is game design work.

### Speech design rules
Speech should do precise work.

Use speech for:

* naming a location
* stating a resource count
* explaining a new mechanic
* reading a menu item
* confirming rare or important state changes

Avoid speech for:

* every footstep
* every cursor movement in active combat
* repeating unchanged status constantly
* narrating things the player already clearly hears

Good:

* "North corridor."
* "Potion picked up."
* "Health 30."
* "Locked door."

Bad:

* "You are now still standing in the north corridor and your health remains 30 and the door in front of you is still locked."

### Earcon design rules
Give actions distinct, short sounds.

At minimum, define a sound language for:

* navigation
* selection
* cancel/back
* invalid action
* danger
* reward

The built-in `menu` include already expects this style. Its class exposes properties like `click_sound`, `select_sound`, `edge_sound`, `wrap_sound`, `open_sound`, and `close_sound`. That is not just convenience. It is a design hint.

The player should be able to tell the difference between:

* "I moved"
* "I confirmed"
* "That failed"
* "I reached the edge"
* "I am in danger"

without waiting for speech.

### World audio rules
World sound should answer position and consequence.

Use world audio to tell the player:

* where an object is
* whether it is moving
* how far away it is
* whether it is safe, neutral, or hostile

If you use positional or environment-driven audio, consider `sound_pool.nvgt` for a convenient world-sound workflow. Even if you do not build a full spatial game, thinking in terms of "what sound tells the player where the important thing is" will improve your design.

### Silence is also design
If every moment is noisy, nothing feels important.

Silence can mean:

* safety
* suspense
* empty space
* a pause before a reveal
* a chance for the player to think

Do not fill all silence just because you can.

## Level 4: Design Input Before Content
Many beginners create rooms, enemies, and items before they decide how the player actually acts. That is backwards.

Start with the controls.

### Keyboard-first design
For keyboard play, decide:

* one confirm key
* one cancel key
* movement keys
* one repeat-status key
* one help key

Good default habits:

* arrows or WASD for movement
* `Enter` or `Space` for confirm
* `Escape` for back or pause
* `H` or `F1` for help
* `S` for status

Do not make the player memorize twenty bindings before the game becomes fun.

### Touch-first design
Touch design should not imitate a keyboard blindly.

Good touch mappings:

* one-finger swipe directions for movement
* one-finger double tap for confirm
* two-finger double tap for alternate action or pause
* two-finger swipe left for back or escape
* long press for context or help

NVGT's `touch.nvgt` is built for this style. The `touch_gesture_manager` can convert gestures into keyboard-like input through `touch_keyboard_interface`, which means you can often support touch by mapping gestures onto the same action logic your keyboard controls already use.

That is the important idea:

*Different inputs, shared game actions.*

Do not write one game for keyboard and a separate game for touch. Write one action model, then map both input methods into it.

### Action vocabulary
Define your game actions in plain language first:

* move north
* move south
* attack
* interact
* open menu
* read status
* pause

Then map keys and gestures onto those actions.

This keeps your code cleaner and your design more portable.

## Level 5: Choose the Right NVGT Interface Tool
NVGT gives you several ways to present interaction. Use the simplest one that matches the problem.

### Use `menu.nvgt` when
Use `menu` for:

* title screens
* pause menus
* shop choices
* dialogue choices
* inventory lists
* option lists

It already provides:

* list navigation
* intro speech
* selection handling
* optional wrap behavior
* search and go-to support through the internal form list
* menu navigation sounds

This is usually the fastest way to create a readable non-visual menu.

### Use `form.nvgt` when
Use `audio_form` for:

* settings screens
* save/load dialogs
* character creation
* text entry
* multi-control menus
* structured interfaces with checkboxes, sliders, buttons, lists, and input fields

`audio_form` uses return values and `get_last_error()` instead of exceptions, so when an operation fails, check the result and diagnose it instead of guessing.

Also note the practical shape of the system:

* create a window
* create controls
* focus a sensible first control
* call `monitor()` in a loop
* react to `is_pressed(...)`

That pattern is central to NVGT UI.

### Use direct input loops when
Use direct loops with `key_pressed(...)`, sound playback, and speech when:

* the game is real-time
* the player must react quickly
* menu-style controls would slow the experience down

Examples:

* dodge game
* combat arena
* rhythm challenge
* sonar exploration

### Rule of thumb
If the player is choosing from options, use `menu` or `audio_form`.

If the player is performing actions in time, use a direct game loop.

## Level 6: The Main Loop Is the Heartbeat
Every game needs a heartbeat.

In NVGT, many interactive scripts naturally use a loop like this:

```nvgt
while (running) {
    wait(5);
    // read input
    // update game state
    // play feedback
}
```

This matters for two reasons:

* it keeps the game responsive without busy-waiting
* `wait()` also keeps normal window processing alive

If you are using `menu.monitor()` or `audio_form.monitor()`, the same heartbeat idea still applies. You typically call `monitor()` inside a short loop and let the interface advance one step at a time.

### The order of a healthy game loop
A good loop usually does this:

1. read input
2. update state
3. trigger feedback
4. check win or loss
5. wait briefly

That order keeps cause and effect readable.

### Do not do this
Common early mistakes:

* speaking large status messages every loop
* polling without `wait()`
* stacking too many sounds at once
* hiding game logic inside random global flags
* mixing menu code, battle code, save code, and sound code in one giant function

## Level 7: Build a Tiny Playable Room
The best tutorial is a small game that already feels like a game.

This example is intentionally simple. It is not trying to show every NVGT feature. It shows structure.

### Design goal
The player:

* starts in a room
* presses left or right to move between three positions
* presses space to search
* finds a key at the center
* reaches the locked door at the right
* wins after using the key

### Why this is a good first project
It teaches:

* input handling
* state variables
* speech restraint
* contextual sound feedback
* a small win condition

### Example script
```nvgt
#include "speech.nvgt"

const int POS_LEFT = 0;
const int POS_CENTER = 1;
const int POS_RIGHT = 2;

int player_pos = POS_LEFT;
bool key_found = false;
bool running = true;

void announce_position() {
    if (player_pos == POS_LEFT) speak("Left side of the room.");
    else if (player_pos == POS_CENTER) speak("Center of the room.");
    else if (player_pos == POS_RIGHT) speak("Door.");
}

void move_left() {
    if (player_pos <= POS_LEFT) {
        speak("Wall.");
        return;
    }
    player_pos -= 1;
    announce_position();
}

void move_right() {
    if (player_pos >= POS_RIGHT) {
        speak("Wall.");
        return;
    }
    player_pos += 1;
    announce_position();
}

void search_here() {
    if (player_pos == POS_CENTER && !key_found) {
        key_found = true;
        speak("You found a key.");
        return;
    }
    if (player_pos == POS_RIGHT) {
        if (key_found) {
            speak("Door unlocked. You escaped.");
            running = false;
        }
        else {
            speak("Locked door.");
        }
        return;
    }
    speak("Nothing useful here.");
}

void main() {
    show_window("Tiny room");
    speak("Find the key and open the door. Left and right move. Space searches. Escape quits.");
    announce_position();

    while (running) {
        wait(5);

        if (key_pressed(KEY_LEFT)) move_left();
        if (key_pressed(KEY_RIGHT)) move_right();
        if (key_pressed(KEY_SPACE)) search_here();
        if (key_pressed(KEY_S)) {
            speak("Position " + player_pos + ". Key " + (key_found ? "found" : "not found") + ".");
        }
        if (key_pressed(KEY_ESCAPE)) {
            speak("Goodbye.");
            break;
        }
    }
}
```

### What this tiny game teaches
Notice what it does not do:

* no giant narration
* no overbuilt class hierarchy
* no unnecessary menus
* no fake complexity

It creates a readable loop, a goal, and a reward.

That is enough to start designing.

## Level 8: Add Menus the Smart Way
Many games need a title menu before they need a combat system.

Here is the practical approach:

* use `menu` for the title screen
* use `audio_form` for settings
* use direct input for live gameplay

That division keeps things clean.

### A clean title menu structure
A title menu often needs only:

* New game
* Continue
* Settings
* Credits
* Exit

The `menu` class is ideal here because it already handles list behavior and lets you attach distinct sounds to navigation and selection. It is also built on an internal `audio_form` list, which means it inherits mature list behavior instead of making you reinvent it.

### A clean settings structure
Settings often belong in `audio_form` because forms are good at mixed control types:

* checkbox for tutorial hints
* slider for music or speech volume
* list for difficulty
* button for save

### When forms become bad design
Just because `audio_form` can build large interfaces does not mean you should create giant forms.

Keep forms focused.

A beginner-friendly rule:

* one form, one job

Examples:

* audio settings
* controls
* player name
* save slot selection

not:

* one mega-form that contains every game option, profile system, credits screen, and encyclopedia

## Level 9: Design Feedback That Teaches
A game teaches the player long before any tutorial text does.

### Good feedback loop
Action -> immediate sound -> optional speech -> consequence

Example:

* player presses attack
* swing sound plays
* enemy hurt sound plays
* speech says "Critical hit" only if it matters

### Bad feedback loop
Action -> silence -> delay -> long speech paragraph

That feels broken even when it is technically working.

### Repeat important state on demand, not constantly
Always give the player a way to ask for status:

* health
* ammo
* room name
* objective
* current target

But do not force that information into every second of play.

### Failure should sound different from danger
These are not the same:

* `danger`: a threat is approaching
* `failure`: your action did not work

Example:

* danger = rising alarm pulse
* failure = short error buzz

This distinction reduces confusion fast.

## Level 10: Tutorials Should Disappear
Many beginner games over-explain forever.

The best tutorial is front-loaded and then gets out of the way.

### Teach in layers
Layer 1:
* one sentence goal

Layer 2:
* basic movement

Layer 3:
* one special action

Layer 4:
* the first real challenge

Let the player act between lessons.

### Good tutorial line
"Press left and right to move. Press space to search."

### Bad tutorial line
"Welcome to the ancient trial chamber where your destiny will be shaped by movement, searching, interaction timing, hazard analysis, and tactical awareness..."

### Use repetition sparingly
Allow the player to replay instructions with a help key or menu item. Do not repeat the whole tutorial every time they enter a room.

## Level 11: Difficulty Without Visual Tricks
Without graphics, difficulty often comes from:

* timing
* memory
* recognition
* prioritization
* spatial hearing
* resource tradeoffs

That is enough for deep gameplay.

### Fair difficulty
Fair difficulty means:

* danger has a readable cue
* failure has a clear cause
* recovery is possible
* mastery comes from learning, not guessing

### Unfair difficulty
Unfair difficulty usually sounds like:

* threats arrive with no readable warning
* speech masks essential sounds
* controls are overloaded
* success depends on memorizing hidden rules

If a player loses and cannot explain why, your design likely failed before the player did.

## Level 12: Storytelling Without Pictures
Audio games can be extremely atmospheric, but atmosphere should support interaction.

### Strong audio storytelling tools
Use:

* voice tone
* ambient loops
* recurring motifs
* character catchphrases
* distance and reverb
* silence before important events

### Avoid turning story into blockage
If story speech constantly interrupts play, the player stops listening.

Treat story lines like valuable items:

* place them carefully
* make them distinct
* do not flood the player with them

### The three layers of scene audio
Think of scenes as:

* `bed`: ambience underneath everything
* `signals`: interactable or dangerous sounds
* `speech`: exact meaning

If all three layers fight for attention, reduce one.

## Level 13: Save Systems, Options, and Respect
These are not side features. They are accessibility and trust.

Your game should quickly provide:

* save and load
* configurable speech behavior where appropriate
* volume controls
* repeat-help access
* a reliable way to quit or back out

NVGT's `settings.nvgt`, `ini.nvgt`, and `audio_form` tools make this much easier than hand-rolling everything.

### Respect the player's time
Good:

* fast restarts
* short menus
* skippable intros
* immediate confirmation after key actions

Bad:

* repeating logos forever
* long forced narration after every death
* hidden save behavior
* no pause path

## Level 14: Grow Your Prototype Into a Real Game
Once the tiny prototype works, grow it in this order:

1. make the core action fun
2. make the feedback clearer
3. add one new mechanic
4. add one new content set
5. add settings and save data
6. polish pacing
7. package the game

Do not add networking, crafting, skill trees, lore databases, and procedural weather before step 1 is solid.

### A good expansion pattern
For the tiny room game, expand like this:

* add more rooms
* add one enemy
* add a health value
* add a status key
* add inventory
* add a title menu
* add settings

Each step preserves the original fun loop.

### A bad expansion pattern
* rewrite the prototype three times
* replace all controls at once
* add six resource systems
* add story scenes before the interaction loop feels good

## Level 15: A Simple NVGT Architecture That Scales
You do not need a giant framework.

For many projects, this structure is enough:

* `main.nvgt`: startup, title menu, scene switching
* `game.nvgt`: core gameplay loop
* `ui.nvgt`: menus and forms
* `audio.nvgt`: helper functions for speech and sounds
* `data.nvgt`: constants, item tables, rooms, enemy data
* `save.nvgt`: save and load logic

### Helpful design habits
Use constants for:

* damage values
* timing windows
* volume steps
* room IDs
* menu item IDs

Use helper functions for:

* speaking status
* moving between rooms
* playing common sounds
* checking win or loss

This keeps your code readable and makes balancing easier later.

## Level 16: Keyboard and Touch Together
If you want both desktop and mobile play, start with action parity.

Example action model:

* move left
* move right
* confirm
* cancel
* status

Example mappings:

* keyboard left arrow -> move left
* keyboard right arrow -> move right
* keyboard space -> confirm
* touch swipe left -> move left
* touch swipe right -> move right
* touch double tap -> confirm
* touch two-finger swipe left -> cancel

When touch gestures simulate the same actions as keys, your design stays consistent and your code becomes simpler.

## Level 17: Test Like an Audio Designer
A bug in an audio game is not only a crash.

These are also bugs:

* two important sounds masking each other
* no cue for the edge of a menu
* speech interrupting itself constantly
* a touch gesture doing something different than the equivalent key
* the player getting stuck with no spoken clue

### Manual test checklist
Whenever you add a feature, ask:

* Can the player tell what changed?
* Can the player recover from a mistake?
* Is there a shorter line of speech that would do the same job?
* Does failure have a distinct sound?
* Can the player request status at any time?
* Does the game still make sense with no visuals at all?

If possible, let someone else play without explanation and observe where they hesitate.

Hesitation is design data.

## Level 18: Release Mindset
Before you think about shipping, make sure your game:

* starts quickly
* explains itself quickly
* saves safely
* handles escape and back paths reliably
* has consistent sound levels
* does not overwhelm new players with speech

When you are ready to package your game, read the distribution chapter of the manual for the release workflow. That topic is separate from design, and it is best handled after the game itself is readable and fun.

## Boss Fight: Common Beginner Mistakes
These are the mistakes that most often make a game feel worse than it really is.

### 1. Talking too much
If everything speaks, nothing stands out.

### 2. Using speech where a short sound would be faster
"Cannot move there" is slower than an error earcon unless exact wording matters.

### 3. Hiding state
If health, ammo, position, or objective matter, give the player a status command.

### 4. Building giant forms
Small focused forms beat one massive settings labyrinth.

### 5. Mixing game logic and presentation everywhere
Keep rules separate from the sound and speech used to announce them when you can.

### 6. No onboarding
A game can be hard. It must not be unreadable.

### 7. Scope explosion
Shipping a small finished game teaches more than abandoning a dream MMO.

## Final Treasure: Quick Design Patterns
These patterns work well in NVGT.

### Pattern: Safe menu, risky world
* use `menu` for title and pause
* use direct input for gameplay
* let the player retreat to menus cleanly

### Pattern: Speech on demand
* play short sounds by default
* map one key or gesture to repeat exact status

### Pattern: One mechanic, many situations
* one listening mechanic
* many enemy arrangements, rooms, or timing pressures

### Pattern: Earcon ladder
* soft cue for neutral movement
* sharper cue for danger
* strong cue for failure
* bright cue for success

### Pattern: Shared action map
* keyboard and touch both feed the same game actions

## Cheat Sheet
Keep this section nearby while building.

### Design rules
* Make the next correct action obvious.
* Prefer short sounds over repeated speech.
* Use speech for exact meaning, not constant chatter.
* Give the player a status command.
* Teach one mechanic at a time.
* Shrink scope until the prototype is finishable.

### NVGT tool choices
* `speech.nvgt`: high-level speech output.
* `menu.nvgt`: title screens, pause menus, lists, simple choices.
* `form.nvgt`: settings, text input, structured interfaces.
* `touch.nvgt`: gesture handling and keyboard-style gesture mapping.
* `sound_pool.nvgt`: convenient world or positional sound management.

### UI habits
* Focus the first useful control.
* Pair navigation with click sounds.
* Pair confirm with a distinct select sound.
* Pair invalid actions with a fast error sound.
* Keep forms small and single-purpose.

### Loop habits
* Use short loops with `wait(5)` or similar.
* Read input, update state, then play feedback.
* Do not spam speech every loop.
* Keep the game responsive.

### Input habits
* Define actions first, then map keys and gestures.
* Keep keyboard bindings simple.
* Map touch gestures onto the same action model.
* Reserve one input for help or status.

### Content habits
* Add one mechanic at a time.
* Reuse one mechanic in many situations.
* Make failure readable.
* Let the player recover.

### Sound habits
* Distinguish navigation, confirm, error, danger, and reward.
* Let important sounds cut through.
* Avoid masking gameplay cues with narration.
* Use silence on purpose.

### First game recipe
1. Pick one mechanic.
2. Build a one-room or one-screen prototype.
3. Add clear controls.
4. Add clear feedback.
5. Add a win state and loss state.
6. Add a simple title menu.
7. Add settings and save support if the game needs them.
8. Polish speech until it is shorter.

## Where to go next
After this chapter, the most useful next reading is usually:

* the getting started chapter
* the game development tutorial
* the `audio_form` reference
* the `menu` reference
* the `touch` reference
* the distribution chapter once the game is playable

Build something tiny first. A finished ten-minute audio game is worth more than a hundred pages of unfinished design notes.
