# README 美化器

只做结构和格式层面的修复——不编造、不删内容、不改技术细节。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 对谁有用

- 有 README 但格式混乱、层级不对、代码块没标语言的人
- README 看起来不专业，想整理一下但不想重写的人
- 想统一列表格式、修复标题层级、补齐空行的人

## 触发词

"美化 README"、"整理 README"、"README 格式乱了"、"fix README"、"beautify README"

## 安装

**方式 1：命令安装**

```bash
npx skills add AdgaiWalker/Walkcraft-readme-beautifier --skill readme-beautifier
```

**方式 2：让 AI 帮你安装**

把这段话发给 AI：

```text
帮我安装这个 skill：
https://github.com/AdgaiWalker/Walkcraft-readme-beautifier
skill 名称：readme-beautifier
请帮我用合适的方式完成安装。安装完成后，告诉我最短怎么调用它。
```

## 怎么用

在 Claude Code 中说"美化一下这个 README"或"整理一下 README 格式"。

AI 会按检查清单逐项修复：

| 检查项 | 修什么 |
|--------|--------|
| 标题层级 | h1 只出现一次，不跳级 |
| 代码块 | 全部标注语言 |
| 列表格式 | 统一符号，缩进一致 |
| 空白分隔 | 标题前空行，段间空行 |
| 表格对齐 | 列对齐，表头有意义 |
| 链接检查 | 空链接、占位符 |

## 边界

- 只做美化，不生成新内容——需要从零写 README 用 readme-generator
- 不改技术内容——不改命令、不改配置项、不改代码逻辑
- 不加装饰——不主动加 emoji、分隔线、ASCII art

## License

MIT
