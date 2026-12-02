---
title: "Go-Bibliothek: die Vorschau bearbeiten"
weight: 58
description: "Das Paket editor für Hosts: die Elemente und Bilder der Präsentation mit stabilen IDs und editor.Plan, eine Geste in der Vorschau als Textänderungen der Datei."
tags: [library, editor, api]
---

Das Paket `editor` gibt einem Host (dem Playground, der
[VS-Code-Erweiterung](../vscode/)) die Präsentation als Daten. Seit v0.32.0
beantwortet es auch eine Geste in der Vorschau, etwa das Ziehen an der Ecke eines
Bildes, mit den Textänderungen, die die Datei dasselbe sagen lassen. Danach wird
die Vorschau neu gerendert, wie nach jedem Tastendruck.

## Elemente und Bilder

`editor.Render(req)` liefert neben der Vorschau zwei Listen. Beide sind
JSON-Listen, nie `null`, und leer, wenn die Präsentation nicht geparst werden kann.

| Feld | Inhalt |
|---|---|
| `Elements` | jeder Block der obersten Ebene: `ID` (`s1.b0`, Folie, dann Block), `Span` (Byte-Offsets des Blocks in der Quelle der Anfrage), `SpanUTF16` (dasselbe in UTF-16-Codeeinheiten), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | jedes Inline-Bild eines nicht gesperrten Elements: `ID` (`s1.b0.i0`), `Element`, `Alt` (der Byte-Bereich seines Alternativtexts) und `AltUTF16` (dasselbe in UTF-16-Codeeinheiten), `Width` und `Height`, wie der Renderer sie liest (`400px`, `50%`, `auto`, leer), `Background` für ein `bg`-Bild |

Die IDs sind stabil: Eine Änderung in Folie 2 lässt die IDs von Folie 1 unberührt.
Ein von einer Vorlage erzeugtes Element ist gesperrt und hat keine Bilder, weil
sein Text nicht das ist, was die Datei sagt.

Das Ergebnis enthält außerdem `Digest`, der bezeichnet, woraus die IDs gelesen
wurden: das Layout, zu dem die Präsentation geparst wird (ID, Art, Sperre und
Bereich jedes Elements; ID, Bereich des Alternativtexts und Größen jedes Bildes),
die Quelle, ihr Pfad, `NoConfig` sowie die Projektdateien und Verzeichnislisten der
Anfrage (`Lang` und `HTML` verschieben keine IDs). Das Layout gehört dazu, weil
eine Vorlage einen Block abhängig von dem hinzufügen oder entfernen kann, was sie
außerhalb der Anfrage liest (`env`, `now`); das verschiebt die IDs, ohne dass sich
die Eingaben ändern: Dann ändert sich auch der Digest. `edit.Inverse` trägt
ebenfalls UTF-16-Offsets. In der Go-API sind Offsets Bytes. Ein JavaScript-Host
liest Zeichenketten in UTF-16-Codeeinheiten, daher enthält das JSON beides:
`spanUtf16`, `altUtf16` sowie `startUtf16` und `endUtf16` an jeder Änderung eines
Plans.

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s1.b0.i0",
	Digest: r.Digest,                                  // Pflicht: das Rendering, aus dem die ID stammt
	Width:  &editor.Size{Value: 320},                  // standardmäßig px
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, nie nil
out, err := edit.Apply(req.Source, p.Edits)   // eine Geste, ein Undo-Schritt
back, err := edit.Inverse(req.Source, p.Edits) // die Änderungen, die sie rückgängig machen
```

Die Änderungen schreiben den Wert des letzten Wortes `w:` oder `h:` des Bildes
um oder hängen ` w:320 h:200` hinter das letzte Wort des Alternativtexts an und
berühren kein anderes Byte. Die Schreibweise des Schlüsselworts (`w:`, `width:`)
und ein ausdrückliches `px` bleiben erhalten. Eine Geste, die nichts ändert,
plant keine Änderung. Werte werden auf ganze Zahlen gerundet: 1 bis 100000 `px`,
1 bis 10000 `%`.

Das Ergebnis ist `PlanResult{Edits, Error, Code, Diagnostics}`. Ist `Error` gesetzt,
ist `Edits` leer und `Code` einer von:

| Code | Bedeutung |
|---|---|
| `bad-request` | unbekannte Operation oder Einheit |
| `no-target` | kein solches Bild |
| `bad-size` | null, negativ, keine Zahl oder außerhalb des Bereichs |
| `locked` | das Element stammt aus einer Vorlage oder ist normalisiert |
| `unsupported` | der Renderer würde die Größe ignorieren: eine Prozentangabe bei einem Inline-Bild (Marpit ignoriert sie ebenfalls); ein Hintergrundbild nimmt sie an |
| `unsafe` | die Änderung würde sich nicht wie gewünscht zurücklesen, etwa bei einem Referenzbild (`![a][r]`) |
| `stale` | die Geste wurde aus einer anderen Version der Anfrage gelesen (Quelle, Dateien oder Layout), oder ihre IDs passen nicht mehr zum Text: neu rendern, dann planen |
| `parse` | die Präsentation lässt sich nicht parsen; `Diagnostics` sagt, wo |

Meldungen sind feste Texte, nie das, was ein Parser oder eine Vorlage gesagt oder
gelesen hat.

Ein Plan wird gegen den Renderer geprüft: Das bearbeitete Element wird erneut
geparst, mit ausgeschalteten Vorlagen und ohne Dateizugriff, und abgelehnt, wenn
das Bild sich nicht wie gewünscht zurücklesen würde. Besteht der Alternativtext
nur aus Größenschlüsselwörtern und einfachen Wörtern und ist sein Ziel ein
einfaches `(url)` (ohne Leerzeichen, Klammern oder spitze Klammern; ein
Referenzbild wird immer geprüft), kann nichts darin ändern, wie der Text geparst
wird, und diese Prüfung entfällt: Ein Plan kostet dann 9 Allokationen, gegenüber
2149 vor v0.32.0.

Das darunterliegende Paket `edit` ist reines Go, ohne den Renderer:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` und `edit.Inverse`.
