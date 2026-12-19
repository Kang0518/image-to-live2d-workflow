---
name: image-to-live2d-workflow
description: Live2D 桌宠分阶段制作、动作精修、验收与多会话交接。适用于克里斯项目续作或复用其制作经验。
---

# image-to-live2D-workflow

先确定任务阶段和已验收基线。只读对应小节，跨阶段再补读；不默认加载历史、全量 JSON、日志或视频。通用构建工具仍用独立的 `image-to-live2d`，仅在需要时查对应文档。

- 立绘、GIF 对照、分格验收与拆件 → [素材](references/art.md)
- 关节断缝、翻掌、全身发力与头部形变 → [绑定与动作](references/motion.md)
- 甩发像硬扇、发片突现、衣摆僵直 → [衣发分段与惯性](references/secondary.md)
- 构建、分组对照、网格回归与桌宠复位 → [验收](references/release.md)
- 克里斯项目定位、接力补充 → [交接](references/README.md)

在副本上修改，保留原图、参数 ID 和已验收版本。先用问题帧验证假设，再按交付范围验收。只汇报变化、证据、限制和下一步。
