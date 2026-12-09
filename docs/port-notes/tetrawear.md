# tetrawear 1.20.1 Forge → 1.21.1 NeoForge 移植说明

## 基本信息
- 原包：`tetrawear-1.20.1-1.0.0.jar`，modid `tetrawear`（srg 命名，CFR 反编译后经 MapSrg 全部映射为 mojmap，0 srg 残留）。
- 目标：Minecraft **1.21.1** + **NeoForge 21.1.x**（参考 21.1.238），依赖 **tetra 7.0.0** 与 **mutil 7.0.0**。
- 工程目录：`D:\mod移植\2026-11-13\addons\tetrawear`（脚手架沿用 tetracompat/tetra_view 等已移植附属的结构）。
- 最终产物：`outputs\tetrawear-1.21-1.21.1-1.0.0.jar`。
- 构建命令：`gradlew -p <工程> build --offline`（`JAVA_HOME=C:\Program Files\Java\jdk-21.0.12`）。
- 依赖引用方式：tetra / mutil 以 `compileOnly files(...)` 原地引用 `D:\mod移植\2026-11-13\addons\tetracompat\libs` 下的 jar；`createMinecraftArtifacts` 保持启用。

## 完整性核对
- 源码 **102 个文件 → jar 内 117 个 class**（差值为内部/匿名类），逐一比对 0 遗漏。
- 数据 **576** 项、资源 **471** 项全部保留，未裁剪任何玩法、内容或数据。
- **7 个 Mixin** 全部保留，目标方法已用 1.21.1 实际字节码核对存在：
  - `Entity.makeStuckInBlock`、`LivingEntity.canFreeze`、`Player.interactOn`、`PowderSnowBlock.canEntityWalkOnPowderSnow`、`ServerPlayerGameMode.useItem/useItemOn`、`MultiPlayerGameMode.useItem/useItemOn`、`ArmorStandRenderer`（已移入 client mixins 列表，避免专服加载）。

## 主要 API 映射（1.20.1 → 1.21.1）
- 注册：`RegistryObject` → `DeferredHolder`；`DeferredRegister.create(BuiltInRegistries.ITEM/BLOCK, id)`，属性/药水用 `Registries.ATTRIBUTE/MOB_EFFECT`。
- `AttributeModifier` 变为 record：`new AttributeModifier(ResourceLocation, double, Operation)`；操作枚举为 `ADD_VALUE / ADD_MULTIPLIED_BASE / ADD_MULTIPLIED_TOTAL`；`AttributeInstance` 用 `ResourceLocation` 作 key（`addTransientModifier` / `removeModifier(ResourceLocation)`）。
- `MobEffect.addAttributeModifier(Holder<Attribute>, ResourceLocation, double, Operation)`：第二个参数由字符串 UUID 改为 `ResourceLocation`。
- `ItemStack` NBT：改用 `se.mickelus.tetra.util.ItemStackTagHelper`（getTag/getOrCreateTag/mutate/getTagElement/removeTagKey/setTag），适配组件化。
- Capability 体系已移除：温度系统由 `Capability/LazyOptional/AttachCapabilitiesEvent` 改为静态 `WeakHashMap<Player, PlayerTemperature>`，在两端 tick 中维护。
- GUI 覆盖层：`RegisterGuiOverlaysEvent/IGuiOverlay` → `RegisterGuiLayersEvent.registerBelowAll(ResourceLocation, LayeredDraw.Layer)`，`Layer.render(GuiGraphics, DeltaTracker)`。
- 事件：`LivingAttackEvent` → `LivingIncomingDamageEvent`；`PlayerTickEvent.Post.getEntity()`；客户端 tick 事件包为 `net.neoforged.neoforge.client.event.ClientTickEvent`。
- 条件序列化：`NeoForgeRegistries.Keys.CONDITION_CODECS`（旧 `CONDITION_SERIALIZERS` 已不存在）；`ICondition` 提供 `codec()` 返回 `MapCodec`，无 `IConditionSerializer`。
- 网络：`PacketHandler(id,"main","1")` + `registerPacket` + 在 `RegisterPayloadHandlersEvent` 上 `packetHandler.register(event)`；每个 `AbstractPacket` 需 `CustomPacketPayload.Type TYPE` + `type()`。
- 装备：`ArmorMaterial` → `Holder<ArmorMaterial>`；饰纹走 `DataComponents.TRIM`；染色走 `DataComponents.DYED_COLOR`；`ToolAction` → `ItemAbility`、`ToolActions` → `ItemAbilities`。
- 亡灵判定：`MobType`/`getMobType()` 已移除 → `entity.getType().is(EntityTypeTags.UNDEAD)`。
- `ResourceLocation` 构造：`new ResourceLocation(ns, path)` → `ResourceLocation.fromNamespaceAndPath(ns, path)`。
- `ModularRenderLayer` 初始化从主类静态 `@OnlyIn` 方法移至 `ClientSetup` 的客户端 MOD 总线 `EntityRenderersEvent.AddLayers` 监听，避免专服加载客户端类。

