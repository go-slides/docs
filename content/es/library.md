---
title: "Biblioteca Go: editar la vista previa"
weight: 59
description: "El paquete editor para anfitriones: los elementos e imágenes de la presentación con identificadores estables, y editor.Plan, un gesto sobre la vista previa convertido en ediciones de texto del archivo."
tags: [library, editor, api]
---

El paquete `editor` da a un anfitrión (el playground, la
[extensión de VS Code](../vscode/)) la presentación como datos. Desde v0.32.0
también responde a un gesto sobre la vista previa, como arrastrar la esquina de
una imagen, con las ediciones de texto que hacen que el archivo diga lo mismo.
Después la vista previa se renderiza de nuevo, como tras cualquier pulsación de
tecla.

## Elementos e imágenes

`editor.Render(req)` devuelve, además de la vista previa, dos listas. Ambas son
listas JSON, nunca `null`, y están vacías cuando la presentación no se analiza.

| Campo | Contenido |
|---|---|
| `Elements` | cada bloque de primer nivel: `ID` (`s0.b0`, diapositiva y luego bloque), `Span` (desplazamientos en bytes del bloque en la fuente de la petición), `SpanUTF16` (lo mismo en unidades de código UTF-16), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | cada imagen en línea de un elemento no bloqueado: `ID` (`s0.b0.i0`), `Element`, `Alt` (el rango de bytes de su texto alternativo) y `AltUTF16` (lo mismo en unidades de código UTF-16), `Width` y `Height` tal como los lee el renderizador (`400px`, `50%`, `auto`, vacío), `Background` para una imagen `bg` |

Los identificadores cuentan desde 0: `s0.b0` es el primer bloque de la primera
diapositiva, `s0.b0` el primer bloque de la segunda. Los identificadores son
estables: una edición dentro de la segunda diapositiva deja en paz los de la
primera. Un elemento producido por una plantilla o sintetizado por la
presentación está bloqueado y no tiene imágenes, porque su texto no es lo que
dice el archivo.

El resultado también contiene `Digest`, que identifica de qué se leyeron los
identificadores: la disposición a la que se analiza la presentación (identificador,
tipo, bloqueo y rango de cada elemento; identificador, rango del texto alternativo
y tamaños de cada imagen), la fuente, su ruta, `NoConfig`, y los archivos de
proyecto y listados de directorios de la petición (`Lang` y `HTML` no desplazan
los identificadores). La disposición forma parte de él porque una plantilla puede
añadir o quitar un bloque según lo que lea fuera de la petición (`env`, `now`), lo
que desplaza los identificadores sin cambiar las entradas: entonces el resumen
también cambia. En la API de Go los
desplazamientos son bytes. Un anfitrión JavaScript lee las cadenas en unidades de
código UTF-16, así que el JSON lleva ambos: `spanUtf16`, `altUtf16`, y
`startUtf16` y `endUtf16` en cada edición de un plan. Las ediciones de
`edit.Inverse` también llevan desplazamientos UTF-16, contados en el texto
editado (el texto una vez aplicado el plan).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // obligatorio: el renderizado del que viene el id
	Width:  &editor.Size{Value: 320},                  // px por defecto
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, nunca nil
out, err := edit.Apply(req.Source, p.Edits)   // un gesto, un paso de deshacer
back, err := edit.Inverse(req.Source, p.Edits) // las ediciones que lo deshacen
```

Las ediciones reescriben el valor de la última palabra `w:` o `h:` de la imagen, o
añaden ` w:320 h:200` tras la última palabra del texto alternativo, y no tocan
ningún otro byte. Se conservan la grafía de la palabra clave (`w:`, `width:`) y un
`px` explícito. Un gesto que no cambia nada no planifica ninguna edición. Los
valores se redondean a enteros: de 1 a 100000 `px`, de 1 a 10000 `%`.

El resultado es `PlanResult{Edits, Error, Code, Diagnostics}`. Cuando `Error` está
establecido, `Edits` está vacío y `Code` es uno de:

| Código | Significado |
|---|---|
| `bad-request` | operación o unidad desconocida |
| `no-target` | no existe tal imagen |
| `bad-size` | cero, negativo, no es un número o fuera de rango |
| `locked` | el elemento viene de una plantilla, está normalizado o sintetizado |
| `unsupported` | el renderizador ignoraría el tamaño: un porcentaje en una imagen en línea (Marpit también lo ignora); una imagen de fondo sí lo acepta |
| `unsafe` | la edición no se leería de vuelta como se pidió, como en una imagen por referencia (`![a][r]`) |
| `stale` | el gesto se leyó de otra versión de la petición (su fuente, archivos o disposición), o sus identificadores ya no encajan con el texto: renderizar de nuevo y luego planificar |
| `parse` | la presentación no se analiza; `Diagnostics` dice dónde |

Los mensajes son textos fijos, nunca lo que dijo o leyó un analizador o una
plantilla.

Un plan se comprueba contra el renderizador: el elemento editado se analiza de
nuevo, con las plantillas desactivadas y sin acceso a archivos, y se rechaza si la
imagen no se leería de vuelta como se pidió. Cuando el texto alternativo son solo
palabras clave de tamaño y palabras simples, y su destino es un `(url)` simple (sin
espacios, paréntesis ni ángulos; una imagen por referencia siempre se comprueba),
nada en él puede cambiar cómo se analiza el texto, y esa comprobación se omite. Medido
en una presentación de 100 diapositivas, `edit.Plan` sobre una presentación ya
analizada cuesta entonces 9 asignaciones; `editor.Plan`, que analiza la
presentación en cada llamada, cuesta unas 6313.

El paquete `edit` que hay detrás es Go puro, sin el renderizador:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` y `edit.Inverse`.
La presentación debe analizarse con `deck.Options{SpanMap: true}`; sin eso,
`edit.Plan` devuelve `edit.ErrNoSpanMap`.
