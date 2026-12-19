# image-to-live2d-workflow

一个用于 Live2D 桌宠的制作与验收 Skill。它让助手先确定已通过验收的版本，再针对具体画面调整动作，最后用相同时间点的预览对比结果。它本身不生成模型。

## 致谢与引用

特别感谢 **mvrks-inc 团队及所有贡献者**开发的 [image-to-live2d](https://github.com/mvrks-inc/image-to-live2d)。从单张立绘拆件、补画遮挡区域到构建 Cubism 运行时模型和预览动作，这些能力让我们能逐帧检查桌宠的实际表现。

本仓库是独立的配套工作流，补充了克里斯项目中的动作精修、回归检查和交接经验，不是上游官方版本。上游工具请单独安装，参见[英文使用指南](https://github.com/mvrks-inc/image-to-live2d/blob/main/README.en.md)和[上游 Apache-2.0 许可证](https://github.com/mvrks-inc/image-to-live2d/blob/main/LICENSE)。本仓库不附带上游程序、Cubism SDK 或角色素材。

## 安装

如果助手已配置读取 `~/.skill`，在 PowerShell 中执行以下命令。私有仓库需要读取权限；已有同名目录时请跳过克隆，保留原文件。

```powershell
git clone https://github.com/Kang0518/image-to-live2d-workflow.git "$HOME\.skill\image-to-live2d-workflow"
```

只做动作评审或交接时，直接读取 [SKILL.md](SKILL.md) 即可。需要实际构建时，按上游指南安装 `image-to-live2d`，准备 C++17 编译器和 Cubism SDK for Native。Windows PowerShell 环境还需 Python 3.12+（x64）；使用浏览器查看器时另备 Cubism SDK for Web。重新加载助手，确认两个 Skill 均可识别。

## 使用示例

**从立绘开始**：附上你有权使用的原图，把文件名换成实际路径。

> 用 $image-to-live2d 检查 character.png 和构建环境，配合 $image-to-live2d-workflow 先输出拆件与补图对照。等我确认后再做眨眼和待机，交付模型 ZIP 和预览视频。

**修复已有动作**：提供模型包、基线预览和问题时间点。

> 用 $image-to-live2d-workflow 检查 wave.zip。挥手到 1.2 秒时袖口露缝，请用 $image-to-live2d 在副本上修复。保留参数 ID，对比 1.1、1.2、1.3 秒的画面，并检查回到待机后能否复位。

**跨会话继续**：记录已验收版本、尚未解决的问题、对照帧和下一步。新角色请使用自己的路径和参数，不要套用克里斯的交接记录。

## 按问题查阅

[素材拆件](references/art.md) · [绑定与动作](references/motion.md) · [衣发惯性](references/secondary.md) · [交付验收](references/release.md) · [项目交接](references/README.md)