## 资源 / 数据迁移
- 目录单复数：`loot_table`（单数）、`tags/block`、`tags/item`、`tags/entity_type`。
- 战利品条目：`"name"` → `"value"`（1.21 loot entry schema）。
- 条件类型：`forge:not` → `neoforge:not`。
- 模型层 `draw_N` → `filtered_grid_texture` + `filter`；移除旧 `static` 修饰标志，按 1.21.1 语义保留效果。
- tetra 自定义数据里的 `forge:` 前缀属性（如 `forge:reach_distance`）保持不变——与 tetra 7.0.0 自身发布的数据一致，由 tetra 解析层处理，避免与参考工程行为分叉。

## 约束遵守
- 未修改 PCL 实例目录、整合包 KubeJS 或标签文件；所有改动仅限 `D:\mod移植\2026-11-13\addons\tetrawear` 与输出目录。
- 未启动游戏。
- 未使用 Remove-Item / Copy-Item / Move-Item；产物通过 .NET `File.Copy` 落到 outputs。

## 已知状态
- `compileJava` 与 `build` 均 BUILD SUCCESSFUL（仅 14 个过时/未检查警告，0 错误）。
- 受约束未做游戏内实机验证；建议首次加载时关注日志中是否有 Mixin 应用失败或数据解析报错，以便在真机环境微调。
- 运行时必须同版本加载 tetra 7.0.0 与 mutil 7.0.0。

---

# tetra_insight 0.1.6 1.20.1 Forge → 1.21.1 NeoForge 移植说明

## 基本信息
- 原包：`D:\PCL 正式版 2.13.0.1\.minecraft\versions\Create-Delight-Remake\mods\tetra_insight-0.1.6.jar`（modid `tetra_insight`，srg 命名，经 CFR/Vineflower 反编译后用 MapSrg 全部映射为 mojmap，0 srg 残留）。
- 目标：Minecraft **1.21.1** + **NeoForge 21.1.x**（21.1.238），依赖 **tetra 7.0.0**、**mutil 7.0.0**，联动项 **ExtraHoloPage**（软依赖）。
- 工程目录：`D:\mod移植\2026-11-21\traveloptics-port\work\tetra_insight-project`（按本批次产出约束统一放在 traveloptics-port/work）。
- 反编译/映射中间产物：`work\tetra_insight-decompiled`（原始）、`work\tetra_insight-mapped`（mojmap）、`work\tetra121-reference`（tetra 1.21.1 参考源码）。
- 最终产物：`outputs\tetra_insight-1.21-1.21.1-0.1.6.jar`（427,580 B，SHA256 `D874C851DC616E2C76CCD271A87B15137FB675108491A07F249AA42862D5B2B4`）。
- 构建命令：`extraholopage\gradlew.bat -p work\tetra_insight-project build --offline`。
- 依赖引用：tetra / mutil 以 `compileOnly files(...)` 原地引用 `addons\tetracompat\libs`，未复制。

## 完整性核对
- 源码 **176 个 .java** 全量迁移，产物 jar 内 **212 个 class**（差值均为内部/匿名类），未裁剪任何类。
- **55 个 Mixin** 全部保留，并写入 `tetra_insight.mixins.json` 的 `client` 列表；同时在 `META-INF/neoforge.mods.toml` 中以 `[[mixins]] config="tetra_insight.mixins.json"` 声明（NeoForge 1.21 必需）。
- 资源：`assets/tetra_insight/lang/en_us.json`、`zh_cn.json`、`icon.png` 全部保留；无数据包内容（原包即纯客户端增强）。
- ExtraHoloPage 两个 Mixin 保持 `@Pseudo` + `require = 0`，未安装该模组时静默跳过。

