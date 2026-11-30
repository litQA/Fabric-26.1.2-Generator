# Changelog

All notable changes to the Fabric 26.1.2 generator are recorded in this file.

## 2026.3-1.0.5.4-beta

### Changes

- Target build is the MCreator 2026.3 release `2026.3.48716`; `supportedversions` is `[202600348716, 202600399999]` and the plugin version is `2026.3-1.0.5.4-beta`.
- Source tree relocated from `plugin/` to `plugin-branch-2026.3/`; `LICENSE` and `CHANGELOG.md` stay in the repository root and all other documentation moved to `docs/`.
- Plugin project and embedded workspace wrappers use Gradle 9.9.2 from the public distribution URL.
- Embedded workspace uses Fabric Loom `1.19-SNAPSHOT`.
- A successful build copies `build/libs/generator-fabric-26.1.2.zip` into the `plugins` folder of the local MCreator installation.
- `tools/package.ps1` and `tools/check-archive.ps1` derive the generator directory names and the archive name from `mcVersion`.
- Validation asserts the target build number, the data-standard metadata, the documentation layout, the Loom version and the public Gradle URL.

### Fixes

Fixed 2 bug(s).
- MCreator rejected the generator on startup because the published `supportedversions` list still pointed at the EAP build number.
- The archive name and the archive checks were fixed to the 26.1.2 directory name, so a version bump left stale paths behind.

## 2026.3-1.0.4.3-beta

### Changes

- Version raised to `2026.3-1.0.4.3-beta` and rebuilt.
- Validation references now use generic test-workspace labels only.

### Fixes

Fixed 2 bug(s).
- Private test-workspace names and private generated-class names appeared in the changelog, the migration report and the feature report.
- Some ZIP entry paths used backslashes and could be rejected by the plugin loader.

## 2026.3-1.0.3.1-beta

### New Content

- Source-tree audit in `tools/validate.ps1` rejects hardcoded local absolute paths and `file:///` drive URLs in the plugin source and workspace templates.

### Changes

- Plugin version migrated to the four-field format `2026.3-1.0.3.1-beta`; the build sequence starts at 1 under the new scheme.
- The plugin wrapper and all three embedded `workspacebase` wrappers default to `https://services.gradle.org/distributions/gradle-9.8.0-bin.zip`.
- Any local Gradle fallback is no longer committed to source; it must be resolved dynamically from the workspace root and the `reference_resources` archive.

### Fixes

Fixed 1 bug(s).
- The plugin wrapper and the embedded workspace templates carried hardcoded local `file:///` distribution URLs, so builds failed on any machine without those paths.

## 2026.3-1.0.2-beta

### New Content

- Plugin-level `README.md` with the standard banner, build, install, validation and layout sections.
- A `packagePlugin` Gradle alias and a reproducible `tools/package.ps1` fallback.
- Custom Java armor head models normalize the Blockbench root translation through `prepareCustomHeadPart`.
- The equipment layer mixin applies `ArmorModel.getArmorTexture`, so custom armor model textures are used instead of the equipment layer texture.

### Changes

- Version raised to `2026.3-1.0.2-beta`.
- Custom armor model documentation added to the migration and feature reports.

### Fixes

Fixed 2 bug(s).
- Custom armor models rendered with the equipment layer texture instead of their own model texture.
- Custom armor helmet models inherited the Blockbench entity/block Y offset in head space.

## 2026.3-1.0.1-beta

### New Content

- `player_useitem_finish` trigger backed by `ENTITY_FINISH_USING_ITEM` and a `completeUsingItem` mixin.
- All 13 `block_inv_*` procedure blocks backed by vanilla `Container` access.
- Eight `entity_nbt_*` procedure blocks backed by a generated persistent Fabric attachment helper.

### Changes

- Armor item model generation uses the correct `suffix` variable for all four armor pieces.
- Workspace-driven compatibility fixes are recorded in the migration report.

### Fixes

Fixed 3 bug(s).
- Workspaces that used the finish-use trigger produced no procedure class, so the generated procedures class did not compile.
- Block inventory and entity NBT procedure blocks emitted empty expressions and invalid Java.
- Armor inventory icons resolved to a missing texture while the worn armor rendered correctly.

## 2026.3-1.0.0-beta

### New Content

- Fabric Generator 26.1.2 target is MCreator EAP 2026.3.44621, with Fabric Loader 0.20.1, Fabric API 0.155.3 and Java 25.
- Embedded datapack and NeoForge-derived base layers are distributed under `fabric-26.1.2-base/`, so the plugin loads without an external datapack or NeoForge generator plugin.
- Element definitions declare `base_types`; template conditions use the 2026.3 `types.<plural>` and `types.base_<plural>` model.
- Generator fragments feed custom mixin class names and access transformer lines into the generated `mixins.json` and class tweaker.
- Multipart block state support is available through the embedded block state template and the Fabric block shape union.
- Custom block redstone conduction override is generated from `forceRedstoneConductor`.
- Void dimension world generation is registered through the embedded datapack `dimension_void.json.ftl` template.
- Enchantment data supports the new damage, knockback and armor effectiveness components, ordered value modifiers and level-based numeric inputs.
- Synced entity data can be used directly as animation and model layer conditions.
- Armor durability 0 removes `DataComponents.MAX_DAMAGE`, producing unbreakable armor pieces.
- Creative tab title hiding is implemented with an access transformer fragment on Minecraft 26.1.2.
- New procedure blocks cover strong redstone emission, vector dot product, line of sight, invulnerable time, attack cooldown, forced player attack, entity movement, item repair, empty stacks, piglin currency and item damage-source checks.
- New AI task `attack_with_procedure` adds a custom melee attack goal driven by a procedure.
- The piglin-currency check uses the vanilla `PiglinAi.isBarterCurrency` helper through an access transformer fragment; the NeoForge-only item property remains excluded.

### Changes

- `plugin.json` uses generator ID `generator-fabric-26.1.2`, weight 10, author LitQA and version `2026.3-1.0.0-beta`.
- Only the main generator keeps `generator.yaml`; both embedded base layers are namespaced and have no `generator.yaml`.
- `modbase/mixin.json.ftl` uses `defaultRequire: 0`; all generated `@Inject` annotations use `require = 0`.
- The workspace Gradle wrapper pointed at the Gradle 9.8.0 distribution at the time of release.
- The NeoForge base attribute mapping is trimmed of `NeoForgeMod` entries to avoid generating NeoForge Java references.

### Fixes

Fixed 2 bug(s).
- Generator base layers depended on externally installed `datapack-26.1.x` or `neoforge-26.1.2` plugin paths.
- Item registration was driven by element-only keys, so block items, armor, tools and other item-providing elements were missing when no standalone item element existed.
