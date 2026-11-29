---
title: "Plantillas"
weight: 30
description: "Interpolación con text/template de Go en una presentación: valores, diapositivas generadas, números de página, inclusiones."
tags: [templates]
---

La presentación es una [`text/template`](https://pkg.go.dev/text/template) de Go,
evaluada **antes** de analizar el Markdown. Todo lo que ofrece el lenguaje de
plantillas de Go (acciones, tuberías, `if`, `range`, `with`, variables)
funciona en una presentación.

## Datos {#data}

El punto de la plantilla contiene las claves del front matter, luego las claves
de su mapa `data:`, y luego los datos indicados en la línea de comandos o en
`slides.yaml`, cada uno sobrescribiendo al anterior.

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

Desde la línea de comandos:

| Opción | Aporta |
| --- | --- |
| `--data file.yaml` | un archivo YAML o JSON de datos (repetible) |
| `--set key=value` | un valor (repetible) |

## Generar diapositivas {#generating-slides}

Todo el cuerpo es una plantilla, así que un `range` que escribe `---` escribe
diapositivas:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Página y total {#page-and-total}

`{{ page }}` y `{{ total }}` son el número de la diapositiva y el número de
diapositivas. Solo se conocen una vez dividida la presentación, así que se
rellenan entonces: una presentación generada cuenta las diapositivas que generó.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Incluir {#include}

`{{ include "parts/agenda.md" }}` inserta otro archivo, relativo a la
presentación.

## El código se deja tal cual {#code-is-left-alone}

Los bloques de código y los fragmentos de código en línea se apartan antes de
ejecutar la plantilla y se restituyen sin cambios, de modo que una diapositiva
sobre plantillas de Go puede mostrar `{{ .Name }}` sin escaparlo.

## Imprimir la versión de la presentación {#printing-the-decks-version}

`{{ git "describe" }}` imprime la etiqueta y el commit a partir de los que se
construyó la presentación, de modo que un PDF no pueda alegar una versión de la
que no procede:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verbo | Da |
| --- | --- |
| `describe` | como `git describe --tags`, más `-dirty` si el árbol de trabajo difiere |
| `tag` | la etiqueta en HEAD |
| `commit` | el nombre del commit de 7 caracteres |
| `dirty` | `true` o `false`; utilizable como `{{ if git "dirty" }}` |

En un front matter HCL es `git("describe")`. La función lee el repositorio del
**archivo** de la presentación, no del directorio de trabajo; un archivo
incluido pregunta por el suyo.

Sin repositorio o sin etiqueta, la construcción falla con `git.norepo` o
`git.notag`, indicando archivo y línea. Un segundo argumento es el valor
alternativo explícito: `{{ git "describe" "unversioned" }}` (no para `dirty`).
Cualquier otro verbo es `git.verb`; un repositorio dañado o que supera un
límite da `git.unreadable` o `git.limit`; una compilación WebAssembly (el
navegador) responde `git.unavailable`.

La presentación no es de fiar, ni tampoco el repositorio que la rodea: **el
binario git nunca se ejecuta**, porque un `.git/config` puede hacer que
`git status` ejecute un programa (`core.fsmonitor`). Las referencias, las refs
empaquetadas, las etiquetas anotadas, los archivos `.git` (worktrees) y el
índice se leen en Go. Un árbol de trabajo está sucio (dirty) cuando el índice
difiere de HEAD, una ruta está en conflicto o añadida con `-N`, o un archivo
seguido difiere del índice: primero por los datos stat (tamaño, mtime, modo) y
luego, cuando eso no lo decide o la entrada es «racily clean», calculando el
hash del archivo sin ningún filtro ni hook, de modo que un repositorio que
convierte los finales de línea aparece como sucio, nunca como limpio sin serlo.
Una ruta seguida alcanzada por un enlace simbólico fuera del árbol de trabajo
cuenta como cambiada. Los archivos sin seguimiento no cuentan, como en
`git describe --dirty`.

Límites: 200 000 rutas, un índice de 64 MiB, 16 MiB por objeto, 200 000
commits recorridos, 100 000 etiquetas, 256 MiB de archivos con hash y el plazo
de 10 segundos de la plantilla. Desde v0.30.0.

## Límites {#limits}

La ejecución de plantillas tiene un presupuesto de pasos, para que una
presentación cuyas plantillas anidan `range` sobre listas de datos grandes no
pueda tener ocupado el renderizador durante minutos. Pasados 1 048 576 pasos
(iteraciones de bucle y llamadas a plantillas, compartidos con los `include` de
una misma expansión) o 10 s, la presentación se rechaza con el diagnóstico
`template.limit` en lugar de colgarse. Un paso cuesta unos 260 ns, así que las
presentaciones normales quedan muy por debajo del límite. Desde v0.17.1.

## Desactivarlas {#turning-it-off}

`--no-template` lee la presentación como Marp plano: `{{` es texto.
