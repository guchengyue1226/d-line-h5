# 一趟没能抵达终点的地铁

融合新闻互动 H5 · 第一人称 · 双线抉择 · 暗调写实插画

在线地址：<https://guchengyue1226.github.io/d-line-h5/>（GitHub Pages，长期发布，不设到期时间）

## 作品说明

以 2026 年 11 月 25 日纽约地铁 D 线梁杰财遇害事件为新闻蓝本，用第一人称互动叙事呈现车厢环境、当事人处境，以及事件背后的美国地铁治安、贫富差距、住房与精神健康服务问题。所有画面均为自制矢量插画，不含外部图片与音视频文件；声音由 Web Audio 即时合成。

2026 年 12 月改版新增了「打烊之前」序章互动、车厢位置选择与少年车厢段落的手势操作，并重写了配乐：提高整体可听度，移除持续低频轰鸣。两条线路现在拥有不同的过程与结局：

- **A 线（假设分支）**：侧身避让、保持距离。他没有与对方发生正面冲突，也没有回嘴。故事呈现「如果这次退让换来了安全」的可能，同时保留深夜地铁里仍需提防陌生人的不安。**A 线不是真实案情。**
- **B 线（真实走向）**：止步、抬手、开口制止，冲突升级。依公开报道合流至站台遇袭、昏迷、抢救无效、法医判定他杀的经过。**B 线对应公开报道中的真实经过。**

两条线路任一结局都会解锁同一份新闻档案。档案中的数据、事实与来源未作改动，数据截至 2026 年 12 月 20 日。

## 怎么玩

- 建议开启声音并佩戴耳机。右上角可静音，不提供音量滑杆。
- 序章在厨房画面点击三个标记完成下班前的动作。
- 车厢内可左右拖动环视，先选一个位置，再点击五个数字标记查看细节。
- 少年车厢段有四次手势：下滑压低帽檐、右滑移开视线、左滑保持距离、长按握紧吊环；动作不对会原地提示重试，不影响剧情走向。
- 最后在「侧身避让」与「开口对峙」两张卡面之间选择：左滑进入 A 线，长按进入 B 线。
- 阅读完整 H5 约需 6 分钟。如要通过另一条线体验，可在对应结局页再次进入。

## 内容与伦理

- 不呈现殴打、血腥、受伤或死亡画面，只用现场环境、声音与文字推进。
- 不公开未成年嫌疑人姓名或面容。情节依据公开报道与庭审信息叙事化重构；人物内心独白不是当事人原话。
- 案件仍在审理中，所有被告在依法判决前应视为无罪。
- 数据与事实来源：AP、纽约时报中文网、DW 中文、The Guardian、ABC7NY、AMNY、The City Reporter、NYC Comptroller、AAA 等，完整链接列在 H5 的「新闻档案」中。
- 关于穷困与美国地铁的公开数据：NYC Comptroller《Safer for All》（2025-01-13）、《Recent Trends in Personal Income & Wage Inequality》（2026-09-02），以及 AAA《Your Driving Costs 2025》。2024 年 1 月纽约市露宿者统计为 4,140 人，比 2021 年增加 75%，约 24% 被估计患有严重精神疾病；2024 年统计显示近 2,000 人常住地铁系统。

## 本地构建与测试

```powershell
cd E:\DSH\subway_h5
node build.mjs                 # 生成单文件 dist/index.html（约 180 KB）
node qa.mjs                    # Playwright + 本机 Chrome；默认走 http://127.0.0.1:8800/
node verify-qr.mjs             # 用 jsQR 解码校验二维码 PNG
```

`qa.mjs` 覆盖 390×844 与 360×640 两个尺寸，包括完整 A 线、重走 B 线、手势失败重试、两处结局、档案解锁与刷新后持久化。Web 服务器可用 `python -m http.server 8800 --directory dist --bind 127.0.0.1` 启动。

线上回归可通过环境变量指向 GitHub Pages 地址：

```powershell
$env:H5_URL = 'https://guchengyue1226.github.io/d-line-h5/'
node qa.mjs
```

2026-12-21 已在上述线上地址完整运行两轮尺寸回归，全部断言通过、无浏览器错误。

## 部署与二维码

- 公网发布使用 GitHub Pages（公开仓库 [guchengyue1226/d-line-h5](https://github.com/guchengyue1226/d-line-h5)，发布分支 `main` 根目录），页面不设到期时间。
- 二维码与海报位于 `deliverables/`：`qr-code.png`（1600×1600）、`qr-code-bw.png`（1600×1600 黑白）、`qr-poster.png`（2400×3360）、`qr-poster.html`、`qr-verification.json`。
- 三个二维码文件指向同一个 GitHub Pages 地址。`verify-qr.mjs` 会在多种缩放尺寸下解码，结果写入 `qr-verification.json`。

## 目录

- `src/template.html`、`src/symbols.svg`、`src/style.css`、`src/app.js`：源文件
- `dist/index.html`：可直接打开的单文件成品
- `build.mjs`：把模板、SVG、样式和脚本内联为单文件
- `qa.mjs`、`qa/`：浏览器回归脚本与截图
- `deliverables/`：最终二维码、海报和校验结果
- `tools/`：GitHub 设备码登录与 Pages 部署脚本（不包含令牌）
- `deploy.json`：当前 GitHub Pages 发布记录（不含令牌）
- `deploy.ship-page.json`：此前 ship.page 试发布记录（旧链接，仅留档，二维码不使用）
