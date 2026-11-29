---
title: "Templates"
weight: 30
description: "Interpolação com text/template do Go em uma apresentação: valores, slides gerados, números de página, includes."
tags: [templates]
---

A apresentação é um [`text/template`](https://pkg.go.dev/text/template) do Go,
avaliado **antes** de o Markdown ser analisado. Tudo o que a linguagem de
templates do Go tem — ações, pipelines, `if`, `range`, `with`, variáveis —
funciona em uma apresentação.

## Dados {#data}

O ponto (dot) do template contém as chaves do front matter, depois as chaves do
mapeamento `data:`, depois os dados informados na linha de comando ou em
`slides.yaml` — cada um sobrescrevendo o anterior.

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

Pela linha de comando:

| Flag | Fornece |
| --- | --- |
| `--data file.yaml` | um arquivo YAML ou JSON de dados (repetível) |
| `--set key=value` | um valor (repetível) |

## Gerar slides {#generating-slides}

O corpo inteiro é um só template, então um `range` que escreve `---` escreve
slides:

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## Página e total {#page-and-total}

`{{ page }}` e `{{ total }}` são o número do slide e o número de slides. Eles só
são conhecidos depois que a apresentação foi dividida, então são preenchidos
nesse momento — uma apresentação gerada conta os slides que gerou.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## Include {#include}

`{{ include "parts/agenda.md" }}` insere outro arquivo, relativo à
apresentação.

## O código é deixado em paz {#code-is-left-alone}

Blocos de código delimitados e trechos de código em linha são postos de lado
antes de o template rodar e restaurados literalmente, então um slide sobre
templates Go pode mostrar `{{ .Name }}` sem escapá-lo.

## Imprimir a versão da apresentação {#printing-the-decks-version}

`{{ git "describe" }}` imprime a tag e o commit a partir dos quais a
apresentação foi construída, de modo que um PDF não possa alegar uma versão de
que não provém:

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| Verbo | Devolve |
| --- | --- |
| `describe` | como `git describe --tags`, mais `-dirty` se a árvore de trabalho diferir |
| `tag` | a tag em HEAD |
| `commit` | o nome do commit de 7 caracteres |
| `dirty` | `true` ou `false`; utilizável como `{{ if git "dirty" }}` |

Num front matter HCL é `git("describe")`. A função lê o repositório do
**arquivo** da apresentação, não do diretório de trabalho; um arquivo incluído
pergunta pelo seu.

Sem repositório ou sem tag, a construção falha com `git.norepo` ou
`git.notag`, indicando arquivo e linha. Um segundo argumento é o valor
alternativo explícito: `{{ git "describe" "unversioned" }}` (não para `dirty`).
Qualquer outro verbo é `git.verb`; um repositório danificado ou além de um
limite dá `git.unreadable` ou `git.limit`; uma compilação WebAssembly (o
navegador) responde `git.unavailable`.

A apresentação não é de confiança, nem o repositório à sua volta: **o binário
git nunca é executado**, pois um `.git/config` pode fazer `git status` executar
um programa (`core.fsmonitor`). Referências, refs empacotadas, tags anotadas,
arquivos `.git` (worktrees) e o índice são lidos em Go. Uma árvore de trabalho
está suja (dirty) quando o índice difere de HEAD, um caminho está em conflito ou
adicionado com `-N`, ou um arquivo rastreado difere do índice: primeiro pelos
dados stat (tamanho, mtime, modo) e, depois, quando isso não decide ou a entrada
é «racily clean», pelo hash do arquivo sem qualquer filtro ou hook, de modo que
um repositório que converte fins de linha aparece como sujo, nunca como limpo
sem o ser. Um caminho rastreado alcançado por um link simbólico para fora da
árvore de trabalho conta como alterado. Arquivos não rastreados não contam,
como em `git describe --dirty`.

Limites: 200 000 caminhos, um índice de 64 MiB, 16 MiB por objeto, 200 000
commits percorridos, 100 000 tags, 256 MiB de arquivos com hash e o prazo de
10 segundos do modelo. Desde a v0.30.0.

## Limites {#limits}

A execução dos templates tem um orçamento de passos, para que uma apresentação
cujos templates aninham `range` sobre listas de dados grandes não possa manter o
renderizador ocupado por minutos. Passados 1.048.576 passos (iterações de laço e
chamadas de template, compartilhados com os `include`s de uma mesma expansão) ou
10 s, a apresentação é recusada com o diagnóstico `template.limit` em vez de
travar. Um passo custa cerca de 260 ns, então as apresentações comuns ficam bem
abaixo do limite. Desde a v0.17.1.

## Desativar {#turning-it-off}

`--no-template` lê a apresentação como Marp simples: `{{` é texto.
