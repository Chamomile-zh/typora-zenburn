# Zenburn Theme for Typora

基于 [bbatsov/zenburn-emacs](https://github.com/bbatsov/zenburn-emacs) (`v2.11.0`) 配色生成的 Typora 主题，保持原版低对比度、暖灰护眼的视觉风格。

## 文件

- [`zenburn.css`](./zenburn.css)：完整的 Typora 主题文件（含完整 Zenburn 调色板 CSS 变量、Markdown 正文与表格/引用/任务列表/Alert、CodeMirror 代码高亮、源代码模式、侧边栏/搜索/菜单/对话框 UI 以及打印导出浅色适配）。

## 安装方法

1. 打开 Typora，进入 **偏好设置（Preferences）→ 外观（Appearance）→ 打开主题文件夹（Open Theme Folder）**。
   常见默认路径：
   - **Linux**: `~/.config/Typora/themes/`
   - **macOS**: `~/Library/Application Support/abnerworks.Typora/themes/`
   - **Windows**: `%APPDATA%\Typora\themes\`
2. 将 `zenburn.css` 复制到该 `themes` 目录中。
3. 重启 Typora，在菜单栏 **主题（Themes）** 中选择 **Zenburn**。

## 配色映射（对照 `zenburn-theme.el`）

| 元素 | Zenburn 变量 | Hex |
| --- | --- | --- |
| 主背景 | `zenburn-bg` | `#3F3F3F` |
| 主文字 | `zenburn-fg` | `#DCDCCC` |
| 代码块 / 引用 / 侧边栏背景 | `zenburn-bg-05` | `#383838` |
| 选区背景 | `zenburn-blue-5` | `#366060` |
| H1 / H2 / H3 | `orange` / `green+4` / `blue-1` | `#DFAF8F` / `#BFEBBF` / `#7CB8BB` |
| H4 / H5 / H6 | `yellow-2` / `cyan` / `green+2` | `#D0BF8F` / `#93E0E3` / `#9FC59F` |
| 链接 | `zenburn-yellow` | `#F0DFAF` |
| 高亮 `<mark>` | `zenburn-yellow` on `zenburn-bg` | `#F0DFAF` / `#3F3F3F` |
| 行内代码 | `zenburn-cyan` | `#93E0E3` |
| 注释 | `zenburn-comment` (`green`) | `#7F9F7F` |
| 字符串 | `zenburn-string` (`red`) | `#CC9393` |
| 关键字 | `zenburn-keyword` (`yellow`) | `#F0DFAF` |
| 函数名 | `zenburn-function-name` (`cyan`) | `#93E0E3` |
| 变量名 / 属性 | `zenburn-variable-name` (`orange`) | `#DFAF8F` |
| 类型 | `zenburn-type` (`blue-1`) | `#7CB8BB` |
| 数字 / 常量 | `zenburn-constant` (`green+4`) | `#BFEBBF` |

## 自定义配色

`zenburn.css` 顶部 `:root` 中保留了完整的 `--zenburn-*` 变量（对应 Emacs 版 `zenburn-default-colors-alist` 与 `zenburn-default-semantic-colors-alist`），如需微调（类似 `zenburn-override-colors-alist`），只需在 `zenburn.user.css` 中覆盖对应变量即可。
