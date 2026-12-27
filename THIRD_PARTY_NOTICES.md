# Third-Party Notices & Attribution

本仓库的网页界面代码为原创；以下第三方组件、模型、数据与设计参考遵循各自许可。若您是权利人并认为署名或使用方式需要调整，请通过 Issue 联系。

## 1. 模型权重 `models/best.onnx`

- **来源**：`13shisan53/YOLO-Scratch-Detection-System`（MetalScan，<https://github.com/13shisan53/YOLO-Scratch-Detection-System>，代码 MIT）中的 `weights/best.onnx`（与 `best.pt` 同源）。
- **训练框架 / 许可**：由 Ultralytics YOLO26n 训练导出。ONNX 元数据标注许可为 **AGPL-3.0**（<https://www.ultralytics.com/license>）；按 Ultralytics 的许可口径，基于其代码训练/导出的模型受 AGPL-3.0 约束。商用或闭源分发需遵循 AGPL-3.0（本仓库即应用源码所在处）或向 Ultralytics 购买商业授权。
- **原仓库说明**：验证集 mAP50 = 0.874（作者自报，本项目未独立复测）；训练集 415 张（作者说明经标注内容校验）。本项目仅将模型用于学习、研究与演示。
- **训练数据**：NEU-DET（东北大学热轧钢带表面缺陷数据集）与 GC10-DET（钢材表面缺陷数据集）。相关数据集用于学术研究，版权归原机构/作者所有。

## 2. 样例图片（16 张，内嵌于 `index.html`）

- 来自上述 MetalScan 仓库的 `dataset_samples/`（scratch / dent / stain / normal_part 各 4 张），原始来源为 NEU-DET 与 GC10-DET 的公开样例。
- 仅用于本应用的功能演示；如用于其他用途，请自行核对原始数据集的许可与引用要求。

## 3. ONNX Runtime Web 1.31.1（`vendor/ort/`）

- 文件：`ort.wasm.min.js`、`ort-wasm-simd-threaded.mjs`、`ort-wasm-simd-threaded.wasm`
- 许可：MIT License，Copyright (c) Microsoft Corporation。
- 来源：<https://www.npmjs.com/package/onnxruntime-web>（v1.31.1，取自其 npm 发行包的 `dist/`）。

## 4. 交互设计参考：LeiBox

- 项目：`leishifu666/LeiBox`（<https://github.com/leishifu666/LeiBox>），许可：MIT + Commons Clause License Condition v1.0（Copyright (c) 2026 David Haz）。
- 本页面以原生 CSS/JS 重写并适配了以下交互思路，未整包再分发其组件源码：
  - **流光描边 border-beam**（设计/上游：border-beam，MIT，Copyright (c) 2026 Jakub Antalik / Libraries.dev）
  - **立体按压按钮 tactile-push-button**（社区投稿：少荃）
  - **点阵加载 ai-generating**（20×20 点阵、双焦点呼吸）
  - **流体提示气泡 fluid-tooltip** → 样例库筛选的滑动胶囊
  - **弹性图片对比 image-compare**（MIT，Copyright (c) 2026 Lorenzo Cabra；adapted from Bencho）→「对比增强」拖拽分界线
- 页面页脚与「使用说明」弹窗内已保留上述署名。

## 5. 字体（`vendor/fonts/`）

- **IBM Plex Sans**（400 / 500 / 600）与 **IBM Plex Mono**（400 / 500），文件为拉丁字符子集 woff2：`ibm-plex-sans-400.woff2`、`ibm-plex-sans-500.woff2`、`ibm-plex-sans-600.woff2`、`ibm-plex-mono-400.woff2`、`ibm-plex-mono-500.woff2`。
- 许可：**SIL Open Font License 1.1**（Copyright © IBM Corp.）；来源为 Fontsource 分发的 Google Fonts 子集（`@fontsource/ibm-plex-sans`、`@fontsource/ibm-plex-mono`）。
- 中文与未覆盖字符回退到访问者设备的系统字体（PingFang SC / HarmonyOS Sans SC / Microsoft YaHei / Noto Sans SC 等）。字体随本站自托管，不产生任何第三方请求。

## 6. 背景视觉与其他

- 背景为内联 SVG 原创重绘的蓝灰抽象波纹（渐变、层叠曲线与等高线由页面生成），未拷贝任何外部图片或水印素材。
- 无统计脚本、无广告、无第三方请求。
- 界面视觉体系（"检测台"主题）在自研基础上参考了公开的设计方法论文档 Impeccable（`pbakaus/impeccable`，Apache-2.0）中的可用性、对比度与排版检查项；未复用其任何代码或资产。

## 7. 免责声明

本项目为学习与研究用途的 AI 质检演示应用，不是经过认证的质量检测系统。模型输出受训练数据、拍摄条件与设备性能影响，可能存在误检或漏检；任何生产、质量判定或安全相关决策请以正式质检流程与人工复核为准。
