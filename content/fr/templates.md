---
title: "Gabarits"
weight: 30
description: "Interpolation de gabarits Go text/template dans une présentation : valeurs, diapositives générées, numéros de page, inclusions."
tags: [templates]
---

La présentation est un gabarit Go [`text/template`](https://pkg.go.dev/text/template),
évalué **avant** l'analyse du Markdown. Tout ce qu'offre le langage de gabarits
de Go — actions, pipelines, `if`, `range`, `with`, variables — fonctionne
dans une présentation.

## Données {#data}

Le point du gabarit contient les clés du front matter, puis les clés de son
mapping `data:`, puis les données fournies en ligne de commande ou dans `slides.yaml`
— chacune remplaçant la précédente.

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

En ligne de commande :

| Option | Fournit |
| --- | --- |
| `--data file.yaml` | un fichier de données YAML ou JSON (répétable) |
| `--set key=value` | une valeur (répétable) |

## Générer des diapositives {#generating-slides}

Le corps entier est un seul gabarit : un `range` qui écrit `---` écrit donc des diapositives :

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Numéro de page et total {#page-and-total}

`{{ page }}` et `{{ total }}` sont le numéro de la diapositive et le nombre de
diapositives. Ils ne sont connus qu'une fois la présentation découpée : ils sont donc renseignés
à ce moment-là — une présentation générée compte les diapositives qu'elle a générées.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Inclusion {#include}

`{{ include "parts/agenda.md" }}` insère un autre fichier, relatif à la
présentation.

## Le code n'est pas touché {#code-is-left-alone}

Les blocs de code délimités et les extraits de code en ligne sont mis de côté avant l'exécution du gabarit
puis restitués tels quels : une diapositive consacrée aux gabarits Go peut ainsi montrer
`{{ .Name }}` sans l'échapper.

## Afficher la version du diaporama {#printing-the-decks-version}

`{{ git "describe" }}` affiche le tag et le commit dont le diaporama a été
construit, si bien qu'un PDF ne peut pas prétendre à une version dont il n'est
pas issu :

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verbe | Donne |
| --- | --- |
| `describe` | comme `git describe --tags`, plus `-dirty` si l'arbre de travail diffère |
| `tag` | le tag sur HEAD |
| `commit` | le nom du commit sur 7 caractères |
| `dirty` | `true` ou `false` ; utilisable comme `{{ if git "dirty" }}` |

Dans un front matter HCL, c'est `git("describe")`. La fonction lit le dépôt du
**fichier** du diaporama, pas du répertoire courant ; un fichier inclus
interroge le sien.

Sans dépôt ou sans tag, la construction échoue avec `git.norepo` ou
`git.notag`, en nommant le fichier et la ligne. Un second argument est la
valeur de repli explicite : `{{ git "describe" "unversioned" }}` (pas pour
`dirty`). Tout autre verbe est `git.verb` ; un dépôt endommagé ou au-delà d'une
borne donne `git.unreadable` ou `git.limit` ; une build WebAssembly (le
navigateur) répond `git.unavailable`.

Le diaporama n'est pas fiable, ni le dépôt qui l'entoure : **le binaire git
n'est jamais lancé**, car un `.git/config` peut faire exécuter un programme à
`git status` (`core.fsmonitor`). Les références, les refs empaquetées, les tags
annotés, les fichiers `.git` (worktrees) et l'index sont lus en Go. Un arbre de
travail est modifié (dirty) quand l'index diffère de HEAD, qu'un chemin est en
conflit ou ajouté avec `-N`, ou qu'un fichier suivi diffère de l'index :
d'abord par les données stat (taille, mtime, mode), puis, quand cela ne
tranche pas ou que l'entrée est « racily clean », par le hachage du fichier
sans aucun filtre ni hook, de sorte qu'un dépôt qui convertit les fins de ligne
paraît modifié, jamais propre à tort. Un chemin suivi atteint par un lien
symbolique hors de l'arbre de travail compte comme modifié. Les fichiers non
suivis ne comptent pas, comme avec `git describe --dirty`.

Bornes : 200 000 chemins, un index de 64 Mio, 16 Mio par objet, 200 000
commits parcourus, 100 000 tags, 256 Mio de fichiers hachés, et le délai de
10 secondes du modèle. Depuis v0.30.0.

## Limites {#limits}

L'exécution des gabarits a un budget d'étapes, pour qu'une présentation dont les gabarits imbriquent
des `range` sur de grandes listes de données ne puisse pas occuper le moteur de rendu pendant des
minutes. Au-delà de 1 048 576 étapes (itérations de boucle et appels de gabarit, partagés avec les
`include` d'une même expansion) ou de 10 s, la présentation est refusée avec le diagnostic
`template.limit` au lieu de se bloquer. Une étape coûte environ 260 ns : les présentations
ordinaires restent donc très en dessous de la borne. Depuis la v0.17.1.

## Désactivation {#turning-it-off}

`--no-template` lit la présentation comme du Marp ordinaire : `{{` est du texte.
