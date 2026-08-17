# Asset Harbor User Guide

## Setup

1. Enable the `AssetHarbor` plugin.
2. Restart the Unreal Editor if prompted.
3. Open Window > Asset Harbor.
4. Open Settings from the panel and set a unique User-Agent before distributing the plugin.

The plugin supports Unreal Engine 5.6, 5.7, and 5.8.

## Settings

- `ApiBaseUrl`: API base URL. Leave empty to use the built-in default API.
- `UserAgent`: Sent with every API and download request.
- `CacheDirectory`: Local download cache. Defaults to `Saved/AssetHarborCache`.
- `ImportRootPath`: UE content root for imported assets. Defaults to `/Game/AssetHarbor`.
- `DefaultResolution`: Default file resolution used by the panel.
- `TextureFormat`: Preferred texture format. The importer falls back to common alternatives.
- `HdriFormat`: Preferred HDRI format, usually `hdr` or `exr`.
- `bUseDirectXNormalMaps`: Use `nor_dx` when available, which matches Unreal's normal convention.
- `bCreateOrUpdateSkyLight`: Automatically create or update a Sky Light for imported HDRIs.
- `SkyLightIntensity`: Intensity applied when assigning HDRIs to the Sky Light.
- `BackgroundIntensity`: Emissive brightness of the visible HDRI background.
- `BackgroundSphereScale`: Background sphere coverage. The sphere is centered on the active editor camera when applied.
- `MaxConcurrentThumbnailDownloads`: Limits simultaneous thumbnail requests. The default is 8.
- `ThumbnailResolution`: Maximum list-thumbnail dimension requested from the CDN. The default is 256.
- `DetailPreviewResolution`: Maximum selected-asset preview dimension. The default is 1024.
- `MaxInMemoryThumbnailBrushes`: Caps resident Slate thumbnail brushes. The default is 384.

## Browsing

Use the type selector to show all assets, HDRIs, textures, or models. Use the category selector and search field to match names, categories, IDs, and tags. Clicking a detail tag adds an AND search chip. Each chip has its own remove button, and the X beside the search field clears both text and all chips.

The main browser uses a virtualized thumbnail grid. List thumbnails request a maximum dimension of 256 pixels and display inside 144 x 144 pixel cards. They are cached in `Saved/AssetHarborCache/_thumbs`. Cached images retain their real dimensions, so portrait model previews are letterboxed instead of stretched. Completed requests invalidate paint only; the whole grid is not rebuilt for every image. The selected card shows a 1-pixel primary-blue outline matching the UE5 Content Browser tile selection style. Asset names are left-aligned and truncate with an end ellipsis when they do not fit the card.

The type, category, and resolution selectors and the search text are remembered in the project's `Saved/Config/WindowsEditor/Editor.ini` (`[AssetHarborPanel]`) and restored when the panel is reopened, including after an editor restart. Switching the resolution selector to 8k or 16k opens a confirmation dialog warning about large downloads and performance impact; declining restores the previous resolution.

Selecting an asset starts an independent high-priority 1024-pixel preview request. Detail previews are cached in `Saved/AssetHarborCache/_previews` and displayed in a 320-pixel-high aspect-preserving region, so the detail panel does not upscale the 256-pixel list image. Rapid scrolling prioritizes the newest visible cards, limits the pending queue to 96 entries, and caps resident thumbnail brushes to avoid unbounded editor memory growth.

Asset Harbor defensively handles WebP thumbnails for the supported UE 5.6, 5.7, and 5.8 packages. When Poly Haven returns a WebP thumbnail that `ImageWrapper` cannot decode directly, the plugin converts it to PNG with the engine-provided FreeImage library before Slate loads it. Invalid responses are discarded safely and do not continuously retry during the same panel session.

## Apply HDRI

1. Select an HDRI asset.
2. Choose a resolution.
3. Choose `Lighting Only` or `Light + Background`.

`Lighting Only` assigns the imported TextureCube to a Sky Light without changing the visible environment. `Light + Background` also creates or updates `AssetHarbor_HDRI_Background`, using an unlit two-sided sphere centered on the active editor camera.

Applying an HDRI that already exists under `/Game/AssetHarbor/HDRIs/<asset>` uses a quick-switch path: the plugin immediately updates the Sky Light and optional background without requesting a manifest, downloading, or rebuilding the TextureCube. First-time imports show byte-level download progress and an Unreal slow-task dialog while the HDR texture is decoded and built.

Visible backgrounds sample the cubemap from the full inverse camera vector `(-X, -Y, -Z)` rather than the sphere surface normal. This converts Unreal's pixel-to-camera vector into the camera-to-pixel lookup ray, keeping the panorama upright and stable when the editor camera moves away from the background actor's original location.

Resolution fallback never upgrades beyond the selected size. For example, a `2k` request can fall back to `1k`, but never to `4k`, `8k`, or `16k`.

