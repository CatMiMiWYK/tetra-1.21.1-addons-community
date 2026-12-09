# 通用卷轴（Universal Scroll）附属 Mod — 规格说明

工作目录：`D:\mod移植\2026-11-13\addons\universalscroll`
源码依据：tetra 1.21.1 为第三方授权受限内容，仅作编译依赖，不随本仓库分发。
目标版本：Minecraft 1.21.1 / NeoForge 21.1.266 / Tetra 7.0.0

## 1. 机制确认（已逐条对照源码，非推测）

### 1.1 卷轴物品与数据载体
- `ScrollItem extends BlockItem implements InitializableItem`，注册名 `scroll_rolled`（`blocks/scroll/ScrollItem.java`）。
- 数据载体是 DataComponent：`ScrollData` 由 `ScrollData.MAP_CODEC/CODEC/STREAM_CODEC` 序列化，存放于 `TetraRegistries.scrollData`（`ScrollData.java#L83-L88`、`TetraRegistries.java#L184、L492`），读写走 `ScrollData.read/write`，不使用物品旧 NBT。
- `ScrollData` 字段：`key / details / intricate / material / ribbon / glyphs / schematics / effects`（`ScrollData.java#L30-L49`）。
- 物品贴图：`assets/tetra/models/item/scroll_rolled.json`（parent `minecraft:item/generated`，`layer0=tetra:item/scroll`、`layer1=tetra:item/scroll_binding`），可直接作为本附属物品的模型父级，无需新贴图。
- `ScrollRenderer` 是**已放置卷轴方块**的 `BlockEntityRenderer`（`ScrollRenderer.java#L36`），与物品“使用”逻辑无关。

### 1.2 卷轴“使用”的真实调用链（关键结论）
- `ScrollItem#use`（`ScrollItem.java#L248-L255`）：仅当 `details != null` 时在**客户端**打开纯文本 `ScrollScreen`，不触发任何 schematic。
- `ScrollItem#useOn`（`ScrollItem.java#L257-L288`）：把卷轴放成方块；若点击面下方是 `AbstractWorkbenchBlock`，`getPlacementState`（#L290-L307）会选择 `OpenScrollBlock`。
- `ScrollBlock implements ISchematicProviderBlock`（`ScrollBlock.java#L37`），`getSchematics` 读取 `ScrollTile#getSchematics`（`ScrollTile.java#L50-L57`，按 `isIntricate` 过滤）。
- `AbstractWorkbenchBlock#getSchematics`（#L157-L170）扫描工作台周围 `(-2,0,-2)~(+2,4,+2)`，收集所有 `ISchematicProviderBlock` 的 schematic，作为 `WorkbenchTile#getUnlockedSchematics()`。
- `GuiSlotDetail#updateSchematicList`（#L174-L181）用 `getUnlockedSchematics()` 构造 `CraftingContext`，再 `SchematicRegistry.getSchematics(context)` 生成工作台图纸列表。

**结论：原版卷轴不具备“直接应用某 schematic”的能力；它的真实作用是“放在工作台旁，使该 schematic 出现在工作台对应槽位的图纸列表里”。真正的应用发生在工作台：`WorkbenchTile#craft`（#L359-L427）。**

### 1.3 schematic 注册表与枚举
- `DataManager.schematicData = new SchematicStore(gson, "tetra", "schematics", this)`（`DataManager.java#L173`）。
- mutil `DataStore#prepare` 只加载 namespace 为 `tetra` 的资源（`mutil/.../DataStore.java#L59-L66`）；`SchematicStore#processData` 把 `definition.key` 设为路径（`SchematicStore.java#L40-L43`）。
  → 所有本体与附属图纸都必须位于 `data/tetra/schematics/**.json`，键为 `tetra:<path>`。
- 枚举 API（全部为 public static，可直接调用）：
  - `SchematicRegistry.getAllSchematics()`（#L49-L51）
  - `SchematicRegistry.getSchematic(ResourceLocation)` / `getSchematic(String)`（#L41-L47）
  - `UpgradeSchematic#getName/getDescription/getSources/getType/getRarity/getGlyph/isRelevant/isApplicableForSlot/matchesRequirements/isHoning`（`UpgradeSchematic.java#L17-L170`）
  - 图标：`GlyphData.textureLocation/textureX/textureY/tint`（`GlyphData.java#L20-L33`），默认 `tetra:textures/gui/glyphs.png`，16×16 单元（`GuiSchematicListItem.java#L39-L60`）。
