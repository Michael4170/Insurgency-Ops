# Insurgency Ops: Network Sizing Guide

How large to make the insurgent network for your server's player count and map size.

## How the network is built

Each campaign plans the whole insurgent network at the start:

- **Leader**: one per campaign. Killing the leader ends the campaign.
- **Commanders**: each one controls a region of the map.
- **Cells**: insurgent groups based in towns within a commander's region.
- **Caches**: weapon caches held by cells, destroyed with demolition charges.

**Total nodes** = commanders + cells + caches + 1 (leader)

## The rule of thumb

- **Map size sets the network size.** The campaign isn't finished until the whole map is cleared, so every area needs something in it. Larger maps need more commanders and cells.
- **Player count sets how many caches there are and how much AI is active.** With more players, each cell can hold more caches, and more AI can be awake at once so several squads can fight at the same time.

## Network size

Values are **commanders · cells · caches**.

| Players | Small map (≤6 km) | Medium map (~8–10 km) | Large map (12 km+, Everon-size) |
|---|---|---|---|
| **12** | 2 · 6 · 8 | 3 · 9 · 12 | 3 · 12 · 15 |
| **24** | 2 · 8 · 12 | 3 · 12 · 18 | 4 · 16 · 24 |
| **48** | 3 · 10 · 16 | 4 · 16 · 26 | 5 · 22 · 35 |

**Total nodes**

| Players | Small | Medium | Large |
|---|---|---|---|
| **12** | 17 | 25 | 31 |
| **24** | 23 | 34 | 45 |
| **48** | 30 | 47 | 63 |

## Active AI caps

These limits control how many insurgents can be spawned at once.

| Players | Map AI cap | Per-region AI cap |
|---|---|---|
| **12** | 70 | 25 |
| **24** | 95 | 35 |
| **48** | 120 | 40 |

## Notes

- **Small maps run out of towns before they run out of cells.** If a small map has too few locations, regions get merged and the network ends up smaller than you set. If that keeps happening, lower the commander count first.
- **Low player counts on large maps make long campaigns.** For example, 12 players on a large map will take about twice as many sessions to clear as 48 players. The campaign persists through server restarts, so this works, but test it before running it live.
- **Watch the per-region cap at 48 players.** A cache guard group can have 12–20 insurgents on the ground. Make sure the per-region cap still leaves room for the cells and the commander's group when several caches in one region are active.
- **Quiet regrouping matters more with small teams.** Units that aren't in contact refill their manpower after a quiet period (300 s by default). Small teams break contact more often, so they'll see this refill more.
- **Changes need a new campaign.** A persistent campaign that is already running keeps the network it planned when it started. To apply new sizes, start a fresh campaign.

## Choosing a map size

| Size | Rough playable area | Typical layout |
|---|---|---|
| Small | Up to ~6 × 6 km | A handful of towns, one main road network |
| Medium | ~8–10 km across | Several town clusters |
| Large | 12 km+ across | Many towns and villages, multiple regions |

If you aren't sure which size a map is, start with **Medium** and adjust based on how many regions get merged in the server log.