## 主要 API 映射（1.20.1 → 1.21.1）
- 入口：`DistExecutor` + `FMLJavaModLoadingContext` → `@Mod(value = MOD_ID, dist = Dist.CLIENT)` + 构造注入 `IEventBus`。
- 事件：`MinecraftForge.EVENT_BUS` → `NeoForge.EVENT_BUS`；`net.minecraftforge.*` → `net.neoforged.neoforge.*`；`TickEvent.ClientTickEvent(Phase.END)` → `ClientTickEvent.Post`；`ScreenEvent.KeyPressed.Pre`、`ItemTooltipEvent`、`RegisterClientCommandsEvent`、`RegisterClientReloadListenersEvent`、`RegisterKeyMappingsEvent` 包路径更新。
- `ToolAction` → `ItemAbility`（1.21.1 NeoForge 工具能力体系改名）。
- 注册表：`ForgeRegistries.*` → `BuiltInRegistries.ATTRIBUTE/ITEM`，`getValue` → `get`，`tags().getTag(...)` → `getTagOrEmpty(...)` 并取 `Holder#value()`；`getValues()` → `stream()`。
- 附魔：1.21 附魔为数据驱动注册表，`BuiltInRegistries.ENCHANTMENT.getValue(id)` → `level.registryAccess().registryOrThrow(Registries.ENCHANTMENT).get(id)`；名称改用 `Enchantment#description()`。
- 物品 NBT：`ItemStack#getTag/hasTag` 已移除，缓存键/比较统一改为 `getComponents()` 与 `DataComponents.CUSTOM_DATA`；`isSameItemSameTags` → `isSameItemSameComponents`；预览 id 清理改用 `CustomData#copyTag` + `set(DataComponents.CUSTOM_DATA, ...)`。
- 判定器：`net.minecraft.advancements.critereon.ItemPredicate` → tetra 7.0.0 的 `se.mickelus.tetra.data.predicate.TetraItemPredicate`。
- `AttributeModifier` record：`getAmount()/getOperation()` → `amount()/operation()`；`Attributes.ATTACK_DAMAGE` 为 `Holder<Attribute>`，取 `value()` 后再取描述键。
- 类移动：`ToggleableSlot` 由 mutil 迁到 `se.mickelus.tetra.blocks.forged.container.ToggleableSlot`。
- Mixin 类中指向目标类型的 `(X) this` 改为 `(X)(Object) this`（反编译丢失了原有的桥接转换），不改运行时语义。

## Mixin 静态核对
- 对 tetra 7.0.0 源码逐项核对 `@Shadow` 字段/方法、`@Accessor/@Invoker`、`@Inject` 目标方法名与参数个数，全部存在且匹配（两处构造注入仅接收 `CallbackInfo`，属合法省略参数）。
- `@Redirect/@ModifyArg` 目标已对照 1.21.1 字节码语义确认：
  - `ConfigSchematic#getPreviews` 的 `Stream.filter` ordinal 1（去重谓词）；
  - `HoloImprovementGui#updateVariants` 内 `new HoloImprovementVariantGui(...)` 九参构造；
  - `StatSorters.derivedSorters/staticSorters` 字段读取；
  - `SchematicRegistry#getPreviewSchematics(CraftingContext, boolean)`；
  - `HoloImprovementButton#updateCount(int)`。

## 回调类型修复（首轮实机崩溃后）
- 崩溃：`InvalidInjectionException ... VerticalTabGroupGuiMixin -> @Inject::tetraInsight$ignoreUnavailablePersistentShortcut(char, CallbackInfo)V ! CallbackInfoReturnable is required!`
- 根因：`VerticalTabGroupGui#keyTyped(char)` 在 tetra 7.0.0 返回 `boolean`（1.20.1 为 void），回调必须为 `CallbackInfoReturnable<Boolean>`，取消时需 `cir.setReturnValue(...)` 而非 `ci.cancel()`。
- 修复：`VerticalTabGroupGuiMixin` 改为 `CallbackInfoReturnable<Boolean>`，命中快捷键时 `cir.setReturnValue(true)`（按目标语义表示按键已消费），未命中不干预原逻辑。
- 全量复核：对 55 个 Mixin（tetra/mutil/Minecraft 目标 53 个 + ExtraHoloPage 2 个）的全部 75 个 `@Inject`、5 个 `@Redirect`、1 个 `@ModifyArg`、1 个 `@ModifyVariable` 逐一比对目标返回类型与回调/处理器类型：
  - 非 void 目标一律为 `CallbackInfoReturnable<T>`（如 `keyTyped → boolean`、`getTooltipLines → List<Component>`、`expandMaterialImprovement → Stream<ImprovementData>` 等）；
  - void 目标一律为 `CallbackInfo`（含全部构造注入）；
  - `@Redirect` 处理器返回类型与 `NEW/INVOKE/FIELD` 目标类型一致；`@ModifyArg` 与 `@ModifyVariable` 处理器返回类型与目标参数/变量一致。
  - 复核结果：除 `keyTyped` 外无其他回调类型不匹配。

