# Asset Harbor 用户指南

## 安装与启动

1. 启用 `AssetHarbor` 插件。
2. 如有提示，重启 Unreal 编辑器。
3. 打开 Window > Asset Harbor。
4. 在面板中打开设置，并在分发插件之前设置唯一的 User-Agent。

本插件支持 Unreal Engine 5.6、5.7 和 5.8。

## 设置项

- `ApiBaseUrl`: API 基础地址。留空则使用内置默认 API。
- `UserAgent`: 每次 API 与下载请求都会携带。
- `CacheDirectory`: 本地下载缓存目录，默认 `Saved/AssetHarborCache`。
- `ImportRootPath`: 导入资产的 UE 内容根路径，默认 `/Game/AssetHarbor`。
- `DefaultResolution`: 面板默认使用的文件分辨率。
- `TextureFormat`: 首选贴图格式，导入器会回退到常见的替代格式。
- `HdriFormat`: 首选 HDRI 格式，通常为 `hdr` 或 `exr`。
- `bUseDirectXNormalMaps`: 优先使用 `nor_dx`（与 Unreal 的法线约定一致）。
- `bCreateOrUpdateSkyLight`: 导入 HDRI 时自动创建或更新 Sky Light（天空光）。
- `SkyLightIntensity`: 将 HDRI 应用到 Sky Light 时使用的强度。
- `BackgroundIntensity`: 可见 HDRI 背景的自发光亮度。
- `BackgroundSphereScale`: 背景球覆盖范围。应用时球体以当前活动编辑器相机为中心。
- `MaxConcurrentThumbnailDownloads`: 同时进行的缩略图请求数上限，默认 8。
- `ThumbnailResolution`: 从 CDN 请求的列表缩略图最大尺寸，默认 256。
- `DetailPreviewResolution`: 选中资产预览的最大尺寸，默认 1024。
- `MaxInMemoryThumbnailBrushes`: 常驻内存的 Slate 缩略图画刷上限，默认 384。

## 浏览

使用类型选择器显示全部资产、HDRI、贴图或模型。使用分类选择器和搜索框匹配名称、分类、ID 和标签。点击详情面板中的标签会添加一个"与"搜索标签条（chip）；每个标签条都有独立的移除按钮，搜索框旁的 X 按钮可清除全部文本与标签条。

主浏览器使用虚拟化缩略图网格。列表缩略图请求最大 256 像素的图片，显示在 144×144 的卡片中，并缓存在 `Saved/AssetHarborCache/_thumbs`。缓存图片保留真实尺寸，因此竖构图模型预览会加黑边（letterbox）而不是被拉伸。请求完成后只重绘而不重建整个网格。选中卡片显示 1 像素主蓝描边，与 UE5 内容浏览器（Content Browser）的 tile 选中样式一致。资产名称左对齐，超出卡片宽度时在末尾显示省略号。

类型、分类、分辨率选择器以及搜索文本会保存在项目的 `Saved/Config/WindowsEditor/Editor.ini`（`[AssetHarborPanel]` 段）中，重新打开面板时恢复，包括重启编辑器后。将分辨率切换到 8k 或 16k 时会弹出确认窗口，提示下载体积大、可能影响性能；选择否会恢复为之前的分辨率。

选中资产后会发起一个独立的、高优先级的 1024 像素预览请求。详情预览缓存在 `Saved/AssetHarborCache/_previews`，并显示在 320 像素高、保持宽高比的区域中，因此详情面板不会放大 256 像素的列表图。快速滚动时优先请求最新可见的卡片，待处理队列上限 96 条，并限制常驻缩略图画刷数量以避免编辑器内存无限增长。

Asset Harbor 会在支持的 UE 5.6、5.7、5.8 包中防御性处理 WebP 缩略图。当 Poly Haven 返回 `ImageWrapper` 无法直接解码的 WebP 缩略图时，插件会在 Slate 加载前用引擎自带的 FreeImage 将其转换为 PNG。无效响应会被安全丢弃，且在同一面板会话中不会反复重试。

## 应用 HDRI

1. 选中一个 HDRI 资产。
2. 选择分辨率。
3. 选择 `Lighting Only`（仅光照）或 `Light + Background`（光照 + 背景）。

`Lighting Only` 将导入的 TextureCube 赋给 Sky Light，不改变可见环境。`Light + Background` 还会创建或更新 `AssetHarbor_HDRI_Background`——一个以当前活动编辑器相机为中心的双面无光照球体。

如果 HDRI 已存在于 `/Game/AssetHarbor/HDRIs/<asset>` 下，会走快速切换路径：插件立即更新 Sky Light 和可选背景，无需重新请求 manifest、下载或重建 TextureCube。首次导入显示字节级下载进度，并在解码、构建 HDR 纹理期间显示 Unreal 慢任务对话框。

可见背景使用完整逆相机向量 `(-X, -Y, -Z)` 采样立方体贴图，而不是球面法线。这会把 Unreal 的"像素到相机"向量转换为"相机到像素"的查找射线，使全景保持正立，编辑器相机远离背景 Actor 初始位置时也不会扭曲。

分辨率回退永远不会升级到高于所选尺寸。例如 `2k` 请求可以回退到 `1k`，但绝不会回退到 `4k`、`8k` 或 `16k`。

