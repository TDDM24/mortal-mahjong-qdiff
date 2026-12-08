# Release v1.0.1（Windows 桌面版修复）

> 用途：GitHub Release `v1.0.1` 正文。整段复制粘贴即可。
> 说明：这次只动桌面版，**安卓 APK 无变化**，仍用 v1.0.0 那个文件。

---

Windows 桌面版 v1.0.1：修两个会让工具「看起来坏了」的问题。

## 下载

| 文件 | 说明 |
|---|---|
| `麻将记录-win-1.0.1.zip` | Windows 桌面版，解压即用（约 215 MB，自带 Python 与界面库） |

安卓版没有变化，继续用 [v1.0.0](https://github.com/TDDM24/mortal-mahjong-qdiff/releases/tag/v1.0.0) 里的 `mahjong-record-Android-1.0.0.apk`。

## 修了什么

### 1. 内嵌复盘页过不了人机验证

点「复盘」时打开的 mjai 页面会卡在 hCaptcha，反复重试也过不去。

原因有两个，叠在一起：

- 发布版启动参数里写死了 `--disable-gpu --disable-gpu-compositing`，`QT_OPENGL=software` —— 内嵌浏览器拿不到 WebGL（`canvas.getContext('webgl2')` 返回 `null`），而 hCaptcha 要靠 WebGL / canvas 指纹来判定「这是真人」。
- 代码把 UA 伪造成了 `Chrome/158.0.0.0`，但实际内核是 Chromium 140 —— UA 比内核新 18 个版本，风控直接判异常。

改法：默认只保留 `--no-sandbox`（它跟渲染无关，是让 QtWebEngine 能起子进程用的），不再禁用 GPU；UA 不再覆盖，让引擎自报。白屏的机器仍可回退：设环境变量 `MAHJONG_SOFTWARE_GL=1` 就切回旧的软件渲染。

### 2. 日志无限递归刷屏

日志文件里会刷出成千上万行 `ERROR stdout: … ERROR stdout: …`，越滚越大。

根因是 `--windowed` 模式下 `sys.stderr` 被换成了写日志的流，而日志系统又往 stderr 挂了一个 handler —— 自己喂自己，无限递归。

改法：给日志流加标记与线程本地防重入；检测到 stderr 已经是日志流时，不再往 stderr 挂 handler。实测：同样的噪声输入，日志 387 字节，嵌套计数 0。

## 三条自验

```bash
node test/test_golden.js
# PASS 429 个字段全部一致（容差 0.000001）

python3 research/analysis.py --md results_check.md
# 与 research/results.md 逐字一致

python3 -c "import sys;sys.path.insert(0,'desktop');import mr,json;r=json.load(open('desktop/reports/0b0d6c2336b144eb.json'));s=mr.summary(mr.analyze(r));print(s['loss'],s['severe'],mr.final_scores(r))"
# 9.9885 1.6304 (26900, 3)
```

计算核心这次**没有改动**，三条自验的结果与 v1.0.0 相同。

## Windows 用法

1. 解压到任意目录（不要放在压缩包里直接双击）
2. 如果系统提示「已阻止」，先双击同目录的 `解除锁定.bat`
3. 双击 `麻将记录.exe`；SmartScreen 提示时点「更多信息 → 仍要运行」

## 已知限制

- 桌面版仍需在内嵌页面里完成一次人机验证才能抓取报告；如果所在网络访问 hCaptcha 不畅，建议改用「按 ID 抓取」或在手机上用安卓版记录
- 账密敏感：不要把自己的 Mortal 账号分享给他人
