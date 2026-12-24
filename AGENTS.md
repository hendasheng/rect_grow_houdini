# Rect Grow 维护约定

- 正式资产为 otls/hendasheng.rect_grow.1.0.hdalc，类型 hendasheng::rect_grow::1.0。
- 先读 README.md、docs/DEVELOPMENT.md、docs/VALIDATION.md，再操作当前 Houdini 会话。
- src 是生成的可读快照，编辑它不会改变 HDA。保存定义后刷新快照，和库一起提交。
- examples 是使用 HDA 的场景；不在不同 HIP 中维护平行 subnet 主版本。
- 不改变当前节点布局。保持 1 个必需几何输入、1 个可选 mask 输入和 4 路输出契约。
- 核心增长资产不包含机械臂。MOPs/Labs 是建筑示例的外围依赖。
- 兼容修改通过 Git 跟踪；只有破坏兼容性时才增加类型名版本。
- 不能把 .hdalc 改后缀当作商业格式转换，也不移除许可标识。
- 修改后验证独立新实例、时间动画、速度属性和四路输出；如未验证某项，应明确记录。