## 约束遵守与未验证项
- 未启动游戏、未修改 PCL 实例、未使用 Remove-Item / Copy-Item / Move-Item；产物由 Gradle `jar.destinationDirectory` 直接写入 outputs。
- 按要求未做实机验证：本次仅完成编译期与静态注入点核对，加载期 Mixin 应用结果需首次进游戏时查看 `latest.log` 确认。
- 运行时必须同版本加载 tetra 7.0.0 与 mutil 7.0.0；ExtraHoloPage 为可选联动。

## 显示问题根因与修复（2026-11-28）

### 证据核对（1.21.1 实例 latest.log + 玩家 5 张截图）
- 加载正常：10:43:54 扫描到 `tetra_insight-1.21-1.21.1-0.1.6.jar`，mod 列表含 `Tetra Insight 1.21.1-0.1.6`；全日志无 MixinApplyError / InvalidInjectionException。
- mixin 实际生效：10:51:05 全息球打开时输出 `Enabled collapsible holo material groups ... entries=31, items=31, visible=7`，证明 HoloGui、HoloSchematicGui、ExtraHoloPage 材料组等 mixin 已 apply（`defaultRequire=1`，apply 失败会当场崩溃）。
- 数据链路正常：`Captured 55 improvements / 346 variants / 321 schematics`、`Indexed 83693 logical material candidates`、`Resolved material display translations`。
- 玩家截图逐张核对：11:15 模块化锤 tooltip、11:09 原理图卷轴 tooltip、11:08 创造模式 Tetra 列表、10:52 全息球「系统」页、10:51 全息球「结构」页——均不属本 mod 的注入点。全息球「结构/系统」页在 1.20.1 原版与 1.21.1 都没有 tetra_insight 内容（mixin 清单无对应目标）；材料 tooltip 只对材料原料生效，不含模块化成品与卷轴。
- mod 内容真正出现的位置：① Tetra 工作台详情页 A/S/D 常驻标签与材料浮层；② 全息球 CRAFT 页选中模块/变体后的 “View N improvements”、appl 图标、材料影响面板、排序分页/过滤；③ 材料原料物品 tooltip；④ 悬停材料按 H 的材料档案（需背包内有全息球）。

### 代码缺陷与修复
- 缺陷：`MaterialInsightIndex` 在移植时把材料身份比较从 1.20.1 的 `ItemStack#getTag()` 改成了 `stack.getComponents().toString()`。无组件栈得到 `"{}"`，导致 `source.nbt().isEmpty()` 通配分支永久失效；同时比较对象变成整份组件补丁字符串，物品只要带任意组件（耐久/自定义名/KubeJS 或其他 mod 写入的 CUSTOM_DATA）就会漏匹配，材料 tooltip 静默不显示。
- 修复：新增 `customDataString(stack)`，仅取 `DataComponents.CUSTOM_DATA`，无自定义数据返回空串；`snapshot` 与 `findProfiles` 均改用它，恢复“物品 ID + 自定义 NBT（无则通配）”语义。`matchesSource` 不变。
- 诊断增强（一次性 INFO，不改变行为）：
  - `Material insight index: {} profiles, {} sources, {} item ids, {} materials with usages`；
  - `Material tooltip probe: item={}, profiles={}, candidates={}, tooltipLines={}`；
  - `Applied persistent workbench tab labels: tabGroup={}`。

