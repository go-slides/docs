---
title: "Biblioteka Go: edycja podglądu"
weight: 59
description: "Pakiet editor dla hostów: elementy i obrazy prezentacji ze stabilnymi identyfikatorami oraz editor.Plan, gest na podglądzie zamieniony na zmiany tekstu pliku."
tags: [library, editor, api]
---

Pakiet `editor` daje hostowi (playground, [rozszerzenie VS Code](../vscode/))
prezentację jako dane. Od v0.32.0 odpowiada też na gest na podglądzie, na przykład
przeciągnięcie rogu obrazu, zmianami tekstu, po których plik mówi to samo. Podgląd
jest potem renderowany ponownie, jak po każdym naciśnięciu klawisza.

## Elementy i obrazy

`editor.Render(req)` zwraca, oprócz podglądu, dwie listy. Obie są listami JSON,
nigdy `null`, i są puste, gdy prezentacji nie da się przeanalizować.

| Pole | Zawartość |
|---|---|
| `Elements` | każdy blok najwyższego poziomu: `ID` (`s0.b0`, slajd, potem blok), `Span` (przesunięcia bloku w bajtach w źródle żądania), `SpanUTF16` (to samo w jednostkach kodu UTF-16), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | każdy obraz liniowy elementu niezablokowanego: `ID` (`s0.b0.i0`), `Element`, `Alt` (zakres bajtów jego tekstu alternatywnego) i `AltUTF16` (to samo w jednostkach kodu UTF-16), `Width` i `Height` tak, jak czyta je renderer (`400px`, `50%`, `auto`, puste), `Background` dla obrazu `bg` |

Identyfikatory liczą się od 0: `s0.b0` to pierwszy blok pierwszego slajdu,
`s1.b0` pierwszy blok drugiego. Identyfikatory są stabilne: zmiana wewnątrz
drugiego slajdu nie rusza identyfikatorów pierwszego. Element wytworzony przez
szablon lub zsyntetyzowany przez prezentację jest zablokowany i nie ma obrazów,
bo jego tekst nie jest tym, co mówi plik.

Wynik zawiera także `Digest`, który określa, z czego odczytano identyfikatory:
układ, na który prezentacja się parsuje (identyfikator, rodzaj, blokada i zakres
każdego elementu; identyfikator, zakres tekstu alternatywnego i rozmiary każdego
obrazu), źródło, jego ścieżkę, `NoConfig` oraz pliki projektu i listingi katalogów
żądania (`Lang` i `HTML` nie przesuwają identyfikatorów). Układ jest jego częścią,
bo szablon może dodać lub usunąć blok zależnie od tego, co czyta spoza żądania
(`env`, `now`), co przesuwa identyfikatory bez zmiany danych wejściowych: wtedy
zmienia się też skrót. W API Go przesunięcia są
w bajtach. Host JavaScript czyta łańcuchy w jednostkach kodu UTF-16, więc JSON
niesie oba: `spanUtf16`, `altUtf16` oraz `startUtf16` i `endUtf16` przy każdej
zmianie planu. Zmiany z `edit.Inverse` także niosą przesunięcia UTF-16, liczone w
zmienionym tekście (tekście po zastosowaniu planu).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // wymagane: render, z którego pochodzi id
	Width:  &editor.Size{Value: 320},                  // domyślnie px
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, nigdy nil
out, err := edit.Apply(req.Source, p.Edits)   // jeden gest, jeden krok cofania
back, err := edit.Inverse(req.Source, p.Edits) // zmiany, które go cofają
```

Zmiany przepisują wartość ostatniego słowa `w:` lub `h:` obrazu albo dopisują
` w:320 h:200` po ostatnim słowie tekstu alternatywnego i nie dotykają żadnego
innego bajtu. Pisownia słowa kluczowego (`w:`, `width:`) i jawne `px` są
zachowane. Gest, który niczego nie zmienia, nie planuje zmiany. Wartości są
zaokrąglane do liczb całkowitych: od 1 do 100000 `px`, od 1 do 10000 `%`.

Wynikiem jest `PlanResult{Edits, Error, Code, Diagnostics}`. Gdy `Error` jest
ustawiony, `Edits` jest puste, a `Code` to jeden z:

| Kod | Znaczenie |
|---|---|
| `bad-request` | nieznana operacja lub jednostka |
| `no-target` | nie ma takiego obrazu |
| `bad-size` | zero, ujemny, nie liczba lub poza zakresem |
| `locked` | element pochodzi z szablonu, jest znormalizowany lub zsyntetyzowany |
| `unsupported` | renderer zignorowałby rozmiar: procent na obrazie liniowym (Marpit też go ignoruje); obraz tła go przyjmuje |
| `unsafe` | zmiana nie odczytałaby się z powrotem tak, jak zamówiono, jak w obrazie przez odwołanie (`![a][r]`) |
| `stale` | gest odczytano z innej wersji żądania (jego źródła, plików lub układu) albo jego identyfikatory już nie pasują do tekstu: wyrenderuj ponownie, potem planuj |
| `parse` | prezentacji nie da się przeanalizować; `Diagnostics` mówi, gdzie |

Komunikaty to stałe teksty, nigdy to, co powiedział lub odczytał parser czy szablon.

Plan jest sprawdzany względem renderera: edytowany element jest analizowany
ponownie, z wyłączonymi szablonami i bez dostępu do plików, i odrzucany, jeśli obraz
nie odczytałby się z powrotem tak, jak zamówiono. Gdy tekst alternatywny składa się
tylko ze słów kluczowych rozmiaru i zwykłych słów, a jego cel to zwykłe `(url)`
(bez spacji, nawiasów i nawiasów ostrych; obraz przez odwołanie jest zawsze
sprawdzany), nic w nim nie może zmienić sposobu analizy tekstu i to sprawdzenie jest
pomijane. Zmierzono na prezentacji ze 100 slajdami: `edit.Plan` na już
sparsowanej prezentacji kosztuje wtedy 9 alokacji; `editor.Plan`, który parsuje
prezentację przy każdym wywołaniu, około 6313.

Stojący za tym pakiet `edit` to czysty Go, bez renderera:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` i `edit.Inverse`.
Prezentacja musi być sparsowana z `deck.Options{SpanMap: true}`; bez tego
`edit.Plan` zwraca `edit.ErrNoSpanMap`.
