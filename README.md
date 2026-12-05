# 2027 版 SWUST 综合设计报告 LaTeX 模板

**LaTeX 模板整理**　西南科技大学 23 级人工智能专业 张成伍

本工程根据西南科技大学信息与控制工程学院的本科专业综合设计报告 Word 模板整理。前五页以 PDF 嵌入，便于打印和手写。设计题目、摘要及后续部分可在 LaTeX 中编辑。原 Word 模板和编译示例随工程附带。

## 使用方法

1. 下载并解压整个工程，用支持 XeLaTeX 的 TeX 发行版（如完整版 TeX Live）打开 `main.tex`，替换示例内容。
2. 在工程目录运行 `latexmk -xelatex main.tex`，生成 `main.pdf`。也可在 LaTeX 编辑器中选择 XeLaTeX 编译。
3. 如需合入已填写的手写页，用同一页序、相同 A4 尺寸的扫描 PDF 替换 `assets/frontmatter.pdf`，再编译一次。

缺少宋体、黑体或 Times New Roman 时会使用 TeX 自带的替代字体，字形和换行可能略有差异。页面字号、行距等设置集中在 `report-format.sty`。
