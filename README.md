# leocarbin-photography

用 LeoCarbin 的**方法论**来做摄影调色分析与指导的 Agent Skill。

> 第三方学习型 Skill。基于公开教程/笔记中总结的方法论启发而作，**非 LeoCarbin 官方发布或授权**，也不代表其本人观点。

## 做什么

面对"调色分析 / 仿色 / 电影感 / 日系 / 青橙色调 / 用 Leocarbin 思路看这张图"这类请求时，让 Agent 按固定流程思考：

1. **影调诊断**：先看直方图与明度分布，判断灰从哪来
2. **色彩关系拆解**：主色/辅色/点缀色、冷暖分工、浑浊风险
3. **调整方向**：按面板顺序逐项给"方向 → 作用 → 风险"
4. **风险自查 + 可选参数区间**：交付前逐项核对，参数只作起点

重点不是给固定配方，而是教 Agent **面对一张照片如何观察与判断**。

## 文件结构

```
leocarbin-photography/
├── SKILL.md                  # 触发元数据 + 方法论正文
├── README.md                 # 本文件
└── references/
    └── checklist.md          # 影调/色彩/质感/交付前速查清单
```

## 安装

复制整个目录到：

- 用户级：`~/.workbuddy/skills/leocarbin-photography/`（所有项目可用）
- 项目级：`<project>/.workbuddy/skills/leocarbin-photography/`（随仓库共享）

Agent 在识别到调色/仿色/影调分析类请求时会自动加载 `SKILL.md`；需要逐项核对时再加载 `references/checklist.md`。

## 使用示例

- "这张海边岩石照，用 Leocarbin 的思路分析一下"
- "帮我仿这个电影感色调，不要直接给参数"
- "为什么我调完发灰发脏？按 LeoCarbin 的方法帮我找原因"
- "这组 Lightroom 参数合理吗？按色彩分离逻辑审一遍"

## 边界

- 不是预设包，不是参数大全。所有数值都是起点，需按实际画面微调。
- 不声称官方授权；方法论来源为公开教程的学习总结。
- 优先影调、后色彩；有真值参数（XMP sidecar）时直接读取，不从像素猜。
