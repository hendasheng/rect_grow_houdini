# 初次 HDA 封装验证

环境：Houdini 22.0.508，24 fps。类型 rect_grow::1.0，定义版本 1.0.0，文件 .hdalc。

## 已验证

- 定义位于外部库，非 Embedded；要求至少 1 个输入，最多 2 个输入，4 个输出。
- 基于原 RECT_GROWTH 的参数面板封装，保留 speed_curve Ramp。
- 明确接入几何和 Mask 的 subnet indirect input，读取到的内部非默认参数未发现 /obj 绝对路径、两级越界相对路径、$HIP/$JOB 或盘符文件引用。
- 在单独 Geometry 内新建该 HDA 实例，输入仅为 2×3×1 Box；未复制原建筑、Mask 或 geo2 网络。
- Box 测试 divisions=4、growth_frames=60、duration=12、birth_frames=6，未接 Mask。
- Open 输出检查第 1、21、41、61 帧，均无错误，几何随时间变化。

| 帧 | 点数 | 面数 | v 分量范围 |
|---:|---:|---:|---|
| 1 | 6 | 2 | 约 -0.0000456 至 0.0000457 |
| 21 | 19 | 7 | -2.535886 至 2.535886 |
| 41 | 86 | 30 | -5.983144 至 9.136827 |
| 61 | 144 | 52 | 0 至 0 |

第 61 帧 Open 包围盒恢复 Box 的 2×3×1 尺寸。Capped 输出 192 点/144 面；静态切割输出 192 点/144 面；活动中心点输出为 0，包含稳定 name 和 v 的属性结构。全部完成后活动点为空符合筛选规则。

独立测试网络 verify_network 返回 healthy=true、error_nodes=[]。作者建筑网络转换前后均可生成几何；该输入还存在 Boolean 交叉边、找不到可选 name 和空 piece 组清理等警告，未把它们描述为无警告。

## 本次未覆盖

未测试其他 Houdini 版本、其他许可环境、干净机器自动安装、全范围每帧回归、全部非流形输入、碰撞或渲染画面。Mask 分支保留原实现与原示例连接，本次没有对所有属性类别逐一做数值断言。

源码快照不是无损重建输出；hotl 完整文本展开失败后已删除不完整结果。

## 默认速度曲线修订

HDA 的 speed_curve 新增持久化 rampfloatdefault 标签：Linear，位置 [0,1]，数值 [1,1]。新建独立实例时未设置 speed_curve，读取结果已为 [1,1]，验证后删除临时实例。当前建筑实例保持平坦曲线，verify_network 返回 healthy=true、error_nodes=[]；没有修改时间积分或 Mask 逻辑。
