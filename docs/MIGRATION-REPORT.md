# Fabric 26.1.2 Generator Migration Report

## 1. Baseline and target

| Item | Value |
|---|---|
| Baseline generator | Fabric Generator 26.1.2, upstream `2026.2-2.8.1`, ported to MCreator EAP 2026.3.44621 |
| Baseline MCreator | EAP 2026.3.44621 (`202600344621`, snapshot) |
| Target MCreator | 2026.3 release `2026.3.48716` (`202600348716`, not a snapshot) |
| Target Minecraft | 26.1.2 |
| Generator ID | `generator-fabric-26.1.2` |
| Plugin version | `2026.3-1.0.6.5-beta` |
| Source directory | `plugin-branch-2026.3/` |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.155.3 (`0.155.3+26.1.2`) |
| Loom | `1.19-SNAPSHOT` |
| Gradle | 9.9.2 (plugin project and embedded workspaces) |
| Java | 25 |
| Author | LitQA |
| License file | CC BY-NC 4.0, as required by the delivery specification; upstream GPL headers are retained in copied templates |

The port keeps the upstream Fabric 26.1.2 element model and its Minecraft 26.1.2 API calls. It applies
the MCreator 2026.3 generator semantics and adds the missing 2026.3 features listed in
`new_features.txt`.

### 1.1 Reference comparison

| Reference | Role in this port | Adopted | Deliberately not adopted |
|---|---|---|---|
| `Fabric-Generator-MCreator-26.1.2-2026.3-2.8.1` | Baseline element model, templates, procedures, triggers and Minecraft 26.1.2 API calls | Main generator source tree | Upstream MCreator 2026.2 loading assumptions |
| `Fabric-Generator-MCreator-26.3-2026.3-2.9-beta` | Feature-complete Fabric 26.3 implementation for features and templates | New feature templates, Tab hide-title, armor unbreakable, synced-data branches, new procedure blocks | MC 26.3 rendering API changes (`SubmitNodeCollector`, `GuiGraphicsExtractor`, render-state refactors), 26.3 sign model paths, brewing recipe data changes |
| Release built-in `fabric-26.3` (2.10, shipped in the EAP) and `generator-fabric-1.21.1.zip` (shipped in the release) | Third-snapshot migration reference and real packaging reference | `base_types`, fragments, `types.<plural>` migration patterns, `defaultRequire` behaviour, release `plugin.json` metadata wording | MC 26.3-only API calls and element fields |
| `NeoForge-26.1.2-Generator-main` (EAP port) | Same-Minecraft reference for `base_types`, multipart block states, force redstone conduction, void dimension, synced data, loot modifiers and invulnerable-time field access | Datapack and NeoForge-derived base layers, multipart/block/entity templates, `types.base_*` registration pattern | NeoForge Java registries, `@Mod`, capabilities, loot modifiers (no Fabric equivalent) |
| `NeoForge-26.3` / `datapack-26.3.x` | Feature-reference implementation for new procedure blocks and data-driven features | `attack_with_procedure`, strong-power procedure, item piglin-currency reference, enchantment effect fragments | NeoForge-only loot modifier generation, MC 26.3-only API changes |
| `fabric-example-mod-26.1.2` | Authoritative workspace versions for Minecraft 26.1.2 | Gradle plugin usage, `it.options.release = 25`, `source`/`target` 25, `loom_version=1.19-SNAPSHOT`, `fabric_api_version=0.155.3+26.1.2` | Its `9.8.2` wrapper, which is below the required Gradle 9.9.2 |
| `MCreator-2026.3.zip` source tree | Target core procedure definitions, shadow blocks, localisation and the plugin loading contract | Behavioural contract only; no core files are copied into the plugin | Any core class or resource |

The main structural finding is that the old Fabric 26.1.2 and Fabric 26.3 generator trees share most
procedure, trigger and mapping files. The 2026.3 work is concentrated in element definitions, the
`types` template variable, base types, fragments, registration conditions and a small number of
feature templates. The 26.3 rendering and worldgen path changes were not copied because the target
remains Minecraft 26.1.2.

## 2. Embedded generator architecture

