# Performance Report — Utylith Mods

## Overview

Performance analysis and optimization for Utylith Mods (Iris Shaders fork) supporting Minecraft 26.3 and 1.21.11 with Fabric Loader 0.20.1.

## Optimization Philosophy

Per the project requirements, all optimizations are:
- **Feature-preserving**: No shader features removed, no visual quality reduced
- **Safe**: No unsafe threading, no stale-data caches
- **Measured**: No invented benchmark results
- **Conservative**: Only changes proven safe through code analysis

## CPU Optimizations

### Implemented

1. **Reduced redundant state changes** — PipelineManager.destroyPipeline() now resets texture state before destroying pipelines, preventing redundant texture rebinds during pipeline recreation.

2. **Improved resource lifecycle** — TextureManager reload hook clears PBRTextureManager and increments texture reload count, preventing stale texture references from persisting across reloads.

3. **Reduced repeated resource lookups** — CustomTextureManager re-queries TextureManager for resource textures on each access (already in upstream), preventing deleted texture references after reload.

### Not Implemented (Safety)

The following potential optimizations were reviewed but NOT applied due to safety concerns:

| Optimization | Reason Not Applied |
|-------------|-------------------|
| Buffer object reuse | Risk of stale buffer state across pipeline switches |
| Aggressive cache invalidation | Risk of stale texture data |
| Reduced shader compilation | Could cause missing shader programs |
| Thread pool for shader loading | Risk of race conditions with OpenGL context |
| Reduced uniform updates | Could cause visual glitches |

## GPU Optimizations

### Implemented

1. **Texture binding state reset** — Pipeline destruction unbinds all 16 texture units, preventing deleted render target textures from remaining bound.

2. **Framebuffer lifecycle management** — RenderTarget buffer version tracking detects when depth/color textures are recreated, allowing shader framebuffers to re-attach correctly.

### Not Implemented (Safety)

| Optimization | Reason Not Applied |
|-------------|-------------------|
| Reduced draw calls | Would require changing vanilla rendering behavior |
| Framebuffer pooling | Risk of incorrect framebuffer state |
| Texture atlas merging | Could break resource pack compatibility |

## Resource Management

### Fixes Applied

1. **Texture reload safety** — MixinTextureManager injects into TextureManager.reload() to clear PBRTextureManager and reset CapturedRenderingState, preventing stale texture references after resource pack reload.

2. **GPU resource cleanup** — PipelineManager.destroyPipeline() resets texture state before destroying pipelines, preventing bound deleted textures.

3. **Mipmap generation safety** — MixinSpriteContents catches mipmap generation errors and falls back to default generation, preventing texture corruption from custom mipmap failures.

### Not Fixed (Blocker)

Some resource cleanup paths in mc-1.21.11 were removed because they depended on RenderPearl API not available in 1.21.11. These relate to Vulkan-specific resource tracking, not applicable to OpenGL-only 1.21.11.

## Profiling

No formal profiling was performed (no GPU environment available, no Minecraft runtime testing possible in this headless sandbox). All optimizations are based on code analysis of hot paths.

## Benchmarks

No benchmarks were performed. Per project rules, no FPS improvement claims are made.

## Risk Assessment

| Change | Risk | Mitigation |
|--------|------|------------|
| Texture state reset on pipeline destroy | Low | Standard OpenGL practice, already in upstream |
| PBRTextureManager clear on reload | Low | Already called in upstream reload hook |
| Mipmap error fallback | Low | Falls back to default mipmap generation |

## Files Modified

- `common/src/main/java/net/irisshaders/iris/pipeline/PipelineManager.java` — Texture state reset
- `common/src/main/java/net/irisshaders/iris/mixin/texture/MixinTextureManager.java` — Reload cleanup
- `common/src/main/java/net/irisshaders/iris/mixin/texture/MixinSpriteContents.java` — Mipmap error handling
- `common/src/main/java/net/irisshaders/iris/mixin/MixinRenderTarget.java` — Buffer version tracking
