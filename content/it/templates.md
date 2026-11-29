---
title: "Template"
weight: 30
description: "Interpolazione con text/template di Go in una presentazione: valori, slide generate, numeri di pagina, inclusioni."
tags: [templates]
---

La presentazione è un [`text/template`](https://pkg.go.dev/text/template) di Go,
valutato **prima** che il Markdown venga analizzato. Tutto ciò che il linguaggio
dei template Go offre — azioni, pipeline, `if`, `range`, `with`, variabili — funziona
in una presentazione.

## Dati {#data}

Il punto del template contiene le chiavi del front matter, poi le chiavi della mappa
`data:`, poi i dati forniti sulla riga di comando o in `slides.yaml`
— ciascuno sovrascrive il precedente.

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

Dalla riga di comando:

| Flag | Fornisce |
| --- | --- |
| `--data file.yaml` | un file di dati YAML o JSON (ripetibile) |
| `--set key=value` | un valore (ripetibile) |

## Generare slide {#generating-slides}

L'intero corpo è un unico template, quindi un `range` che scrive `---` scrive slide:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Pagina e totale {#page-and-total}

`{{ page }}` e `{{ total }}` sono il numero della slide e il numero di
slide. Sono noti solo dopo che la presentazione è stata divisa, quindi vengono compilati
in quel momento — una presentazione generata conta le slide che ha generato.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Include {#include}

`{{ include "parts/agenda.md" }}` inserisce un altro file, relativo alla
presentazione.

## Il codice non viene toccato {#code-is-left-alone}

I blocchi di codice delimitati e le porzioni di codice in linea vengono messi da parte prima che il template
venga eseguito e ripristinati alla lettera, quindi una slide sui template Go può mostrare
`{{ .Name }}` senza fare l'escape.

## Stampare la versione della presentazione {#printing-the-decks-version}

`{{ git "describe" }}` stampa il tag e il commit da cui la presentazione è
stata costruita, così un PDF non può dichiarare una versione da cui non
proviene:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verbo | Restituisce |
| --- | --- |
| `describe` | come `git describe --tags`, più `-dirty` se l'albero di lavoro differisce |
| `tag` | il tag su HEAD |
| `commit` | il nome del commit di 7 caratteri |
| `dirty` | `true` o `false`; usabile come `{{ if git "dirty" }}` |

In un front matter HCL è `git("describe")`. La funzione legge il repository del
**file** della presentazione, non della directory di lavoro; un file incluso
interroga il proprio.

Senza repository o senza tag la build fallisce con `git.norepo` o `git.notag`,
indicando file e riga. Un secondo argomento è il valore di ripiego esplicito:
`{{ git "describe" "unversioned" }}` (non per `dirty`). Ogni altro verbo è
`git.verb`; un repository danneggiato o oltre un limite dà `git.unreadable` o
`git.limit`; una build WebAssembly (il browser) risponde `git.unavailable`.

La presentazione non è affidabile, e nemmeno il repository che la circonda: **il
binario git non viene mai eseguito**, perché un `.git/config` può far eseguire un
programma a `git status` (`core.fsmonitor`). Riferimenti, ref impacchettati, tag
annotati, file `.git` (worktree) e indice sono letti in Go. Un albero di lavoro è
sporco (dirty) quando l'indice differisce da HEAD, un percorso è in conflitto o
aggiunto con `-N`, o un file tracciato differisce dall'indice: prima in base ai
dati stat (dimensione, mtime, modo), poi, quando ciò non decide o la voce è
«racily clean», calcolando l'hash del file senza alcun filtro o hook, così un
repository che converte i fine riga risulta sporco, mai pulito quando non lo è.
Un percorso tracciato raggiunto tramite un symlink fuori dall'albero di lavoro
conta come modificato. I file non tracciati non contano, come in
`git describe --dirty`.

Limiti: 200.000 percorsi, un indice di 64 MiB, 16 MiB per oggetto, 200.000
commit percorsi, 100.000 tag, 256 MiB di file sottoposti a hash e la scadenza
di 10 secondi del template. Dalla v0.30.0.

## Limiti {#limits}

L'esecuzione dei template ha un budget di passi, in modo che una presentazione i cui template annidano
`range` su grandi liste di dati non possa tenere occupato il renderer per minuti. Oltre
1.048.576 passi (iterazioni di ciclo e chiamate di template, condivisi con gli `include`
di una stessa espansione) o 10 s, la presentazione viene rifiutata con la diagnostica
`template.limit` invece di bloccarsi. Un passo costa circa 260 ns, quindi le presentazioni
ordinarie restano ben al di sotto del limite. Dalla v0.17.1.

## Disattivarlo {#turning-it-off}

`--no-template` legge la presentazione come Marp semplice: `{{` è testo.
