# CelShaderPlugin

Shader-driven cel shading for Unreal Engine 5.7 projects.

> Plugin not included in this example project. Install the plugin from the fab.com marketplace, or copy it into the project Plugins folder.

## What it does

- Applies quantized lighting bands in a fullscreen post process pass.
- Adds optional depth and normal based outlines.
- Supports optional rim lighting.
- Supports Fresnel accents, roughness and metallic response controls, and sky-driven art direction from Ultra Dynamic Sky.
- Adds configurable color flattening, highlight quantization, reflection flattening, and stylized metal remapping for glossy materials.
- Adds shadow band hysteresis and temporal band stability controls to reduce flicker on animated or wind-driven surfaces.
- Excludes the sky from geometry outlines in global mode and adds a separate cloud-outline pass for stylized sky silhouettes.
- Works globally or only on actors with `UCelShaderComponent`.
- Adds `UStylizedMaterialOverlayComponent` for non-destructive actor-level stylization across complex Blueprint actors.
- Allows per-actor local overrides through shared style slots without forcing material rewrites.
- Exposes runtime controls through `UCelShaderSubsystem` and Blueprint nodes.

## Stylized Material Overlay

`UStylizedMaterialOverlayComponent` is the actor-facing overlay system for the plugin.

- It scans the owner plus optional attached child actors once on demand, not every frame.
- It tracks mesh components and caches their original material references for bookkeeping and editor revert workflows.
- It applies stylization by routing the actor's meshes into the existing stencil-driven cel-shader pass.
- It does not replace or wrap the actor's materials at runtime, so base color, normals, roughness, metallic, emissive, opacity, virtual textures, Nanite, and Lumen-compatible shading data remain intact.

This design is intentional. Unreal does not provide a generic runtime path for injecting arbitrary compiled material graphs into every existing material without author-side rewiring. The plugin therefore stylizes the final deferred shading inputs instead of trying to rebuild materials.

### Overlay Material Contract

`SetOverlayMaterial(UMaterialInterface*)` accepts an optional material or material instance as a style source.

- The material is not assigned to meshes.
- The plugin reads agreed scalar, vector, and texture parameters from it, converts them into `FCelShaderVisualSettings`, and then applies a real overlay-filter composite in the cel shader pass.
- Missing parameters simply fall back to the component's current local settings.

Supported parameter names include:

- Overlay filter scalars: `OverlayBlend`, `Blend`, `Opacity`, `OverlayEmissiveIntensity`, `Emissive`, `OverlaySaturation`, `OverlayContrast`, `OverlayNormalInfluence`, `NormalStrength`, `OverlayRoughnessInfluence`, `Roughness`, `OverlayMetallicInfluence`, `Metallic`
- Overlay filter vectors: `OverlayTint`, `BaseColor`, `FilterColor`, `OverlayShadowTint`, `ShadowColor`, `OverlayHighlightTint`, `HighlightColor`, `OverlayEmissiveTint`, `EmissiveColor`
- Scalars: `ShadingBands`, `ShadowThreshold`, `ShadowSmoothness`, `DarkBandScale`, `EffectBlend`, `HysteresisWidth`, `BandStabilityStrength`, `TemporalBandBlend`, `RimLightIntensity`, `RimLightExponent`, `FresnelIntensity`, `FresnelBias`, `FresnelExponent`, `SkyColorInfluence`, `CloudCoverageInfluence`, `RoughnessScale`, `RoughnessBias`, `MetallicScale`, `MetallicBias`, `ColorFlattenStrength`, `SaturationReduction`, `BrightnessCompression`, `ReflectionFlattening`, `HighlightQuantization`, `MetalnessThreshold`, `ReflectiveRoughnessMax`, `MetalColorOverrideStrength`, `OutlineThickness`, `DepthSensitivity`, `NormalSensitivity`, `CloudOutlineIntensity`, `CloudOutlineThickness`, `CloudOutlineThreshold`, `RampRow`
- Bool-as-scalar: `EnableRimLighting`, `EnableFresnel`, `EnableUltraDynamicSkySupport`, `EnableOutline`, `ExcludeSkyFromOutline`, `EnableCloudOutline`, `UseColorRamp`
- Vectors: `RimLightColor`, `FresnelColor`, `OutlineColor`, `MetalColorOverride`, `CloudOutlineColor`
- Textures: `RampTexture`

## Runtime classes

- `UCelShaderComponent`
- `UStylizedMaterialOverlayComponent`
- `UCelShaderSubsystem`
- `UCelShaderSettings`
- `UCelShaderBlueprintLibrary`