```text
plugin-branch-2026.3/
  LICENSE
  CHANGELOG.md
  build.gradle / settings.gradle / gradle.properties
  gradle/wrapper/
  docs/
    README.md
    MIGRATION-REPORT.md
    FEATURE-ALIGNMENT-REPORT.md
  tools/validate.ps1
  tools/package.ps1
  tools/check-archive.ps1
  tools/validate/ValidateYaml.java
  tools/validate/ValidateFtl.java
  src/main/resources/
    plugin.json
    LICENSE
    help/
    fabric-26.1.2/
      generator.yaml
      *.definition.yaml
      templates/ procedures/ triggers/ aitasks/ cmdargs/ utils/ variables/ mappings/
      workspacebase/
    fabric-26.1.2-base/
      datapack/        # namespaced, no generator.yaml
      neoforge/        # namespaced, no generator.yaml
```

`LICENSE` and `CHANGELOG.md` are the only documentation files allowed in the repository root; every
other document lives in `docs/`.

The two base directories are private resource layers. `fabric-26.1.2/generator.yaml` imports them by
path:

```yaml
import:
  - fabric-26.1.2-base/datapack
  - fabric-26.1.2-base/neoforge:
    exclude:
      - procedures
      - triggers
```

Only the main generator has a `generator.yaml`. The namespaced paths prevent collisions with an
externally installed datapack or NeoForge generator plugin that uses the global MCreator plugin
classloader.

## 3. EAP to release delta

The upgrade moves from a snapshot to a release build of the same minor version, so no element model,
template variable or project format changed. The delta is a version gate plus version alignment.

### 3.1 Plugin compatibility gate

`net.mcreator.plugin.Plugin#isCompatible()` decides whether the launcher accepts a generator:

```java
if (supportedversions == null) return true;
if (supportedversions.contains(Launcher.version.versionlong)) return true;
return !Launcher.version.isSnapshot() && supportedversions.contains(Launcher.version.majorlong);
```

`MCreatorVersionNumber` derives `majorlong = 2026003` from `2026.3` and
`versionlong = majorlong * 10^5 + build = 202600348716` from build `48716`.

The EAP build advertised `[202600344621, 202600399999]`. On the release both entries miss: `44621` is
not the current build number and `2026003` is not in the list, so `PluginLoader` classified the
generator as incompatible, reported `incompatible MCreator version` and dropped it unless
`MCREATOR_PLUGINS_DEV` was set. The published range is now `[202600348716, 202600399999]`, which
matches the exact release build and keeps every later 2026.3 build working.

`PluginLoader` also rejects third-party plugins with a missing `supportedversions` list, so the field
cannot be omitted.

### 3.2 Generator surface

The plugin contains no `src/main/java`; it ships `plugin.json`, YAML definitions, FreeMarker templates
and workspace bases only. The only Java source in the tree is the generated datapack pack loader
template, which is compiled inside a Minecraft workspace and not against MCreator classes. There is
therefore no compiled API surface to revalidate between the EAP and the release.

The YAML and template layer was re-parsed against the release class path as part of section 6.1, and
the packaged generator was loaded by the release `PluginLoader` in section 6.2.

### 3.3 Version alignment

| Item | Before | After | Source of truth |
|---|---|---|---|
| `mcreatorVersion` | `2026.3.44621` | `2026.3.48716` | `data_table.md` |
| Published compatibility | `[202600344621, 202600399999]` | `[202600348716, 202600399999]` | `MCreatorVersionNumber` |
| Plugin version | `2026.3-1.0.4.3-beta` | `2026.3-1.0.6.5-beta` | version template, patch +1 and revision +1 |
| Generator subversion | `6` | `7` | `WorkspaceGeneratorSetup.shouldSetupBeRan` |
| Loom | `1.17-SNAPSHOT` | `1.19-SNAPSHOT` | `fabric-example-mod-26.1.2`, `data_table.md` |
| Gradle (plugin and workspaces) | `9.8.0` | `9.9.2` | `data_table.md` |
| Fabric Loader | `0.20.1` | `0.20.1` | `data_table.md` |
| Fabric API | `0.155.3` | `0.155.3` | `data_table.md` |
| Java | 25 | 25 | `data_table.md` |

