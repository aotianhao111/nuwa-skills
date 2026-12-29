# Juan Linietsky — Casebook（真实案例集，截止 2026-12）

> 收录 5 个可溯源的公开代表案例，覆盖内部引擎开源起源、开源有机治理与规模化、Unity 危机期间的定位坚守、Godot 4.5–4.6 核心演进，以及 2026-12 W4 Games 主机移植技术捐赠里程碑。

## Case 1：从南美内部闭源引擎到 MIT 开源（起源与 2022 访谈复盘）
- **来源**：《The Role of Open Source Game Engines: Godot and O3DE》访谈文字稿（2022-02-01，`https://www.buildingtheopenmetaverse.org/episodes/open-source-game-engines`）。
- **核心决策**：在不再亲自做游戏开发后，Juan Linietsky 将此前在南美游戏公司自用的内部引擎直接放到 GitHub 上开源，采用宽松 MIT 许可，不依赖任何巨型商业母公司控制。
- **结果与影响**：从小步同步社区需求开始，逐步成长为全球最活跃的开源游戏引擎生态之一；核心吸引力不仅在于“免费”，更在于工作室可以自由修改源码以贴合自身项目，并广泛进入高中等教育场景。

## Case 2：坚持“Godot 不是新 Unity”定位（2023–2024）
- **来源**：Unity Runtime Fee 讨论（2023-09）及 Godot 社区与联合创始人公开表态汇总（Reddit `/r/godot` 2024-09 引用 Rémi Verschelde 访谈）。
- **核心决策**：面对 Unity 收费政策危机带来的海量涌入用户，拒绝为了迎合“难民”需求而把 Godot 改造成 Unity 翻版；坚持自身场景/节点/信号哲学，核心团队甚至坦言“原本宁愿 Unity 别炸，好让真正认同 Godot 本身的人主动选择它”。
- **结果与影响**：成功沉淀下一批认同 Godot 设计理念的长期开发者与贡献者，避免了架构在短期流量压力下失焦。

## Case 3：Godot 4.5 重构核心效率与平台合规（2025-09-15 / 4.5.2 2026-03-19）
- **来源**：Godot 官方发布页（`https://godotengine.org/releases/4.5/`、`https://godotengine.org/download/archive/`）。
- **核心决策**：持续啃下“不性感但极大提升生产效率”的底层硬骨头——包括将 2D TileMapLayer 物理从“一格一刚体”彻底重构为合并碰撞形状的 **Chunk tilemap physics**、推进脚本通过 **UID 而非脆弱路径** 预加载资源、扩展 `GDExtension` 类检测、支持 Google Play 自 2025-11-01 起强制要求的 **16KB 内存页**，以及无需重启即可切换编辑器语言。
- **结果与影响**：显著改善 2D 物理性能与大型项目资源重构安全性，同时同步覆盖桌面端、Play Store、Horizon Store（Meta Quest 3 & Pro）与 .NET 生态。

## Case 4：Godot 4.6 编辑器体验统一（2026-05-20 `4.6.3-stable`）
- **来源**：Godot 4.6 官方发布页与下载归档（`https://godotengine.org/releases/4.6/`、`https://godotengine.org/download/archive/`）。
- **核心决策**：集成并默认启用去蓝调化、更低视觉干扰的 **Modern** 灰度编辑器主题（方便色彩敏感的美术工作），统一底部与侧边停靠面板支持自由拖拽浮动，**解耦 Select 与 Transform 模式** 减少复杂场景误操作，并支持瓦片场景 90 度旋转与资源列表实时场景预览。
- **结果与影响**：直接回应了资深开发者与美术团队多年来最集中的高频编辑器痛点，在保持轻量安装体积的前提下逼近商业引擎的日常顺手度。

## Case 5：W4 Games 向 Godot Foundation 捐赠主机移植技术（2026-12-04）
- **来源**：Godot Foundation 官方公告（`https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/`，2026-12-04）及 WindowsForum 当日深度报道。
- **核心决策**：商业公司 W4 Games（2024–2026 曾提供约 $800/年起的商业主机移植订阅）正式将商业主机移植技术无偿捐赠给荷兰非营利 **Godot Foundation**，转为 Foundation 推荐的企业定制服务与咨询伙伴；Foundation 计划在 2027 年面向已获平台方授权的开发者**免费提供 PS5、Xbox Series X|S（Switch 推进中）导出模板**。
- **结果与影响**：彻底移除了长期卡住开源引擎进军主机市场的“中间件软件许可费”障碍，成为“商业生态反哺非营利开源内核”的标志性案例。
