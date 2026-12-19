---
name: image-to-live2d-workflow
description: 按角色原画、动作目标与运行环境规划 Live2D 拆件、补图、绑定和表演，诊断形变与交互问题，组织实渲验收及交接。适用于新角色、现有模型精修和桌宠集成。
---

# 角色自适应 Live2D 工作流

先确认用户要规划、制作还是评审。新角色从可见结构和目标动作出发；旧模型先核实已验收基线、参数与宿主。保留原图和旧版本，在副本上工作。只读当前任务所需章节，不默认加载案例、全量日志或视频。

- 新角色 → [制作阶段](references/workflow.md) + [角色分析](references/character-analysis.md)
- 原画、GIF、局部补绘 → [素材](references/art.md)；网格与遮挡 → [绑定](references/rigging.md)
- 动作、表情、待机可选用 [人物设定](references/character-analysis.md#persona)；未提供时按当前目标继续，不要求补填。
- 表情与辨识度 → [面部](references/face.md)；动作节奏 → [表演](references/motion.md)；衣发饰品 → [次级运动](references/secondary.md)
- 待机、点击与控制权 → [交互](references/interaction.md)；问题定位 → [诊断](references/diagnostics.md)
- 对照与回归 → [验收](references/validation.md)；打包与接力 → [交付](references/release.md)
- 仅按需查 [历史案例与证据](references/README.md)，不继承案例的角色设定、参数或验收结论。

实际构建可配合独立的 `image-to-live2d`。没有实渲证据时标为建议或未测；不得将方案当作成品。