### 产物
- `tetra_insight-1.21-1.21.1-0.1.6.jar`：429,037 字节，SHA256 `C7449E15650C13E98F5A53FB24505D1025874DB3483DD595F89908D539BE6A8F`；`tetra_insight.mixins.json` 仍为 55 条 client mixin。
- 构建：`traveloptics-project\gradlew.bat -p <tetra_insight-project> build --offline` → BUILD SUCCESSFUL。

### 玩家侧复测路径（需回传 latest.log）
1. 背包悬停铁锭/木板等材料原料 → 出现材料行，日志 `Material tooltip probe` 中 `profiles>0`。
2. 全息球 → 合成页 → 选中模块与变体 → 右上出现 “View N improvements”，点开有 appl 列表。
3. 打开 Tetra 工作台 → A/S/D 常驻标签，日志出现 `Applied persistent workbench tab labels`。
4. 悬停材料 + 背包内有全息球 → 按 H 打开材料档案。
5. 日志判读：`candidates=0` ⇒ 索引问题；`candidates>0 且 profiles=0` ⇒ 匹配仍有偏差，按日志 item 继续定位。

## 创造页签物品紫黑格全链路修复（2026-11-29）

### 根因
- 1.20.1 的 34 个 item 模型使用 Forge 模型加载器 `"loader": "forge:separate_transforms"`；NeoForge 21.1.238 只注册 `neoforge:separate_transforms`（`ClientNeoForgeMod#registerModelLoaders`），未提供 `forge:` 兼容别名。
- 加载器绑定失败 → 整个 item 模型回落 MissingModel → 创造页签紫黑格。上一轮"252 个 item model 文件均存在"只验证了文件存在，未解析 loader 及 base/perspectives 子链。

### 全链路审计（注册项 → item model → loader/parent → textures → PNG）
- 工具：`work\FullChainAudit.java`；资源根：项目 assets、`libs/irons_spellbooks-1.21.1-3.16.3.jar`、原版 1.21.1 resources jar。
- 修复前：页签共 168 项（物品 64 / 装备 89 / lore 15），BAD=16，全部为 `BAD_LOADER forge:separate_transforms`（均在装备页签）；物品与 lore 页签 0 问题。
- 修复后：页签 168 项 BAD=0；全量 228 个已注册物品 BAD=1（`boss_phase_debugger`，1.20.1 原包同样无模型且不在任何页签，非本次回归）。

### 紫黑格物品名单（16 项，断点均为 loader 命名空间）
- 7 本书：archive_of_abyssal_secrets、guide_to_watery_whispers、codex_of_the_crushing_depths、the_accused_codex、chronicles_of_the_firelord、tome_of_abyssal_flora、the_diamantic_archive
- 3 把泰坦权杖：titanlord_scepter、titanlord_scepter_retro、titanlord_scepter_tectonic
- 6 把武器：abyssal_tidecaller、flames_of_eldritch、harbingers_wrath、scourge_of_the_sands、thorns_of_oblivion、voidstrike_reaper

### 修复
- 34 个 `models/item/**` 的 `"loader"` 改为 `neoforge:separate_transforms`（清单 `work\loader-rename-58.txt`：34 文件/34 处）。
- 与 1.20.1 原包（`work\decompiled-7.2.0`）对照：34 个模型仅 loader 命名空间不同；`weapon/harbingers_wrath_model.json` 的悬空 `"parent": "harbingers_wrath"`（原包同样存在，vanilla 仅告警不致命）已移除。
- 子链复核：书 base→`irons_spellbooks:item/template_spell_book_model` 已在 Iron's jar 内解析通过；GUI 模型 layer0 纹理 PNG 全部存在；base 的 `displaysettings/*_display` 为 `builtin/entity`（仅显示变换，无需纹理）。

### 产物
- `traveloptics-1.21.1-7.2.0.jar`：41,646,591 字节，SHA256 `5A3BE6899F468D55DEA495177EDA1FE4A3B00809C78217DB78D0A5B8AEFB322E`。
- 包内校验：item 模型 252 个；`neoforge:separate_transforms` 34 个；`forge:separate_transforms` 0 个；`harbingers_wrath_model.json` 无 parent 字段。

## tetrawear 盔甲架渲染修复（2026-12-04）

