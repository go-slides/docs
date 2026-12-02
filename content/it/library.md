---
title: "Libreria Go: modificare l'anteprima"
weight: 59
description: "Il pacchetto editor per gli host: gli elementi e le immagini della presentazione con identificatori stabili, e editor.Plan, un gesto sull'anteprima tradotto in modifiche di testo del file."
tags: [library, editor, api]
---

Il pacchetto `editor` fornisce a un host (il playground, l'
[estensione di VS Code](../vscode/)) la presentazione come dati. Dalla v0.32.0
risponde anche a un gesto sull'anteprima, come trascinare l'angolo di un'immagine,
con le modifiche di testo che fanno dire al file la stessa cosa. L'anteprima viene
poi renderizzata di nuovo, come dopo qualsiasi battuta di tasto.

## Elementi e immagini

`editor.Render(req)` restituisce, oltre all'anteprima, due liste. Entrambe sono
liste JSON, mai `null`, e vuote quando la presentazione non viene analizzata.

| Campo | Contenuto |
|---|---|
| `Elements` | ogni blocco di primo livello: `ID` (`s0.b0`, diapositiva poi blocco), `Span` (offset in byte del blocco nella sorgente della richiesta), `SpanUTF16` (lo stesso in unità di codice UTF-16), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | ogni immagine in linea di un elemento non bloccato: `ID` (`s0.b0.i0`), `Element`, `Alt` (l'intervallo di byte del suo testo alternativo) e `AltUTF16` (lo stesso in unità di codice UTF-16), `Width` e `Height` come li legge il renderer (`400px`, `50%`, `auto`, vuoto), `Background` per un'immagine `bg` |

Gli identificatori contano da 0: `s0.b0` è il primo blocco della prima
diapositiva, `s1.b0` il primo blocco della seconda. Gli identificatori sono
stabili: una modifica nella seconda diapositiva lascia in pace quelli della
prima. Un elemento prodotto da un modello o sintetizzato dalla presentazione è
bloccato e non ha immagini, perché il suo testo non è ciò che dice il file.

Il risultato contiene anche `Digest`, che identifica ciò da cui sono stati letti
gli identificatori: la disposizione in cui la presentazione viene analizzata
(identificatore, genere, blocco e intervallo di ogni elemento; identificatore,
intervallo del testo alternativo e dimensioni di ogni immagine), la sorgente, il
suo percorso, `NoConfig`, e i file di progetto e gli elenchi di directory della
richiesta (`Lang` e `HTML` non spostano gli identificatori). La disposizione ne fa
parte perché un modello può aggiungere o togliere un blocco in base a ciò che legge
fuori dalla richiesta (`env`, `now`), il che sposta gli identificatori senza
cambiare gli ingressi: anche il digest allora cambia. Nell'API Go gli
offset sono byte. Un host JavaScript legge le stringhe in unità di codice UTF-16,
quindi il JSON porta entrambi: `spanUtf16`, `altUtf16`, e `startUtf16` ed
`endUtf16` su ogni modifica di un piano. Anche le modifiche di `edit.Inverse`
portano offset UTF-16, contati nel testo modificato (il testo dopo l'applicazione
del piano).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // obbligatorio: il rendering da cui viene l'id
	Width:  &editor.Size{Value: 320},                  // px per impostazione predefinita
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, mai nil
out, err := edit.Apply(req.Source, p.Edits)   // un gesto, un passo di annullamento
back, err := edit.Inverse(req.Source, p.Edits) // le modifiche che lo annullano
```

Le modifiche riscrivono il valore dell'ultima parola `w:` o `h:` dell'immagine, o
aggiungono ` w:320 h:200` dopo l'ultima parola del testo alternativo, e non toccano
nessun altro byte. Si conservano la grafia della parola chiave (`w:`, `width:`) e un
`px` esplicito. Un gesto che non cambia nulla non pianifica alcuna modifica. I
valori sono arrotondati a interi: da 1 a 100000 `px`, da 1 a 10000 `%`.

Il risultato è `PlanResult{Edits, Error, Code, Diagnostics}`. Quando `Error` è
impostato, `Edits` è vuoto e `Code` è uno tra:

| Codice | Significato |
|---|---|
| `bad-request` | operazione o unità sconosciuta |
| `no-target` | nessuna immagine di questo tipo |
| `bad-size` | zero, negativo, non un numero o fuori intervallo |
| `locked` | l'elemento viene da un modello, è normalizzato o sintetizzato |
| `unsupported` | il renderer ignorerebbe la dimensione: una percentuale su un'immagine in linea (anche Marpit la ignora); un'immagine di sfondo la accetta |
| `unsafe` | la modifica non verrebbe riletta come richiesto, come per un'immagine per riferimento (`![a][r]`) |
| `stale` | il gesto è stato letto da un'altra versione della richiesta (sorgente, file o disposizione), oppure i suoi identificatori non corrispondono più al testo: renderizzare di nuovo, poi pianificare |
| `parse` | la presentazione non viene analizzata; `Diagnostics` dice dove |

I messaggi sono testi fissi, mai ciò che un analizzatore o un modello ha detto o
letto.

Un piano viene verificato contro il renderer: l'elemento modificato viene analizzato
di nuovo, con i modelli disattivati e senza accesso ai file, e rifiutato se
l'immagine non verrebbe riletta come richiesto. Quando il testo alternativo è fatto
solo di parole chiave di dimensione e parole semplici, e la sua destinazione è un
semplice `(url)` (senza spazi, parentesi o parentesi angolari; un'immagine per
riferimento è sempre verificata), nulla in esso può cambiare il modo in cui il testo
viene analizzato, e quella verifica viene saltata. Misurato su una presentazione
di 100 diapositive, `edit.Plan` su una presentazione già analizzata costa allora
9 allocazioni; `editor.Plan`, che analizza la presentazione a ogni chiamata,
ne costa circa 6313.

Il pacchetto `edit` che sta dietro è Go puro, senza il renderer:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` e `edit.Inverse`.
La presentazione deve essere analizzata con `deck.Options{SpanMap: true}`; senza,
`edit.Plan` restituisce `edit.ErrNoSpanMap`.