## 4. 2026.3 breaking-change handling

### 4.1 `types` variable and `base_types`

MCreator 2026.3 builds the template `types` map from element plural names and `base_<plural>`
base-type names. `types[...]` bracket lookups and the old `??` existence checks are no longer
reliable because the map is pre-populated with empty lists.

Handling:

- Added `base_types` to fourteen element definitions: armor, attribute, block, dimension, feature,
  fluid, item, itemextension, livingentity, particle, plant, projectile, specialentity and tool.
- Replaced every legacy `types["..."]` lookup in `modbase/mod.java.ftl`, `modbase/mod_client.java.ftl`
  and `modbase/mixin.json.ftl`.
- Base-provided initializers use `types.base_blocks`, `types.base_items`, `types.base_entities`,
  `types.base_blockentities`, `types.base_features` and `types.base_dispensebehaviors`. This is
  intentionally stricter than the upstream 26.3 Fabric templates, which use element-only keys in
  several places and can miss items or block entities in element-only workspaces.
- Added `common.dispensebehaviors.yaml` so the `dispensebehavior` base type drives
  `DispenseBehaviors.load()`.

### 4.2 Generator fragments

- `modbase/mixin.json.ftl` merges `(fragments.mixin)![]` into the generated mixin list and uses
  `defaultRequire: 0`.
- `modbase/accesswidener.ftl` renders `fragments.accesstransformer` before the user-code block.
- `tab.definition.yaml` declares the `hideTitle` access transformer as an element fragment. This is
  the only new access transformer introduced by this port; existing conditional access transformer
  lines remain in `accesswidener.ftl` for parity with the upstream generator.
- All 24 `@Inject` annotations in the mixin templates were changed to `@Inject(require = 0, ...)`.

### 4.3 YAML merge and loading

- The embedded base paths are namespaced; the definition provider only matches
  `fabric-26.1.2/*.definition.yaml` and `fabric-26.1.2/common.*.yaml`, so base definitions are not
  merged into the Fabric generator.
- The base `mappings/attributes.yaml` was trimmed of `NeoForgeMod.SWIM_SPEED` and
  `NeoForgeMod.NAMETAG_DISTANCE` so the merged attribute list cannot emit NeoForge Java references.
- The main generator has no `net.neoforged`, `@Mod`, `@EventBusSubscriber`, `Capability`,
  `IItemHandler` or `IFluidHandler` references.

### 4.4 Workspace versions and Gradle wrapper

- `generator.yaml` uses `buildfileversion: 0.155.3` and `subversion: 7`.
- `workspacebase/build.gradle` uses `net.fabricmc:fabric-loader:0.20.1` and Fabric Loom
  `1.19-SNAPSHOT`, matching `fabric-example-mod-26.1.2`.
- The plugin wrapper and all three embedded `workspacebase` wrappers use the public Gradle 9.9.2 URL:
  `https://services.gradle.org/distributions/gradle-9.9.2-bin.zip`.
- No local absolute Gradle URL is committed. A local fallback is permitted only when it is resolved
  dynamically from the workspace root and the archive exists under `reference_resources`.

### 4.5 Refreshing workspaces generated by the pre-release

The pre-release round produced four test workspaces before the release wrapper policy existed. Their
`gradle/wrapper/gradle-wrapper.properties` still contained

```text
distributionUrl=file\:///.../Reference%20resources/gradle-9.8.0-bin.zip
```

a path that no longer exists (the reference folder is now `reference_resources` and the archive is
`gradle-9.9.2-bin.zip`). Every Gradle operation on those workspaces aborted with
`The specified Gradle distribution ... does not exist` before compilation started.

Editing the workspaces by hand is not a repair: the same stale value would survive any future
regeneration. The workspace base is instead refreshed through the version marker MCreator keeps in
`.mcreator/setupInfo`:

