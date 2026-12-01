# Turbo Tumble 🏐

A bright, speedy 3D downhill ball game that runs right in your browser. Roll down an endless
sky-high track, dodge the blocks, fly over the gaps, and don't fall off!

## Play

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). Double-clicking the
file works fine, and you don't need to install anything.

| Action | Keyboard | Phone / tablet |
| --- | --- | --- |
| Steer left | `←` or `A` | Hold the left side of the screen |
| Steer right | `→` or `D` | Hold the right side of the screen |
| Start / restart | `Space` or `Enter` | Tap |
| Pause | `P` or `Esc` | Pause button |
| Mute | `M` | Speaker button |

## Difficulty modes

Pick a mode on the title screen (click it, use `←` `→`, or press `1` `2` `3`).

| Mode | Ball | Hitbox | Top speed | Tracks |
| --- | --- | --- | --- | --- |
| Easy | Small | Smaller than the ball (forgiving) | 144 km/h | Wide |
| Normal | Medium | A little smaller than the ball | 180 km/h | Medium |
| Hard | Big | Exactly the ball | 216 km/h | Skinny, packed with blocks |

Each mode keeps its own best score. On every mode, the open gaps between blocks are sized for
that mode's ball, so even Hard always has a way through.

## Ball types

Pick a ball on the title screen (click it, or use `↑` `↓`). Each ball's size and speed are
compared with the current mode's normal ball, so a Zoomer on Hard is still bigger than a Zoomer
on Easy.

| Ball | Size | Speed | Steering | Trade-off |
| --- | --- | --- | --- | --- |
| Marble | 55% | 135% | Extra nimble | Lots of wiggle room, very little time to react |
| Zoomer | 70% | 120% | Nimble | Small and speedy |
| Classic | 100% | 100% | Normal | The all-rounder |
| Boulder | 150% | 80% | Heavy | More time to react, tighter squeezes |
| Moon | 170% | 70% | Heaviest | Slowest, but the gaps feel tiny |

Your best score for each mode remembers which ball you used.

## How it works

- The ball keeps speeding up, tracks get skinnier and the blocks pile up the farther you go.
- Every 500 m you roll into a new zone with fresh colors: Peach Sunset, Mint Lagoon,
  Grape Galaxy, Lemon Fizz and Berry Storm.
- Watch for sliding blocks, skinny bridges, zigzags, big jumps and hop pads.
- Every level is made up on the fly, so no two runs are the same. The level maker always leaves
  you an open lane you can reach in time.
- Your best distance is saved in your browser.

## Files

- `index.html` is the whole game: the 3D world, physics, sounds and menus.
- `three.min.js` is [three.js](https://threejs.org) r149 (MIT license), the 3D engine it uses.
