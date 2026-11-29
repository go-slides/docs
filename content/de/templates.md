---
title: "Vorlagen"
weight: 30
description: "Interpolation mit Go-text/template in einem Foliensatz: Werte, erzeugte Folien, Seitenzahlen, Includes."
tags: [templates]
---

Der Foliensatz ist ein Go-[`text/template`](https://pkg.go.dev/text/template),
das **ausgewertet wird, bevor** das Markdown geparst wird. Alles, was die Go-Template-
Sprache bietet – Aktionen, Pipelines, `if`, `range`, `with`, Variablen –, funktioniert
in einem Foliensatz.

## Daten {#data}

Der Punkt der Vorlage enthält die Schlüssel des Front-Matters, dann die Schlüssel seiner
`data:`-Map, dann die Daten, die auf der Kommandozeile oder in `slides.yaml` angegeben werden
– jede Stufe überschreibt die vorherige.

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

Von der Kommandozeile:

| Flag | Liefert |
| --- | --- |
| `--data file.yaml` | eine YAML- oder JSON-Datei mit Daten (wiederholbar) |
| `--set key=value` | einen Wert (wiederholbar) |

## Folien erzeugen {#generating-slides}

Der gesamte Rumpf ist eine einzige Vorlage, sodass ein `range`, das `---` schreibt, Folien schreibt:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Seite und Gesamtzahl {#page-and-total}

`{{ page }}` und `{{ total }}` sind die Nummer der Folie und die Anzahl der
Folien. Sie sind erst bekannt, nachdem der Foliensatz aufgeteilt wurde, und werden deshalb
erst dann eingesetzt – ein erzeugter Foliensatz zählt die Folien, die er erzeugt hat.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Include {#include}

`{{ include "parts/agenda.md" }}` fügt eine andere Datei ein, relativ zum
Foliensatz.

## Code bleibt unberührt {#code-is-left-alone}

Codeblöcke und Inline-Code-Spans werden beiseitegelegt, bevor die Vorlage
läuft, und unverändert wiederhergestellt, sodass eine Folie über Go-Vorlagen
`{{ .Name }}` zeigen kann, ohne es zu maskieren.

## Die Version der Präsentation ausgeben {#printing-the-decks-version}

`{{ git "describe" }}` gibt das Tag und den Commit aus, aus denen die
Präsentation gebaut wurde, sodass ein PDF keine Version vortäuschen kann, aus
der es nicht stammt:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verb | Liefert |
| --- | --- |
| `describe` | wie `git describe --tags`, plus `-dirty`, wenn der Arbeitsbaum abweicht |
| `tag` | das Tag auf HEAD |
| `commit` | den 7-stelligen Commit-Namen |
| `dirty` | `true` oder `false`; nutzbar als `{{ if git "dirty" }}` |

In einem HCL-Front-Matter heißt es `git("describe")`. Die Funktion liest das
Repository der **Datei** der Präsentation, nicht des Arbeitsverzeichnisses;
eine eingebundene Datei fragt nach ihrem eigenen.

Ohne Repository oder ohne Tag schlägt der Build mit `git.norepo` oder
`git.notag` fehl und nennt Datei und Zeile. Ein zweites Argument ist der
ausdrückliche Ersatzwert: `{{ git "describe" "unversioned" }}` (nicht für
`dirty`). Jedes andere Verb ist `git.verb`; ein beschädigtes oder über eine
Grenze hinausgehendes Repository ergibt `git.unreadable` oder `git.limit`; ein
WebAssembly-Build (der Browser) antwortet `git.unavailable`.

Die Präsentation ist nicht vertrauenswürdig, und das Repository um sie herum
ebenso wenig: **das git-Binary wird nie gestartet**, da eine `.git/config`
`git status` ein Programm ausführen lassen kann (`core.fsmonitor`).
Referenzen, gepackte Refs, annotierte Tags, `.git`-Dateien (Worktrees) und der
Index werden in Go gelesen. Ein Arbeitsbaum ist dirty, wenn der Index von HEAD
abweicht, ein Pfad im Konflikt steht oder mit `-N` hinzugefügt wurde oder eine
verfolgte Datei vom Index abweicht: zuerst anhand der stat-Daten (Größe,
mtime, Modus), dann, wenn das nicht entscheidet oder der Eintrag „racily
clean" ist, durch Hashen der Datei ohne Filter oder Hook, sodass ein
Repository, das Zeilenenden umwandelt, als dirty gilt und nie fälschlich als
sauber. Ein verfolgter Pfad, der über einen Symlink aus dem Arbeitsbaum
hinausführt, zählt als geändert. Unverfolgte Dateien zählen nicht, wie bei
`git describe --dirty`.

Grenzen: 200.000 Pfade, ein 64-MiB-Index, 16 MiB je Objekt, 200.000
durchlaufene Commits, 100.000 Tags, 256 MiB gehashte Dateien und die
10-Sekunden-Frist des Templates. Seit v0.30.0.

## Grenzen {#limits}

Die Ausführung einer Vorlage hat ein Schrittbudget, damit ein Foliensatz, dessen
Vorlagen `range` über große Datenlisten verschachteln, den Renderer nicht
minutenlang beschäftigen kann. Jenseits von 1.048.576 Schritten (Schleifendurchläufe
und Vorlagenaufrufe, gemeinsam mit den `include`s einer Expansion) oder 10 s wird der
Foliensatz mit der Diagnose `template.limit` abgelehnt, statt zu hängen. Ein Schritt
kostet etwa 260 ns, sodass gewöhnliche Foliensätze weit unter der Grenze bleiben.
Seit v0.17.1.

## Abschalten {#turning-it-off}

`--no-template` liest den Foliensatz als reines Marp: `{{` ist Text.