### 排查结论（均为静态/日志证据，未启动游戏）
- **mixin 确实 apply 成功**：实例日志 `logs\debug.log` 有 `Mixing ArmorStandRendererMixin from tetrawear.mixins.json into net.minecraft.client.renderer.entity.ArmorStandRenderer`；11-22 崩溃报告栈帧出现 `ArmorStandRenderer.handler$zfd000$tetrawear$addModelLayers`，证明注入方法在构造期被执行。
- 11-22 旧包（877,117 字节）在该注入点抛出 `IllegalArgumentException: No model for layer tetrawear:item/armor#main`（`ArmorStandRenderer.<init>` ← `EntityRenderers.createEntityRenderers` ← `EntityRenderDispatcher.onResourceManagerReload`）。说明**在渲染器构造期烘焙 tetrawear 自定义模型层存在时序风险**：构造函数执行时模型层尚未进入 `EntityModelSet`，`context.bakeLayer` 直接抛异常。
- 渲染逻辑与 1.20.1 原包逐行对照：`ModularRenderLayer`、`Humanoid/Skin/Custom/Elytra/Trim` 各 PartialRenderer、`ModularArmor#getModels/getModelCacheKey` 除 1.21.1 API 签名外逻辑一致；模型/纹理路径全部来自数据文件（`tetra:improvements/**`）未改动，故路径侧不是差异点。
- `ArmorStandArmorModel` 在 1.21.1 仅有 `hat.visible=false` 与姿态设置，无 `skipDraw` 屏蔽；`ModelPart.copyFrom` 不复制 `visible`，且 `setPartVisiblity` 在 `copyPropertiesTo` 之后执行，因此可见性不会被子模型覆盖。

### 修复
- 删除 `ArmorStandRendererMixin` 的注册（源码改名为 `ArmorStandRendererMixin.java.disabled`，不再打包），`tetrawear.mixins.json` 由 5 common + 2 client 变为 5 common + 1 client。
- 盔甲架渲染层改在 `ClientSetup#addEntityLayers`（`EntityRenderersEvent.AddLayers`）中注册：`event.getRenderer(EntityType.ARMOR_STAND)` 取实际在用的 `ArmorStandRenderer`，用 `event.getEntityModels()`（与玩家层同一 `EntityModelSet`）烘焙 `ARMOR_STAND_INNER/OUTER_ARMOR`、`PLAYER`、`ELYTRA`、`tetrawear:item/armor#main`，再 `addLayer`。该事件在全部渲染器构造完成、模型层烘焙完成之后触发，等价于 NeoForge 1.21.1 官方推荐写法，消除构造期烘焙依赖。
- 玩家侧仍走原 `ModularRenderLayer.init`，未改动。

### 产物
- `tetrawear-1.21-1.21.1-1.0.0.jar`：882,136 字节，SHA256 `7FB67ABBC386879B0C1E16F7E31C98474264F1F8FB17888CB6FA5575E32B8F81`。
- 包内校验：mixin 6 个（common 5 / client 1），无 `ArmorStandRendererMixin.class`；`ClientSetup#addEntityLayers` 字节码含 `EntityType.ARMOR_STAND` → `getRenderer` → `ArmorStandRenderer` → `addLayer`。
- 同一包已同步覆盖 `outputs\tetra-ecosystem\ported\` 下的同名文件。

## 2026-12-06 法杖施法崩溃修复（traveloptics 共享施法链路）

### 现象与取证
- 玩家实机反馈：使用 Tetra 法杖（more_mod_tetra 铁法杖，走 IronSpellCastingEvent）与 Iron's Spells 法杖（StaffItem，走 ServerPlayerEvents）右键施法均崩溃；客户端未生成 crash-report，latest.log 仅到载入阶段，无异常栈。
- 静态排查结论：两套法杖最终都汇入 irons_spellbooks 的 `attemptInitiateCast` → `castSpell` → `SpellOnCastEvent` 链路，traveloptics 的 `ForgeServerEvents#onSpellCast` 在每次施法时无条件执行 `event.getSchoolType().equals(...)`。

### 根因
- 1.21.1 的 `AbstractSpell#getSchoolType()` 由 `SpellConfigManager` 解析，值来自 `SchoolRegistry.getSchool(raw.schoolResource)`；当法术配置中的学派 id 无法解析（第三方法术附属声明了未安装/未注册的学派，或配置被改写）时该值为 `null`。
- `onSpellCast` 直接对可能为 `null` 的 `schoolType` 调用 `equals`，抛出 NPE；该处理器对任意法杖、任意法术都会执行，因此两套法杖表现为同一处崩溃。`onSpellPreCast` / `onSpellCrit` 存在同类未判空写法。

