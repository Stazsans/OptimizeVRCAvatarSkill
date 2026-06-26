# Per-metric remediation

For each metric that exceeds the target rank, follow its decision tree top to bottom: try non-destructive steps first, escalate to destructive only after explicit user confirmation. Cross-reference `optimization-tools.md` for install/components and `performance-ranking.md` for the numeric target. Always re-measure on the **baked clone** after each change — source-scene components do not change stats until built.

Order of attack: fix whichever metric currently sets the rank first (the single worst one), then re-measure, because one fix can change which metric is now the bottleneck.

## Triangles (over budget)

1. **Non-destructive — remove unseen geometry:** `AAO Remove Mesh By BlendShape` / `By Mask` / `In Box` to delete body polygons hidden under clothing, and never-shown parts. No silhouette impact when done right.
2. **Non-destructive — decimate:** add a build-time simplifier (Meshia / Mantis / lilNDMFMeshSimplifier) targeting the budget from the rank table (≤70k PC Good, ≤10k Android Good). Verify silhouette on the baked clone.
3. **Check Read/Write:** if Triangles reports "Mesh Read/Write Disabled" the avatar is auto-Very Poor — disable Read/Write on the mesh import settings (this is a fix, not a cost). See its own section below.
4. **Destructive (confirm):** Blender/Unity Decimate to a reduced-poly **copy** when build-time reduction is insufficient. Never overwrite the source mesh.
- Risk: over-decimation breaks hands/face/silhouette. Reduce in stages and re-check.

## Material Slots (over budget)

1. **Non-destructive — atlas:** TexTransTool `AtlasTexture` to merge textures so multiple materials collapse into one slot.
2. **Non-destructive — merge materials:** AAO `Trace And Optimize` (removes unused slots) and/or d4rkAvatarOptimizer aggressive material merge.
3. **Reduce material count at source (confirm):** if two materials only differ by a tint, consolidate.
- Risk: merging materials can break per-material toggles and shaders that rely on separate materials (e.g. an emission-only material). On Android, verify Toon Lit colors after atlasing.

## Skinned Meshes (over budget)

1. **Non-destructive — merge:** AAO `Merge Skinned Mesh` or d4rkAvatarOptimizer mesh merge to combine multiple SkinnedMeshRenderers into one.
2. **Confirm outfit/toggle logic first:** if separate skinned meshes back clothing on/off toggles, merging can break those toggles unless the optimizer is told they are animated. Verify each toggle on the baked clone after merging.
- Risk: blendshape name collisions across merged meshes; merging meshes that are toggled independently. AAO preserves animated toggles it can detect — confirm detection by testing.

## Basic Meshes (over budget)

1. Convert/merge static MeshRenderers where possible, or remove decorative non-skinned props.
2. Disable/remove unused world-static meshes that shipped with the avatar.
- Note: disabling does not reduce the count — the object must be removed or excluded at build (e.g. tagged EditorOnly, or removed by AAO).

## Texture Memory (over budget)

1. **Non-destructive — atlas:** TexTransTool to combine textures and drop redundant maps.
2. **Audit oversized maps:** find 4K/8K textures that do not need it (small props, single-color masks).
3. **Destructive (confirm):** on a **copy** of each oversized texture, lower Max Size (4096 → 2048 → 1024) and enable Crunch compression. This edits import settings — duplicate first or get explicit per-texture sign-off. Biggest single lever for Android.
- Risk: visible blurring on face/main body textures — reduce secondary maps first, keep the main albedo highest.

## Bones (over budget)

1. **Non-destructive:** AAO `Trace And Optimize` removes unused bones; Modular Avatar `Merge Armature` reuses the base skeleton when merging outfits instead of duplicating bones.
2. Remove leftover rig bones from deleted/merged meshes.
- Risk: removing bones that are actually weighted or animated. Let the optimizer detect usage; verify deformation on the baked clone.

## PhysBone Components / Transforms / Colliders / Collision Check Count (over budget)

1. **Non-destructive — merge:** AAO `Merge PhysBone` to combine similar chains into one component.
2. **Reduce affected transforms:** raise the chain's end-bone cutoff / limit the number of animated transforms per chain.
3. **Cut colliders & collision checks:** remove redundant colliders; reduce which bones collide. Collision Check Count ≈ chains × colliders, so it drops fast when either side shrinks.
4. **Remove decorative PhysBones (confirm):** delete physics on parts the user does not need to jiggle.
- Android note: exceeding the floor strips *all* PhysBones/Contacts at runtime, so bring these well under the target.

## Contacts (over budget)

1. Remove unused Contact Senders/Receivers (many avatars ship with head-pat, hug, and marker contacts the user may not need).
2. Merge duplicate receivers where possible.
- Risk: removing contacts breaks interaction gimmicks (head pat, etc.); confirm which the user wants to keep.

## Constraints (Count / Depth over budget)

1. Remove redundant constraints; convert long constraint chains to simpler setups.
2. Prefer VRChat Constraints over heavy Unity constraint stacks where applicable.
- Android note: exceeding the floor strips *all* Constraints at runtime.

## Animators (over budget)

1. Consolidate extra Animator components into the avatar's main FX/animator layers.
2. Remove leftover sub-animators on props.
- Android note: only the root animator survives past the floor.

## Lights (over budget)

1. **Remove or set EditorOnly** every Light on the avatar — avatar lights are bad practice and Android removes them all past the floor. Disabling is not enough; the component must be removed/excluded at build.
- PC allows at most 1 (Poor); Android allows 0 for any non-Very-Poor rank.

## Particle Systems / Total Particles Active (over budget)

1. **Remove** unneeded particle systems (disabling still counts — they must be removed or excluded at build, e.g. EditorOnly / AAO removal).
2. Reduce max particle counts where a particle effect is wanted on PC.
- Android note: past the floor, all particle systems are stripped at runtime.

## Mesh Read/Write enabled (auto Very Poor)

1. Select each mesh/model importer flagged with Read/Write enabled and **uncheck Read/Write Enabled** in the model import settings, then reimport. This is a fix with essentially no downside for normal avatars (Read/Write is only needed by a few runtime mesh-editing scripts).
- This is frequently the single cheapest path out of Very Poor — check it before doing any heavy mesh work.
