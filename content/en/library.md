---
title: "Go library: editing the preview"
weight: 59
description: "The editor package for hosts: the deck's elements and images with stable ids, and editor.Plan, a gesture on the preview as text edits of the deck file."
tags: [library, editor, api]
---

The `editor` package gives a host (the playground, the
[VS Code extension](../vscode/)) the deck as data. Since v0.32.0 it also
answers a gesture on the preview, such as dragging an image's corner, with the
text edits that make the deck file say the same thing. The preview then renders
again, as it does after any keystroke.

## Elements and images

`editor.Render(req)` returns, besides the preview, two lists. Both are JSON
lists, never `null`, and empty when the deck does not parse.

| Field | Holds |
|---|---|
| `Elements` | each top-level block: `ID` (`s0.b0`, slide then block), `Span` (byte offsets of the block in the request's source), `SpanUTF16` (the same in UTF-16 code units), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | each inline image of an unlocked element: `ID` (`s0.b0.i0`), `Element`, `Alt` (the byte range of its alternative text) and `AltUTF16` (the same in UTF-16 code units), `Width` and `Height` as the renderer reads them (`400px`, `50%`, `auto`, empty), `Background` for a `bg` image |

Ids count from 0: `s0.b0` is the first block of the first slide, `s1.b0` the
first block of the second. Ids are stable: an edit inside the second slide
leaves the ids of the first alone. An element produced by a template, or
synthesised by the deck, is locked and has no images, because its text is not
what the file says.

The result also holds `Digest`, which identifies what the ids were read
from: the layout the deck parses to (each element's id, kind, lock and span,
each image's id, alternative-text span and sizes), the source, its path,
`NoConfig`, and the request's project files and directory listings (`Lang` and
`HTML` do not shift ids). The layout is part of it because a template can add or
remove a block with what it reads outside the request (`env`, `now`), which
moves the ids with no change to the inputs: the digest then changes too.
Offsets are bytes in the Go API. A JavaScript host reads strings in
UTF-16 code units, so the JSON carries both: `spanUtf16`, `altUtf16`, and
`startUtf16` and `endUtf16` on each edit of a plan. The edits of `edit.Inverse`
carry UTF-16 offsets too, counted in the edited text (the text after the plan
applies).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // required: the render the id came from
	Width:  &editor.Size{Value: 320},                  // px by default
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, never nil
out, err := edit.Apply(req.Source, p.Edits)   // one gesture, one undo step
back, err := edit.Inverse(req.Source, p.Edits) // the edits that undo it
```

The edits rewrite the value of the image's last `w:` or `h:` word, or add
` w:320 h:200` after the last word of the alternative text, and touch no other
byte. The spelling of the keyword (`w:`, `width:`) and an explicit `px` are
kept. A gesture that changes nothing plans no edit. Values are rounded to
whole numbers: 1 to 100000 `px`, 1 to 10000 `%`.

The result is `PlanResult{Edits, Error, Code, Diagnostics}`. When `Error` is
set, `Edits` is empty and `Code` is one of:

| Code | Meaning |
|---|---|
| `bad-request` | unknown op or unit |
| `no-target` | no such image |
| `bad-size` | zero, negative, not a number, or out of range |
| `locked` | the element is templated, normalised or synthesised |
| `unsupported` | the renderer would ignore the size: a percentage on an inline image (Marpit ignores it too); a background image takes it |
| `unsafe` | the edit would not read back as asked, as for a reference image (`![a][r]`) |
| `stale` | the gesture was read from another version of the request (its source, files or layout), or its ids no longer fit the text: render again, then plan |
| `parse` | the deck does not parse; `Diagnostics` says where |

Messages are fixed texts, never what a parser or a template said or read.

A plan is checked against the renderer: the edited element is parsed again, with
templates off and no file access, and refused if the image would not read back as asked. When the alternative text is
only size keywords and plain words, and its destination is a plain `(url)` (no spaces, parentheses or angle brackets; a reference image is always checked), nothing in it can change how the text
parses, and that check is skipped. Measured on a 100-slide deck, `edit.Plan` on
an already parsed deck then takes 9 allocations; `editor.Plan`, which parses the
deck on every call, takes about 6313.

The `edit` package behind it is plain Go, without the renderer:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` and `edit.Inverse`.
The deck must be parsed with `deck.Options{SpanMap: true}`; without it
`edit.Plan` returns `edit.ErrNoSpanMap`.