| Piece | Location | Behaviour |
|---|---|---|
| Marker | `.mcreator/setupInfo` | `buildFileVersion=<buildfileversion>/<subversion>` |
| Gate | `generator/setup/WorkspaceGeneratorSetup.java:165-178` (`shouldSetupBeRan`) | Runs setup when the stored marker differs from `getFullGeneratorVersion()` |
| Refresh | `generator/setup/WorkspaceGeneratorSetup.java:138-163` (`setupWorkspaceBase`) | Rewrites every `workspacebase` resource into the workspace; `.gradle`, `.properties` and `.txt` are templated first |
| Gating on open | `ui/MCreator.java:288` | Opens `WorkspaceGeneratorSetupDialog` when the gate returns `true` |
| Version string | `generator/IGenerator.java:55-60` | `getGeneratorBuildFileVersion() + "/" + getGeneratorSubVersion()` |

Raising `subversion` from `6` to `7` therefore changes the marker to `0.155.3/7`, so the four
workspaces run the base setup once on the next open and receive the template wrapper (public Gradle
9.9.2 URL), the Loom `1.19-SNAPSHOT` build file and the current `gradle.properties`.

The `subversion` value is read by `GeneratorConfiguration.java:180-182` through a `(String)` cast. That
cast is safe because `util/yaml/YamlUtil.java` loads generator YAML with `FailsafeScalarResolver`, which
resolves unquoted scalars such as `7` or `0.155.3` as strings; the probe in 6.4 confirms the runtime
types.

## 5. `new_features.txt` status summary

The full item-by-item matrix is in `FEATURE-ALIGNMENT-REPORT.md`.

| Status | Count |
|---|---|
| Done | 15 |
| Core-driven | 2 |
| Done with adaptation | 2 |
| Not applicable | 1 |

The two adapted items are the creative tab `hideTitle` option and the piglin-currency procedure block.
Both use the generator fragments access-transformer path because Minecraft 26.1.2 and Fabric expose
the required behavior only through non-public members. The only not-applicable item is the NeoForge
global loot modifier feature. Fabric API 0.155.3 has no equivalent registry; `lootTableToModify` is
excluded instead of generating NeoForge code.

### 5.1 Workspace-driven compatibility fixes

Four test workspaces with 100-500 elements each were used as acceptance fixtures. They exposed five
compatibility gaps that were not visible in the `new_features.txt` matrix:

| Test workspace | Symptom | Root cause | Fix |
|---|---|---|---|
| Test workspace A | The generated procedure class was missing, leaving the generated procedures class uncompilable | The core 2026.3 trigger `player_useitem_finish` had no Fabric trigger template | Added `ENTITY_FINISH_USING_ITEM`, a `completeUsingItem` mixin injection and `triggers/player_useitem_finish.java.ftl` |
| Test workspace B | Empty expressions such as `||>=64`, `sn = ;` and `== <generated items field>...` in generated procedures | NeoForge `block_inv_*` procedure blocks had no Fabric templates; the old Fabric generator only shipped a small subset | Added all 13 `block_inv_*` templates backed by vanilla `Container` helpers |
| Test workspace B | Empty numeric expressions from `entity_nbt_num_get/set` | NeoForge `Entity#getPersistentData()` is not a Fabric API | Added `entity_nbt_*` templates and a generated `${JavaModName}EntityNbt` helper backed by a persistent Fabric attachment |
| Test workspace D | Armor inventory icon rendered as a missing texture while the worn armor rendered correctly | The armor item definitions used the misspelled variable `sufix`; the item model template reads `suffix` | Corrected all four armor model suffixes to `suffix` |
| Test workspace A (follow-up) | Custom Java armor model texture and skeleton rendered incorrectly | The equipment layer mixin ignored `ArmorModel.getArmorTexture`; the custom head part kept the Blockbench entity/block Y offset | Mixin now applies the per-model texture; `prepareCustomHeadPart` zeroes the root translation |

Test workspace C compiled and launched before these fixes and remains the control fixture.

## 6. Verification record

### 6.1 Static validation

Command:

```powershell
pwsh plugin-branch-2026.3/tools/validate.ps1
```

Result:

```text
Checks: 62, failures: 0
YAML files: 172, errors: 0
FTL files: 2604, errors: 0
```