- `ConfigSchematic#getKey` 返回**路径**（#L79-L81），`SchematicRegistry.getSchematic(String)` 自动补 `tetra:` 命名空间（#L45-L47），因此 `WorkbenchPacketUpdate`（#L60-L74）与 `WorkbenchTile#loadAdditional`（#L496-L497）的字符串键回读对所有图纸成立。

### 1.4 打开工作台图纸的可行路径（本附属采用）
- `WorkbenchTile#setCurrentSchematic(schematic, slot)`（#L280-L287）在服务端设置当前图纸并同步方块实体。
- `WorkbenchTile implements MenuProvider`（#L56），`createMenu`（#L574-L576）返回 `WorkbenchContainer`；Tetra 已为它注册 GUI（`ClientSetup.java#L116-L118`）。
- 因此服务端校验后可 `player.openMenu(tile)`，客户端直接进入工作台界面，并已停留在所选图纸的详情/应用页（`GuiSlotDetail#onTileEntityChange`，`GuiSlotDetail.java#L125-L158`）。

## 2. 可行性结论（明确边界）

### 2.1 可做到
1. 一个物品列出**当前已加载的全部** Tetra schematic（本体 + 所有附属，含搜索、图标、名称、类型/来源分类）。
2. 选中后：若玩家对工作台使用本物品，且工作台内有目标物品，则直接打开该工作台 GUI 并预选该图纸，后续材料/工具/合成流程与“卷轴解锁后在工作台选中图纸”完全一致（同一 `WorkbenchTile#craft`）。
3. 图纸兼容性判定复用原版：`isRelevant` + `isApplicableForSlot` + `matchesRequirements(CraftingContext)`。

### 2.2 不可做到（不近似冒充）
1. 单靠物品**直接应用** schematic：应用必须要有工作台方块、槽位 0 的目标物品、材料槽材料、以及工具/经验等条件；原版卷轴同样做不到。
2. `matchesRequirements` 不满足（如需要特定解锁/携带材料/进阶条件）的图纸无法进入应用页——原版工作台列表也不会显示它们，本附属同样拒绝并给出原因。
3. 目标物品为空、或目标物品没有该图纸可用槽位时，只能“列出但不能进入”，与原版 `getSchematics(context)` 过滤一致。
4. 因此产品定位是：**“把你带到对应图纸”——在工作台处一步直达所选图纸的应用界面**，不是“凭空合成”。

## 3. 实现设计

### 3.1 标识
- modid：`universalscroll`（`addons/` 与实例 mods 中均无同名，避免冲突）
- 包名：`ovo.yiran.universalscroll`
- 物品注册名：`universalscroll:universal_scroll`
- 架构：复用 `geotetraarmor` 的 NeoForge ModDev 离线脚手架与 `libs/tetra|mutil` 编译依赖。

### 3.2 物品 `UniversalScrollItem`（非 BlockItem）
- 模型：`assets/universalscroll/models/item/universal_scroll.json`，parent `tetra:item/scroll_rolled`。
- 使用行为：
  - `use(...)`：客户端打开选择界面（`workbenchPos = null`，仅浏览；点击时提示“需对工作台使用”）。
  - `useOn(...)`：若 `context.getLevel().getBlockState(pos).getBlock() instanceof AbstractWorkbenchBlock` 且非潜行，客户端打开选择界面并带上 `pos`；否则退化为浏览。
  - 不消耗物品（可重复使用）。
- DataComponent（1.21.1 规范）：
  - `DeferredRegister<DataComponentType<?>>` 注册 `universalscroll:selected_schematic`（`ResourceLocation`，`persistent(ResourceLocation.CODEC)` + `networkSynchronized(ResourceLocation.STREAM_CODEC)`）。
  - 服务端成功选中后写入手持物品；tooltip 显示“上次选择：<键>”。

