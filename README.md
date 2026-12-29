# 大连理工大学本科外文翻译

## latex格式的大论文模板后续出

## 在 Overleaf 开始写作

1. 新建项目时选择 Upload Project，上传完整 ZIP。在项目设置的 Compiler 中选择 **XeLaTeX**，主文件选根目录的 **main.tex**。首次编译应看到封面、外文翻译要求和译文示例，共三页。
2. 在 main.tex 中把单独一行的 `\sampletrue` 改为 `\samplefalse`。在同一文件中填写题目、个人信息、作者和单位。中文题目会同步用于封面、译文和页眉。
3. 打开 translation.tex，替换摘要、关键词和正文。段落之间留一个空行即可。没有摘要或关键词时，删除对应命令。用 `\DUTHeading{1\quad 引言}` 这类命令输入原文编号和译后标题。
4. 将原文 PDF 命名为 original.pdf，上传到和 main.tex 相同的目录。正式稿会按封面、外文原文、中文译文的顺序排版。没有该文件时可直接写译文。原文保留自身页码，中文译文从第 1 页开始。打印时选择 A4、实际大小、双面长边翻转。
5. 图表名称译为中文。保留参考文献时使用原文。若保留致谢或参考文献，按实际情况修改或删去 translation.tex 末尾的 `\DUTOmissionNote`。如有附件说明，放在译文之后。

## 如何使用与本地预览相同的字体

项目优先使用 fonts 文件夹中的字体，其次查找编译环境中的同名字体。ZIP 不含 Windows 字体。若有权在云端使用这些字体，可把下表中的文件放到项目的 fonts 文件夹中，保留 settings.tex。文件名区分大小写。

| 用途 | 文件名 | 缺少时的替代字体 |
| --- | --- | --- |
| 宋体，封面中文题目、译文标题、正文 | simsun.ttc | FandolSong |
| 黑体，关键词 | simhei.ttf | FandolHei |
| Times New Roman，英文题目和西文 | times.ttf 和 timesbd.ttf | TeX Gyre Termes |
| Calibri，封面英文校名、页码和要求页部分字符 | calibri.ttf | TeX Gyre Heros |

如需 Times New Roman 斜体，可另放 timesi.ttf。没有原字体也能编译。在日志中搜索 DUT font fallback 可查看发生的替换。若需要严格使用原字体，建议在已安装上述字体的电脑上用 XeLaTeX 编译最终稿，或在许可范围内为 Overleaf 项目配置字体。字体不同会影响字形和断行。

## 排版依据

- 封面中文题目用二号宋体加粗，英文题目用三号 Times New Roman 加粗，个人信息用小四宋体。较长的中英文题目可自动换行。
- A4 纸，上边距 35 mm，左右和下边距 25 mm。译文页眉距顶 25 mm，居中显示中文题目，页脚距底 20 mm。封面和要求页不显示页眉、页码。
- 译文主标题用三号宋体加粗，作者用小三号，中文单位用四号宋体，关键词用小四黑体加粗，文中各级标题用小四宋体加粗。
- 正文用 12 磅宋体，首行缩进 24 磅，段前段后均为零，不对齐网格。按原 Word 中宋体 1.25 倍行距的实测值，普通正文行距设为 19.45 磅。较高的公式会自然撑开行距。
- requirements.tex 和 sample.tex 仅供预览原稿。写作时只需编辑 main.tex 和 translation.tex。正文按内容自动分页，Word 和 XeLaTeX 在中西文混排、标点压缩及分页上可能存在差别。
