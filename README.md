# Rect Grow for Houdini

用于矩形分块、铰链展开和渐进生长的 SOP HDA。

**正式维护入口：`otls/rect_grow.1.0.hdalc`。** 之前的 `Rect_Growth_Master_v001.hiplc` 是封装前的场景快照；后续不要把不同场景里的 subnet 副本当成并行主版本。

## 安装

1. 在 Houdini 选择 **Assets → Install Asset Library**。
2. 安装 `otls/rect_grow.1.0.hdalc`。
3. 在 Geometry 内按 Tab 搜索 **Rect Grow**。
4. 第一个输入接多边形几何；第二个输入可选，接带 `mask` 的几何。

节点类型为 `rect_grow::1.0`，定义版本为 `1.0.0`。本次在 **Houdini 22.0.508** 验证。资产按当前 Houdini 许可保存为 `.hdalc`，请使用相应许可兼容的 Houdini 环境，不要通过改扩展名转换许可格式。

## 输入和输出

| 接口 | 内容 |
|---|---|
| 输入 1 | 待切割的多边形几何，必需 |
| 输入 2 | 可选 Mask 几何，标量属性 `mask`，范围 0–1 |
| 输出 1（索引 0） | 带封口的动画碎块 |
| 输出 2（索引 1） | 无切割封口的动画表面，带 Point `v` |
| 输出 3（索引 2） | 静态切割结果 |
| 输出 4（索引 3） | 活动碎块中心点，`0 < growth < 1`，带稳定 `name` 和 Point `v` |

接入第二输入时，`mask` **覆盖**时间/路径进度。支持 Detail、Primitive、Point、Vertex 属性；Point/Vertex 插值优先于 Primitive，Primitive 优先于 Detail。纯点 Mask 使用最近点。第二输入接了几何却没有 `mask` 时，增长为 0；不使用 Mask 时请断开第二输入。

## 参数

| 参数 | 用途 |
|---|---|
| Cells Along Longest Side | 沿包围盒最长方向的切割密度；增加后 Boolean 成本上升 |
| Seed Relative X/Y/Z | 相对包围盒的起点位置，通常在 0–1 内 |
| Start Frame / Total Growth Frames | 时间驱动模式的起始帧和总时长 |
| Piece Rotation Duration | 每块的旋转过渡时长 |
| Edge Reveal Frames | 从铰链方向展开显现的时长 |
| Unfold Angle | 初始展开角度 |
| Arrival Stagger | 按碎块身份固定的时间错开 |
| Growth Speed Curve | 默认 1 → 1 为匀速；调整曲线形状控制加减速，积分归一到总时长；全零时回退为匀速 |

## 示例

先安装 HDA，再打开 `examples/rect_grow_building.hiplc`。

- `/obj/geo1`：基础建筑模型。
- `/obj/geo2/RECT_GROWTH`：已封装的 HDA，连接建筑和 MOPs Mask。
- `/obj/RECT_GROW_HDA_TEST`：独立 Box → Rect Grow → Open 输出测试，无需建筑网络。

HDA 核心使用 Houdini 自带 SOP 和 VEX。建筑示例的资产外建模与 Mask 网络使用 **SideFX Labs、MOPs**；这两项不应被误记为核心 HDA 的输入依赖。

## 速度和身份属性

- `piece_name`：切割后的碎块身份。
- `name`：尽可能恢复输入几何原有的 Primitive name，可继续用于材质分类；活动中心点的 name 用作碎块追踪。
- Open 输出的 `v` 在隐藏未到达碎块之前计算，并通过稳定 `rect_growth_id` 匹配；单位为 Houdini 单位/秒。
- 中心点速度按 name 匹配后，再筛出活动点。全部生长完成后中心点输出为空是预期行为。
- Capped 输出当前没有计算 Point `v`，不要把它误当成带速度的 Open 输出。
- Redshift 使用速度模糊时仍需启用对象层的 velocity deformation blur 和渲染层 Motion Blur / Deformation Blur，并保留 Point `v`。

## 仓库结构与版本规则

```text
otls/       可安装的 HDA 库，正式交付入口
examples/   场景示例，使用正式 HDA
src/        节点、参数、界面及 VEX 可读快照
docs/       资产帮助、维护说明和验证记录
```

`src/` 是用于 AI 阅读和 Git diff 的快照，不是无损重建格式。当前工具对有限商业许可库执行完整 `hotl -t` 展开时返回 `Cannot convert non-commercial HDAs`，未将部分展开结果作为源码提交。

修改流程见 [维护说明](docs/DEVELOPMENT.md)。兼容修改使用 Git 提交记录和版本标签；只有输入输出或参数契约不兼容时，才增加类型名中的 `::1.0` 版本。

## 限制

这是程序化动画，不是刚体或碰撞模拟。复杂非流形、交叉边和开放表面可能产生 Boolean/封口警告。没有全局避碰、父级变换继承或物理铰链求解。速度计算需要输入拓扑和身份稳定。更多实际验证范围见 [验证记录](docs/VALIDATION.md)。

默认曲线两端均为 1。1 → 0.2 表示先快后慢，0.2 → 1 表示先慢后快；从 0 起步会造成缓慢显现。整体等比例抬高曲线不会缩短总时长。