### 3.3 选择界面 `SchematicSelectionScreen`（客户端）
- 数据源：`SchematicRegistry.getAllSchematics()`，按 来源(`getSources`) → 类型(`getType`) → 名称 排序。
- 每行：16×16 图标（`getGlyph()` 的 `textureLocation/textureX/textureY`，`GuiGraphics#blit`）、名称（按 `getRarity().tint` 着色）、右侧灰色 `key` 与来源/类型。
- 顶部 `EditBox` 搜索（匹配名称/key/来源，忽略大小写）；鼠标滚轮滚动；仅渲染可见行。
- 悬停 tooltip：名称、key、来源、类型、`getDescription(ItemStack.EMPTY)`、`getRequirementDescription()`（若存在）。
- 点击：有 `workbenchPos` → 发送 `SelectSchematicPayload(pos, schematicRL)` 并关闭；无 → 本地提示“请对着工作台使用”。

### 3.4 网络与服务端校验
- `SelectSchematicPayload(BlockPos, ResourceLocation)`：`CustomPacketPayload` + `StreamCodec`，在 `RegisterPayloadHandlersEvent` 中 `playToServer` 注册。
- 服务端处理：
  1. 方块实体必须是 `WorkbenchTile`；玩家距离 ≤ 6 格。
  2. `SchematicRegistry.getSchematic(rl)` 必须存在。
  3. `tile.getTargetItemStack()` 非空且为 `IModularItem`。
  4. 在 `getMajorModuleKeys + getMinorModuleKeys` 中找第一个满足 `isRelevant(target)` 且 `isApplicableForSlot(slot, target)` 的槽位。
  5. `new CraftingContext(level,pos,blockState,player,target,slot,unlocks)` 下 `matchesRequirements` 为真。
     - `unlocks` = 工作台自身 `getUnlockedSchematics()` ∪ 已加载 schematic 原始 JSON 中所有 `"type": "tetra:locked"` 的 key。
       依据：卷轴解锁的真实实现就是把这些 key 放入 `CraftingContext.unlocks`（`LockedRequirement.java#L19`），
       通用卷轴语义上等价于“已获得全部卷轴”，但仍严格保留 `module/improvement/materialReveal` 等真实条件。
  6. `tile.setCurrentSchematic(schematic, slot)`；写 DataComponent；`player.openMenu(tile, pos)`。
     - 必须使用带 `pos` 的重载：`WorkbenchContainer` 的客户端工厂（`TetraRegistries.java#L428-L429`）会从额外数据读取 BlockPos，
       原版 `AbstractWorkbenchBlock.java#L47` 同样调用 `player.openMenu(te, pos)`。
  7. 任一步失败：`player.displayClientMessage` 给出具体原因（无工作台/无目标物品/无可用槽位/条件不满足/图纸不存在），不改动工作台。

### 3.5 资源与元数据
- `META-INF/neoforge.mods.toml`：`modId=universalscroll`；依赖 `neoforge [21.1.0,)`、`minecraft [1.21.1,1.22)`、`tetra [7.0.0,)`；**本实现不使用 mixin，因此不写 `[[mixins]]`**（规则要求是“若使用 mixin 必须写入”，此处无 mixin）。
- 语言文件：`zh_cn.json` / `en_us.json`（物品名、tooltip、界面标题、搜索提示、失败提示）。
- 创造模式标签：加入 `tetra:default`（与 `geotetraarmor` 相同做法）。

### 3.6 构建与交付
- `build.gradle` 复用 geotetraarmor 脚手架：`net.neoforged.moddev 2.0.141`、工具链 21、`mavenLocal()`、禁用 `neoFormRuntimeExternalTools` 传递依赖、`libs/tetra-1.21.1-7.0.0.jar` + `libs/mutil-1.21.1-7.0.0.jar`。
- 离线构建：`.\gradlew.bat -p D:\mod移植\2026-11-13\addons\universalscroll build --offline --console=plain`。
- 产物交付到 `D:\mod移植\2026-11-13\deploy-mods`（实例 mods 目录只读，不直接写入）。

