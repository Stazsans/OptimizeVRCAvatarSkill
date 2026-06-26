# VRChat avatar performance ranks

Use this reference to turn raw `AvatarPerformanceStats` numbers into a rank, and to decide which metric to fix first.

Sources (verified 2026-06-26):
- VRChat Creators docs — Performance Ranks: https://creators.vrchat.com/avatars/avatar-performance-ranking-system
- VRChat Wiki — Avatar Performance Ranking: https://wiki.vrchat.com/wiki/Guides:Avatar_Performance_Ranking

Re-verify these numbers against the official pages before reporting, because VRChat changes thresholds between SDK releases (texture-memory and material-slot rules changed in 2025).

## Core rules

- **The avatar's rank equals its single worst metric.** One metric over the Poor limit drops the whole avatar to Very Poor, no matter how good everything else is. Optimization is therefore a game of raising the floor, not the average.
- **A value at or below the column limit qualifies for that column.** "Excellent" requires every metric to sit at or under the Excellent limit. A value above the Poor limit is Very Poor.
- **Disabled objects still count.** Every GameObject and Component counts toward the rank even when inactive or toggled off. Removing a cost means deleting it or excluding it at build time, not just disabling it.
- **Mesh Read/Write enabled forces Very Poor.** If any mesh (including particle systems) has Read/Write enabled, the Triangles stat reports "Mesh Read/Write Disabled" and the avatar is immediately Very Poor regardless of the real triangle count. Check this first — it is a common, cheap-to-fix cause of Very Poor.
- **PC and Android (Quest / mobile) use different tables.** An avatar that is Good on PC can be Very Poor on Android. Always measure and report both platforms when the avatar may be uploaded for Quest/mobile.
- **Going past the Very Poor floor on Android strips features.** On Android, exceeding the limits causes VRChat to forcibly remove components at runtime (PhysBones, Contacts, Constraints, Animators, Lights, Particle Systems) or replace the avatar with its Fallback — see the enforcement table below.

## Rank thresholds — PC

Maximum value allowed for each rank. A value above the Poor column is Very Poor.

| Metric | Excellent | Good | Medium | Poor |
| --- | --- | --- | --- | --- |
| Triangles | 32,000 | 70,000 | 70,000 | 70,000 |
| Texture Memory | 40 MB | 75 MB | 110 MB | 150 MB |
| Skinned Meshes | 1 | 2 | 8 | 16 |
| Basic Meshes | 4 | 8 | 16 | 24 |
| Material Slots | 4 | 8 | 16 | 32 |
| PhysBone Components | 4 | 8 | 16 | 32 |
| PhysBone Affected Transforms | 16 | 64 | 128 | 256 |
| PhysBone Colliders | 4 | 8 | 16 | 32 |
| PhysBone Collision Check Count | 32 | 128 | 256 | 512 |
| Contacts | 8 | 16 | 24 | 32 |
| Constraint Count | 100 | 250 | 300 | 350 |
| Constraint Depth | 20 | 50 | 80 | 100 |
| Animators | 1 | 4 | 16 | 32 |
| Bones | 75 | 150 | 256 | 400 |
| Lights | 0 | 0 | 0 | 1 |
| Particle Systems | 0 | 4 | 8 | 16 |
| Mesh Particle Polygons | 0 | 2,000 | 2,000 | 2,000 |

Notes:
- Past Good (70,000) more triangles never improve the PC rank, so reducing below 70,000 only matters to reach Good/Excellent. Aim for ≤70,000 for Good and ≤32,000 for Excellent; cutting further than the target column is wasted effort.
- Bounds Size also affects the rank (2.5m cube for Excellent, larger for lower ranks) but is rarely the limiting metric on a purchased avatar.

## Rank thresholds — Android (Quest / mobile)

Maximum value allowed for each rank. Android is far stricter; this is usually where a purchased avatar fails hardest.

| Metric | Excellent | Good | Medium | Poor |
| --- | --- | --- | --- | --- |
| Triangles | 7,500 | 10,000 | 15,000 | 20,000 |
| Texture Memory | 10 MB | 18 MB | 25 MB | 40 MB |
| Skinned Meshes | 1 | 1 | 2 | 2 |
| Basic Meshes | 1 | 1 | 2 | 2 |
| Material Slots | 1 | 1 | 2 | 4 |
| Animators | 1 | 1 | 1 | 2 |
| Bones | 75 | 90 | 150 | 150 |
| PhysBone Components | 0 | 4 | 6 | 8 |
| PhysBone Affected Transforms | 0 | 16 | 32 | 64 |
| PhysBone Colliders | 0 | 4 | 8 | 16 |
| PhysBone Collision Check Count | 0 | 16 | 32 | 64 |
| Contacts | 2 | 4 | 8 | 16 |
| Constraint Count | 30 | 60 | 120 | 150 |
| Constraint Depth | 5 | 15 | 35 | 50 |
| Particle Systems | 0 | 0 | 0 | 2 |
| Total Particles Active | 0 | 0 | 0 | 200 |

Notes:
- For Android the cheapest big wins are usually Texture Memory (atlas + resolution/compression), Material Slots (atlas/merge to 1–4), and Skinned Meshes (merge to 1–2).
- Android additionally enforces a hard upload size limit and may show the avatar as a Fallback/Impostor if it is too large, independent of these stats.

## Android enforcement when a metric exceeds the Very Poor floor

On Android, blocking is not just cosmetic — VRChat removes the offending parts at runtime:

| Metric over limit | What VRChat does |
| --- | --- |
| Triangles / Texture Memory / Skinned Meshes / Basic Meshes / Material Slots / Bones | Avatar replaced with Fallback |
| PhysBone Components / Transforms / Colliders / Collision Check Count / Contacts | All PhysBone, PhysBone Collider, and Contact components removed |
| Constraint Count or Depth | All Constraint components removed |
| Animators | All animators except the root animator removed |
| Lights | All Lights removed |
| Particle Systems / Total Particles Active | All Particle Systems removed |

This means a non-destructive plan must bring the avatar *under* the target rank's limits; merely "close" still triggers stripping or Fallback on Android.

## How to choose a target

- **Good is usually the right goal.** It is shown by default to most users and is reachable on a typical purchased avatar without sacrificing visible quality. Excellent often requires giving up toggles/outfits.
- Report each metric's current value, its rank for that value, and the limit it must reach for the chosen target. Lead with the metric(s) currently setting the rank.