## 创建材质实例

1. 选中一个贴图资产或模型资产。
2. 选择分辨率。
3. 点击 `Create PBR Material Instance`。

插件下载兼容的 PBR 贴图，导入到 `/Game/AssetHarbor/Materials/<asset>/Textures`，创建或复用 `/Game/AssetHarbor/_Shared/M_AssetHarborSurface_v1`，然后创建 `/Game/AssetHarbor/Materials/<asset>/MI_<asset>`。只有带显式 alpha 或 opacity 贴图的资产才会使用遮罩（masked）母材质变体。

创建完成后，内容浏览器会自动聚焦并选中生成的材质实例；模型导入同理聚焦导入的 Static Mesh，首次 HDRI 导入聚焦生成的 TextureCube。

共享目录中还包含用于颜色、法线、遮罩和线性高度输入的单像素默认贴图。这些默认值保证在导入的贴图覆盖每个参数之前，UE 采样器校验始终正确。

重新导入会在原地更新已有的 `MI_<asset>`。旧版 PolyHavenBrowser 0.2.x 导入的资产（位于 `/Game/PolyHaven`、使用 `M_PolyHaven*` 母材质）不再自动迁移；重新导入一次即可用当前母材质重新生成。

生成的实例支持：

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
- `BaseColorTint` 和 `BaseColorBrightness`
- `NormalStrength`
- `RoughnessMultiplier` 和 `RoughnessBias`
- `MetallicMultiplier`、`AOIntensity` 和 `Specular`
- `EmissiveIntensity` 和 `AnisotropyStrength`
- `DisplacementAmount`

贴图处理规则：

- `BaseColor`: 开启 sRGB，默认颜色压缩。
- `Normal`: 关闭 sRGB，法线贴图压缩，优先使用 `nor_dx` 以匹配 Unreal 约定；`nor_gl` 回退时自动翻转绿色通道。
- `Roughness`、`Metallic`、`AO`、`ARM`: 关闭 sRGB，遮罩压缩。
- `ARM`: 按 R=AO、G=Roughness、B=Metallic 处理。导入 ARM 贴图时，实例的 `UsePackedARM` 置为 1。
- Metallic 默认使用黑色 Masks 贴图且 `MetallicMultiplier=0`；仅当存在 Metallic 或打包 ARM 贴图时，倍率自动设为 1。
- `Displacement`: 关闭 sRGB，灰度压缩 + Linear Grayscale 采样器。通过 `DisplacementAmount` 驱动可选视差，即使存在高度贴图默认也为 0。
- `MaterialMask`: 关闭 sRGB，遮罩压缩。Poly Haven 的通用 `Mask` 贴图保留在此处，不会让表面变透明。
- `Opacity`: 关闭 sRGB，遮罩压缩。只有显式 `alpha` 或 `opacity` 贴图使用遮罩母材质。
- `Emissive`: 开启 sRGB，颜色压缩。glTF 中作者设置的自发光强度会复制到材质实例。
- `Anisotropy`: 关闭 sRGB，线性灰度压缩。

详情描述为只读可选文本，支持标准右键复制菜单。标签是可点击按钮，每次点击创建可移除的搜索标签条，多个标签条共同收窄结果。

## 导入模型

1. 选中一个模型资产。
2. 选择分辨率。
3. 点击 `Import Model + Materials`。

插件下载 FBX、依赖贴图和一个小型 glTF 元数据文件。先导入贴图，根据 Poly Haven 后缀（如 `_diff`、`_nor_dx`、`_rough`、`_arm`、`_emit`、`_disp`）识别贴图用途，然后为每个源材质创建一个材质实例。

FBX 导入被显式配置为合并的 Static Mesh，并禁用嵌入材质/贴图/动画导入，避免受支持的 UE5 Interchange 路径把静态 Poly Haven 道具错误识别为 Skeletal Mesh。导入器仍保留 Skeletal Mesh 槽位分配的回退路径，以兼容自定义导入行为的项目。

glTF 元数据用于选择不透明、遮罩或半透明母材质，并把作者设置的基础色 alpha、透射、IOR、清漆粗糙度、alpha 剔除、自发光强度、金属度系数和双面状态带入实例。玻璃默认金属度为零，使用前向光照折射材质。材质实例按归一化源名称匹配到网格槽位；未匹配的槽位保持原样，不会被分配不相关材质。

模型导入成功后，内容浏览器聚焦导入的 Static Mesh。仅材质和 HDRI 工作流同样聚焦生成的材质实例或 TextureCube。

选中资产的 ID 和分辨率在导入开始时即被捕获。下载期间可以继续浏览面板，不会改变该次导入的缓存目录、分辨率、目标路径或材质名称。

## 注意事项

- 模型导入质量取决于 Unreal 已安装的 FBX/导入器支持以及源资产可用的文件。
- `.blend` 文件有意不导入，因为 Unreal 无法原生导入 Blender 文件。
- 大型 8k/16k 资产可能消耗大量时间和磁盘空间。
- 下载使用字节进度、90 秒无活动超时，以及 manifest 大小/MD5 校验。无效的缓存文件会被丢弃并重新下载。
- 缓存可以安全删除；已导入的 UE 资产保留在 Content 中。
