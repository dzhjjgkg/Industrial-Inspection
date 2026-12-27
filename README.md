# INSPEC AI · 工业表面缺陷质检台

> 一个完全在浏览器本地运行的工业表面缺陷检测应用：打开网页即可上传工件图片，由 YOLO26n（ONNX）实时完成缺陷定位、分类、OK/NG 判定与质检报告，图片不会上传到服务器。

在线地址：**https://dzhjjgkg.github.io/Industrial-Inspection/**

## 功能

- **真实浏览器端推理**：模型 `models/best.onnx`（约 9.6 MB）由 ONNX Runtime Web（WASM）在访客设备上直接运行，无需后端、无需 GPU、无需安装任何软件。
- **上传即测**：点击「上传图片检测」、把图片拖到画面里，或直接 `Ctrl+V` 粘贴（JPG / PNG / WebP 等，单张 ≤ 8 MB），新工件会进入列表并实时推理、归档。
- **内置 16 张样例**：页面加载后会逐张在后台推理，KPI、缺陷分布、检测记录随结果实时填充。
- **缺陷检测与分类**：定位并分类 3 类钢表面缺陷——划痕 `scratch`、缺角/凹陷 `dent`、污渍/锈斑 `stain`；同时给出 OK / NG 判定、主缺陷类型与严重度。
- **置信度阈值滑条**：实时联动检测框、判定、良率、记录与「与真值一致率」，可直观观察漏检 / 过杀的取舍。
- **质检工作流**：质量总览（KPI + 缺陷类型分布 + 判定构成）、检测记录表、CSV 导出、可打印的质检报告（另存为 PDF）。
- **交互细节**：对比增强（拖动分界线对比原图 / 增强图）、批量复检、键盘 `←` `→` 切换、玻璃质感界面、流光描边按钮、点阵推理加载动效等。

## 默认阈值（0.50）下的实测结果

在 Edge（Chromium，无头模式，单线程 WASM）中对 16 张内置样例实际运行：

| 指标 | 结果 |
|---|---|
| 判定与样本真值一致 | **16 / 16**（12 件缺陷全检出，4 件良品零误报） |
| 合格 / 不合格 | 4 / 12 |
| 缺陷框总数 | 14 |
| 严重度分布 | 4 严重 / 6 一般 / 2 轻微 |
| 单张推理耗时 | 约 0.16–0.61 s（视图片与设备而定） |

> 样例为公开学术数据集中的富缺陷样本，仅用于演示模型能力，不代表真实产线分布或生产精度。

## 技术实现

```
工件图片
  → Canvas 等比缩放 + 灰边 letterbox 到 640×640，BGR/RGB 归一化到 [0,1]，NCHW Float32
  → YOLO26n (best.onnx, 输出 [1, 8, 8400]：4 个框坐标 + 4 个类别分数)
  → 取 scratch / dent / stain 三类分数最高者，置信度 ≥ 0.12 保留
  → 按类别做 NMS（IoU 0.45）
  → 坐标反映射、归一化 → 页面按阈值（默认 0.50）过滤 → OK / NG、严重度、汇总、报告
```

- 推理引擎：`onnxruntime-web@1.31.1` WASM 构建（`vendor/ort/`，自托管，不依赖 CDN），单线程（`numThreads = 1`）以适配 GitHub Pages 的响应头限制。
- 无需 COOP/COEP 头；兼容现代 Chrome / Edge / Firefox / Safari（需支持 WebAssembly）。
- 模型输出共 4 类，第 4 类 `normal_part` 为正常件负类，不计入缺陷。
- 像素重采样使用浏览器 Canvas，与作者原 Python 环境的置信度会有小数点后微小差异，属正常现象；16 张样例的判定结论与原实现一致。

### 严重度规则（页面内置启发式，非训练所得）

- 严重：最大缺陷框面积占比 ≥ 10%，或缺陷数 ≥ 3
- 一般：最大缺陷框面积占比 ≥ 4%，或缺陷数 ≥ 2
- 轻微：其余 NG 情况；合格：无检出缺陷

## 目录结构

```
Industrial-Inspection/
├── index.html                 # 单页应用（含 16 张样例图 base64 与全部逻辑）
├── models/best.onnx           # YOLO26n 缺陷检测模型（约 9.6 MB）
├── vendor/ort/                # ONNX Runtime Web 1.31.1 WASM 构建（自托管）
├── THIRD_PARTY_NOTICES.md     # 第三方来源、许可与署名
├── .nojekyll                  # GitHub Pages：跳过 Jekyll 处理
└── README.md
```

## 本地运行

由于浏览器不允许 `file://` 页面读取模型与 WASM，本地预览请起一个静态服务器：

```bash
# 在仓库根目录
python -m http.server 8080
# 打开 http://127.0.0.1:8080/
```

## 部署到 GitHub Pages

本仓库已按 GitHub Pages 的「分支部署」配置：`main` 分支根目录即站点根目录。如需重新部署：

1. 将改动推送到 `main`；
2. 仓库 **Settings → Pages → Build and deployment**：Source 选 *Deploy from a branch*，Branch 选 `main` / `/ (root)`；
3. 等待 Pages 构建完成，访问 `https://<用户名>.github.io/Industrial-Inspection/`。

## 性能与加载

- 首次访问需下载模型（约 9.6 MB）与 ONNX Runtime WASM（约 15 MB，传输层 gzip 后更小）；之后由浏览器缓存。
- 加载期间画面显示「正在加载模型与推理引擎」，单张推理约 0.2–0.6 秒（桌面 CPU 参考值，设备越弱越慢）。
- 所有推理都在访客设备上完成，服务器只提供静态文件；没有上传接口、没有数据库、没有第三方统计。

## 已知边界

- 模型仅覆盖 3 类钢表面缺陷，使用较少样本（原仓库说明 415 张训练集）训练；换工件材质、换缺陷类型、换打光条件时效果会下降，需要用自己的数据重新训练。
- 批次号、型号、工位、检测时间为示例元数据；「批号信息」为展示位，尚未接入 OCR / MES。
- 报告为 AI 辅助初检结果，不构成正式质量凭证；模型输出存在误检 / 漏检。
- 页面内结构化字段（工单、审签等）为演示用途；批量分析会在后台把全部样例跑一遍，低端设备上可能占用几秒 CPU。

## 来源与许可（简述，详见 THIRD_PARTY_NOTICES.md）

- 模型与应用形态参考：MetalScan —— `13shisan53/YOLO-Scratch-Detection-System`（MIT）；`best.onnx` / `best.pt` 与 16 张样例图来自该仓库。
- 模型：Ultralytics YOLO26n 训练并导出，**AGPL-3.0**；商用或闭源分发需遵循 AGPL-3.0 或取得 Ultralytics 商业授权。
- 训练数据：NEU-DET、GC10-DET 学术研究数据集；样例图版权归原作者，仅用于学习与研究。
- 推理引擎：ONNX Runtime Web 1.31.1（MIT，© Microsoft）。
- 交互参考：LeiBox（`leishifu666/LeiBox`，MIT + Commons Clause）：流光描边（上游 border-beam，MIT © Jakub Antalik / Libraries.dev）、立体按压按钮（少荃）、点阵加载、流体切换胶囊、弹性图片对比（MIT © Lorenzo Cabra / Bencho）。
- 背景视觉：内联 SVG 原创重绘的蓝灰抽象波纹，未使用任何外部图片。
