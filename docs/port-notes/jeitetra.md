# JEI Tetra 1.21.1 / NeoForge 21.1.x 移植记录

## 基本信息

| 项 | 值 |
| --- | --- |
| 源 jar | `JEI Tetra-6.9.0-1.2.2.1.jar`（1.20.1 Forge，modid `jeitetra`） |
| 目标平台 | Minecraft 1.21.1 / NeoForge 21.1.238 / JEI 19.70.0.469 / tetra 7.0.0 / mutil 7.0.0 |
| 联动依赖 | ALI（AdvancedLootInfo）2.5.0 + ACI（AdvancedCoreInfo）1.5.0 |
| 工程目录 | `D:\mod移植\2026-11-13\addons\jeitetra`（build.gradle 直接引用本机 jar，未复制依赖） |
| 产物 | `D:\mod移植\2026-11-21\traveloptics-port\outputs\jeitetra-1.21-1.21.1-6.9.0-1.2.2.1.jar` |
| 大小 / SHA256 | 99,702 B / `28B2B1A9B0A92EC3A9CA41EC55810886F914F97AB6F79E201CB5E9FB6D13EA52` |
| 构建命令 | `gradlew -p D:\mod移植\2026-11-13\addons\jeitetra build --offline`（复用 geotetraarmor 的 Gradle 9.6.1 wrapper） |

## 内容完整性

原有 26 个 Java 类中 25 个完成移植，7 个 JEI 配方分类、4 个配方管理器插件、3 个自定义 ingredient、3 个渲染器、2 个 subtype interpreter、2 个 lang 文件、3 张 gui 贴图与 icon 全部保留。

唯一剔除项：

- `compat/ExtendEnchantCompat`：依赖 `net.yiran.tee.core.IEnchantmentsDataProvider`（Tetra Extend Enchant，modid `tetra_extend_enchant`）。目标实例、参考实例与工作区内均不存在该 mod 的 1.21.1 构建，无法编译；`GuiCustomData` 中对应的两处 `forEachEnchantments` 调用同步移除。若后续获得该前置，可按原逻辑恢复。

## 主要 API 迁移

### Forge → NeoForge

- `@Mod` 构造器改为 `(IEventBus, ModContainer)`，并声明 `dist = Dist.CLIENT`（本 mod 为 JEI 客户端插件）。
- `ForgeConfigSpec` → `net.neoforged.neoforge.common.ModConfigSpec`；所有 `define` 在 `SPEC = builder.build()` 之前完成；注册时指定唯一文件名 `jeitetra-common.toml`。
- `FMLEnvironment.dist.isClient()` → `FMLEnvironment.dist == Dist.CLIENT`。
- `net.minecraftforge.common.CreativeModeTabRegistry` → `net.neoforged.neoforge.common.CreativeModeTabRegistry`，`CreativeModeTab#getDisplayItems()`。
- `ForgeRegistries.ITEMS` → `BuiltInRegistries.ITEM`；`new ResourceLocation(...)` → `ResourceLocation.parse/fromNamespaceAndPath`。

### tetra 7.0.0

- `ToolAction` → `ItemAbility`（`ToolRequirementGui`、`PropertyHelper.getPlayerToolLevel`、`ToolData.levelMap`），工具名键改为 `tetra.tool.<ItemAbility.name()>`。
- 材料取值由 `MaterialData` 自身字段提供；`OutcomeMaterial.getApplicableItemStacks()` 替代 predicate 枚举。
- tetra 的 `TetraItemPredicate`（唯一实现 `SimpleItemPredicate`）私有 `items`/`tag`、`ItemEffect.effectMap`、`ItemModuleMajor.improvements` 均为 private/protected。MDG 的 AT 只作用于 Minecraft/NeoForge 构件，不转换外部 mod 的编译类路径，故改用只读反射（`util/TetraReflection`）访问，行为与原版一致。
- `IModularItem.getImprovementName` 新增 `ItemStack` 参数，JEI 侧以 `ItemStack.EMPTY` 调用并在异常时回退到强化键。
- `ItemStack.hasTag()` 已移除，subtype 判定改用 `!getComponentsPatch().isEmpty()`。

### JEI 19

- `TypedIngredient` 迁移至 `mezz.jei.common.ingredients`。
- `IJeiGuiEventListener#mouseScrolled` 为四参（含 scrollDeltaX/Y）。
- `IIngredientHelper#getUniqueId`、`IIngredientRenderer#getTooltip`、`IIngredientSubtypeInterpreter`、`IRecipeCategory#getBackground`、`IModIngredientRegistration#register` 等旧签名仍可用但已标记 removal，按原逻辑保留。

### ALI 1.20.1 → 2.5.0（`AliActionRecipeCategory` 重写）

- `GenericUtils.decompressLootData(IClientUtils, byte[], RegistryAccess)` 返回 `Pair<Map<id,IDataNode>, Map<id,IDataNode>>`，不再有 `LootData/TradeData` 包装；数据在 `Minecraft.getInstance().level` 可用时解压。
- `JeiBaseLoot.Holder` 改为 `(List<IDataNode> options, RelativeRect rect)`，槽位物品通过 `IItemNode#getItems()` 获取。
- `JeiScrollWidget(Rect, int, int, List<IRecipeWidget>)` 四参；`AbstractScrollWidget.getArea()` 的 `ScreenRectangle` 使用 `left()/top()/width()/height()`。
- 标题改为 `GenericUtils.prepareGameplayTitle` 返回的 `oshi.util.tuples.Triplet`。
- `LootTableWidget` 仍为 `(IWidgetUtils, IDataNode, RelativeRect, int)`；滚动/槽位偏移通过 `ShiftedAliScrollWidget` 包装保持原 40px 下移效果。

## 资源与元数据

- `assets/jeitetra/**`、`icon.png` 全量保留；`pack.mcmeta` 更新为 `pack_format: 34`。
- 1.20.1 的 `META-INF/mods.toml` 与 `META-INF/accesstransformer.cfg` 不再需要，改为 `META-INF/neoforge.mods.toml`（声明 tetra 必需、jei 必需、ali/aci 可选）。
- 未包含任何 mixin。

## 构建依赖来源

`build.gradle` 以绝对路径 `compileOnly` 引用，不复制、不打包：

- tetra：`2026-11-21\traveloptics-port\outputs\tetra-1.21.1-7.0.0.jar`
- mutil：`2026-11-13\addons\geotetraarmor\libs\mutil-1.21.1-7.0.0.jar`
- ali / aci / jei：目标实例 `Create-Delight-Project-Rebirth-Community\mods` 内实际安装版本

## 未验证项

- 未启动游戏、未修改实例（遵循既有约束），仅完成离线编译与 jar 结构自检。
- JEI 页面实际渲染、ALI 战利品表联动、反射字段在后续 tetra 版本中的可用性均未实机验证。
