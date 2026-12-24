# 后续维护与 AI 衔接

## 唯一维护入口

维护 `otls/rect_grow.1.0.hdalc` 内的 `rect_grow::1.0` 定义。安装库后在示例中修改该类型，不再从旧生产场景随机挑选 subnet 副本覆盖主版本。

Git 记录每次变化。示例 HIP 只负责展示用法和提供回归输入；保存 HIP 不等于保存 HDA 定义。修改内部网络后必须执行 **Save Node Type / Save Operator Type**（自动化工具对应 `update_hda`），确认定义写回仓库中的库文件。

## 已有实现

核心 59 个直接子节点，保留原始布局。几何和 Mask 分别通过 subnet indirect input 0、1 进入 `GROW_INPUT`、`MASK_INPUT`。没有把 geo1/geo2 的几何固定打包进 HDA。

正交平面切割 → 连通图和最短路径 → 接触边选铰链 → packed 碎块变换 → capped/open 输出。表面模式有单独切割与封口处理。`grow_animate` 的 mask_connected 根据第二输入连接状态计算。速度用 Trail 在全量身份稳定数据上计算，再过滤未显现表面或非活动中心点。

VEX 快照位于 `src/vex/`；参数引用和原生节点配置见 `src/parameters.json`，连接见 `src/network.json`，界面见 `src/interface.json`。参数快照包含作者场景下的求值结果；判断依赖时优先看 raw_value / 表达式，而不是当时的数值。

## 修改步骤

1. 确认加载的是仓库 otls 内定义，检查 Houdini 会话和 Git 状态。
2. 读取当前 HDA、节点参数和引用，再实施最小修改。保持几何和可选 Mask 输入契约。
3. 保留原有节点位置，避免自动整理网络。优先使用原生 SOP，VEX 只承担已有的属性计算逻辑。
4. 保存 HDA 定义，记录兼容性。兼容修改不用不断增加 `::2.0`、`::3.0`。
5. 新建实例，用简单 Box 验证时间增长，用带 mask 的输入验证覆盖行为，再检查建筑示例。
6. 检查所有四个输出，确认 Open 的 Point v、中心点稳定 name、完成帧为空的预期行为。不要只检查显示口。
7. 更新 src 快照、帮助和 VALIDATION，保存示例，提交 HDA 与对应文本快照。

## 快照说明

src 是检查视图，不能直接修改后声称 HDA 已更新。当前完整 hotl 文本展开被许可格式限制，仓库没有提供未经验证的重建命令。更新快照时从当前 HDA 读取 network overview、非默认参数（包含表达式）、parameter template tree，并把各 Wrangle snippet 导出为 vfl。

不要改文件扩展名或尝试移除 Houdini 许可标识。后续如果使用合法支持完整展开的环境，应先证明 round-trip 重建结果与库一致，再采用文本构建流程。

## 已知注意点

- 旧场景中的 OUT_GROWTH_OPEN 名称不代表它必然接索引 1；检查真实连接。
- 输出 0 当前没有 Point v，输出 1 有。
- 连接空 Mask 或不含 mask 的几何会使增长为 0。
- 部分 Merge、Boolean、Attribute Rename、Group Delete 节点可能有输入相关警告；不要未经判断删除几何来清警告。
- 当前封装不包含机械臂，不把后续机械臂逻辑混入核心增长资产。
- 示例包含 MOPs/Labs，核心 HDA 独立 Box 实例不依赖它们。

## 速度曲线默认值

默认值通过 Ramp 模板的 rampfloatdefault 标签保存，两点位置为 0、1，数值均为 1，插值为 Linear。仅修改某个实例的曲线不会更新新建节点的默认曲线。格式依据 [SideFX Ramp 默认值文档](https://www.sidefx.com/docs/hdk/_h_d_k__h_d_a_intro__dialog_script.html)。
