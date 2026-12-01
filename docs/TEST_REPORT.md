# Test Report — Utylith Mods

## Overview

Test results for Utylith Mods supporting Minecraft 26.3 and 1.21.11 with Fabric Loader 0.20.1.

## Test Status Key

- **PASS** — Test passed
- **FAIL** — Test failed
- **SKIPPED** — Test skipped (with reason)
- **NOT TESTED** — Test not performed

## Build Tests

### mc-26.3 (Minecraft 26.3)

| Test | Status | Details |
|------|--------|---------|
| Gradle configuration | PASS | `./gradlew :fabric:help` succeeds |
| Dependency resolution | PASS | All Maven dependencies resolve (CaffeineMC, Fabric, etc.) |
| Common compilation | PASS | `:common:compileJava` succeeds |
| Fabric compilation | PASS | `:fabric:compileJava` succeeds |
| Artifact packaging | PASS | `Utylith-Mods-26.3-Fabric.jar` produced (2.8 MB) |
| JAR validation | PASS | Valid ZIP/JAR, no corruption |
| fabric.mod.json validation | PASS | Correct name, version, license, contacts |

### mc-1.21.11 (Minecraft 1.21.11)

| Test | Status | Details |
|------|--------|---------|
| Gradle configuration | PASS | `./gradlew :fabric:help` succeeds |
| Dependency resolution | PASS | All Maven dependencies resolve |
| Common compilation | PASS | `:common:compileJava` succeeds |
| Fabric compilation | PASS | `:fabric:compileJava` succeeds |
| Artifact packaging | PASS | `Utylith-Mods-1.21.11-Fabric.jar` produced (2.8 MB) |
| JAR validation | PASS | Valid ZIP/JAR, no corruption |
| fabric.mod.json validation | PASS | Correct name, version, license, contacts |

### Mixin Remapping Warning (mc-1.21.11)

| Test | Status | Details |
|------|--------|---------|
| RemapJar task | PASS (warning) | Warning: `Cannot remap lambda$addSkyPass$8 because it does not exist in any of the targets`. Non-critical; build succeeds. |

## Source Validation Tests

| Test | Status | Details |
|------|--------|---------|
| License file present | PASS | LICENSE (LGPL-3.0-only) in repository |
| Attribution preserved | PASS | Upstream authors credited in fabric.mod.json and README |
| Rebranding applied | PASS | Display name "Utylith Mods" in fabric.mod.json |
| Mod ID preserved | PASS | Mod ID "iris" kept for compatibility |
| No secrets committed | PASS | No tokens or credentials in repository |
| Git status clean | PASS | All changes committed on both branches |

## Code Audit Tests

| Test | Status | Details |
|------|--------|---------|
| Mixin audit | PASS | All Mixin configs reviewed; documented in docs/MIXIN_AUDIT.md |
| Texture fix audit | PASS | Texture reload, mipmap, GPU lifecycle fixes applied |
| Rendering pipeline audit | PASS | PipelineManager, debug_filled_box handling reviewed |
| Performance audit | PASS | Documented in docs/PERFORMANCE_REPORT.md |

## Runtime Tests

The following runtime tests were **NOT PERFORMED** because no Minecraft runtime environment is available in this headless sandbox:

| Test | Status | Reason |
|------|--------|--------|
| Minecraft startup | SKIPPED | No GUI/display environment |
| Mod loading | SKIPPED | No Minecraft runtime |
| Shader loading | SKIPPED | No Minecraft runtime |
| Shader compilation | SKIPPED | No Minecraft runtime |
| Shader switching | SKIPPED | No Minecraft runtime |
| Resource pack switching | SKIPPED | No Minecraft runtime |
| Resource reload | SKIPPED | No Minecraft runtime |
| Particle rendering | SKIPPED | No Minecraft runtime |
| Ender Pearl rendering | SKIPPED | No Minecraft runtime |
| Eye of Ender rendering | SKIPPED | No Minecraft runtime |
| GUI rendering | SKIPPED | No Minecraft runtime |
| Pipeline switching | SKIPPED | No Minecraft runtime |
| Debug rendering | SKIPPED | No Minecraft runtime |
| GPU resource lifecycle | SKIPPED | No GPU environment |
| Shutdown/Restart | SKIPPED | No Minecraft runtime |

## Files Removed (mc-1.21.11 Only)

The following files were removed from mc-1.21.11 because they depend on APIs not available in Minecraft 1.21.11:

### RenderPearl API (Vulkan rendering — not in MC 1.21.11)
- MixinGlRenderPipeline, MixinGlRenderPass, MixinGpuTexture3
- MixinUniformData, GpuDeviceAccessor, MixinGlProgram
- MixinPipelineBuilder, MixinPreparedRenderType
- MixinRenderPass2, MixinRenderPass3
- UndoReverseZOne/Two/Three/Four/Five
- MixinRenderType (vertices/immediate)
- IrisBindings

### Minecraft API incompatibilities
- MixinCamera (state.level package)
- BannerRendererMixin/Accessor (sprite package)
- BlockModelFeatureRenderer mixins (class not in 1.21.11)
- MixinHud

### Sodium API incompatibilities
- MixinArenaAggregator (arena package)
- ShaderPackScreenPlaceholder (PreferredGraphicsApi)

### Other
- MatrixUtils, GlintTransformer, MixinKeyboardHandler

## Summary

| Category | mc-26.3 | mc-1.21.11 |
|----------|---------|------------|
| Build tests | PASS | PASS |
| Source validation | PASS | PASS |
| Code audit | PASS | PASS |
| Runtime tests | SKIPPED | SKIPPED |
| GPU tests | SKIPPED | SKIPPED |

## Conclusion

Both targets compile and build successfully. JARs are valid. No runtime testing was possible due to lack of Minecraft runtime environment. All feature removals in mc-1.21.11 are due to API incompatibilities (RenderPearl/Vulkan, newer Minecraft APIs) that do not exist in Minecraft 1.21.11.