The YAML and FreeMarker files are parsed with the libraries from the target MCreator installation
(`apps/MCreator20263/lib`) on the target JDK. The validator also checks generator imports, single
`generator.yaml`, template references, literal include resolution, legacy `types[...]` usage, NeoForge
Java pollution, `defaultRequire`, fragment use, `base_types`, void dimension, enchantment effect
templates, the new procedure templates, the custom attack AI task, Loader/API/Loom versions, the
target build number, the data-standard metadata, the public Gradle URL, the repository layout and the
absence of hardcoded local paths in source and workspace templates.

### 6.2 Real MCreator plugin load

The packaged archive was installed into `apps/MCreator20263/plugins` and loaded by the actual release
`PluginLoader`. The application classes were taken from the release executable payload
(`MCreator-Version: 2026.3`, `Build-Date: 48716`, `Build-Is-Snapshot: false`), so the probe runs
against the same code and version number as the installed application.

Result:

```text
MCreator versionlong=202600348716
loaded plugins=10
PLUGIN generator-fabric-26.1.2 infoVersion=2026.3-1.0.6.5-beta version=2026.3.48716 loaded=true compatible=true weight=10 file=.\plugins\generator-fabric-26.1.2.zip
failed plugins=0
```

`version=2026.3.48716` is the MCreator plugin interface version reported by the loader; the generator
own version is `infoVersion`. The same probe confirms that the EAP-era range would have failed: the
release build number does not appear in it.

### 6.3 Archive verification

```text
Archive: build/libs/generator-fabric-26.1.2.zip
Size: 1238329 bytes
SHA-256: 71D90FB919F6261D4F430BD927FCD48CD302982F80C79C1F1321C21795615348
Top-level entries: fabric-26.1.2, fabric-26.1.2-base, help, LICENSE, plugin.json
generator.yaml count: 1
embedded base generator.yaml count: 0
backslash entries: 0
```

`tools/check-archive.ps1` reports zero failures for these properties and for the absence of `build/`,
`docs/`, `tools/`, `.gradle/` and `.git/` entries.

### 6.4 Workspace refresh probe

`ProbeGeneratorSetup` resolves the version marker the way `GeneratorConfiguration` does: it calls
`YamlMerge.multiLoadYAML(PluginLoader.INSTANCE, "fabric-26.1.2/generator.yaml", new AdaptiveYamlMergePolicy("name"))`,
applies the same `(String)` casts and composes `buildfileversion + "/" + subversion`. It then compares that
marker with the `buildFileVersion` entry of each workspace `.mcreator/setupInfo`.

Before the subversion change, with the archive installed:

```text
buildfileversion=0.155.3 (String)
subversion=6 (String)
fullVersion=0.155.3/6
matches=true setupWillRun=false        (all four fixtures)
```

After raising the subversion to `7` and reinstalling the rebuilt archive:

```text
buildfileversion=0.155.3 (String)
subversion=7 (String)
fullVersion=0.155.3/7
matches=false setupWillRun=true        (all four fixtures)
```

The workspace labels are the generic ones used in 5.1. All four fixtures therefore run the base setup
once on the next open, and the file they receive is the packaged
`fabric-26.1.2/workspacebase/gradle/wrapper/gradle-wrapper.properties` with the public Gradle 9.9.2 URL.
A scan of the four workspaces for `file:///` or `Reference resources` finds that wrapper file only, so
the refresh removes the single stale pointer. The same refresh also replaces the Loom version the
fixtures still declare (`id 'net.fabricmc.fabric-loom' version '1.17-SNAPSHOT'`) with the packaged
`1.19-SNAPSHOT` line.

### 6.5 Gradle build status

The Gradle build could not be executed in this environment. Two independent obstacles were measured:

1. The wrapper cannot download its distribution because outbound access to `services.gradle.org`
   fails (`java.net.ConnectException: Connection timed out`). The pinned Gradle 9.9.2 distribution
   from `reference_resources/gradle-9.9.2-bin.zip` was used instead; the committed wrapper URL stays
   public.
