---
title: "模板"
weight: 30
description: "在演示文稿中使用 Go text/template 插值：变量值、生成幻灯片、页码、文件引入。"
tags: [templates]
---

演示文稿本身就是一个 Go [`text/template`](https://pkg.go.dev/text/template)，
在解析 Markdown **之前**求值。Go 模板语言的所有功能（动作、管道、`if`、`range`、`with`、变量）
都可以在演示文稿中使用。

## 数据 {#data}

模板的点（dot）依次包含 front matter 的键、其 `data:` 映射中的键，
以及通过命令行或 `slides.yaml` 提供的数据，后者覆盖前者。

```markdown
---
marp: true
title: Quarterly review
data:
  team: Platform
---

# {{ .title }}

Presented by the {{ .team }} team.
```

通过命令行提供：

| 参数 | 提供的内容 |
| --- | --- |
| `--data file.yaml` | 一个 YAML 或 JSON 数据文件（可重复） |
| `--set key=value` | 一个值（可重复） |

## 生成幻灯片 {#generating-slides}

整个正文是一个模板，因此写出 `---` 的 `range` 就能生成幻灯片：

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## 页码与总页数 {#page-and-total}

`{{ page }}` 和 `{{ total }}` 分别是当前幻灯片的序号和幻灯片总数。
只有在演示文稿被拆分之后才能知道它们的值，所以它们在那时才被填入：
生成的演示文稿统计的是它实际生成的幻灯片。

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## 引入文件 {#include}

`{{ include "parts/agenda.md" }}` 会插入另一个文件，路径相对于演示文稿。

## 代码不受影响 {#code-is-left-alone}

围栏代码块和行内代码在模板执行之前会被暂存，之后原样还原，
因此一张讲解 Go 模板的幻灯片可以直接显示 `{{ .Name }}`，无需转义。

## 打印幻灯片的版本 {#printing-the-decks-version}

`{{ git "describe" }}` 会打印构建幻灯片所依据的标签和提交，因此 PDF 不可能声称一个并非出自它的版本：

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| 动词 | 返回 |
| --- | --- |
| `describe` | 同 `git describe --tags`，工作树有差异时再加 `-dirty` |
| `tag` | HEAD 上的标签 |
| `commit` | 7 个字符的提交名 |
| `dirty` | `true` 或 `false`；可用作 `{{ if git "dirty" }}` |

在 HCL front matter 中写作 `git("describe")`。该函数读取的是幻灯片**文件**所在的仓库，而不是工作目录的仓库；被包含的文件查询它自己的仓库。

没有仓库或没有标签时，构建会以 `git.norepo` 或 `git.notag` 失败，并指出文件和行号。第二个参数是显式的回退值：`{{ git "describe" "unversioned" }}`（不适用于 `dirty`）。任何其他动词为 `git.verb`；仓库损坏或超出限制为 `git.unreadable` 或 `git.limit`；WebAssembly 构建（浏览器）返回 `git.unavailable`。

幻灯片不可信，其周围的仓库同样不可信：**从不运行 git 二进制文件**，因为 `.git/config` 可以让 `git status` 执行程序（`core.fsmonitor`）。引用、打包的 ref、带注释的标签、`.git` 文件（worktree）和索引都用 Go 读取。工作树在以下情况为 dirty：索引与 HEAD 不同，某路径处于冲突状态或以 `-N` 添加，或某个已跟踪文件与索引不同。先比较 stat 数据（大小、mtime、模式）；若无法判定，或该条目是 racily clean，则在不应用任何过滤器或钩子的情况下对文件做哈希，因此转换换行符的仓库会被判为 dirty，而不会在其实不干净时被判为干净。经由指向工作树之外的符号链接到达的已跟踪路径算作已更改。未跟踪的文件不计入，与 `git describe --dirty` 相同。

限制：200,000 个路径、64 MiB 的索引、每个对象 16 MiB、遍历 200,000 个提交、100,000 个标签、哈希 256 MiB 的文件，以及模板的 10 秒期限。自 v0.30.0 起。

## 限制 {#limits}

模板执行有一个步数预算，这样，在大型数据列表上嵌套 `range` 的演示文稿
就不会让渲染器忙上几分钟。超过 1,048,576 步（循环迭代和模板调用，
与一次展开中的各个 `include` 共用）或 10 秒时，演示文稿会被拒绝并给出
诊断 `template.limit`，而不是卡住不动。一步约耗时 260 ns，
因此普通的演示文稿远低于这个上限。自 v0.17.1 起。

## 关闭 {#turning-it-off}

`--no-template` 会将演示文稿当作纯 Marp 读取：`{{` 就是普通文本。