## 4. 验收标准
1. `build` 成功，jar 内含：主类、物品类、payload 类、客户端 Screen、模型 JSON、两份语言文件、`neoforge.mods.toml`。
2. jar 内**不得**包含 `se/mickelus/tetra/**` 或 `se/mickelus/mutil/**` 的 class（编译依赖不得打包）。
3. `neoforge.mods.toml` 的 modId/版本/依赖正确；版本号不带 `1.21.1-` 前缀（FML Maven 比较规则）。
4. 输出 jar 路径、字节大小、class 数量、资源数量；说明放入 mods 的注意事项（需 tetra 7.0.0、仅客户端/服务端均需安装、选择界面为客户端功能）。

## 5. 已知限制（写进交付说明）
- 图纸数量取决于当前加载的包（本体 389 个 + 各附属，如 art_of_forging 176、geotetraarmor 35 等），界面动态枚举，不做硬编码。
- 需要工作台与目标物品才能“进入图纸”；不在工作台处使用时只能浏览。
- 不提供“无需材料直接合成”，这是 Tetra 机制限制，不是实现取舍。

## 6. 2026-11-14 增补：异次元口袋图标 + 百宝卷轴

### 6.1 物品图标
- `assets/universalscroll/textures/item/universal_scroll.png` 改为 16×16「哆啦A梦异次元口袋」：深蓝描边、哆啦A梦蓝底、白色口袋、深色袋口。

### 6.2 新增方块与物品
| 项 | 注册 id |
|---|---|
| 方块 | `universalscroll:omni_scroll` |
| 物品（BlockItem） | `universalscroll:omni_scroll`（百宝卷轴 / Treasure Scroll） |

- 方块 `OmniScrollBlock implements ISchematicProviderBlock, ICraftingEffectProviderBlock`：
  - `canUnlockSchematics / canUnlockCraftingEffects` 恒为 true；
  - `getSchematics` 返回“全部卷轴解锁键”，收集方式：
    1. 遍历 `DataManager.instance.schematicData` 中所有图纸定义的 `requirement`，递归取 `tetra:locked` 的 `key`
       （And/Or 组合条件的 children 字段为包私有、Tetra 未提供读取接口，此处用反射遍历；反射失败仅跳过该分支）；
    2. 并入全部图纸键 `tetra:<UpgradeSchematic#getKey()>` 作为兜底。
    说明：卷轴 `schematics` 字段里的键（如 `tetra:warforge/axe`）不一定登记为图纸，所以不能只返回图纸键。
    结果按数据包重载监听（`schematicData.onReload`）清空缓存。
  - `getCraftingEffects` 返回 `DataManager.instance.craftingEffectData` 的全部键。
- 依据：`AbstractWorkbenchBlock#getSchematics/getCraftingEffects` 扫描工作台周围 `(-2,0,-2)~(2,4,2)` 内的 provider 方块，把返回值并入工作台的 `unlocks`；工作台 GUI 仍用 `SchematicRegistry.getSchematics(CraftingContext)` 做 `isRelevant / isApplicableForSlot / matchesRequirements` 过滤。
- 放置行为：无 BlockEntity 的静态方块，碰撞/选取形状 `[2,0,5]~[14,3,11]`；`data/universalscroll/loot_table/blocks/omni_scroll.json` 掉落自身。

### 6.3 豁免范围（重要）
- 只豁免“卷轴解锁类”条件：即 `LockedRequirement#test` 对 `context.unlocks` 的包含判断。等价于“玩家已持有全部卷轴”，且只对 `tetra:locked` 这一种条件类型生效。
- 不修改 `matchesRequirements`，不修改 tetra/mutil 本体。以下条件全部保留、照常校验：模块/槽位存在、材料与材料揭示、工具能力与等级、经验等级、工作台范围等。
- 边界：解锁键集合来自“已加载图纸里所有 `tetra:locked` 引用的 key + 全部图纸键”。若某条件引用了既非图纸键、也没有被任何图纸定义引用的自定义键（例如只写在卷轴数据/战利品表里的孤立标记），本方块不会凭空提供该键——这是“只豁免卷轴解锁”的精确范围。

