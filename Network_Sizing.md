# Insurgency Ops: Network Sizing Guide

How large to make the insurgent network for your server's player count and map size.

## How the network is built

Each campaign plans the whole insurgent network at the start:

- **Leader**: one per campaign. Killing the leader ends the campaign.
- **Commanders**: each one controls a region of the map.
- **Cells**: insurgent groups based in towns within a commander's region.
- **Caches**: weapon caches held by cells, destroyed with demolition charges.

Every region gets a random number of cells between the min and max. Every cell gets a random number of caches between its own min and max. The totals below are averages, so the actual network will vary with the seed and with how many towns the map has.

**Total nodes** = commanders + cells + caches + 1 (leader)

There is no setting for nodes. The node count is the result of the network settings below, so you control it through commanders, cells and caches.

## Settings

These are in the `network` section of `IOP_Config.json` (in `<profile>/InsurgencyOps/` on the server):

```json
"network": {
    "commanders": 4,
    "cellsPerCommanderMin": 3,
    "cellsPerCommanderMax": 6,
    "cachesPerCellMin": 1,
    "cachesPerCellMax": 2
}
```

| Key | What it does | Default |
|---|---|---|
| `commanders` | Number of commanders (one region each) | 4 |
| `cellsPerCommanderMin` | Fewest cells a commander can have | 3 |
| `cellsPerCommanderMax` | Most cells a commander can have | 6 |
| `cachesPerCellMin` | Fewest caches a cell can have | 1 |
| `cachesPerCellMax` | Most caches a cell can have | 2 |

## The rule of thumb

- **Map size sets the commanders and cells.** The campaign isn't finished until the whole map is cleared, so every area needs something in it. Larger maps need more regions and more cells.
- **Player count sets the caches per cell and the AI caps.** With more players, each cell can hold more caches, and more AI can be awake at once so several squads can fight at the same time.

## Recommended values

### Small map (up to ~6 km across)

| Players | Commanders | Cells per commander | Caches per cell | ~Cells | ~Caches | ~Nodes |
|---|---|---|---|---|---|---|
| **12** | 2 | 3–4 | 1–1 | 7 | 7 | 17 |
| **24** | 2 | 4–5 | 1–2 | 9 | 13 | 25 |
| **48** | 3 | 3–4 | 1–2 | 10 | 16 | 30 |

### Medium map (~8–10 km across)

| Players | Commanders | Cells per commander | Caches per cell | ~Cells | ~Caches | ~Nodes |
|---|---|---|---|---|---|---|
| **12** | 3 | 3–4 | 1–1 | 10 | 10 | 24 |
| **24** | 3 | 4–5 | 1–2 | 13 | 20 | 37 |
| **48** | 4 | 4–5 | 1–2 | 18 | 27 | 50 |

### Large map (12 km+ across, Everon-size)

| Players | Commanders | Cells per commander | Caches per cell | ~Cells | ~Caches | ~Nodes |
|---|---|---|---|---|---|---|
| **12** | 3 | 4–5 | 1–1 | 13 | 13 | 30 |
| **24** | 4 | 4–5 | 1–2 | 18 | 27 | 50 |
| **48** | 5 | 4–6 | 1–2 | 25 | 38 | 69 |

The defaults (4 commanders, 3–6 cells, 1–2 caches) give about 18 cells and 27 caches. That suits 24 players on a large map or 48 players on a medium one.

## AI caps

These limits control how many insurgents can be alive at once. They are in the `director` section of `IOP_Config.json`.

| Players | `globalAICap` | `regionAICap` |
|---|---|---|
| **12** | 120 | 60 |
| **24** | 180 | 100 |
| **48** | 250 (default) | 150 (default) |

For scale, with the default group templates the number of AI on the ground is:

- Cell: 14–48
- Cache guards: 12–20 per cache
- Commander: 18–60
- Leader: 24–72

Group size also grows with nearby players, so smaller servers already get smaller groups. The caps are a ceiling, not a target.

## Notes

- **Small maps run out of towns before they run out of cells.** On a small map with few locations, regions reuse towns, and a region with only one town is merged into its neighbour. If the server log keeps showing merged regions, lower `commanders` before you lower the cells.
- **The safe zone takes up space.** No node is placed within `network.safeZoneRadius` (1500 m by default) of player spawns. On small maps this can remove a lot of usable towns, so think about lowering it to around 1000 m.
- **Low player counts on large maps make long campaigns.** For example, 12 players on a large map will take about twice as many sessions to clear as 48 players. The campaign persists through server restarts, so this works, but test it before running it live.
- **Quiet regrouping matters more with small teams.** A town replaces its losses after `director.regroupSeconds` (300 s by default) without casualties. Small teams break contact more often, so they'll see this more.
- **Changes need a new campaign.** In `PERSISTENT_CAMPAIGN` mode (`session.sessionMode`), a campaign that is already running keeps the network it planned when it started. To apply new sizes, start a fresh campaign.

## Choosing a map size

| Size | Rough playable area | Typical layout |
|---|---|---|
| Small | Up to ~6 × 6 km | A handful of towns, one main road network |
| Medium | ~8–10 km across | Several town clusters |
| Large | 12 km+ across | Many towns and villages, multiple regions |

If you aren't sure which size a map is, start with **Medium** and check the server log for how many regions get merged.
