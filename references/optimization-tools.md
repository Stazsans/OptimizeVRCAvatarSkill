# Optimization tool catalog

Each card lists what the tool fixes, how it installs, whether it is non-destructive, and the key component or entry point to add at build time. Prefer non-destructive (build-time) tools first. Package ids and versions verified 2026-06-26 against the VPM listings linked below; re-check the listing before quoting a version.

All NDMF-based tools apply their changes when **entering Play mode or building the avatar**, not to the source scene. The source hierarchy keeps its original meshes/materials; the optimized result only exists on the uploaded/preview clone. This matches the read skill's "source state vs built state" distinction — always measure the *built* clone, never the source scene, to know the final rank.

## Framework: NDMF (Non-Destructive Modular Framework)

- Package id: `nadena.dev.ndmf`
- Role: the build-time plugin runner that Modular Avatar, Avatar Optimizer, TexTransTool, and most mesh simplifiers hook into. Required (directly or transitively) by almost every tool below.
- Manual bake: `Tools > NDMF > Manual bake avatar` produces a baked clone you can measure without uploading. Use this to verify final stats.
- Non-destructive: yes (it *is* the non-destructive layer).

## AAO: Avatar Optimizer (anatawa12) — primary workhorse

- Package id: `com.anatawa12.avatar-optimizer`
- VPM repo: `https://vpm.anatawa12.com/vpm.json` · Docs: https://vpm.anatawa12.com/avatar-optimizer/en
- Fixes: Skinned Meshes (merge), Material Slots (merge + remove unused), Triangles (remove hidden/occluded geometry), Bones (merge), PhysBones (merge).
- Non-destructive: yes. Applied on Play/build.
- Key components / entry points:
  - `AAO Trace And Optimize` (on the avatar root) — one-click automatic pass; safe default. Enable "Optimize" options; it auto-merges skinned meshes, removes unused material slots, removes unused objects, and more without breaking toggles it can prove are animated.
  - `AAO Merge Skinned Mesh` — explicitly merge several SkinnedMeshRenderers into one (reduces Skinned Meshes and, combined with atlasing, Material Slots).
  - `AAO Merge PhysBone` — merge multiple PhysBone chains into one component (reduces PhysBone Components).
  - `AAO Remove Mesh By BlendShape` / `Remove Mesh By Mask` / `Remove Mesh By Box` / `Remove Mesh In Box` — delete never-seen polygons (e.g. body under clothing) to cut Triangles.
- Best first tool: add `Trace And Optimize` to the root, re-measure, then add targeted components for whatever still exceeds the target.

## d4rkAvatarOptimizer (d4rkc0d3r)

- Package id: `d4rkpl4y3r.d4rkavataroptimizer`
- Install: add the author's VPM/VCC repository, then add the package. Repo URL is on the GitHub README: https://github.com/d4rkc0d3r/d4rkAvatarOptimizer
- Fixes: Skinned Meshes (aggressive mesh merge), Material Slots (material merge + atlas), Triangles indirectly.
- Non-destructive mode: add the `d4rkAvatarOptimizer` component to the avatar root and rely on **"Apply on Upload"** (build-time). This composes with Modular Avatar / VRCFury.
  - Avoid the legacy **"Create Optimized Copy"** button: it bakes a separate avatar destructively in the scene and does not see other non-destructive tools' build-time changes. Only use it if explicitly requested, and only on a copy.
- Strength: often merges materials/meshes more aggressively than AAO, useful when Material Slots or Skinned Meshes are the blocking metric. Verify visuals on the baked clone, since aggressive material merging can change shader behavior.

## TexTransTool / TTT (ReinaS_64892)

- Package id: `net.rs64.tex-trans-tool` (confirm exact id in the VCC listing before install)
- Fixes: Texture Memory and Material Slots — atlases multiple textures/materials into one, allowing several material slots to collapse into a single material.
- Non-destructive: yes, applied at build time via NDMF.
- Key entry points: `AtlasTexture` (build an atlas across selected renderers/materials) plus the TTT phase components. Pair with AAO/d4rk material merging.
- Note for Android: when atlasing for Quest, keep the target shader in mind (Quest uses VRChat/Mobile shaders such as Toon Lit); verify colors on the baked clone because atlasing can shift UVs/shader assumptions.

## Mesh simplification (triangle reduction)

Non-destructive NDMF reducers — pick one:

- **Meshia Mesh Simplification** — package id `com.ramtype0.meshia.mesh-simplification`. Burst-accelerated, easy to set up, strong quality. Recommended default reducer.
- **NDMF Mantis LOD Editor** (Hitsub) — decimates Unity meshes at build time via NDMF.
- **lilNDMFMeshSimplifier** — NDMF-based simplifier from the lil ecosystem.

All reduce Triangles non-destructively (the source mesh is untouched; a decimated copy is built). Set a target triangle budget from `performance-ranking.md` (e.g. ≤70,000 PC Good, ≤10,000 Android Good) and verify silhouette quality on the baked clone.

## Modular Avatar (bd_)

- Package id: `nadena.dev.modular-avatar`
- Fixes: indirectly helps Bones (Merge Armature reuses the base skeleton instead of adding bones) and overall structure; primarily an assembly tool, not an optimizer.
- Non-destructive: yes.
- Relevance here: when merging outfits/skinned meshes, `MA Merge Armature` avoids duplicate bone hierarchies that would inflate the Bones metric.

## Inspection / measurement helpers (optional, convenience)

- **anatawa12's gists pack** (`com.anatawa12.gists`) and **lilAvatarUtils** — show live rank values in the Unity editor. Useful for a human double-checking the skill's measured stats. Not required by this skill (this skill measures via batch mode).

## Destructive fallbacks (only after explicit confirmation, only on copies)

Use only when non-destructive tools cannot reach the target rank, and only on duplicated assets — never overwrite originals.

- **Texture import settings** — lower Max Size (e.g. 4096 → 2048 → 1024) and enable Crunch compression on a *copy* of the texture. Directly cuts Texture Memory. This edits import settings, which affects the asset; duplicate the texture first or restrict to clearly oversized maps with user sign-off.
- **Mesh decimation in Blender/Unity** — generate a reduced-poly *copy* of a mesh when build-time simplifiers are unavailable or insufficient. Never replace the original mesh asset.

Record exactly which destructive change was made, on which copy, so it can be reviewed or reverted.
