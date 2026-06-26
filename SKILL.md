---
name: OptimizeVRCAvatar
description: Diagnose and reduce a VRC SDK avatar's performance rank (Very Poor toward Good or Excellent) using non-destructive, build-time tools first. Use when Codex needs to measure an avatar's AvatarPerformanceStats for PC and Android, identify which metric sets the rank, propose a fix plan, and apply NDMF / Avatar Optimizer / d4rk / TexTransTool / Modular Avatar components after user confirmation. Measures the built avatar, never the source scene alone, and never uploads, overwrites originals, or applies destructive changes without explicit confirmation.
---

# Optimize VRC Avatar

Lower the avatar's VRChat performance rank in layers: measure the real rank, fix the worst metric first, prefer non-destructive build-time tools, and confirm before any change. The rank equals the single worst metric, so this is about raising the floor, not the average.

This skill is the action counterpart to `read-vrc-unity-project` (diagnosis). It is self-contained: it can locate and measure the avatar on its own, and it works even if the read skill is not installed.

## Preserve the avatar

- Default to non-destructive optimization. Never modify original meshes, textures, materials, or animator controllers.
- Never upload an avatar or invoke a VRChat SDK publish/build-and-upload action.
- Do not save scenes, prefabs, or assets unless the user explicitly asks to persist a change. Attaching build-time components in memory and baking a throwaway clone is enough to measure the final rank.
- Treat any destructive step (changing texture import settings, decimating a mesh in an external tool) as opt-in: propose it, get explicit confirmation, and apply it only to a copy — never overwrite the source asset.
- Check workspace status before making changes; never revert unrelated work. Put reports under `Temp/CodexReports/`.
- When a required VPM tool is missing, report the gap and recommend installing it. Do not force a workaround that risks breaking the avatar.

## Establish the baseline

1. Confirm the directory contains `Assets/`, `Packages/`, and `ProjectSettings/`.
2. Read `ProjectSettings/ProjectVersion.txt` and use the exact Unity editor version.
3. Read `Packages/vpm-manifest.json`, `Packages/manifest.json`, and `Packages/packages-lock.json` when present. Record the installed versions of: VRC SDK, NDMF, Modular Avatar, AAO (Avatar Optimizer), d4rkAvatarOptimizer, TexTransTool, mesh simplifiers (Meshia / Mantis / lilNDMFMeshSimplifier), VRCFury.
4. Locate the avatar scene and `VRCAvatarDescriptor`. If `read-vrc-unity-project` is installed, use it for discovery. Otherwise discover the descriptor directly via the batch measure script.

## Measure the current rank

Measure the real `AvatarPerformanceStats` — do not count triangles or material slots by hand, because the SDK definitions (material slots = submesh count, PhysBone collision check count, etc.) differ from naive counts.

- Run the two-pass Unity batch workflow in [references/unity-batch-optimization.md](references/unity-batch-optimization.md) to compute stats for **both PC and Android**.
- Compare each metric against [references/performance-ranking.md](references/performance-ranking.md). Identify the metric(s) currently setting the rank (the single worst one per platform).
- Check the cheap auto-Very-Poor causes first: Mesh Read/Write enabled, and stray Lights/Particle Systems.

## Propose a plan (confirm before applying)

- Map each over-budget metric to its remediation using [references/per-metric-remediation.md](references/per-metric-remediation.md) and the tool details in [references/optimization-tools.md](references/optimization-tools.md).
- Present the plan: current rank, target rank (Good is the usual goal), the ordered list of changes, which are non-destructive vs destructive, and the expected risk of each (e.g. merging skinned meshes can affect outfit toggles).
- Wait for explicit confirmation before applying anything. Never start with destructive steps.

## Apply non-destructive optimizations

- Use the batch `Apply` workflow to attach build-time components: start with `AAO Trace And Optimize` on the avatar root, then add targeted components (Merge Skinned Mesh, Merge PhysBone, TexTransTool atlas, d4rk Apply-on-Upload, a mesh simplifier) for whatever still exceeds the target.
- Set serialized fields via `SerializedObject` with null-checked `FindProperty`, and resolve component types by name, so the work tolerates tool-version differences.
- These tools transform the avatar at build time only. The source scene keeps its original assets.

## Escalate to destructive (only after explicit confirmation)

- Texture import settings: on a copy of an oversized texture, lower Max Size and enable Crunch compression to cut Texture Memory.
- Mesh decimation: generate a reduced-poly copy in Blender/Unity only when build-time simplifiers cannot reach the triangle budget.
- Only ever touch copies. Record exactly what was changed and on which copy.

## Re-measure and iterate

- Bake a preview clone (NDMF manual bake) and re-run `Measure` on the **built** result — source-scene components do not change stats until built. This is the same source-vs-built distinction the read skill enforces.
- Compare against the target rank for both platforms. Repeat: fix the new worst metric, re-measure, until the target is met or further gains are not worth the risk.
- Record anything dropped or truncated (e.g. a toggle disabled, a contact removed).

## Report the result

- Lead with a before/after table of each metric, its value, and its rank, for PC and Android.
- List the tools/components applied, any destructive changes (and which copies), metrics still over target, and the smallest safe next step.
- State whether each conclusion comes from static source, Unity-resolved source state, or the baked/built clone. Do not claim a final rank from source-scene components alone when build-time tools participate.
