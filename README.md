<div align="center">

# RE: Outbreak (igorgum's fork)

**Smoother online co-op and less waiting, for File #1 and File #2**

A modified version of [Ninjacornix/reo](https://github.com/Ninjacornix/reo),
the Windows port of Resident Evil Outbreak (PS2).

</div>

---

# What's new

## Enemies no longer teleport/desync

> Zombies don't teleport all over the place on the client's screen anymore (refactored the netcode to compensate).

## Instantaneous room transitions

> Walk through a door and you are in the next room, with no fade to black and no loading
> screen.

<img src="docs/readme/room-transition.gif" alt="Walking through a door straight into the next room" width="50%">

## Faster online menus

> No more long waits on the connection and sign-in screens.

## No more delay when picking up items

> Characters don't hang while trying to pick up items because it is waiting for the server to respond.
> It's as fast as in single player.

## Better synchronized player animations

> Other players move smoothly on your screen, and their animations, like walking and
> aiming, match what they are really doing.

## Skip votes are shown

> When someone presses Start during a cutscene, everyone sees **"X/Y players voted to skip"**.

<img src="docs/readme/skip-vote.png" alt="A cutscene showing &quot;1/2 players voted to skip&quot;" width="50%">

## Skip the intro

> Press Start to skip the logos and the opening movie.

## Faster memory card

> Saving and loading no longer take several seconds.

## Streamlined Character Selection

> No need to check the wiki for stats or character type.

<img src="docs/readme/character-select.png" alt="Character select showing a character's type and stats" width="50%">

---

# Getting started

## Setting up

Setting up the game works the same way as in the original project, so follow
[its instructions](https://github.com/Ninjacornix/reo). As there, you need your own copy
of the game.

---

<sub>All credit for the port goes to the [original project](https://github.com/Ninjacornix/reo)
and its contributors. This version only adds the changes listed above.</sub>
