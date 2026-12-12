# Just Translate · 简译

没有复杂的功能和设置, 只是做好文献翻译, 让科学家不用再为翻译费心思.
专注两个简单的功能覆盖大多数科研阅读场景:
1. 划词翻译:在精读的过程中逐字逐句对照
2. pdf 一件全文翻译: 适用于快速阅读, 还有方便分享给他人阅读
   
这些功能都基于本地翻译大模型. 断网也可以使用, 没有复杂的配置还有账号登录环节. 让你专注于阅读

**[下载简译 1.0.10（XPI）](https://github.com/valeryzhu/just-translate-releases/releases/download/v1.0.10/Just-Translate-1.0.10.xpi)** · [下载 Zotero（官网）](https://www.zotero.org/download/)

## 首次设置

1. 打开 Zotero「工具 → 插件」，拖入下载的 `.xpi` 文件，确认安装。
2. 打开「工具 → Just Translate」，按提示准备本地翻译。

## 划词翻译

在 Zotero 阅读器中打开英文 PDF，选中单词查看释义，选中句子或段落查看中文译文。点「加入注释」即可保存译文。

![在 Zotero 中选中原文并保存译文注释](docs/images/selection-translation.jpg)

## PDF 全文翻译

在 Zotero 文献库中右键点击英文 PDF 附件，选择全文翻译。完成后，展开原文献条目，即可打开生成的中文或双语 PDF。

## 项目致谢

- 划词交互参考了 [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate)，全文翻译流程参考了 [Zotero PDF2zh](https://github.com/guaguastandup/zotero-pdf2zh)。
- PDF 解析与排版使用 [PDFMathTranslate-next](https://github.com/PDFMathTranslate/PDFMathTranslate-next) 和 [BabelDOC](https://github.com/funstory-ai/BabelDOC)。
- 本地翻译使用腾讯混元 [HY-MT](https://github.com/Tencent-Hunyuan/HY-MT) 模型，通过 [llama.cpp](https://github.com/ggml-org/llama.cpp) 在电脑上运行。

[使用指南与常见问题](docs/usage-zh.md) · [版本说明](https://github.com/valeryzhu/just-translate-releases/releases/latest) · [反馈问题](https://github.com/valeryzhu/just-translate-releases/issues)
