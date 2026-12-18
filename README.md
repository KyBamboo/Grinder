# Grinder

**Skies over Catville.** The birds of Catville have turned evil, and they're pooping the town into the ground. One orange tabby in a leather helmet, goggles and his dad's old flying jacket climbs into a 1917 biplane to grind them into feather dust, and to find out why the birds went bad.

![Grinder — Ol' Rusty grinding pigeons over Catville](screenshots/hero.png)

**[▶ Play in your browser](https://kybamboo.github.io/Grinder/)**, or download [`index.html`](index.html) and open it (rename it if you like, for example to `Grinder.html`). One file: no install, no server, no build step.

## The story

The birds buried Grinder's house and took his mom and dad. Auntie Patches, the mechanic down the road, gives him the name Grinder and the keys to Dad's biplane, Ol' Rusty. Twelve missions take him from Catville's rooftops, over the farms and down Highway 9, to the smokestacks of Skunkville's chemical plant, where the trail of "soil powder" leads.

![Auntie Patches in her barn](screenshots/story.png)

## How to play

Fly into birds **propeller-first** to grind them into feather dust. Ground-up birds pay double dust; shot birds pay single.

You have two gauges to watch:

- **Health** drops when a bird hits your wings or body, or poop lands on you. Meet birds with the prop, not the plane.
- **RPM** is how fast your prop is spinning. Every bird you grind slows it for a moment, then it spins back up. Below the line on the gauge, a slow prop can't chew: birds smack into you and cost health. At zero the engine **stalls**. You drop, so crank fast to restart it.

**Boost** keeps the prop at full RPM while you grind. Poop that reaches the ground buries the town. If the town's bar empties, the mission fails.

## Controls

| Key | Action |
|---|---|
| **Arrows / WASD** | Fly (or press and drag with a mouse or finger) |
| **Space** | Crank the engine after a stall · fire while guns are off |
| **Shift / K** | Boost |
| **F** | Guns on / off (planes with guns) |
| **P / Esc** | Pause |

On a phone, drag to fly; Pause, Guns and Boost are on-screen buttons.

## Patches' hangar

Spend feather dust in Patches' hangar on **8 planes** and **60 upgrades** (15 upgrade lines, 4 levels each: blades, feather filter, cooling, engine power, starter, boost bottle, armor, poop shield, repairs, dust magnet, dust refinery, caliber, fire rate, gunsight and town defense). Every upgrade works on every plane you own.

![Patches' hangar, planes tab](screenshots/hangar.png)

| Plane | Era | Price | Weapons |
|---|---|---|---|
| Ol' Rusty | 1917 biplane | free | Wooden propeller only |
| Tri-Tabby | 1918 triplane | 500 | Four-blade prop |
| Whisker Wind | 1931 mail racer | 1,400 | Nose gun |
| Sharkpurr | 1941 fighter | 2,800 | Two wing guns |
| Tomcat Twin | 1943 twin-boom | 5,000 | Two guns + nose cannon |
| Clawhawk | 1945 gull-wing | 8,000 | Four guns + homing catnip rockets |
| Jet Kitten | 1953 jet | 12,000 | Two cannons; the intake fan grinds birds |
| A-10 Warthog | 1977 tank-buster | 18,000 | Seven-barrel cannon + rockets. BRRRT. |

## Missions

| # | Mission | Where | Goal |
|---|---|---|---|
| 1 | First flight | Catville | Grind 12 birds |
| 2 | Market day | Catville market | Grind 22 birds |
| 3 | Colonel Crow | Catville | Boss |
| 4 | Green eyes | Tabitha's farm | Grind 26 birds (watch for toxic pigeons) |
| 5 | Highway 9 | Highway 9 | Grind 30 birds |
| 6 | Gertrude | The farms | Boss: Gertrude the giant goose |
| 7 | Bags of yum | The farms | Pop 5 powder blimps |
| 8 | Skunkville skies | Skunkville | Grind 40 birds |
| 9 | The smokestacks | Skunkville | Grind 45 birds |
| 10 | Shut the valves | Skunkville | Destroy 6 waste valves |
| 11 | Night raid | Catville | Survive 100 seconds |
| 12 | The Big Squawk | Skunkville | Final boss |

Finish mission 2 to unlock **Free flight**, an endless mode that gets harder, changes scenery and throws bosses at you.

![Gertrude the Goose](screenshots/boss.png)

## Saving

Progress saves in your browser. **Settings → Save code** gives you a code to copy your progress to another browser or device.

## One file

The whole game is [`index.html`](index.html). Inside it, in order: the page and menus, the game data (planes, upgrades, birds, missions and the story script), the art (every cat, bird, plane, town and story scene, drawn in code), and the engine (flying, grinding, guns, bosses, HUD, hangar, sound and saving).

## License

[MIT](LICENSE) © 2026 Kyle Timothy Tucker. All art, sound, characters, story and missions are generated in code: no image or audio files. Fonts (Alfa Slab One, Nunito) load from Google Fonts; offline, the game falls back to system fonts.
