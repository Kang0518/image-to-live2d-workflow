# 牧濑红莉栖桌宠 Live2D：V9 → V10 交接稿

更新时间：2026-12-17  
项目根目录：`D:\VTP\Kerusitina\makise_kurisu_live2d`  
V9 当前正式候选：构建编号 **27**，动作用 `v9c`。

## 给新会话的任务

继续完善 V9，制作 V10。目标不是继续堆骨骼或只把曲线做得更平滑，而是让动作显得有意图、有预备、有重心变化、有表情回应，消除用户描述的“僵硬的流畅 / 丧尸感”。用户接受这个方向，要求后续会话完成。

重点优先级：

1. **角色表演与视线**：动作前视线先找到目标，头、肩、肘、腕、手指依次响应；表情随动作变化，并有眨眼、停顿、回看或收势。避免身体动作很积极、脸仍是默认呆滞表情。
2. **手掌翻转中间态**：挥手第 14～15 帧仍能察觉掌心/手背绘制切换。V9 通过缩窄和 `ParamPalmRollL` 缓和，但不是完整的连续三维翻腕。避免掌心突然朝上；考虑可用的侧手绘制、中间手型/过渡轮廓和准确的换图时机，不要把离散 `ParamSign` 当连续数值插值。
3. **手臂的空间纵深**：目前大多是二维转动、网格翘曲和透视缩短。改善抬手/挥手时肘、前臂与掌根的体积感和前后关系，避免整条前臂带着手掌一起平移。
4. **手腕与袖口**：手腕不能像一根铰链带动手掌；掌根、腕口、袖口的形变应连续且有轻微滞后，避免断裂、夹扁、超出袖口或绘制穿插。
5. **真实节奏**：加入轻微预备、速度不对称、错峰、停顿和独立回程。避免夸张反弹和机械的规律摆动。动作应自然、克制，贴合牧濑红莉栖的性格。

优先复查动作：挥手、挥指、比耶，以及抱胸 → 叉腰 → 托腮的连演。三连动作要检查切手型发生在腰侧的准备阶段，而不是手已贴近脸时突然换图。

## 当前模型及历史

- V7.1：构建 20，关节连续性版本，用户认可。
- V8：构建 22，增加袖子布料动态惯性，用户认可。
- V9：构建 27，增加手腕掌根/袖口随动和错峰表演尝试。它是当前候选基线，但未解决全部问题。
- 历史版本和试验目录都在 `work/` 中；不要覆盖 V7.1、V8 或 V9。
- 工作区不是 Git 仓库。
- 不要把开发模型自动替换进桌宠工程正式资源目录；用户先前并未授权替换。
- 对话使用中文，用户偏好直接实施、实际回放、逐帧局部比较和坦率指出不足。

## V9 可用交付

根目录：`work/delivery-v9/`

- `MakiseKurisu-Desktop-v9.zip`：适配桌宠的模型包。
- `MakiseKurisu-model.zip`：标准模型包。
- `V9-layers.zip`：分层 PSD、贴图、参数和有限的更改源码。它**不是** Cubism Editor `.cmo3`。

已生成的动态验收材料在 `work/review-09/`：

- `wave-compare.gif`：V8/V9 挥手对比。
- `gestures-compare.mp4`、`gestures-half.mp4`：挥手、挥指、比耶对比。
- `wrist.png`：几个挥手时刻的手腕局部图。
- `three-poses.gif`：抱胸→叉腰→托腮。
- `v8-v9.mp4`：三连动作对比。
- `transitions.png`：三连动作关键帧。
- `reel.mp4`：动作验收总览。
- `desktop-check.json`、`desktop-*.png`：桌宠网页运行时检查。

## V9 文件和构建流程

从项目根目录的 PowerShell 执行：

```powershell
cd D:\VTP\Kerusitina\makise_kurisu_live2d
. ./work/env.ps1
```

`work/env.ps1` 设置 `$py`、`$skill`、UCRT64 PATH 和项目工作目录。

核心源文件：

