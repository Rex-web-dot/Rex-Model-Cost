![Rex Model Cost](cover.svg)

# Rex Model Cost · 3D 模型成本助手

使用 CAD 导出的零件净体积，按材料和用量估算每套成本。

[下载 ZIP](https://github.com/Rex-web-dot/Rex-Model-Cost/archive/refs/heads/main.zip) · [English](#english) · [MIT](LICENSE)

## 运行演示

解压后用现代浏览器打开 `index.html`。无需安装依赖或输入 API 密钥。

**导出体积 → 逐件核算 → 汇总成本**

示例净重共 138 g。材料费 (1.68 + 1.62) × 1.05 = 3.465，加 2 后是 5.465。结果按两位小数显示。只接受手动输入的体积数据，不解析 CAD 文件。

请仅使用脱敏数据。计算在浏览器内完成，页面不主动保存输入。

## 智能体使用

复制 [PROMPT.md](PROMPT.md) 到你选择的 AI 助手，再按需提供脱敏材料。网页用于本地计算和检查，不调用模型。只有你主动发给外部助手的内容才进入其对话。

## English

CAD parts cost estimator. Download the ZIP, extract it and open `index.html` in a modern browser. The UI is in Simplified Chinese. No server or installation is needed.

Enter net part volumes from CAD, density, price per kg and quantity. The example gives 138 g and 5.465 before display rounding. Extra stock is a percentage of net mass. This tool does not parse CAD files or issue quotes. Copy [the Chinese prompt](PROMPT.md) into an assistant of your choice for AI analysis. The browser demo uses deterministic calculations and calls no AI service.

Use anonymized examples only. [MIT license](LICENSE).
