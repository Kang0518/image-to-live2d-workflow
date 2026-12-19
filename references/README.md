# 项目定位和跨会话接力

克里斯项目：`D:\VTP\Kerusitina\makise_kurisu_live2d`。先从项目最新交接确认实际基线，不以最大编号推断。仅当需要 V9 细节且项目交接缺失时查 [历史快照](current-project-handoff.md)，两份不重复读。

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

接力补充 Skill 时，只将本会话验证过的可复用经验合并到相应主题，去重，不复制聊天记录。项目状态写回项目交接稿，格式：版本/take｜改动与原因｜证据路径及帧号｜已测/未测｜下一步。不同会话不要互相覆盖；保存前重读目标段落。若增加新主题，在入口加一行导航；同步唯一 SKILL_OVERVIEW.md 并校验。