2. The Gradle daemon runs under a restricted access token in this sandbox. `File#canWrite()` and
   `Files.isWritable()` return `false` for the workspace directory while real writes succeed from the
   same process:

   ```text
   DIAG realWrite=OK
   DIAG javaIoCanWrite=false
   DIAG nioIsWritable=false
   ```

   Gradle 9.9.2 validates the project directory with those probes and aborts with `Configuring project
   with invalid directory` even for a two-line probe project. This is a false negative of the
   environment, not a permission problem in the project.

The archive above was therefore produced by `tools/package.ps1`, which stages the same resource tree
that the `processResources` and `jar` tasks consume and writes the entries explicitly with forward
slashes. The Gradle build remains the authoritative entry point on a normal machine:

```powershell
$env:JAVA_HOME = "<workspace>/apps/MCreator20263/jdk"
.\gradlew.bat build --no-daemon --console=plain
```

A successful build writes `build/libs/generator-fabric-26.1.2.zip` and copies it into the local
MCreator `plugins` folder.

### 6.6 Generated-code API fixture compile

A fixture containing the new block-inventory helpers, the entity NBT attachment helper, the
finish-use event, the `Container`-based damage path and the custom armor head pose normalization was
compiled with `javac` 25 against:

- the Loom interface-injected Minecraft 26.1.2 jar from a test workspace;
- Fabric Loader 0.20.1;
- the Fabric API 0.155.3 module jars;
- the exact Mojang library versions from the 26.1.2 version manifest (`datafixerupper 9.0.19`,
  `fastutil 8.5.18`, `brigadier 1.3.10`, `authlib 7.0.63`, and related jars).

Result: `exit=0`. This validates the Java API usage of the workspace-driven fixes independently of
MCreator's template rendering. The fixture is a development diagnostic under `caches/tools/fixture/`
and is not part of the plugin.

### 6.7 Source-tree local-path audit

The source tree was audited for Windows drive paths, POSIX home paths and `file:///` drive URLs. Four
wrapper files previously contained a local Gradle distribution URL:

- `gradle/wrapper/gradle-wrapper.properties`
- `src/main/resources/fabric-26.1.2/workspacebase/gradle/wrapper/gradle-wrapper.properties`
- `src/main/resources/fabric-26.1.2-base/datapack/workspacebase/gradle/wrapper/gradle-wrapper.properties`
- `src/main/resources/fabric-26.1.2-base/neoforge/workspacebase/gradle/wrapper/gradle-wrapper.properties`

All four now use `https\://services.gradle.org/distributions/gradle-9.9.2-bin.zip`. The validator
performs a repeatable scan over text source files and excludes `build/` and `.git/`; it reports zero
local-path hits. The generated-project templates therefore contain no local absolute path.

### 6.8 Documentation layout

`LICENSE` and `CHANGELOG.md` are the only documentation files in the repository root. `README.md`,
`MIGRATION-REPORT.md` and `FEATURE-ALIGNMENT-REPORT.md` were moved to `docs/`. The validator fails the
build if a Markdown file reappears in the root or if this report loses the
`## Known Limitations` section.

## Known Limitations

- **Global loot modifiers**: not applicable to Fabric; `lootTableToModify` is hidden.
- **Transformable blocks**: `strippingResult` is hidden because the 26.3 `transformable` base type, axe
  interaction and access transformer are not ported. This is not a regression against the old 26.1.2
  generator.
- **OBJ models**: the inherited NeoForge JSON templates use the `neoforge:obj` model loader. Fabric has
  no built-in equivalent. Custom OBJ models require a user-side check or a dedicated Fabric OBJ loader
  adaptation.
- **Hide tab title**: implemented with an access transformer on `CreativeModeTab$Builder.showTitle`.
  The field is visible in the 26.1.2 NeoForge patch context, but the generated class tweaker must be
  checked during a real client launch.
- **Piglin currency**: `ItemStack.isPiglinCurrency()` is a NeoForge extension and is not available in
  Fabric. The procedure block uses the vanilla `PiglinAi.isBarterCurrency(ItemStack)` helper through
  an access transformer fragment. The `Item` element property `isPiglinCurrency` remains excluded as
  a NeoForge-only field. The generated class tweaker must be checked during a real client launch.