## Create Material Instance

1. Select a texture asset or a model asset.
2. Choose a resolution.
3. Click `Create PBR Material Instance`.

The plugin downloads compatible PBR maps, imports them under `/Game/AssetHarbor/Materials/<asset>/Textures`, creates or reuses `/Game/AssetHarbor/_Shared/M_AssetHarborSurface_v1`, then creates `/Game/AssetHarbor/Materials/<asset>/MI_<asset>`. Only assets with an explicit alpha or opacity map use the masked master variant.

After creation, the Content Browser automatically focuses and selects the generated material instance. Model imports similarly focus the imported Static Mesh, and first-time HDRI imports focus the generated TextureCube.

The shared folder also contains purpose-specific one-pixel defaults for color, normal, masks, and linear height inputs. These defaults keep UE sampler validation correct before imported textures override every parameter.

Reimporting updates an existing `MI_<asset>` in place. Assets imported by PolyHavenBrowser 0.2.x (under `/Game/PolyHaven` with `M_PolyHaven*` masters) are no longer migrated automatically; re-import an asset to regenerate it with the current masters.

The generated instance supports:

- `BaseColor`
- `Normal`
- `Roughness`
- `Metallic`
- `AO`
- `ARM`
- `MaterialMask`
- `Displacement`
- `Opacity`
- `Emissive`
- `Anisotropy`
- `UsePackedARM`
- `UVScale`
- `BaseColorTint` and `BaseColorBrightness`
- `NormalStrength`
- `RoughnessMultiplier` and `RoughnessBias`
- `MetallicMultiplier`, `AOIntensity`, and `Specular`
- `EmissiveIntensity` and `AnisotropyStrength`
- `DisplacementAmount`

Texture handling:

- `BaseColor`: sRGB on, default color compression.
- `Normal`: sRGB off, normal-map compression, prefers `nor_dx` for Unreal. A `nor_gl` fallback flips its green channel automatically.
- `Roughness`, `Metallic`, `AO`, `ARM`: sRGB off, mask compression.
- `ARM`: treated as R=AO, G=Roughness, B=Metallic. When an ARM map is imported, `UsePackedARM` is set to 1 on the material instance.
- Metallic defaults to a black Masks texture and `MetallicMultiplier=0`. The multiplier is automatically set to 1 only when a Metallic or packed ARM texture is present.
- `Displacement`: sRGB off, grayscale compression and a Linear Grayscale sampler. It drives optional parallax through `DisplacementAmount`, which defaults to zero even when a height map exists.
- `MaterialMask`: sRGB off, mask compression. Poly Haven's generic `Mask` map is preserved here and does not make the surface transparent.
- `Opacity`: sRGB off, mask compression. Only explicit `alpha` or `opacity` maps use the masked master material.
- `Emissive`: sRGB on, color compression. Authored glTF emissive strength is copied to the material instance.
- `Anisotropy`: sRGB off, linear grayscale compression.

The detail description is read-only selectable text with the standard copy context menu. Tags are clickable buttons; each click creates a removable search chip, and multiple chips narrow the results together.

## Import Model

1. Select a model asset.
2. Choose a resolution.
3. Click `Import Model + Materials`.

The plugin downloads the FBX, dependency textures, and a small glTF metadata file. It imports textures first, identifies map roles from Poly Haven suffixes such as `_diff`, `_nor_dx`, `_rough`, `_arm`, `_emit`, and `_disp`, then creates one material instance per source material.

FBX import is explicitly configured as a combined Static Mesh with embedded material/texture/animation import disabled. This avoids supported UE5 Interchange paths incorrectly classifying static Poly Haven props as Skeletal Mesh assets. The importer still contains a Skeletal Mesh assignment fallback for projects with custom import behavior.

glTF metadata selects opaque, masked, or translucent masters and carries authored base color alpha, transmission, IOR, clearcoat roughness, alpha cutoff, emissive strength, metallic factor, and two-sided state into the instance. Glass defaults to metallic zero and uses a forward-lit refractive material. Material instances are matched to mesh slots by normalized source names; unmatched slots are preserved instead of receiving an unrelated material.

After a successful model import, the Content Browser focuses the imported Static Mesh. Material-only and HDRI workflows similarly focus the generated material instance or TextureCube.

The selected asset ID and resolution are captured when an import starts. You can continue browsing the panel during a download without changing that import's cache folder, resolution, destination, or material names.

## Notes

- Model import quality depends on Unreal's installed FBX/importer support and the source asset's available files.
- `.blend` files are intentionally not imported because Unreal does not natively import Blender files.
- Large 8k/16k assets can take significant time and disk space.
- Downloads use byte progress, a 90-second no-activity timeout, and manifest size/MD5 verification. Invalid cached files are discarded and downloaded again.
- The cache is safe to delete; imported UE assets remain in Content.
