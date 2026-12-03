<div align="center">

# 🀄 麻将记录 · Mortal Q-diff

**把 Mortal 的逐手分析，变成能追踪、能检验的进步曲线**

*Turn Mortal's per-move Q-values into trackable, testable skill metrics for Riichi Mahjong (Tenhou / Mahjong Soul).*

[![Release](https://img.shields.io/github/v/release/TDDM24/mortal-mahjong-qdiff)](../../releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84)](../../releases)
[![Windows](https://img.shields.io/badge/Windows-zip-0078D4)](../../releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[下载](../../releases) · [三步上手](#三步上手) · [指标与证据等级](#你会看到什么) · [**参与研究 · 填问卷**](https://wj.qq.com/s2/28924176/j3be/) · [研究细节](research/README.md)

<img src="docs/images/record.png" width="230"> <img src="docs/images/list.png" width="230"> <img src="docs/images/detail.png" width="230">

</div>

---

## 它解决什么问题

Mortal 会告诉你**每一手**哪里打得不好。但打了 50 场之后，你真正想知道的是：

- 我最常犯的是哪一类错？
- 这周比上周进步了，还是只是运气好？
- 该先练牌效，还是先练防守？

这个工具把每场的 Mortal 报告**存在本地**，汇总成几个指标，并且**公开检验这些指标到底测不测得出水平**——哪些有证据、哪些还没有，都写在下面，数据和脚本都能复现。

## 三步上手

1. 从 [Releases](../../releases) 下载安卓 APK（`mahjong-record-Android-1.0.0.apk`）或 Windows 包
2. 在 [mjai.ekyu.moe](https://mjai.ekyu.moe) 提交一场天凤 / 雀魂牌谱
3. 把牌谱链接粘进 App，点「取报告并记录」

报告原文会一起存进本地。**mjai 服务器只保留 15 天，存档后过期也能重算。**

## 你会看到什么

| 指标 | 一句话 | 证据等级 |
|---|---|---|
| **严重失误** | 每 100 手里，比 Mortal 首选差 ≥1.0 的手数 | 🟡 探索性：单人数据里最强的信号，待多人验证 |
| **压力分数** | 被立直 / 隐形听牌威胁时，每 100 次决策的失分 | 🟡 探索性 |
| 合计失分 | 所有决策的平均差距（每 100 手） | ⚪ 尚无证据 |
| 每 100 次牌效决策 | 只看牌效类决策 | ⚪ 尚无证据 |
| 每 100 次防守决策 | 只看防守类决策 | ⚪ 尚无证据 |

> 🟡 一名玩家 48 场里与成绩相关，但阈值是在同一批数据上选的，多重比较校正后不过 0.05。⚪ 目前数据分辨不出，**不代表不重要**。
> 单场数字波动很大（严重失误每场 sd≈1.1），**看 20 场以上的平均**，别被一场带偏。

分类优先级：立直判断 → 鸣牌判断 → 防守 → 副露压力下 → 牌效；和了单列一类，不计入五项。

<details>
<summary>桌面版截图（Windows / macOS，PySide6）</summary>

| 记录 | 数据表 |
|---|---|
| ![桌面记录](docs/images/desktop-record.png) | ![桌面数据](docs/images/desktop-data.png) |

桌面版能批量记录、做牌效审计、导出 Excel，数据存在本地 SQLite。详见 [`desktop/README.md`](desktop/README.md)。

</details>

## 研究现状

在一名玩家 2026-10-31 至 11-24 的 48 场里：

| 指标 | 与单场得点的 r | 95% CI | 原始 p | Holm 校正 p |
|---|---|---|---|---|
| 严重失误 | −0.38 | [−0.60, −0.10] | 0.008 | 0.061 |
| 压力分数 | −0.34 | [−0.57, −0.06] | 0.018 | 0.125 |
| 合计失分 | −0.24 | [−0.49, +0.04] | 0.096 | 0.569 |
| 每 100 次防守决策 | −0.11 | [−0.38, +0.18] | 0.465 | 1.000 |
| 每 100 次牌效决策 | −0.02 | [−0.30, +0.27] | 0.919 | 1.000 |

- 严重失误在控制对手强度、桌型、被立直次数后方向和大小都不变（按天聚类回归 β≈−13 ~ −15 得点 / 每 1 分）。
- 但阈值 1.0 是在同一批数据上从 6 档里选出的，所以这批数据只能**提出假设**，不能自己证明它。
- 「牌效测不出关系」只说明这批数据没证明它重要：单人的牌效变化范围窄，区间还覆盖着中等效应。

完整统计、样本口径变化、下一阶段的验证方案见 [`research/`](research/README.md)。

## 参与研究 🙋

我们想回答：**不同段位的玩家，差距主要在牌效、防守，还是大错？** 一个人的数据回答不了，需要不同段位的玩家一起。

- **你需要做**：
  1. 用本 App 记录最近连续 20 场
  2. App「设置」→「导出备份 JSON」，得到一个 `.json.gz` 文件
  3. 填 2 分钟问卷，并在问卷里上传这个文件
- **你会得到**：一份个人报告——你的指标要多少场才稳定、和同段位比在哪、最常见的几类大错
- **隐私**：只存玩家 id 和报告数据，不存姓名；只按段位汇总发表；可随时要求删除

👉 **[填写问卷](https://wj.qq.com/s2/28924176/j3be/)**（腾讯问卷）。有问题可以在 [Issues](../../issues) 留言。

## 开发者

<details>
<summary>校验计算核 / 打包 / 复现研究</summary>

```bash
# 计算核金标准（无需依赖）
cd app
node test/test_golden.js     # 期望：429 个字段全部一致
node test/test_filter.js && node test/test_chunk.js && node test/test_backup.js
```

```bash
# 桌面版
cd desktop
pip install -r requirements.txt
python main_qt.py            # 跑源码；build_win.bat / build_mac.sh 打包
```

```bash
# 复现研究结果
cd research
pip install -r requirements.txt
python3 analysis.py --md results.md   # 输出应与仓库里的 results.md 一致
```

- 安卓打包需自备 keystore（仓库不含签名文件），见 [`docs/构建与签名.md`](docs/构建与签名.md) 与 `app/docs/ANDROID_BUILD.md`
- JS 与 Python 两份计算核在同一份报告上 429 个字段逐位一致；127 份真实报告、19,327 个决策点做过回归校验
- Windows 下中文文件名乱码可先执行 `git config core.quotepath false`

```
.
├── app/         安卓 / 网页版：web/（前端与计算核）+ android/（Capacitor）+ test/
├── desktop/     桌面版：mr.py / core.py / effaudit.py / fastsh.py / main_qt.py
├── research/    数据集、分析脚本、论文、预登记方案、研究日志
└── docs/        历次代码审计与修复记录、构建说明
```

</details>

## 已知限制

- 只支持四人麻将；三麻报告会直接报错
- 依赖 Mortal 报告（`details[0]` 视为最优）；Mortal 本身不是真值
- 振听（同巡 / 立直后）未建模，只做现物与筋的判断
- 每场需要在 mjai.ekyu.moe 手动提交一次（过验证码）
- macOS 暂无打包好的 Release，请跑源码

## 许可

MIT，见 [LICENSE](LICENSE)。研究数据来自作者本人的对局并已去标识；牌谱版权归天凤 / 雀魂。
