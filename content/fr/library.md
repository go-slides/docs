---
title: "Bibliothèque Go : modifier l'aperçu"
weight: 59
description: "Le paquet editor pour les hôtes : les éléments et images du diaporama avec des identifiants stables, et editor.Plan, un geste sur l'aperçu traduit en modifications de texte du fichier."
tags: [library, editor, api]
---

Le paquet `editor` donne à un hôte (le terrain de jeu, l'[extension VS Code](../vscode/))
le diaporama sous forme de données. Depuis v0.32.0, il répond aussi à un geste sur
l'aperçu, comme faire glisser le coin d'une image, par les modifications de texte
qui font dire la même chose au fichier. L'aperçu est ensuite rendu de nouveau,
comme après n'importe quelle frappe.

## Éléments et images

`editor.Render(req)` renvoie, en plus de l'aperçu, deux listes. Ce sont des listes
JSON, jamais `null`, et vides quand le diaporama ne s'analyse pas.

| Champ | Contenu |
|---|---|
| `Elements` | chaque bloc de premier niveau : `ID` (`s0.b0`, diapositive puis bloc), `Span` (décalages en octets du bloc dans la source de la requête), `SpanUTF16` (la même chose en unités de code UTF-16), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | chaque image en ligne d'un élément non verrouillé : `ID` (`s0.b0.i0`), `Element`, `Alt` (la plage d'octets de son texte alternatif) et `AltUTF16` (la même chose en unités de code UTF-16), `Width` et `Height` tels que le moteur de rendu les lit (`400px`, `50%`, `auto`, vide), `Background` pour une image `bg` |

Les identifiants comptent à partir de 0 : `s0.b0` est le premier bloc de la
première diapositive, `s1.b0` le premier bloc de la deuxième. Les identifiants
sont stables : une modification dans la deuxième diapositive laisse ceux de la
première en paix. Un élément produit par un modèle ou synthétisé par le
diaporama est verrouillé et n'a pas d'images, car son texte n'est pas ce que dit
le fichier.

Le résultat contient aussi `Digest`, qui identifie ce dont les identifiants ont été
lus : la disposition en laquelle le diaporama s'analyse (identifiant, genre,
verrou et plage de chaque élément ; identifiant, plage du texte alternatif et
tailles de chaque image), la source, son chemin, `NoConfig`, et les fichiers de
projet et listages de répertoires de la requête (`Lang` et `HTML` ne déplacent
pas les identifiants). La disposition en fait partie parce qu'un modèle peut
ajouter ou retirer un bloc selon ce qu'il lit hors de la requête (`env`, `now`),
ce qui déplace les identifiants sans changer les entrées : le condensé change
alors aussi. Les décalages
sont des octets dans l'API Go. Un hôte JavaScript lit les chaînes en unités de
code UTF-16 ; le JSON porte donc les deux : `spanUtf16`, `altUtf16`, ainsi que
`startUtf16` et `endUtf16` sur chaque modification d'un plan. Les modifications
d'`edit.Inverse` portent elles aussi des décalages UTF-16, comptés dans le texte
modifié (le texte une fois le plan appliqué).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // obligatoire : le rendu d'où vient l'identifiant
	Width:  &editor.Size{Value: 320},                  // px par défaut
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, jamais nil
out, err := edit.Apply(req.Source, p.Edits)   // un geste, une étape d'annulation
back, err := edit.Inverse(req.Source, p.Edits) // les modifications qui l'annulent
```

Les modifications réécrivent la valeur du dernier mot `w:` ou `h:` de l'image, ou
ajoutent ` w:320 h:200` après le dernier mot du texte alternatif, et ne touchent
aucun autre octet. L'orthographe du mot-clé (`w:`, `width:`) et un `px` explicite
sont conservés. Un geste qui ne change rien ne planifie aucune modification. Les
valeurs sont arrondies à l'entier : de 1 à 100000 `px`, de 1 à 10000 `%`.

Le résultat est `PlanResult{Edits, Error, Code, Diagnostics}`. Quand `Error` est
renseigné, `Edits` est vide et `Code` vaut l'un de :

| Code | Signification |
|---|---|
| `bad-request` | opération ou unité inconnue |
| `no-target` | pas de telle image |
| `bad-size` | zéro, négatif, pas un nombre, ou hors limites |
| `locked` | l'élément vient d'un modèle, est normalisé ou synthétisé |
| `unsupported` | le moteur de rendu ignorerait la taille : un pourcentage sur une image en ligne (Marpit l'ignore aussi) ; une image d'arrière-plan l'accepte |
| `unsafe` | la modification ne se relirait pas comme demandé, comme pour une image par référence (`![a][r]`) |
| `stale` | le geste a été lu depuis une autre version de la requête (sa source, ses fichiers ou sa disposition), ou ses identifiants ne correspondent plus au texte : rendre de nouveau, puis planifier |
| `parse` | le diaporama ne s'analyse pas ; `Diagnostics` dit où |

Les messages sont des textes fixes, jamais ce qu'un analyseur ou un modèle a dit ou lu.

Un plan est vérifié contre le moteur de rendu : l'élément modifié est analysé de
nouveau, modèles désactivés et sans accès aux fichiers, et refusé si l'image ne se
relirait pas comme demandé. Quand le texte alternatif n'est fait que de mots-clés
de taille et de mots simples, et que sa destination est un simple `(url)` (sans
espaces, parenthèses ni chevrons ; une image par référence est toujours vérifiée),
rien en lui ne peut changer la façon dont le texte s'analyse, et cette vérification
est sautée. Mesuré sur un diaporama de 100 diapositives, `edit.Plan` sur un
diaporama déjà analysé coûte alors 9 allocations ; `editor.Plan`, qui analyse le
diaporama à chaque appel, en coûte environ 6313.

Le paquet `edit` qui le sous-tend est du Go pur, sans le moteur de rendu :
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` et `edit.Inverse`.
Le diaporama doit être analysé avec `deck.Options{SpanMap: true}` ; sans cela,
`edit.Plan` renvoie `edit.ErrNoSpanMap`.
