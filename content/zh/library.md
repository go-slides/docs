---
title: "Go 库：编辑预览"
weight: 59
description: "面向宿主的 editor 包：带稳定 ID 的演示文稿元素与图片，以及 editor.Plan，把预览上的手势变成对文件的文本编辑。"
tags: [library, editor, api]
---

`editor` 包把演示文稿作为数据交给宿主（playground、
[VS Code 扩展](../vscode/)）。自 v0.32.0 起，它还能回应预览上的手势，例如拖动图片的
角，并给出让文件表达同样内容的文本编辑。随后预览会重新渲染，就像任何一次按键之后
一样。

## 元素与图片

`editor.Render(req)` 除预览外还返回两个列表。两者都是 JSON 列表，绝不为 `null`，
演示文稿无法解析时为空。

| 字段 | 内容 |
|---|---|
| `Elements` | 每个顶层块：`ID`（`s0.b0`，先幻灯片后块）、`Span`（块在请求源文本中的字节偏移）、`SpanUTF16`（同样内容，以 UTF-16 码元计）、`Kind`（`heading`、`paragraph`、`list`、`code`、`quote`、`html`、`table`、`math`、`other`）、`Lock` |
| `Images` | 每个未锁定元素的行内图片：`ID`（`s0.b0.i0`）、`Element`、`Alt`（其替代文本的字节范围）和 `AltUTF16`（同样内容，以 UTF-16 码元计）、渲染器读到的 `Width` 和 `Height`（`400px`、`50%`、`auto`、空）、`bg` 图片的 `Background` |

ID 从 0 开始计数：`s0.b0` 是第一张幻灯片的第一个块，`s0.b0` 是第二张幻灯片的第一个块。
ID 是稳定的：第二张幻灯片内部的编辑不会改变第一张的 ID。由模板生成或由演示文稿合成的
元素被锁定且没有图片，因为它的文本不是文件所写的内容。

结果还包含 `Digest`，它标识 ID 是从什么读出来的：演示文稿解析出的布局（每个元素的
ID、种类、锁定状态和范围；每张图片的 ID、替代文本范围和尺寸）、源文本、其路径、
`NoConfig`，以及请求的项目文件和目录列表（`Lang` 和 `HTML` 不会使 ID 移位）。布局
属于其中，因为模板可以根据它在请求之外读取的内容（`env`、`now`）增加或删除一个块，
这会在输入不变的情况下使 ID 移位：此时摘要也会改变。在 Go API 中偏移以字节计。JavaScript 宿主以 UTF-16 码元读取字符串，因此 JSON
同时携带两者：`spanUtf16`、`altUtf16`，以及计划中每个编辑上的 `startUtf16` 和
`endUtf16`。`edit.Inverse` 的编辑同样携带 UTF-16
偏移，以被编辑后的文本（应用计划之后的文本）计数。

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // 必填：该 id 来自的那次渲染
	Width:  &editor.Size{Value: 320},                  // 默认 px
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}，绝不为 nil
out, err := edit.Apply(req.Source, p.Edits)   // 一个手势，一个撤销步骤
back, err := edit.Inverse(req.Source, p.Edits) // 撤销它的编辑
```

这些编辑会改写图片最后一个 `w:` 或 `h:` 词的值，或在替代文本的最后一个词之后追加
` w:320 h:200`，并且不触碰其他任何字节。关键字的写法（`w:`、`width:`）和显式的 `px`
会保留。不改变任何内容的手势不会规划任何编辑。数值会四舍五入为整数：1 到 100000
`px`，1 到 10000 `%`。

结果是 `PlanResult{Edits, Error, Code, Diagnostics}`。设置了 `Error` 时，`Edits` 为空，
`Code` 是以下之一：

| 代码 | 含义 |
|---|---|
| `bad-request` | 未知的操作或单位 |
| `no-target` | 没有这样的图片 |
| `bad-size` | 零、负数、不是数字或超出范围 |
| `locked` | 该元素由模板生成、已被规范化或由合成而来 |
| `unsupported` | 渲染器会忽略该尺寸：行内图片上的百分比（Marpit 也会忽略）；背景图片接受百分比 |
| `unsafe` | 该编辑读回后与要求不符，例如引用式图片（`![a][r]`） |
| `stale` | 手势读自请求的另一个版本（其源文本、文件或布局），或其 ID 已与文本不符：重新渲染，再规划 |
| `parse` | 演示文稿无法解析；`Diagnostics` 指出位置 |

消息是固定文本，绝不是解析器或模板所说或所读的内容。

计划会对照渲染器检查：被编辑的元素会在关闭模板、无文件访问的情况下重新解析，如果
图片读回后与要求不符就会被拒绝。当替代文本只由尺寸关键字和普通词组成，且其目标是
普通的 `(url)`（不含空格、圆括号或尖括号；引用式图片总是要检查）时，其中没有任何
内容能改变文本的解析方式，这项检查就会跳过。在 100 张幻灯片的演示文稿上测得：对已解析的演示文稿调用
`edit.Plan` 此时耗费 9 次分配；每次调用都要解析演示文稿的 `editor.Plan` 约耗费 6313 次。

其背后的 `edit` 包是纯 Go，不含渲染器：
`edit.Plan(source, deck, edit.Resize{...})`、`edit.Apply` 和 `edit.Inverse`。
演示文稿必须用 `deck.Options{SpanMap: true}` 解析；否则 `edit.Plan` 返回
`edit.ErrNoSpanMap`。
