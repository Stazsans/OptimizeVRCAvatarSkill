# Optimize VRC Avatar

一个用于 Codex 的 VRChat 模型性能优化 Skill。它帮助 Codex 测量 Avatar 的性能评级（Performance Rank），找出拖低评级的指标，并在你确认后用**非破坏的构建期工具**把评级从 Very Poor 降到 Good/Excellent。

这是 `read-vrc-unity-project`（只读诊断）的**动作对应版**：读 skill 负责诊断，本 skill 负责执行优化。本 skill **自包含、可独立使用**——整个目录可以单独剪切到别处安装，不依赖读 skill 也能工作。

## 功能

- 用 VRChat SDK 的 `AvatarPerformance.CalculatePerformanceStats` 测量 **PC 与 Android（Quest/移动端）** 双平台的真实性能指标。
- 对照官方阈值表，找出当前定级的最差指标（评级 = 最差的单项指标）。
- 把每个超标指标映射到对应处置手段，输出方案并**等待你确认后**才动手。
- 优先用非破坏的构建期组件优化：AAO（Avatar Optimizer）、d4rkAvatarOptimizer、TexTransTool、Meshia/Mantis 减面、Modular Avatar。
- 仅当非破坏手段无法达标、且经你确认后，才在**副本**上做破坏性优化（降贴图分辨率/Crunch 压缩、网格减面）。
- 默认非破坏：不修改原始网格/贴图/材质/控制器，不保存场景，不上传 Avatar。

## 工作方式

按"诊断 → 提案 → 确认 → 应用 → 复测"的循环推进：

1. **建立基线**：读取 Unity 版本与已装 VPM 工具（VRC SDK、NDMF、MA、AAO、d4rk、TTT 等），定位 Avatar 场景与 `VRCAvatarDescriptor`。
2. **测量评级**：用 Unity 批处理两遍工作流计算 PC + Android 的性能指标，逐项对照阈值。
3. **提出方案**：把超标指标映射到处置手段，标注非破坏/破坏与风险，等待确认。
4. **应用非破坏优化**：通过批处理给 Avatar 挂构建期组件（先 `AAO Trace And Optimize`，再针对性补充）。
5. **复测迭代**：bake 预览克隆体后**对构建结果**复算指标——源场景挂了组件不等于最终评级。循环到达标或收益递减。

## 安装

把本 `OptimizeVRCAvatar/` 目录**整体**拷贝到 Codex 的全局 Skills 目录，使目录中**直接**包含 `SKILL.md`：

```text
%USERPROFILE%\.codex\skills\OptimizeVRCAvatar
```

PowerShell 示例（从本仓库剪切/复制出去）：

```powershell
Copy-Item -Recurse -Force `
  ".\OptimizeVRCAvatar" `
  "$env:USERPROFILE\.codex\skills\OptimizeVRCAvatar"
```

安装完成后新开 Codex 会话。确保 `%USERPROFILE%\.codex\skills\OptimizeVRCAvatar\SKILL.md` 存在，**不要多嵌套一层目录**。

> 可选：同时安装 `read-vrc-unity-project` 可获得更强的诊断能力，但本 skill 不依赖它也能独立运行。

## 使用

显式调用：

```text
$OptimizeVRCAvatar 测量这个 VRC 模型的性能评级，告诉我哪项指标拖到了 Very Poor，并给出降级方案
```

也可以直接提相关任务，例如：

```text
把这个模型优化到 Good，优先用非破坏手段，破坏性改动先问我
分别测一下 PC 和 Quest 的评级，列出每项指标的等级
材质槽太多导致 Very Poor，帮我用图集/合并降下来
```

## 环境要求

- Codex
- 完整的 Unity 项目目录
- 与 `ProjectSettings/ProjectVersion.txt` 匹配的 Unity Editor
- 已安装相应的 VPM 优化工具（NDMF、AAO、d4rk、TexTransTool、Modular Avatar 等，按需）
- 测量/应用时项目未被 Unity 图形界面占用（否则批处理会因项目锁失败）

## 项目结构

```text
OptimizeVRCAvatar/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── performance-ranking.md         # PC/Android 评级阈值表与核心规则
    ├── optimization-tools.md          # 各优化工具：修哪项、怎么装、是否非破坏
    ├── per-metric-remediation.md      # 按超标指标的处置决策树
    └── unity-batch-optimization.md    # Unity 批处理：测量+应用 C# 脚本
```

`SKILL.md` 是 Codex 的实际执行入口；`references/` 含阈值表、工具目录、决策树和 Unity 批处理脚本模板。

## 注意事项

- 性能评级 = 所有指标中**最差的一项**；一项超标即掉到 Very Poor。
- 任何 mesh 开启 Read/Write 会直接判 Very Poor——这通常是最便宜的修复点。
- NDMF/AAO/d4rk 都是**构建期**变换：源场景挂组件 ≠ 最终评级，必须 bake 克隆体后再测。
- 移动端超过 Very Poor 阈值会被强制移除 PhysBones/Contacts/Constraints/Lights/Particles，所以必须真正降到目标线以下。
- 合并网格/材质可能影响服装开关、独立材质效果——应用前确认，应用后在克隆体上逐项验证。
- 默认不保存、不覆盖原始贴图/网格、不上传。破坏性改动只在副本上、且需你明确确认。
- 阈值与工具版本会随 VRChat / 工具更新变化，引用文件中标注了来源链接与核对日期，必要时请重新核对。
