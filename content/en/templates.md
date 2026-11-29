---
title: "Templates"
weight: 30
description: "Go text/template interpolation in a deck: values, generated slides, page numbers, includes."
tags: [templates]
---

The deck is a Go [`text/template`](https://pkg.go.dev/text/template),
evaluated **before** the Markdown is parsed. Everything the Go template
language has — actions, pipelines, `if`, `range`, `with`, variables — works
in a deck.

## Data

The template's dot holds the front matter's keys, then the keys of its
`data:` mapping, then the data given on the command line or in `slides.yaml`
— each overriding the one before.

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

From the command line:

| Flag | Gives |
| --- | --- |
| `--data file.yaml` | a YAML or JSON file of data (repeatable) |
| `--set key=value` | one value (repeatable) |

## Generating slides

The whole body is one template, so a `range` that writes `---` writes slides:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Page and total

`{{ page }}` and `{{ total }}` are the slide's number and the number of
slides. They are known only once the deck has been split, so they are filled
in then — a generated deck counts the slides it generated.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Include

`{{ include "parts/agenda.md" }}` inserts another file, relative to the
deck.

## Code is left alone

Fenced code blocks and inline code spans are set aside before the template
runs and restored verbatim, so a slide about Go templates can show
`{{ .Name }}` without escaping it.

## Printing the deck's version

`{{ git "describe" }}` prints the tag and commit a deck was built from, so a
PDF cannot claim a version it was not made from:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verb | Gives |
| --- | --- |
| `describe` | as `git describe --tags`, plus `-dirty` when the worktree differs |
| `tag` | the tag on HEAD |
| `commit` | the 7-character commit name |
| `dirty` | `true` or `false`; usable as `{{ if git "dirty" }}` |

In an HCL front matter it is `git("describe")`. The function reads the
repository of the deck **file**, not of the working directory; an included
file asks about its own.

Where there is no repository or no tag the build fails with `git.norepo` or
`git.notag`, naming the file and line. A second argument is the explicit
fallback: `{{ git "describe" "unversioned" }}` (not for `dirty`). Any other
verb is `git.verb`; a damaged repository or one past a bound is
`git.unreadable` or `git.limit`; a WebAssembly build (the browser) answers
`git.unavailable`.

The deck is untrusted, and so is the repository around it: **the git binary
is never run**, since a `.git/config` can make `git status` execute a program
(`core.fsmonitor`). References, packed refs, annotated tags, `.git` files
(worktrees) and the index are read in Go. A worktree is dirty when the index
differs from HEAD, a path is conflicted or added with `-N`, or a tracked file
differs from the index: first by stat data (size, mtime, mode), then, when
that does not settle it or the entry is racily clean, by hashing the file with
no filter or hook applied, so a repository that converts line endings reads as
dirty, never as clean when it is not. A tracked path reached through a symlink
out of the worktree counts as changed. Untracked files do not count, as in
`git describe --dirty`.

Bounds: 200,000 paths, a 64 MiB index, 16 MiB per object, 200,000 commits
walked, 100,000 tags, 256 MiB of files hashed, and the template's 10-second
deadline. Since v0.30.0.

## Limits

Template execution has a step budget, so that a deck whose templates nest
`range` over large data lists cannot keep the renderer busy for minutes. Past
1,048,576 steps (loop iterations and template calls, shared with the `include`s
of one expansion) or 10 s, the deck is refused with the diagnostic
`template.limit` instead of hanging. A step costs about 260 ns, so ordinary
decks stay far below the bound. Since v0.17.1.

## Turning it off

`--no-template` reads the deck as plain Marp: `{{` is text.