### 6.4 鎏金外观实现
- 物品：`Item.Properties#component(DataComponents.ENCHANTMENT_GLINT_OVERRIDE, true)`，强制附魔光效。
- 方块：`textures/block/omni_scroll.png` 为 8 帧 16×128 动画纹理（`omni_scroll.png.mcmeta`，`frametime=3`），金色底 + 移动虹彩高光；束带用静态 `omni_scroll_band.png`。
- 模型：`models/block/omni_scroll.json`（卷轴主体 + 束带两个 cuboid）；`models/item/omni_scroll.json` 为鎏金卷轴物品图标。

### 6.5 功能降级
1. 仍需工作台与目标物品才能实际应用图纸，本方块只负责“提供图纸”，不代替 `WorkbenchTile#craft`。
2. 只在工作台周围 5×5×5 范围内生效（与原版卷轴一致），不是全图/全局解锁。
3. 不消耗、不消失；破坏后按 loot table 掉落自身。

## 7. 天幕片源扩展与三套服务端活动（2026-11-15）

### 7.1 视频源的现实边界（先明确做不到什么）
- JDK 与 Minecraft 1.21.1 都没有 H.264/HEVC 解码器，所以“客户端直接拉一个 mp4/直播 URL 实时解码”在本工程内无法实现，本附属不提供、也不假装提供。
- 采用的播放载体仍是 TSS2 帧包：`int magic("TSS2") / width / height / frameCount / fps / (frameCount+1) 个绝对偏移 / JPEG 帧`，小端，和历史 `frames.bin` 完全一致，旧文件可直接当外部片源使用。
- 两条真正可跑的路线：
  1. **帧包路线（默认）**：片源为 `config/universalscroll/skyscreen/*.tss2`，文件名即片源 id；也可在客户端配置 `remote_sources` 里填 TSS2 直链，预览态选中时异步下载进 `cache/` 并缓存，演出期间零流量。
  2. **ffmpeg 路线（可选）**：客户端命令 `/skyscreen convert <名称> <本地文件|http(s) URL>` 调本机 ffmpeg 一次性转码（固定 960×510、fps=12、MJPEG，保持比例、黑边填充），Java 侧自行封成 TSS2 写入配置目录。做了“一次性离线转码”而不是边解码边播放：避免逐帧进程 I/O 抖动，产物可复用、可分发，播放端只保留一条解码路径。
- 本机实测环境没有安装 ffmpeg，因此 ffmpeg 路线只做了代码路径与失败回退（启动失败/非零退出码/超时都会给出明确提示，不产生半个坏包），转码结果未在本机实测。

### 7.2 客户端片源层（新增/改写）
| 文件 | 作用 |
|---|---|
| `client/SkyPack.java` | TSS2 解析与校验（分辨率必须 960×510、帧率 1..60、偏移单调且在文件内、末偏移等于文件长度）；内置片源读进堆，外部片源只留偏移表 + `FileChannel` 逐帧读 |
| `client/SkyClips.java` | 片源注册表：扫描配置目录与 cache、合并 `remote_sources`、异步加载与下载（上限、超时、失败原因）、`ids()/status()/describe()` |
| `client/SkyScreenVideo.java` | 每个片源一张 `DynamicTexture` + 一个 `ParticleRenderType` 批次，后台线程按播放头预取 6 帧、缓存 10 帧，主线程只做像素上传 |
| `client/SkyScreenShow.java` | 每场演出绑定片源 id 与帧率，按片源时长驱动解码；缺片源时回退内置片源并给玩家提示 |
| `client/SkyCellParticle.java` | 渲染类型改为按片源取（`SkyScreenShow.clipOf(showId)`），首帧未就绪时不画 |
| `client/SkyConverter.java` | ffmpeg 一次性转码 + 封包（`.part` 写完再原子改名） |
| `client/SkyCommand.java` | 客户端命令 `/skyscreen sources|reload|convert|status` |
| `client/ClientConfig.java` | `video_dir / remote_sources / ffmpeg_path / max_download_mb / max_pack_mb / convert_timeout_seconds` |

- 为什么外部片源不整体读进堆、也不用 mmap：mmap 在 Windows 上会把文件锁住，玩家就没法在游戏运行时替换片源；逐帧 `FileChannel` 读 56 KB 的开销在 12 fps 下可以忽略。
- 为什么每个片源单独一个渲染批次：粒子引擎按 `ParticleRenderType` 分批并绑定纹理，想同时播两部不同片子就必须落在不同批次；回收按最近使用时间 + 同时最多 4 张纹理。

