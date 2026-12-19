# 角色案例：克里斯（历史工程，非默认模板）

## V19.10 双手平行全身版（已验收案例，非通用参数）
- 定位：`work/v1910/README.md`、`work/v1910/D.json`、`work/delivery-v1910/DesktopPetKurisu1910.exe`。点击 ID `parallel192`，与普通版 `parallel` 分开。4.4 秒、30 fps，完整预览第 20 帧点击；只对原片使用此偏移。验收不等于部署。
- 按缺陷回查 `work/`：跨步与接地看 `v196/ground.py`；头形对比看 `v1972/compare.py`；右袖收回原片第 114–116 帧断缝看 `v1910/strike.py` 的 `ParamJointFix`。修补曾误伤普通版，保留旧分支后通过回归。此处按该动作估算袖管方向，不是通用肘点求解器。
- 起甩看 `review-1910/storm/onset.mp4`（原片 63–87 帧慢放三轮），整体看 `full.mp4`。A 复用 V19.9 原片，B 拆束与原发让位，C 加速和拖尾，D 加前发与领带。`v1910/storm_layers.py` 拆 Wisp、UpperLock、LowerLock，`flow.py` 从 `../v199/D.json` 派生；`tracks.cjs` 更新复位表。旧版截图不是当前交付。
- 证据：`v1910/reg.log` 的 287 个旧动作采样、`v1910/check.log` 的六个待机入口及取消、`delivery-v1910/integration.log` 的独立宿主记录。续作另开副本，保留已验收的头身、袖管、手型、腿部与衣发；新会话仍以项目最新交接为准。

## V15.3 挥手实例（项目专用）
项目内先查 `HANDOFF-NEXT.md`，技术细节按需查 `HANDOFF-V15.3.md`。`reference/v15/` 的 08 只看受力，08b 第 4 格取腋下压褶，勿混用 V5 编号。`work/v153/` 中 `motion.py` 看合成角与阻尼烘焙，`linkage.py` 看深弯轮廓和肩缝，`build.py` 看手型及袖口。构建会从 V13 复制资源、重写非挥手动作，挥手底稿取 V15.2；新增动作前先核对输入与输出，防止覆盖后续版本。

`work/review-153/` 先看 `tracking.png`，再按需看 `compare.mp4` 或 `stages-slow.mp4`。重点查内挥约 1.9–2.17 秒的角度抵消、外挥约 2.7–2.93 秒的位移尖峰。用户认可改善；Core 和桌宠 viewer 已测，不代表 C# 菜单、点击中断或其他动作已验收。

## 历史实例
V7.1/20 肘部连续 → V8/22 袖身惯性 → V9/27、take v9c 翻腕与错峰。V9 的 `work/review-09/wrist.png`、`transitions.png` 是低成本定位图；挥手 F14–15 仍有切图感，表演与纵深待改善。标准动作见 `work/builder-27/rigpack/score.py`，连演见 `work/actions_v9.py`。这些是历史示例，不是其他模型的默认值。


## 旧工程符号与素材索引
历史实例（仅 V5 编号）：`reference/v5/`，选片记录 `work/selection-v5/selection.md`，提取示例 `work/revise_v5.py`。画面右侧是角色左手。腕部先看 04b、袖口看 08b、肩袖看 07b。

- 旧绑定与手型查 `whole.py`、`elbow.py`、`hair.py`、`pieces.py`、`digits.py`、`make_motion.py`。`Wrist` 管角度，`PalmRoll` 管掌宽投影，`CuffTwist` 延迟响应，`SleeveLag/Ripple` 管袖身。`ParamSignL/R` 选图，Grip、Curl/Fan 管收指，左右不一定都有 `HandTurn`。
- 更早版本见 [V9 快照](kurisu-v9.md)。以下命令依赖当时项目，保留政策以当前授权为准。

## 克里斯工程实例（历史编号构建流程；新版先查项目交接）
在项目根执行 `. ./work/env.ps1`，确认 `$py`、`$skill`、UCRT64 与 Native SDK。先查已验收编号和空闲编号；从选定基线复制 builder、ready 到新编号，保留 art。不要直接重跑旧补丁：`revise_v9.py` 从 22 开始，`release-v9.ps1` 等含固定路径。仅改动作可先用独立 take 试播。

```powershell
# $base、$n 为已确认的基线和新构建编号，新副本已编辑
& $py -B "work/builder-$n/produce.py" "work/ready-$n/project.json" --out "work/run-$n" --size 960 --baseline "work/run-$base/contract.json"
if ($LASTEXITCODE -or !(Test-Path "work/run-$n/contract.json")) { throw '先定位构建或回归错误' }
```

按新路径改写动作与打包脚本副本，核对 build、take、delivery、review 和比较源。生成 custom 动作 → edition 合包 → 桌宠派生包 → audition 开物理和代表表情组合 → verify-sample。旧验收点消失时检查是否漏跟踪隐藏手型，不删断言。历史清理工具 `retention.py --keep` 仅供定位，不默认执行。

- `work/test-core.cjs`、`work/test-pet-v4.cjs`、`work/stress9.cjs` 先核对路径和参数。区分 Web viewer 模拟消息桥与完整 C# 宿主。未经授权不部署。
