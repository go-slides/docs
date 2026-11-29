---
title: "Szablony"
weight: 30
description: "Interpolacja text/template z Go w prezentacji: wartości, generowane slajdy, numery stron, dołączanie plików."
tags: [templates]
---

Prezentacja jest szablonem Go [`text/template`](https://pkg.go.dev/text/template),
wyliczanym **przed** parsowaniem Markdownu. Wszystko, co ma język szablonów
Go — akcje, potoki, `if`, `range`, `with`, zmienne — działa
w prezentacji.

## Dane {#data}

Kropka szablonu przechowuje klucze front matter, potem klucze jego mapy
`data:`, potem dane podane w wierszu poleceń lub w `slides.yaml`
— każde nadpisuje poprzednie.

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

Z wiersza poleceń:

| Flaga | Daje |
| --- | --- |
| `--data file.yaml` | plik danych YAML lub JSON (można powtarzać) |
| `--set key=value` | jedną wartość (można powtarzać) |

## Generowanie slajdów {#generating-slides}

Całe ciało jest jednym szablonem, więc `range`, który zapisuje `---`, zapisuje slajdy:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Strona i suma {#page-and-total}

`{{ page }}` i `{{ total }}` to numer slajdu i liczba slajdów.
Są znane dopiero po podziale prezentacji, więc są wtedy uzupełniane
— wygenerowana prezentacja liczy wygenerowane przez siebie slajdy.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Include {#include}

`{{ include "parts/agenda.md" }}` wstawia inny plik, względem
prezentacji.

## Kod zostaje nietknięty {#code-is-left-alone}

Bloki kodu i fragmenty kodu w tekście są odkładane na bok przed uruchomieniem
szablonu i przywracane bez zmian, więc slajd o szablonach Go może pokazać
`{{ .Name }}` bez ucieczki znaków.

## Wypisywanie wersji prezentacji {#printing-the-decks-version}

`{{ git "describe" }}` wypisuje tag i commit, z których zbudowano prezentację,
dzięki czemu PDF nie może podawać wersji, z której nie powstał:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Czasownik | Daje |
| --- | --- |
| `describe` | jak `git describe --tags`, plus `-dirty`, gdy drzewo robocze się różni |
| `tag` | tag na HEAD |
| `commit` | 7-znakową nazwę commitu |
| `dirty` | `true` lub `false`; użyteczne jako `{{ if git "dirty" }}` |

W front matter HCL jest to `git("describe")`. Funkcja czyta repozytorium
**pliku** prezentacji, a nie katalogu roboczego; dołączony plik pyta o własne.

Bez repozytorium lub bez tagu budowanie kończy się błędem `git.norepo` lub
`git.notag` ze wskazaniem pliku i wiersza. Drugi argument to jawna wartość
zastępcza: `{{ git "describe" "unversioned" }}` (nie dla `dirty`). Każdy inny
czasownik to `git.verb`; uszkodzone repozytorium lub przekroczony limit daje
`git.unreadable` lub `git.limit`; build WebAssembly (przeglądarka) odpowiada
`git.unavailable`.

Prezentacja nie jest zaufana, podobnie jak repozytorium wokół niej: **binarka
git nigdy nie jest uruchamiana**, bo `.git/config` może sprawić, że `git status`
wykona program (`core.fsmonitor`). Referencje, spakowane refy, tagi
adnotowane, pliki `.git` (worktree) i indeks są czytane w Go. Drzewo robocze
jest brudne (dirty), gdy indeks różni się od HEAD, ścieżka jest w konflikcie
lub dodana z `-N`, albo śledzony plik różni się od indeksu: najpierw według
danych stat (rozmiar, mtime, tryb), potem, gdy to nie rozstrzyga lub wpis jest
„racily clean", przez haszowanie pliku bez żadnego filtru ani hooka, tak że
repozytorium konwertujące końce wierszy wygląda na brudne, nigdy na czyste, gdy
takie nie jest. Śledzona ścieżka osiągnięta przez dowiązanie symboliczne poza
drzewo robocze liczy się jako zmieniona. Pliki nieśledzone się nie liczą, jak w
`git describe --dirty`.

Limity: 200 000 ścieżek, indeks 64 MiB, 16 MiB na obiekt, 200 000
przejrzanych commitów, 100 000 tagów, 256 MiB zahaszowanych plików i
10-sekundowy termin szablonu. Od v0.30.0.

## Limity {#limits}

Wykonanie szablonu ma budżet kroków, aby prezentacja, której szablony zagnieżdżają
`range` nad dużymi listami danych, nie mogła zajmować renderera przez minuty.
Po przekroczeniu 1 048 576 kroków (iteracje pętli i wywołania szablonów, wspólne dla
`include` jednego rozwinięcia) lub 10 s prezentacja jest odrzucana z diagnostyką
`template.limit` zamiast się zawieszać. Krok kosztuje około 260 ns, więc zwykłe
prezentacje pozostają daleko poniżej tej granicy. Od v0.17.1.

## Wyłączanie {#turning-it-off}

`--no-template` czyta prezentację jako zwykły Marp: `{{` jest tekstem.
