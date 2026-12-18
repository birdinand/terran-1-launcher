<div align="center">

# Terran-1

**A from-scratch, fully local AI that learns to play Minecraft: Java Edition through curiosity.**

No cloud. No language models. No pretrained weights. No human gameplay data.
No wiki, no recipe list, no goal list.

[What it is](#what-it-is) &nbsp;·&nbsp;
[How it works](#how-it-works) &nbsp;·&nbsp;
[The brain](#the-brain) &nbsp;·&nbsp;
[The app](#the-app) &nbsp;·&nbsp;
[Accounts and game files](#accounts-and-game-files) &nbsp;·&nbsp;
[Status](#status) &nbsp;·&nbsp;
[Design rules](#design-rules) &nbsp;·&nbsp;
[Credits](#credits)

</div>

---

This is the public page of a non-commercial research project. The source code
and the trained brain are private; this page describes, as fully as it can
without them, what the project is, how it works, and how it treats players'
accounts and Mojang's game.

## What it is

Terran-1 is given a body and a set of drives, and nothing else.

It gets senses: a grid of anonymous block IDs around it, an inventory, its own
health and hunger, and an eye with a fovea. It gets controls: the same keys and
mouse movements a person has. And it gets a reason to care: a layered
curiosity system that rewards it for finding things it cannot yet predict, for
getting better at predicting them, and for having real effects on the world.

It is not told what a tree is. It is not told that wood is useful, that a
crafting grid makes tools, or that night is dangerous. It has no list of
objectives. **Everything it ends up knowing, it worked out by playing.**

<div align="center">

<img src="images/agent-view.png" alt="Three frames the agent captured during a session" width="92%">

</div>

Its eye is built the way an animal's is. Every look arrives as two fields: the
whole window, and the middle ninth of it at three times the detail. A periphery
to notice something moving at the edge of vision, and a fovea to look at the
block in front of it. (The frames above are from an earlier version of the eye,
with a single coarse field.)

The blocks and items it sees are anonymous integers. There is no name table
anywhere in the learning code: the agent cannot know it found "oak_log", only
that something changed in a way it did not expect. That rule is enforced by an
automated test.

It plays in its own single-player world, on one PC, and the same individual
carries on from one session to the next: what it learned and what it
remembers are saved after every session and loaded at the start of the next.

> **Honest expectations.** Days to reach wood, tools and surviving nights.
> Weeks to reach iron and perhaps diamonds. The Ender Dragon is the long game,
> not a promise. This is a research project that may plateau, and progress is
> reported with measurements rather than adjectives.

## How it works

<div align="center">

<img src="images/architecture.png" alt="Minecraft and the mod, the brain, and the launcher, and what is saved" width="100%">

</div>

Three programs run side by side on the same machine:

- **Minecraft with a small Fabric mod.** The mod reads the agent's senses out
  of the game, applies its actions from inside the game (never as operating
  system mouse or keyboard input), and draws a status panel over the window
  for people watching.
- **The brain**, a PyTorch program on the PC's NVIDIA graphics card. It holds
  a recurrent world model that learns to predict what happens next, an
  actor-critic that chooses what to do by imagining outcomes inside that model,
  an ensemble of predictors used to measure its own uncertainty, the drive
  system below, and several layers of memory.
- **The Terran-1 app**, which installs and launches the game, signs the player
  in, and shows what the brain is doing.

The game and the brain talk over a socket bound to `127.0.0.1` and nothing
else. The brain never touches the internet.

### The drive system

<div align="center">

<img src="images/drives.png" alt="Share of motivation per drive across 240 audit windows of a real run" width="100%">

</div>

A single reward signal gets gamed. Terran-1 uses layered drives, each closing a
loophole in the others:

| Drive | Rewards | Exploit it closes |
|---|---|---|
| Disagreement curiosity | Disagreement across an ensemble of predictors | Staring at rain or fire: noise makes predictors agree, so it pays nothing |
| Learning progress | *Improvement* in prediction, not surprise itself | Repeating one trick forever; mastered things stop paying |
| Memory novelty | States unlike anything in its memory | Looping around familiar places |
| Empowerment | Large, reliable, predictable effects on the world | Passivity; this is what seeds building |
| Homeostasis | Health, hunger, damage as felt signals | Dying on purpose for novelty |
| Milestones | A tiny one-time bonus per advancement per world | Achievement farming |

Every training window records how much of the agent's motivation came from
each drive. If one drive dominates for too long, the weights rebalance and the
event is logged, except for the body's own channels, which are never turned
down: an agent that stopped minding damage because damage had become common is
exactly the failure the design exists to prevent.

**Being hurt is a sense, not a penalty.** Damage arrives as its own
observation: that it happened, how much, of what kind, and from which
direction. Burning, drowning and a long fall are different signals the agent
can learn different answers to. A hard enough hit interrupts whatever it was
doing, the moment stays present for a while through decaying traces, and
relief (healing, eating, reaching air) is its own signal rather than merely the
absence of a bad one.

**Dying costs a future rather than a number.** The world model predicts whether
life goes on, and imagined futures are discounted by it, so a state the model
expects to be fatal is worth nothing after it. Nothing anywhere says that dying
is bad.

### Memory

It has a past, and it uses it. Moments are kept as episodic memories and
places are found by how its own internal states cluster, not by anything that
knows what a cave is. At every decision its current state is compared against
the moments it has kept, and the closest few come back as part of what it
reads before acting. Not a lookup it consults, and never an action to copy.
It goes back over the day while it plays, drawn to what surprised it and what
hurt.

### Creativity, concretely

The next stage gives it four mechanisms: it **imagines states it has never
seen** and sets itself goals that are novel but reachable; it keeps a **diverse
archive of skills** rather than collapsing to one way of acting; it is rewarded
for **lasting change to the world**, so building can emerge unscripted; and it
**dreams**, recombining things it has never combined and then testing the
promising ones for real. None of these is a goal handed to it by a person.

## The brain

<div align="center">

<img src="images/brain-map.gif" alt="The brain of a real session, turning: thousands of units placed in 3D by what makes them fire together" width="100%">

</div>

**This is not an illustration.** Every point is one unit of a network that was
really trained, and every position was measured. Each unit's activity was
recorded over thousands of steps of real play and correlated with every other
unit's: units that fire together pull together, and units that share nothing
push apart. Colour is the only thing in the picture that comes from the
architecture, so the eye's units drifting into their own island, and the
decision-making parts forming a limb of their own, are findings rather than a
layout.

**The core today** is about 35 million parameters trained by backpropagation,
which is good at predicting the next moment and bad at being large.

**The second half, being built now**, is a large population of spiking units,
wired sparsely, firing rarely, learning from what happens locally at each
connection, and adding and pruning its own connections as it lives. Measured on
the development machine:

| Units | Connections | Memory | Per tick |
|---|---|---|---|
| 16.8 M | 1.07 B | 4.3 GiB | 6.0 ms |
| **25.2 M** | **1.61 B** | **6.4 GiB** | **8.8 ms** |
| 33.5 M | 2.15 B | 8.6 GiB | 306 ms |

The agent decides twenty times a second, so a tick has about 10 ms to spend,
and the working size is twenty-five million units and 1.6 billion connections.
It is measured and tested but **not yet connected to the playing agent**.

For scale, honestly: a fruit fly has about 140,000 neurons and 55 million
synapses, so this is roughly forty fly brains' worth of connections. A human
brain has about 86 billion neurons and around 150 trillion synapses. Nothing
in this project is presented as though the agent had a human's brain.

**What is not claimed.** The project never says the agent is sentient,
conscious or suffering. It has no language and no chatbot, and anything the
app or the overlay says about it is read off a number that is actually driving
its behaviour.

## The app

<div align="center">

<img src="images/overlay.png" alt="The gaze orb and the status panel over the game" width="100%">

</div>

**One window while it plays.** A bubble over the game shows where the agent's
attention is: it goes to whichever part of the picture is driving its next
action, swells when the brain does not understand what it is looking at, and
takes the colour of whichever drive currently has it. The panel in the corner
reads out which drive is in charge, what it wants, and what it remembers.

**And the agent cannot see any of it.** Its frames are captured from the world
before the overlay is drawn, and an automated test paints the whole overlay in
a colour the game never uses and checks that none of it reaches the agent's
eyes. A brain that could read its own readout would be learning from a mirror.

**The Terran-1 app** is a desktop program for Windows. From it a player signs
in to their Minecraft account, installs and starts the game, watches the
session, looks around a 3D view of the brain, and reads the credits for every
mod it uses. It does not need any other launcher.

## Accounts and game files

Terran-1 only ever launches a copy of Minecraft that the signed-in player owns.

- **Sign-in** uses Microsoft's standard flow in the system browser:
  authorization code with PKCE, redirecting back to the app on `127.0.0.1`.
  The app then signs in through Xbox Live, XSTS and Minecraft services and
  checks the player's Minecraft profile. An account that does not own the game
  is refused.
- **Tokens** are kept only in Windows Credential Manager. They are never
  logged, never written to disk in plain text, and never sent anywhere except
  Microsoft and Minecraft services. If the game crashes, the app removes the
  access token from the crash report Java writes.
- **No offline-mode or cracked accounts.** Not supported, by design.
- **Minimal API use.** The app is a public client with no client secret, and it
  uses no Minecraft or Xbox API beyond sign-in and the profile lookup.
- **Game files** are downloaded from Mojang's own servers and checked against
  Mojang's published hashes. Terran-1 never redistributes the game.
- **Single-player only.** The agent plays in its own worlds and never connects
  to multiplayer servers. Worlds are backed up before they are opened.

## Status

Built and verified on real hardware:

- **The game side:** the mod, its senses and actions, hands-off launching,
  automatic world resume, crash recovery, and a status panel the agent cannot
  see.
- **The brain:** a world model that beats simple baselines at predicting held-out
  play, the six drives, learning while it plays, episodic and place memory, and
  sleep-like consolidation.
- **The viewers:** the gaze bubble and panel, and a 3D brain viewer that shows the
  real units live from a running session.
- **Saving:** the brain's state is checked after every session and only replaces
  the previous one if it loads and works.

Over 1,100 automated tests pass. In one unattended hour with a random agent
the bridge made 69,534 decisions, roughly one per game tick, with no dropped
observations.

Still owed, and not claimed:

- That remembering measurably changes what it does.
- The creativity stage.
- Connecting the large spiking half to the playing agent.
- Fitting each session's saved state into its storage budget.
- The first long runs.

### Roadmap

- [x] Environment and benchmarks
- [x] Bridge between game and brain
- [x] One-click launcher
- [x] Senses and actions, with anonymity and frame-capture tests
- [x] World model
- [x] Saving the brain safely after every session
- [x] Drives and actor-critic; first unprompted item pickups
- [x] Episodic, spatial and sleep-consolidated memory
- [ ] Creativity: self-set goals, skill archive, dreaming, growth
- [x] Gaze bubble and status panel
- [x] 3D brain viewer
- [x] Feasibility of a brain-scale spiking substrate
- [ ] The substrate itself, connected and growing
- [ ] Long runs and tuning

## Design rules

These are not preferences; the project is wrong if it breaks them.

1. **Fully local.** The brain never touches the internet.
2. **Zero human data.** No pretrained weights, no recorded gameplay, no wiki or
   recipe data, no imitation learning.
3. **The brain never sees names.** Anonymous integer IDs only, enforced by a
   test.
4. **No scripted goals or macro actions.** No "get wood", no pathfinding
   helpers, no revealed recipes.
5. **The agent never sees the overlay.** Proved by a test.
6. **Normal difficulty, never ramped.**
7. **Quality is not traded for speed.** Default render distance and graphics
   settings.
8. **The player's machine stays theirs.** Input goes into the game from inside
   it, never as operating system mouse or keyboard events, and nothing takes
   focus or captures the pointer.
9. **Resume, don't blindly create.** The world the agent was last in is found,
   checked and backed up before it is opened.
10. **Legitimate accounts only.** See [Accounts and game files](#accounts-and-game-files).

## Credits

Minecraft: Java Edition is made and owned by Mojang Studios. Terran-1 runs it
with these mods, which belong to their authors and are used unmodified under
their own licences:

| Mod | Authors | Licence |
|---|---|---|
| [Fabric Loader](https://fabricmc.net/) | FabricMC | Apache-2.0 |
| [Fabric API](https://github.com/FabricMC/fabric-api) | FabricMC | Apache-2.0 |
| [Sodium](https://github.com/CaffeineMC/sodium) | CaffeineMC | PolyForm Shield 1.0.0 |
| [Lithium](https://github.com/CaffeineMC/lithium) | CaffeineMC | LGPL-3.0-only |

## Contact

Questions about the project can be left as an
[issue on this repository](../../issues).

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR
MICROSOFT.
