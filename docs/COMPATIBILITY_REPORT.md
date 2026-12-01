# Compatibility Report — Utylith Mods

## Overview

Compatibility status for Utylith Mods across supported platforms and mods.

## Compatibility Status Key

- **VERIFIED** — Tested and confirmed working
- **PARTIALLY VERIFIED** — Some aspects tested, others not
- **NOT TESTED** — Not yet tested
- **KNOWN ISSUE** — Known problem, documented

## Minecraft Version Compatibility

| Target | Minecraft Version | Fabric Loader | Status |
|--------|------------------|---------------|--------|
| mc-26.3 | 26.3 | 0.20.1 | BUILD VERIFIED |
| mc-1.21.11 | 1.21.11 | 0.20.1 | BUILD VERIFIED |

**Note:** Build verification confirms compilation and JAR production. Runtime testing was not performed (no Minecraft runtime environment available in this sandbox).

## Mod Compatibility

| Mod | Status | Notes |
|-----|--------|-------|
| Fabric Loader 0.20.1 | VERIFIED (build) | Build configuration updated for both targets |
| Fabric API | PARTIALLY VERIFIED | Build resolves dependencies; runtime not tested |
| Sodium | PARTIALLY VERIFIED | Maven dependency configured; mc-1.21.11 uses 0.8.14+mc1.21.11, mc-26.3 uses 0.9.2+mc26.3 |
| Resource Packs | NOT TESTED | Texture fixes applied but runtime not tested |
| Shader Packs | NOT TESTED | Shader loading pipeline preserved; runtime not tested |
| ModMenu | PARTIALLY VERIFIED | Entry point preserved in fabric.mod.json |
| Sodium Config API | PARTIALLY VERIFIED | Entry point preserved in fabric.mod.json |

## Rendering Mod Compatibility

| Mod | Status | Notes |
|-----|--------|-------|
| Sodium | PARTIALLY VERIFIED | Sodium compatibility mixins retained; sodium 0.8.x incompatibilities removed for mc-1.21.11 |
| Embeddium | BREAKS | Listed in breaks section of fabric.mod.json |
| Canvas | BREAKS | Listed in breaks section of fabric.mod.json |
| OptiFabric | BREAKS | Listed in breaks section of fabric.mod.json |
| Distant Horizons | BREAKS (<=2.1.99 for 1.21.11, <=3.2.0 for 26.3) | Version-specific breaks |

## Texture System Compatibility

| Feature | Status | Notes |
|---------|--------|-------|
| Texture atlas registration | PRESERVED | Upstream texture system maintained |
| Sprite registration/lookup | PRESERVED | Sprite accessor mixins maintained |
| Resource pack reload | FIXED | MixinTextureManager clears PBRTextureManager on reload |
| Mipmap generation | FIXED | Error fallback in MixinSpriteContents |
| GPU texture lifecycle | FIXED | Texture state reset on pipeline destroy |

## Known Issues

### mc-1.21.11

1. **Removed RenderPearl-dependent features** — Minecraft 1.21.11 does not have the `com.mojang.renderpearl.*` Vulkan rendering API. Mixins depending on this API were removed. This affects:
   - Advanced pipeline override features
   - Some GPU buffer management
   - Some debug rendering features

   These features are not applicable to 1.21.11 (OpenGL-only).

2. **Removed Sodium arena compatibility** — `net.caffeinemc.mods.sodium.client.gpu.arena` package not available in Sodium 0.8.14+mc1.21.11. MixinArenaAggregator was removed.

3. **Mixin remapping warning** — Build produces warning: `Cannot remap lambda$addSkyPass$8 because it does not exist in any of the targets`. Non-critical; build succeeds.

### mc-26.3

1. No known issues beyond standard Iris behavior.

## Build System Compatibility

| Feature | Status |
|---------|--------|
| Gradle 9.4.0 | VERIFIED |
| Java 25 toolchain (mc-26.3) | VERIFIED |
| Java 21 toolchain (mc-1.21.11) | CONFIGURED |
| Fabric Loom 1.16.3 (mc-1.21.11) | VERIFIED |
| Fabric Loom 1.17.20 (mc-26.3) | VERIFIED |
| CaffeineMC Maven repository | VERIFIED (dependency resolution) |

## Runtime Testing

**NOT PERFORMED** — No Minecraft runtime environment available in this headless sandbox. All compatibility claims are based on code analysis and build verification only.
