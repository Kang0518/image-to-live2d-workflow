# image-to-live2d-workflow

面向不同画风、体型和服装的 Live2D 制作决策与验收 Skill。先根据**本角色的结构、目标动作与运行端**判断要拆什么、何时补图和怎样验收。已有模型可以从问题帧直接排查。工作流本身不生成模型，也不预设角色参数。

## 致谢与引用

特别感谢 **mvrks-inc 团队及所有贡献者**开发的 [image-to-live2d](https://github.com/mvrks-inc/image-to-live2d)。从单张立绘拆件、补画遮挡区域到构建 Cubism 运行时模型和预览动作，这些能力让我们能逐帧检查桌宠的实际表现。

本仓库是独立的配套工作流，提供角色分析、动作精修、回归检查和交接方法，不是上游官方版本。上游工具请单独安装，参见[英文使用指南](https://github.com/mvrks-inc/image-to-live2d/blob/main/README.en.md)。本仓库不附带上游程序、Cubism SDK 或角色素材。

## 许可与商用

- **本工作流**：除另有标注的第三方内容外，本仓库的原创 Skill 指令、参考文档和配置按 [GNU 通用公共许可证第 3 版](LICENSE) 授权（`GPL-3.0-only`，仅第 3 版）。
- **上游工具**：[mvrks-inc/image-to-live2d](https://github.com/mvrks-inc/image-to-live2d) 适用其自身的 [Apache License 2.0](https://github.com/mvrks-inc/image-to-live2d/blob/main/LICENSE)。本仓库的许可不改变上游授权。再分发上游内容时须遵守其条款，包括保留适用的版权声明、许可证和 NOTICE（如有），并标明对文件的修改。

可以商业使用、修改，也可以免费或收费再分发本工作流。再分发时须遵守 GPLv3，包括随附许可证、保留适用声明、对修改作显著说明并注明日期；分发受许可约束的修改版时须按 GPLv3 授权，分发非源码形式时须按规定提供相应源码。不得额外禁止接收者再分发或转售。

仅使用本工作流制作模型、动画或接受商业委托，不会自动使独立成果适用 GPLv3。若交付物包含本工作流的受保护内容，需另行判断适用条款。角色、原画、素材和 Cubism SDK 的使用与商用权限需分别确认。

## 安装

如果助手已配置读取 `~/.skill`，在 PowerShell 中执行以下命令。私有仓库需要读取权限；已有同名目录时请跳过克隆，保留原文件。

```powershell
git clone https://github.com/Kang0518/image-to-live2d-workflow.git "$HOME\.skill\image-to-live2d-workflow"
```

只做动作评审或交接时，直接读取 [SKILL.md](SKILL.md) 即可。需要实际构建时，按上游指南安装 `image-to-live2d`，准备 C++17 编译器和 Cubism SDK for Native。Windows PowerShell 环境还需 Python 3.12+（x64）；使用浏览器查看器时另备 Cubism SDK for Web。重新加载助手，确认两个 Skill 均可识别。

## 使用示例

**从立绘开始**：附上你有权使用的原图，把文件名换成实际路径。

> 用 $image-to-live2d 检查 character.png 和构建环境，配合 $image-to-live2d-workflow 先输出拆件与补图对照。等我确认后再做眨眼和待机，交付模型 ZIP 和预览视频。

**人设可选**：可以只给动作目标，也可以附上一句性格描述或指定角色卡。详见[人设如何影响表演](references/character-analysis.md#persona)。

> 用 $image-to-live2d-workflow 设计挥手。她平时内向，这次见到久别的朋友格外兴奋。让动作和笑容比平时更明显，结束后回归原有待机。

**换一种角色**：

> 用 $image-to-live2d-workflow 分析这张短发、眼镜、百褶裙角色图。目标是半身问候。列出可见结构、手与眼镜的遮挡风险、最少补图和验证姿态。先不做全身模拟。

**修复已有动作**：提供模型包、基线预览和问题时间点。

> 用 $image-to-live2d-workflow 检查 wave.zip。挥手到 1.2 秒时袖口露缝，请用 $image-to-live2d 在副本上修复。保留参数 ID，对比 1.1、1.2、1.3 秒的画面，并检查回到待机后能否复位。

**跨会话继续**：记录已验收版本、尚未解决的问题、对照帧和下一步。新角色请使用自己的路径和参数，不要套用克里斯的交接记录。

## 按问题查阅

从 [任务导航](SKILL.md) 选读，不必整库加载。新角色先用 [角色分析表](references/character-analysis.md)；修复先用 [诊断表](references/diagnostics.md)。[案例库](references/README.md) 收录具体项目证据，不作为新角色的默认模板。参见 [制作阶段与证据等级](references/workflow.md)：一个项目实测通过，不代表新发型、服装或运行端已经验证。
