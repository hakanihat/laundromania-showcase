# Laundromania

<p align="center"><img src="media/cover.png" alt="Laundromania cover" width="820"></p>

**A cozy laundromat shop sim for the browser.** Customers drop off their laundry bags; you sort, wash, dry, fold and iron everything by hand, then hand it back before they run out of patience. Earn money, grow the shop, learn new skills and decorate it your way.

### ▶ [Play on CrazyGames](https://www.crazygames.com/game/laundromania)

Desktop and mobile, mouse and touch. Solo project: design, code, art direction, sound and release.

> The source code is private. This repository is a showcase of the game.

## Gameplay

| | |
|---|---|
| <img src="media/shop.png" alt="The shop"> | <img src="media/sort.png" alt="Sorting laundry"> |
| **Run the shop**: customers queue, wait and tip by how quickly you serve them. | **Sort** every item into whites, colours and darks, or the colours run. |
| <img src="media/fold.png" alt="Folding"> | <img src="media/iron.png" alt="Ironing"> |
| **Fold** by hand with swipe gestures, one crease at a time. | **Iron** shirts and dresses along their patterns. |
| <img src="media/stain.png" alt="Stain removal"> | <img src="media/skills.png" alt="Skill tree"> |
| **Scrub stains** and fix buttons in close-up mini-games. | **Grow** on a skill tree, from faster drums to the shop's rating. |

## Features

- A full day loop: rushes, patience, tips, daily goals and a between-day hub
- 15 hands-on mini-games: sorting, folding, ironing, stain removal, shoe cleaning, button sewing and six repair puzzles
- A teach-then-try system: each mini-game is shown once, then the player does it alone, with growing variations
- Upgrades, soaps, a skill tree, decorations, achievements and a collection book
- Regular customers with their own stories, plus pets
- A daily wheel of fortune and seasons with weather and events
- Cloud saves with the player's CrazyGames account

<p align="center"><img src="media/end-of-day.png" alt="End-of-day screen" width="760"></p>

## Christmas update

<p align="center"><img src="media/christmas-cover.png" alt="Christmas cover" width="760"></p>

A seasonal event that switches on by itself every December:

- A 24-door advent calendar with decorations, coupons and gold
- A Christmas-only shop with festive decor, wallpapers and floors
- Four new mini-games: gift wrapping, untangling fairy lights, stitching stockings and packing Santa's sleigh
- Every regular and pet dressed for the season, festive laundry bags and a snowy menu

| Advent calendar | Daily wheel |
|---|---|
| <img src="media/advent.png" alt="Advent calendar"> | <img src="media/wheel.png" alt="Daily wheel"> |

## Under the hood

- **Phaser 4, TypeScript and Vite**, as a static build of under 1 MB
- **Everything drawn in code**: characters, garments, machines and decor are vector drawings with live animation, such as customers' arms reaching for their bags
- **Procedural audio**: every sound effect and music track is synthesized at runtime, with no audio files
- **Performance work for low-end phones**: still drawings are baked into textures automatically, and draw calls are batched (for example, 160 to 46 per frame for the Christmas lights)
- **Mobile-first input**: touch with multi-finger recovery, a sideways layout on upright phones, and any screen shape
- **CrazyGames SDK**: rewarded and midgame ads, cloud saves and account sign-in
- **Automated tests**: about 200 unit tests for the game rules, plus browser bots that play every mini-game by touch

## Contact

Made by **Hakan Mehmed**. Questions or job offers: reach out through my [GitHub profile](https://github.com/hakanihat).
