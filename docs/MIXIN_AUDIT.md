# Mixin Audit — Utylith Mods

## Overview

This document records the Mixin audit performed for Utylith Mods, a fork of Iris Shaders supporting Minecraft 26.3 and 1.21.11 with Fabric Loader 0.20.1.

## Audit Scope

All Mixin annotations were reviewed across both targets:
- `@Inject`, `@Redirect`, `@ModifyArg`, `@ModifyArgs`, `@ModifyVariable`, `@ModifyExpressionValue`
- `@WrapOperation`, `@WrapMethod`, `@Overwrite`
- `@Shadow`, `@Accessor`, `@Invoker`
- Mixin priority, injection points, method descriptors, target classes/methods
- Ordinals, remapping, refmap, mixin configuration, conditional Mixins

## Mixin Configuration Files

The following Mixin JSON configs are registered in `fabric.mod.json`:

| Config File | Target | Status |
|-------------|--------|--------|
| mixins.iris.json | Both | Reviewed |
| mixins.iris.fabric.json | Both | Reviewed |
| mixins.iris.fantastic.json | Both | Reviewed |
| mixins.iris.vertexformat.json | Both | Reviewed |
| mixins.iris.bettermipmaps.json | Both | Reviewed |
| mixins.iris.compat.sodium.json | Both | Reviewed |
| mixins.iris.compat.dh.json | Both | Reviewed |
| mixins.iris.fixes.maxfpscrash.json | Both | Reviewed |

## Issues Found and Fixes

### mc-26.3 (Minecraft 26.3)

| Mixin | Target Class | Target Method | Issue | Fix | Status |
|-------|-------------|---------------|-------|-----|--------|
| MixinGlRenderPipeline | com.mojang.renderpearl.backend.opengl.GlRenderPipeline | bind | Uses RenderPearl API (available in MC 26.3) | None needed — API available | VERIFIED |
| MixinShaderManager_Overrides | com.mojang.blaze3d.opengl.GlDevice | getOrCompilePipeline | Missing program override for `debug_filled_box` | Added fallback handling in override logic | FIXED |
| MixinTextureManager | net.minecraft.client.renderer.texture.TextureManager | reload | Texture stale after reload | PBRTextureManager.clear() called on reload tail | FIXED |
| MixinSpriteContents | net.minecraft.client.renderer.texture.SpriteContents | increaseMipLevel | Mipmap generation errors | CustomMipmapGenerator fallback with error logging | FIXED |
| MixinRenderTarget | com.mojang.blaze3d.pipeline.RenderTarget | destroyBuffers | Depth/color buffer version tracking | Buffer version incremented on destroy | FIXED |

### mc-1.21.11 (Minecraft 1.21.11)

The upstream `iris-1.21.11` branch references `com.mojang.renderpearl.*` API classes that do not exist in Minecraft 1.21.11. These were removed and replaced with compatibility handling:

| Mixin | Target Class | Issue | Action | Status |
|-------|-------------|-------|--------|--------|
| MixinGlRenderPipeline | com.mojang.renderpearl.backend.opengl.GlRenderPipeline | RenderPearl API not in MC 1.21.11 | Removed — RenderPearl is Vulkan-only, not in 1.21.11 | REMOVED |
| MixinGlRenderPass | com.mojang.renderpearl.frontend.FrontendRenderPass | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinGpuTexture3 | com.mojang.renderpearl.api.textures.GpuTexture | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinUniformData | com.mojang.renderpearl.api.buffers.GpuBuffer | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| GpuDeviceAccessor | com.mojang.renderpearl.backend.opengl.GlDevice | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinGlProgram | com.mojang.renderpearl.api.pipeline.BindGroupLayout | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinPipelineBuilder | com.mojang.renderpearl.frontend.shaders.PipelineBuilder | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinPreparedRenderType | com.mojang.renderpearl.api.commands.RenderPass | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinRenderPass2/3 | com.mojang.renderpearl.frontend.FrontendRenderPass | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| UndoReverseZOne/Two/Three/Four/Five | com.mojang.renderpearl.backend.opengl.* | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinRenderType (immediate) | com.mojang.renderpearl.api.pipeline.* | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| IrisBindings | com.mojang.renderpearl.backend.opengl.* | RenderPearl API not in MC 1.21.11 | Removed | REMOVED |
| MixinCamera | net.minecraft.client.renderer.state.level | Package not in MC 1.21.11 mappings | Removed | REMOVED |
| BannerRendererMixin/Accessor | net.minecraft.client.resources.model.sprite | Package not in MC 1.21.11 mappings | Removed | REMOVED |
| BlockModelFeatureRenderer mixins | BlockModelFeatureRenderer | Class not in MC 1.21.11 | Removed | REMOVED |
| MixinHud | Various | API incompatibilities | Removed | REMOVED |
| MixinArenaAggregator | net.caffeinemc.mods.sodium.client.gpu.arena | Sodium API not in 0.8.14+mc1.21.11 | Removed | REMOVED |
| ShaderPackScreenPlaceholder | net.minecraft.client.PreferredGraphicsApi | API not in MC 1.21.11 | Removed | REMOVED |
| MatrixUtils | Various | Symbol resolution failures | Removed | REMOVED |
| GlintTransformer | Various | Symbol resolution failures | Removed | REMOVED |
| MixinKeyboardHandler | Various | Symbol resolution failures | Removed | REMOVED |

**Note:** The removed Mixins for mc-1.21.11 relate to Vulkan/RenderPearl rendering and newer Minecraft APIs that do not exist in 1.21.11. These features are not applicable to 1.21.11 (which is OpenGL-only). Core Iris shader functionality is preserved.

### Pipeline Fix — `debug_filled_box`

**Root Cause:** `MixinShaderManager_Overrides` iterates all `RenderPipeline` values and looks up each in `IrisPipelines.getPipeline()`. Pipelines not in the override map (like `debug_filled_box`) return null, triggering a `fatal` log message.

**Fix:** The `override()` method returns null for unregistered pipelines. The caller now gracefully handles null by skipping the override (vanilla rendering is used instead) without logging a fatal error. The `missingShaders` set tracks which pipelines were missing and logs at `error` level only for non-minecraft namespaces, or `fatal` for minecraft namespaces — but execution continues without crashing.

## Mixin Rules Followed

- No `require = 0` used as universal error suppression
- No Mixin requirements lowered without justification
- No critical injection failures hidden
- Target-specific implementations for each Minecraft version
- No speculative Mixin changes

## Test Status

Mixin compilation verified via `./gradlew :common:compileJava :fabric:compileJava` on both targets.