## Blueprint examples

- `EnableCelShading(TargetActor)`
- `DisableCelShading(TargetActor)`
- `ApplyStylizedOverlay(TargetActor, OverlayMaterial)`
- `RemoveStylizedOverlay(TargetActor)`
- `SetActorStylizedOverlayMaterial(TargetActor, OverlayMaterial)`
- `ResetCelShaderToDefaults(WorldContext)`
- `SetCelShaderStyleProfile(WorldContext, SoftPainterly)`
- `SetCelShadingBands(WorldContext, 5)`
- `SetShadowThreshold(WorldContext, 0.4)`
- `SetHysteresisWidth(WorldContext, 0.08)`
- `SetBandStabilityStrength(WorldContext, 0.35)`
- `SetTemporalBandBlend(WorldContext, 0.2)`
- `SetRimLightingIntensity(WorldContext, 0.55)`
- `SetFresnelIntensity(WorldContext, 0.35)`
- `SetRoughnessScale(WorldContext, 0.8)`
- `SetMetallicBias(WorldContext, 0.15)`
- `SetColorFlattenStrength(WorldContext, 0.6)`
- `SetSaturationReduction(WorldContext, 0.45)`
- `SetBrightnessCompression(WorldContext, 0.5)`
- `SetReflectionFlattening(WorldContext, 0.7)`
- `SetHighlightQuantization(WorldContext, 4)`
- `SetMetalColorOverride(WorldContext, FLinearColor(0.32, 0.34, 0.38, 1.0))`
- `SetOutlineThickness(WorldContext, 2.0)`
- `SetActorCelShaderLocalVisualSettings(TargetActor, LocalSettings, true)`

## Setup

1. Enable `CelShaderPlugin` in the project.
2. In Project Settings, open `Plugins > Cel Shader`.
   - Use `Shader Profile` to apply a preset and `Reset Plugin Defaults` to restore the plugin defaults.
3. Set the application mode:
   - `Per Actor Components` for opt-in shading via `UCelShaderComponent`
   - `Global` for fullscreen shading across the scene
4. Ensure the renderer custom depth-stencil pass is enabled if you want per-actor masking.
5. Add `UCelShaderComponent` to characters or world props for opt-in use.
6. For local overrides, assign each actor a unique `Style Slot` on the component and enable `Use Local Visual Settings`.
7. For non-destructive actor overlays, add `UStylizedMaterialOverlayComponent` instead:
   - Call `ApplyStylizedOverlay()`
   - Optionally assign an overlay material instance through `SetOverlayMaterial()`
   - Leave the actor's existing mesh materials unchanged

## Notes

- The current implementation is shader based, so no `.uasset` post process material is required.
- The opt-in actor path uses custom depth and stencil to isolate visible meshes.
- `UStylizedMaterialOverlayComponent` extends the same path and expands primitive discovery to attached child actors and large multi-mesh Blueprints.
- In global mode, actors with `UCelShaderComponent` can override the global style by using a populated local style slot.
- Local overrides reuse the currently active ramp texture; all other visual settings can diverge per style slot.
- Reflective materials can be pushed toward matte gunmetal-style tones by combining `ReflectionFlattening`, `MetalColorOverride`, and `MetalColorOverrideStrength`.
- Stable presets can tune `HysteresisWidth`, `BandStabilityStrength`, and `TemporalBandBlend` per style slot or local override.
- Sky backgrounds can keep their original color while `Cloud Outline` adds anime-style cloud edges without blacking out the whole sky.
- The effect is intended for desktop SM5 deferred rendering paths where Lumen and Nanite are available.
- Ultra Dynamic Sky integration reads sky tint and cloud coverage style cues from the active UDS actor when present in the level.

## Key Files

- `Source/CelShaderRuntime/Public/StylizedMaterialOverlayComponent.h`
- `Source/CelShaderRuntime/Private/StylizedMaterialOverlayComponent.cpp`
- `Source/CelShaderRuntime/Public/CelShaderBlueprintLibrary.h`
- `Source/CelShaderRuntime/Private/CelShaderBlueprintLibrary.cpp`
- `Source/CelShaderEditor/Public/StylizedMaterialOverlayEditorLibrary.h`
- `Source/CelShaderEditor/Private/StylizedMaterialOverlayEditorLibrary.cpp`
- `Source/CelShaderEditor/Private/StylizedMaterialOverlayComponentDetails.h`
- `Source/CelShaderEditor/Private/StylizedMaterialOverlayComponentDetails.cpp`
- `Docs/StylizedMaterialOverlay.md`