- `work/ready-27/project.json`：V9 角色、肢体、贴图、动作指导配置。
- `work/builder-27/rigpack/score.py`：动作评分、骨骼轨迹、V9 表演节奏和挥手腕部补偿。
- `work/builder-27/rigpack/whole.py`：手腕、手掌和袖口局部变形；另含 V8 布料形变。
- `work/builder-27/rigpack/visibility.py`：V9 侧手轮廓及手指跟踪验收。
- `work/builder-27/rigpack/pieces.py`、`digits.py`：手型库、握力和五指控制。
- `work/revise_v9.py`：从 V8（构建 22）复制后制作 V9 构建配置的脚本。
- `work/actions_v9.py`：生成四个 custom 动作，含三连动作姿势。
- `work/choreo-v9c/`：V9 最终动作 motion3 JSON、动作清单和关键帧源数据。
- `work/run-27/`：正式 V9 构建、SDK 预览和 `contract.json`，该目录已 retention keep。
- `work/delivery-v9/`：正式包。

如果要构建新编号（例如 28），先查看 `work/revise_v9.py`、对应 `builder-27/produce.py` 与 baseline 行为。按项目既有流程从 V9 工作副本制作新工作副本；新输出目录必须独立。可以参考 `work/build9.ps1`、`work/release-v9.ps1` 和 `work/validate9.ps1`，但这些脚本硬编码了 27/V9，不能不检查就直接重复使用。

## 参考素材

- 动作参考：`reference/Gemini_Generated_Gif_eszkc1eszkc1eszk.gif`（用户提供的三姿势过渡参考）。
- 角色底图：`reference/kurisu_base.jpg`。
- V5/手腕和袖口绘制素材：`reference/v5/`。
- 之前选片和验收参考：`work/selection-v5/selection.md`、`work/04bgrid.png`、`work/08bgrid.png`、`work/07bgrid.png`。

## V9 已完成与验证

构建 27 验收输出报告：96 个参数、181 个 ArtMesh、7 个物理组、8 个表情、12 个动作。已检查：

- Cubism SDK 回放全部 12/12 动作；模型生成器的翻三角候选为 0。
- 10 组表情/动作配对，779 帧通过 SDK 验收。
- 桌宠项目 Web 运行时加载成功，表情、动作和头部/身体点击响应通过。
- 参数极值网格压力检查约 45,187,128 个三角形样本通过，最小保留面积比约 0.1057。
- SDK physics 与模型包一致；保留 V8 的袖子惯性物理链。

解释限制：这些检查证明文件可加载、运动可播放、采样网格未翻面，不等于动作已达到满意的美术质量。V9 总览/逐帧检查发现手掌换图、面部表演和手臂纵深仍不足。没有完整启动 C# 桌宠宿主进行端到端桌面交互。

## V10 开工前的具体检查顺序

1. 先看 `work/review-09/wave-compare.gif`、`wrist.png`、`three-poses.gif` 和 `transitions.png`，再逐帧检查对应 mp4。不要只依据 JSON 参数猜画面。
2. 读取 `work/ready-27/project.json` 的 `actions.wave`、`actions.emphasize`、`actions.excited` 指导和 `work/choreo-v9c/source.json`。判断手型切换为何还会显形，以及视线/表情是否与意图一致。
3. 在新版本中优先通过参数轨迹、视线和身体节奏解决表演；若翻掌本质由缺少侧视素材造成，应明确记录素材限制，优先复用已有 `Side`/`PointSide` 资产，必要时提出最少量的补素材需求，不要用过度网格扭曲伪造完全三维效果。
4. 生成 V10 实际 SDK 回放、关键帧接触表和 V9/V10 并排对比。必须自己看结果，验证切图、手腕/袖口、表情/视线和回程，不要只报告构建通过。
5. 测试仅需按项目制作流程做模型构建与验收（用户此前持续要求可运行模型），但不要运行会改动桌宠生产工程文件的部署操作。

## 桌宠工程位置

`D:\C_project\CSharp_Desktop_Pet`，运行时目录为 `Resources\Live2DRuntime`。V9 曾通过它的 Web viewer 与 Cubism Core 5.1 做本地无网络加载和动作试播。新会话若无法找到上下文，可阅读 `work/test-pet-v4.cjs`、`work/test-core.cjs`、`work/validate9.ps1`；运行时测试可能依赖该路径、MS Edge、Node 依赖和 Playwright。