### 修复
- `onSpellCast`：先取 `SchoolType schoolType = event.getSchoolType()`、`SchoolType lightning = SchoolRegistry.LIGHTNING.get()`，任一为 `null` 直接返回，再比较。
- `onSpellPreCast`：`event.getEntity()`、`event.getSpellId()`、`COUNTERSPELL_SPELL.get()` 全部判空后再比较，避免对 null spellId 调用 equals。
- `onSpellCrit`：`event.getCaster()` 判空后再读取效果。
- 新增 import：`io.redspace.ironsspellbooks.api.spells.SchoolType`。
- 仅改动 traveloptics 源码；tetra / more_mod_tetra 未改动，故不重建对应包。

### 产物
- `traveloptics-1.21.1-7.2.0.jar`：41,651,333 字节（修复前 41,651,136），SHA256 `273AB5C16A48A20C4A5A0B61B56F91432C1DD125221ACE89A9AD0B2E15E8D300`。
- 构建校验：`gradlew build --offline` 通过；`verifyStartupConfigs` 通过（Weapon/Spells/Armor 均为 STARTUP）；jar 内 `com/gametechbc/traveloptics/events/ForgeServerEvents.class` 已更新。
- outputs\tetra-ecosystem\ported 与 dist 下无 traveloptics 副本，无需同步。

---

## 2026-12-06 中风险空值审计修复（法术链同类问题批量收口）

承接法杖崩溃修复后的同类空值审计，按清单修复 5 个“中”风险项中的 4 个（tetra 本体 ScanHelper 见“未修复项”说明）。

### 修复项
1. **traveloptics — 战利品表展平 null 入集**：`util/LootTableFlattener.java` `addItem` 改为 `if (item != null && item != Items.AIR)`，避免系统黑客奖励预览时把 null 塞进集合后 `new ItemStack(null)` 抛 NPE。
2. **traveloptics — 法术书 tooltip 学派空值**（4 处同构）：`TheAccusedCodexSpellbook`、`CodexOfTheCrushingDepthsSpellbook`、`ChroniclesOfTheFirelordSpellbook`、`ArchiveOfAbyssalSecretsSpellbook` 的 `appendHoverText` 先取 `SchoolType school = spell.getSchoolType()`，用 `school != null ? school.getDisplayName().getStyle() : Style.EMPTY` 保护；补 `SchoolType`/`Style` import。
3. **tetracelium — 复活僵尸 create/owner 未判空**：`ReanimatingEffect.spawnZombie` 对 `TFEntities.LOYAL_ZOMBIE.get().create(level)` 返回 null 直接 return；`onLivingDeath` 入口加 `killer != null`，防止三叉戟由发射器投掷（owner 为 null）时 `owner.getUUID()` 抛 NPE。
4. **tetracelium — 吸血效果 identifier 空值 equals**：`SappingEffect.getHand` 在 `usedIdentifier == null` 时 return null，避免模块化物品缺 id 标签时 `usedIdentifier.equals(...)` 抛 NPE（未用 Objects.equals，防止两个空 id 被误判为同一件物品）。

### 未修复项
- **tetra 本体 `ScanHelper.hasStructure` 的 `Optional.get()`**：当前仅有 `D:\mod移植\2026-11-13\reference` 下的参考源码（禁止修改）与反编译参考，无 tetra 本体的可编辑构建工程，无法直接改源码。若需修复，建议在我们维护的某个附属（如 tetracompat / more_mod_tetra）里用 mixin 在 `ScanHelper.hasStructure` 入口做代理改写（`.map(...).orElse(false)`），待确认后另开任务。

### 产物
- `traveloptics-1.21.1-7.2.0.jar`：41,651,757 字节，SHA256 `BBA695FE0E8B66955A1B75E29B3FCB5D65C067E85459E9D25D5D114C68505D05`。
- `tetracelium-1.21-1.21.1-1.3.1.jar`：298,175 字节，SHA256 `A69613742A12A1510E7EDD5FC4D9C8A1DB1F95207D01568FD0F5C8F1EB2E26B2`（已同步覆盖 outputs 根目录、outputs\tetra-ecosystem\ported、outputs\tetra-ecosystem\dist 三处副本）。
- 两个工程 `gradlew build --offline` 均通过（exit 0）；未改动 PCL 实例与 KubeJS。

