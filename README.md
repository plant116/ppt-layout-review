# PPT 一键排版优化与审阅助手

![PPT 一键排版优化与审阅助手产品预览](assets/cover.png)

五页汇报里，有一页标题偏右，字号也小了一圈。打开整份 PPTX，工具会定位到第 4 页，让你先看调整效果，再决定是否应用。

[![下载 macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple_Silicon_Download-087565?style=for-the-badge)](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/mac-arm64.dmg) [![下载 Windows x64](https://img.shields.io/badge/Windows-x64_Download-5040C6?style=for-the-badge)](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/windows-x64.zip)　[版本说明与 SHA-256](https://github.com/plant116/ppt-layout-review/releases/tag/v1.2.0) · [English](#english)

**[Mac 下载](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/mac-arm64.dmg)**　适用于 Apple 芯片。打开 DMG，拖入「应用程序」。此版使用临时签名，macOS 可能提示无法验证开发者。

**[Windows 下载](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/windows-x64.zip)**　适用于 x64。完整解压 ZIP，保留配套文件，运行目录里的同名 EXE。

## 第 4 页的标题变了哪里？

![同一页标题调整前后的实际预览](assets/compare.png)

1. **选页。** 打开 PPTX，在「统一规范」中选择全部页面或仅选异常页。旧版 PPT 需先另存为 PPTX。
2. **对照。** 点「一键优化」，在「查看原稿」与「预览效果」之间切换。示例中第 4 页只有标题对齐和字号两处调整，图表、表格仍在原位。
3. **确认。** 检查文字换行和图表位置，再点「应用优化」。可以撤销或重做。页面太少、样式分散或修改风险较高时，可改用手动规范。
4. **交付。** 选中标题，写下「请补充统计周期」，按接收人需要导出。

| 接下来要做什么 | 选择导出 |
| --- | --- |
| 继续在 PowerPoint 中修改 | 修改后的 PPTX |
| 请同事逐页核对 | 带批注的 PPTX |
| 把修改要求交给 AI | Markdown 修改清单 |

复杂文稿建议先用副本试排，交付前在目标电脑上复核字体、图表和换行。

## 操作演示

![PPT 一键排版优化与审阅助手分步演示](assets/demo.gif)

<details>
<summary>打开高清步骤截图</summary>

[1 选择待检查页面](assets/step-1.png) · [2 查看偏离规范的原稿](assets/step-2.png) · [3 预览标题变化](assets/step-3.png) · [4 应用优化](assets/step-4.png) · [5 在标题上留下批注](assets/step-5.png) · [6 选择导出格式](assets/step-6.png)

</details>

## English

Open a PPTX file, review inconsistent titles and compare the proposed layout with the original. Apply changes after checking charts and tables. Export an editable deck, a commented copy or Markdown feedback. Convert older PPT files to PPTX first.

[Download for Mac · Apple silicon](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/mac-arm64.dmg) · [Download for Windows · x64](https://github.com/plant116/ppt-layout-review/releases/download/v1.2.0/windows-x64.zip)

Chinese interface. On Mac, drag the app into Applications. This build is ad hoc signed and macOS may warn that the developer cannot be verified. On Windows, extract the entire archive before launching the EXE.

---

如果它帮你少做了一轮返工，欢迎点右上角 **Star** 收藏。遇到问题请在 [Issues](https://github.com/plant116/ppt-layout-review/issues) 留下系统版本、操作步骤和脱敏截图。

Carin · [MIT](LICENSE) · 另一个工具 [ HTML 批注与设计体检 ](https://github.com/plant116/html-review-assistant)
