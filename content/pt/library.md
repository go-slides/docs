---
title: "Biblioteca Go: editar a pré-visualização"
weight: 59
description: "O pacote editor para anfitriões: os elementos e imagens da apresentação com identificadores estáveis, e editor.Plan, um gesto na pré-visualização convertido em edições de texto do arquivo."
tags: [library, editor, api]
---

O pacote `editor` dá a um anfitrião (o playground, a
[extensão do VS Code](../vscode/)) a apresentação como dados. Desde a v0.32.0
também responde a um gesto na pré-visualização, como arrastar o canto de uma
imagem, com as edições de texto que fazem o arquivo dizer o mesmo. A
pré-visualização é então renderizada de novo, como após qualquer tecla digitada.

## Elementos e imagens

`editor.Render(req)` devolve, além da pré-visualização, duas listas. Ambas são
listas JSON, nunca `null`, e vazias quando a apresentação não é analisada.

| Campo | Conteúdo |
|---|---|
| `Elements` | cada bloco de primeiro nível: `ID` (`s0.b0`, slide e depois bloco), `Span` (deslocamentos em bytes do bloco na fonte da requisição), `SpanUTF16` (o mesmo em unidades de código UTF-16), `Kind` (`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | cada imagem em linha de um elemento não bloqueado: `ID` (`s0.b0.i0`), `Element`, `Alt` (o intervalo de bytes do seu texto alternativo) e `AltUTF16` (o mesmo em unidades de código UTF-16), `Width` e `Height` como o renderizador os lê (`400px`, `50%`, `auto`, vazio), `Background` para uma imagem `bg` |

Os identificadores contam a partir de 0: `s0.b0` é o primeiro bloco do primeiro
slide, `s1.b0` o primeiro bloco do segundo. Os identificadores são estáveis: uma
edição dentro do segundo slide deixa em paz os do primeiro. Um elemento produzido
por um modelo ou sintetizado pela apresentação é bloqueado e não tem imagens,
porque o seu texto não é o que o arquivo diz.

O resultado também contém `Digest`, que identifica de onde os identificadores
foram lidos: o layout em que a apresentação é analisada (identificador, tipo, bloqueio e
intervalo de cada elemento; identificador, intervalo do texto alternativo e
tamanhos de cada imagem), a fonte, o seu caminho, `NoConfig`, e os arquivos de
projeto e listagens de diretórios da requisição (`Lang` e `HTML` não deslocam os
identificadores). O layout faz parte dele porque um modelo pode acrescentar ou
remover um bloco conforme o que lê fora da requisição (`env`, `now`), o que desloca
os identificadores sem mudar as entradas: o resumo então também muda.
Na API Go os deslocamentos são bytes. Um anfitrião JavaScript lê as strings em
unidades de código UTF-16, por isso o JSON leva os dois: `spanUtf16`, `altUtf16`,
e `startUtf16` e `endUtf16` em cada edição de um plano. As edições de
`edit.Inverse` também levam deslocamentos UTF-16, contados no texto editado (o
texto depois de aplicado o plano).

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // obrigatório: a renderização de onde veio o id
	Width:  &editor.Size{Value: 320},                  // px por padrão
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, nunca nil
out, err := edit.Apply(req.Source, p.Edits)   // um gesto, um passo de desfazer
back, err := edit.Inverse(req.Source, p.Edits) // as edições que o desfazem
```

As edições reescrevem o valor da última palavra `w:` ou `h:` da imagem, ou
acrescentam ` w:320 h:200` depois da última palavra do texto alternativo, e não
tocam em nenhum outro byte. A grafia da palavra-chave (`w:`, `width:`) e um `px`
explícito são mantidos. Um gesto que não muda nada não planeja nenhuma edição. Os
valores são arredondados para inteiros: de 1 a 100000 `px`, de 1 a 10000 `%`.

O resultado é `PlanResult{Edits, Error, Code, Diagnostics}`. Quando `Error` está
definido, `Edits` está vazio e `Code` é um de:

| Código | Significado |
|---|---|
| `bad-request` | operação ou unidade desconhecida |
| `no-target` | não existe essa imagem |
| `bad-size` | zero, negativo, não é um número ou fora do intervalo |
| `locked` | o elemento vem de um modelo, é normalizado ou sintetizado |
| `unsupported` | o renderizador ignoraria o tamanho: uma porcentagem numa imagem em linha (o Marpit também a ignora); uma imagem de fundo a aceita |
| `unsafe` | a edição não seria lida de volta como pedido, como numa imagem por referência (`![a][r]`) |
| `stale` | o gesto foi lido de outra versão da requisição (fonte, arquivos ou layout), ou os seus identificadores já não encaixam no texto: renderizar de novo e depois planejar |
| `parse` | a apresentação não é analisada; `Diagnostics` diz onde |

As mensagens são textos fixos, nunca o que um analisador ou um modelo disse ou leu.

Um plano é verificado contra o renderizador: o elemento editado é analisado de
novo, com os modelos desligados e sem acesso a arquivos, e recusado se a imagem
não fosse lida de volta como pedido. Quando o texto alternativo é feito só de
palavras-chave de tamanho e palavras simples, e o seu destino é um `(url)` simples
(sem espaços, parênteses nem colchetes angulares; uma imagem por referência é
sempre verificada), nada nele pode mudar a forma como o texto é analisado, e essa
verificação é dispensada. Medido numa apresentação de 100 slides, `edit.Plan`
sobre uma apresentação já analisada custa então 9 alocações; `editor.Plan`, que
analisa a apresentação a cada chamada, custa cerca de 6313.

O pacote `edit` por trás é Go puro, sem o renderizador:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply` e `edit.Inverse`.
A apresentação deve ser analisada com `deck.Options{SpanMap: true}`; sem isso,
`edit.Plan` devolve `edit.ErrNoSpanMap`.