---

## 2026-12-07 攻击/施法断线与卡死崩端修复（traveloptics 粒子包 + 爆发特效矩阵栈）

### 玩家报错（原文）
```
Internal Exception: io.netty.handler.codec.DecoderException: java.io.IOException:
Packet play/clientbound/minecraft:level_particles (ClientboundLevelParticlesPacket)
was larger than I expected, found 3 bytes extra whilst reading packet clientbound/minecraft:level_particles
```
表现为：手持模组武器攻击/释放法术后连接断开，随后客户端卡死崩端。

### 根因一：自定义粒子 StreamCodec 读写不对称
- 文件：`particle/charging_trail/ChargingTrailParticleOptions.java`
- 1.20.1 原版（`work\decompiled-7.2.0`）为 `buffer.readInt()` / `buffer.writeInt()`；移植时解码被误改为 `buf.readVarInt()`，编码仍是 `writeInt()`。
- 小 lifetime（法术调用处为 5/6）写 4 字节、`readVarInt` 只消费 1 字节，**每次正好多出 3 字节**，与报错完全一致，客户端解析 `level_particles` 时判定包尾多余并断开。
- 触发点：`CatalyticBlastFire/Aqua/AcidSpell`、`BeastBeneathSpell` 及多个 Boss/投射物实体。
- 修复：`readVarInt()` → `readInt()`，与编码端对称。

### 根因二：爆发特效渲染泄漏 modelview 矩阵栈
- 文件：`shaders/ExplosionBurstHandler.java`、`shaders/ImplosionBurstHandler.java`
- `DirectCoreShaderRenderer.begin(false,false)` 会 `RenderSystem.getModelViewStack().pushMatrix()`，但两个 Handler 的 `onRenderLevel` 渲染完爆发特效后**从未调用 `end()`**。
- 只要有爆发/内爆特效处于激活状态，每帧泄漏 1 次 push；`Matrix4fStack` 上限 16，约 0.27 秒后 `pushMatrix()` 抛 `IllegalStateException: max stack size of 16 reached`，客户端崩溃。
- 之前的 crash-report 栈顶常显示 Xaero 或 Loconautics 的 push 失败，它们只是泄漏满之后的“第一个受害者”，并非根因。
- 修复：在两个 Handler 的渲染循环结束后补 `SHADER_RENDERER.end();`。

### 静态与离线验证
- `javap` 确认新 jar 内 `ChargingTrailParticleOptions` 调用 `readInt()`；两个 Handler 均含 `DirectCoreShaderRenderer.end()`。
- 用启动参数 classpath 编写 `CodecTest` 做 STREAM_CODEC 往返：
  - 旧包（build/libs 11-21 构建）：`written=22 remaining=3 lifetime=1`（复现 3 字节多余）；
  - 新包：`written=22 remaining=0 lifetime=5` → `CODEC_ROUNDTRIP_OK`。

### 实机复测（TravelopticsTest-1.21.1，NeoForge 21.1.266）
- 测试期间临时禁用 Xaero 小地图 / Loconautics 定位问题，确认根因后**已恢复启用**；`pauseOnLostFocus` 临时改 false，复测后已改回 true。源实例 `1` 未改动。
- 进入存档后连续执行：`/cast traveloptics:catalytic_blast_fire/aqua/acid`、`beast_beneath`；手持深渊唤潮者右键施法；召唤僵尸左键连续攻击 5 次；连续召唤 3 个 `end_eruption_bomb` + `dying_star` 触发爆发/内爆特效；再等待 60 秒。
- 结果：客户端全程 `Responding=True`；`latest.log` 中 `larger than I expected / DecoderException / level_particles` 计数 0，`max stack size of 16` 计数 0；本轮无新增 crash-report（最后一份仍是修复前的 22:32:56）。

### 产物
- `traveloptics-1.21.1-7.2.0.jar`：41,651,790 字节，SHA256 `10B99F208C71C48ADB0638A61ED6F850DEF52DD21EA29453A8F506D0DF0AE51D`。
- 已覆盖 `outputs\traveloptics-1.21.1-7.2.0.jar` 与测试实例 `mods\traveloptics-1.21.1-7.2.0.jar`，两处哈希一致。