- **Invulnerable-time field**: `entity_invulnerabletime` and `entity_set_invulnerabletime` use direct
  `invulnerableTime` field access, matching the NeoForge 26.1.2 reference. If the 26.1.2 runtime
  exposes accessors instead, the templates need a one-line change.
- **Entity NBT**: entity NBT is stored in a persistent Fabric data attachment, not NeoForge
  `Entity#getPersistentData()`. The generated helper covers numeric, logic, text and item-stack get/set
  blocks.
- **Block inventory procedures**: the `block_inv_*` family uses vanilla `Container` block entities.
  NeoForge `IItemHandler`-only blocks are not covered.
- **Finish-use trigger**: the `completeUsingItem` mixin uses `require = 0`; if the target method
  changes, the trigger is skipped rather than crashing.
- **Custom Java armor models**: the equipment mixin applies the per-model texture and the helmet root
  translation is normalized. Authored rotation/scale and non-head custom parts are not normalized; full
  block models may still need manual placement.
- **Gradle local fallback**: the wrapper defaults to the public distribution URL. With no outbound
  access the build needs the `reference_resources` archive resolved dynamically from the workspace
  root, or `tools/package.ps1`.
- **Workspaces created by the pre-release**: the four fixtures carry a local Gradle archive path in
  their wrapper. They are repaired by the generator subversion bump described in 4.5, which runs on the
  first open; any workspace still opened with the pre-release plugin keeps the stale path until it is
  opened with this build. Workspaces that are never reopened are not touched.
- **Gradle daemon writability probe**: environments whose access token makes `Files.isWritable()`
  report `false` while writes succeed cannot run the Gradle build; `tools/package.ps1` covers that
  case and produces the same archive layout.
- **Gradle tooling API version**: the MCreator 2026.3 installation bundles Gradle Tooling API 9.8.2
  while the generated workspace wrapper requires 9.9.2. The workspace wrapper still decides the build
  distribution; confirm on the user machine that a generated workspace provisions 9.9.2.
- **Level-based enchantment input naming**: the `divided` input is represented by the
  `level_based_value_fraction.json.ftl` template. Confirm that the 2026.3 blockly XML uses the
  `fraction` template key.
- **No in-game test**: workspace creation, code generation, generated Gradle build and client launch
  were not performed in this sandbox.
- **License context**: the plugin LICENSE is CC BY-NC 4.0 per the delivery specification, while copied
  upstream templates retain their GPL-3.0 headers. Legal review is required before redistribution.

## Required user-side verification

1. Install `generator-fabric-26.1.2.zip` into the MCreator 2026.3.48716 `plugins` folder.
2. Confirm the Fabric 26.1.2 generator appears in the generator list without plugin errors.
3. Create a minimal workspace with one block (with a block item), one item and one procedure; confirm
   setup succeeds.
4. Generate code and run the generated Gradle build. Confirm that the workspace wrapper provisions
   Gradle 9.9.2 and that Loom `1.19-SNAPSHOT` resolves.
5. Launch the client and verify the block model, item model, creative tab (including `hideTitle` if
   selected), enchantment effects and the new procedure blocks.
6. For a block entity workspace, verify that `Blocks.load()` and `BlockEntities.load()` are both
   generated and that the block entity registers.
7. If a custom OBJ model or a global loot modifier is selected, expect the documented limitation rather
   than a successful build.
8. Regenerate Test workspace A and confirm the missing generated procedure class is emitted and the
   build succeeds.
9. Regenerate Test workspace B and confirm the `block_inv_*` and `entity_nbt_*` procedures compile
   without empty expressions.
10. Regenerate Test workspace D and confirm the armor inventory icons use
    `assets/<modid>/textures/item/<piece>.png` instead of the missing-texture placeholder. Re-run Test
    workspace C as the regression control.
11. Regenerate Test workspace A and confirm the custom Java armor model uses
    `assets/<modid>/textures/entities/<helmetModelTexture>` and is positioned at the head. Full block
    models may still require minor manual placement because only the root translation is normalized.