### 7.3 网络与校验
- `SkyScreenPayload` 增加 `videoId`、`durationTicks`（服务端 → 客户端：哪部片子 + 摆在哪 + 多长）。
- `SkyScreenAdjustPayload` 增加 `videoId`、`durationTicks`（客户端 → 服务端：预览里确认的最终几何与片源）。
- 服务端校验：片源 id 必须匹配 `[a-z0-9_.-]{1,48}`，否则回退 `builtin`；时长夹在 100..36000 tick（5 秒~30 分钟）；幕布中心与玩家眼睛距离必须在 `MIN_DISTANCE-1`..`MAX_DISTANCE+20` 之间；两根轴必须非退化并归一化。
- 时长由选片方提供（它知道片源里有多少帧），服务端只做夹紧，避免两端各算一遍导致散场时间不同步。

### 7.4 露天影院之夜（`logic/CinemaEvent` + `logic/CinemaCommand` + `item/CinemaTicketItem`）
- 状态机 `IDLE → VOTING → PLAYING → IDLE`，**每秒**检查一次；投票是 `Map<UUID, 片源id>`，可改票，开演那一刻统计一次；平票按片单顺序取靠前的。
- 命令：`/cinema vote <序号或片源id>`、`/cinema status`、`/cinema start [秒]`（权限 2）、`/cinema stop`（权限 2）。
- 开演复用 `SkyScreenTrigger.broadcast`：幕布中心、朝向、尺寸全部来自服务端配置，观众朝向 `facing_yaw`，法线朝观众，右轴 = 上 × 法线（保证不镜像）。
- 散场：在幕布半径 `audience_radius` 内的玩家各得一张 `universalscroll:cinema_ticket`（背包满则掉落）。
- 服务端配置 `universalscroll-server.toml`：`cinema.enabled / auto_start / auto_time / vote_seconds / films / dimension / x / y / z / facing_yaw / scale / audience_radius / souvenir`。
- `films` 条目格式为 `片源id:时长秒`，因为服务端拿不到客户端片源包，无法自行得知片长。

### 7.5 午夜彩蛋（`logic/MidnightEgg`）
- 判定：世界时间落在 `[18000, 18020)`（每秒检查一次），同一世界每个游戏日只判定一次；同一世界内 `alone_radius` 格内没有第二名玩家；每名玩家还有独立的现实时间冷却 `cooldown_minutes`。
- 表现：给本人挂 `universalscroll:vertigo`（时长 `duration_ticks`），并**只向本人**发送标题/副标题/时间轴与一条 `ClientboundSoundPacket`。没有调用任何会广播的 API，旁边的玩家既看不到也听不到。

### 7.6 鸭鸭军团（`logic/DuckLegion`）
- 每 4 tick 跨维度统计所有玩家头盔槽是否为 `universalscroll:duck_headwear`；达到 `threshold` 且距上次触发超过 `cooldown_seconds` 才触发。
- “合唱版”：不是另一段录音，而是把同一句 `SAKURA_VOICE` 按三个声部（0.86 / 1.0 / 1.26）错开 0/4/8 tick，各自在该玩家头顶播放，并给每个人发音符粒子。声源分散在各人位置，听感是轮唱而不是一个人叠三层。
- 全服播报“鸭鸭军团集结完毕（n 只）：名单”。

### 7.7 已知限制
1. 服务端与客户端都拿不到对方的片源列表：多人时若某客户端缺少服务端片单里的片源，会回退内置片源并在动作栏提示，位置/时长不变，只是内容不同。
2. `/skyscreen convert` 在“命令所在端”执行：单人游戏就是本机；专用服务端上转出的片源需要人工分发到各客户端。
3. 外部片源质量取决于转码参数：固定 960×510 / 12 fps / MJPEG `-q:v 4`，默认上限 30 分钟、21600 帧、单包 400 MB。低于 12 fps 的源会被重复帧，高于 12 fps 的源会被丢帧，没有音轨（天幕历史上就只有画面）。



