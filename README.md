```markdown
# md2docx (with GUI for Windows)

这是一个基于 Pandoc 的 Markdown 转换工具，提供命令行与简单的图形界面。功能包括：

- 把单个或批量 Markdown (.md) 转换为 Word (.docx) 或 网页 (.html)
- 支持 reference.docx 保留样式（--reference-doc）
- 支持 LaTeX 数学（pandoc 的 tex_math 扩展）
- 支持文献引用（.bib + .csl + --citeproc）
- 提供 Windows 友好的 GUI（基于 PySimpleGUI）
- 支持 CI 批量转换（示例 Windows workflow 已包含）

快速开始（Windows）
1. 在 Windows 上安装 Python 3.8+ 并加入 PATH。
2. 安装 Pandoc（推荐下载官方 Windows 安装包或使用 Chocolatey）：
   - 官方下载：https://pandoc.org/installing.html
   - 或（管理员 PowerShell/命令提示符）：choco install pandoc
3. 克隆并安装依赖：
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
4. 运行 GUI：
   python -m md2docx.gui
   或安装后运行：md2docx-gui

命令行示例
- 单文件转换并使用 reference.docx：
  python -m md2docx convert --input README.md --output build --reference reference.docx

- 目录批量转换：
  python -m md2docx convert --input docs/ --output build/docs --reference reference.docx --bibliography refs.bib --csl ieee.csl --jobs 4

注意
- GUI 只是对已有命令行功能的封装，后端仍依赖本地 pandoc。
- pandoc 版本需 >= 2.11 以确保 --citeproc 正常工作。
- 如果需要把此工具打包为 Windows 可执行文件（.exe），可以使用 PyInstaller；我可以帮你写打包脚本。
```
