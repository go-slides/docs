---
title: "Go 라이브러리: 미리보기 편집"
weight: 59
description: "호스트를 위한 editor 패키지: 안정적인 ID를 가진 슬라이드의 요소와 이미지, 그리고 미리보기 위의 제스처를 파일의 텍스트 편집으로 바꾸는 editor.Plan."
tags: [library, editor, api]
---

`editor` 패키지는 호스트(플레이그라운드,
[VS Code 확장](../vscode/))에 슬라이드를 데이터로 제공합니다. v0.32.0부터는 이미지
모서리 끌기 같은 미리보기 위의 제스처에도 응답하여, 파일이 같은 내용을 말하게 하는
텍스트 편집을 돌려줍니다. 그다음 미리보기는 키 입력 뒤와 똑같이 다시 렌더링됩니다.

## 요소와 이미지

`editor.Render(req)`는 미리보기 외에 두 개의 목록을 반환합니다. 둘 다 JSON 목록이며
`null`이 되는 일은 없고, 슬라이드를 파싱할 수 없으면 비어 있습니다.

| 필드 | 내용 |
|---|---|
| `Elements` | 최상위의 각 블록: `ID`(`s0.b0`, 슬라이드 다음 블록), `Span`(요청 소스 안에서 블록의 바이트 오프셋), `SpanUTF16`(같은 값을 UTF-16 코드 단위로), `Kind`(`heading`, `paragraph`, `list`, `code`, `quote`, `html`, `table`, `math`, `other`), `Lock` |
| `Images` | 잠기지 않은 요소의 각 인라인 이미지: `ID`(`s0.b0.i0`), `Element`, `Alt`(대체 텍스트의 바이트 범위)와 `AltUTF16`(같은 값을 UTF-16 코드 단위로), 렌더러가 읽는 `Width`와 `Height`(`400px`, `50%`, `auto`, 빈 값), `bg` 이미지의 `Background` |

ID는 0부터 셉니다. `s0.b0`은 첫 번째 슬라이드의 첫 번째 블록이고, `s1.b0`은 두 번째
슬라이드의 첫 번째 블록입니다. ID는 안정적입니다. 두 번째 슬라이드 안의 편집은 첫 번째
슬라이드의 ID를 건드리지 않습니다. 템플릿이 만들었거나 덱이 합성한 요소는 잠겨 있고
이미지가 없습니다. 그 텍스트는 파일이 말하는 내용이 아니기 때문입니다.

결과에는 `Digest`도 들어 있으며, ID를 무엇에서 읽었는지 나타냅니다. 슬라이드가
파싱되어 나오는 레이아웃(각 요소의 ID, 종류, 잠금, 범위, 각 이미지의 ID, 대체 텍스트
범위, 크기), 소스, 그 경로, `NoConfig`, 그리고 요청의 프로젝트 파일과 디렉터리 목록입니다
(`Lang`과 `HTML`은 ID를 옮기지 않습니다). 레이아웃이 포함되는 이유는 템플릿이 요청 밖에서
읽는 것(`env`, `now`)에 따라 블록을 추가하거나 제거할 수 있고, 입력이 바뀌지 않아도
ID가 밀리기 때문입니다. 그 경우 다이제스트도 바뀝니다. Go API에서 오프셋은 바이트입니다. JavaScript 호스트는 문자열을
UTF-16 코드 단위로 읽으므로 JSON은 둘 다 가지고 있습니다: `spanUtf16`, `altUtf16`, 그리고
계획의 각 편집에 있는 `startUtf16`과 `endUtf16`입니다. `edit.Inverse`의 편집도
UTF-16 오프셋을 가지며, 편집된 텍스트(계획을 적용한 뒤의 텍스트) 기준으로 셉니다.

## `editor.Plan`

```go
r := editor.Render(req)
p := editor.Plan(req, editor.Gesture{
	Op:     "resize",
	ID:     "s0.b0.i0",
	Digest: r.Digest,                                  // 필수: 이 id가 나온 렌더링
	Width:  &editor.Size{Value: 320},                  // 기본은 px
	Height: &editor.Size{Value: 200, Unit: "px"},
})
// p.Edits: []edit.TextEdit{{Start, End, Text}}, nil이 되지 않음
out, err := edit.Apply(req.Source, p.Edits)   // 제스처 하나, 실행 취소 단계 하나
back, err := edit.Inverse(req.Source, p.Edits) // 그것을 되돌리는 편집
```

편집은 이미지의 마지막 `w:` 또는 `h:` 단어의 값을 다시 쓰거나, 대체 텍스트의 마지막
단어 뒤에 ` w:320 h:200`을 덧붙이며, 다른 바이트는 건드리지 않습니다. 키워드의 표기
(`w:`, `width:`)와 명시된 `px`는 유지됩니다. 아무것도 바꾸지 않는 제스처는 편집을 계획하지
않습니다. 값은 정수로 반올림됩니다: 1에서 100000 `px`, 1에서 10000 `%`.

결과는 `PlanResult{Edits, Error, Code, Diagnostics}`입니다. `Error`가 설정되면 `Edits`는
비어 있고 `Code`는 다음 중 하나입니다.

| 코드 | 의미 |
|---|---|
| `bad-request` | 알 수 없는 동작 또는 단위 |
| `no-target` | 그런 이미지가 없음 |
| `bad-size` | 0, 음수, 숫자가 아님, 또는 범위를 벗어남 |
| `locked` | 요소가 템플릿에서 나왔거나 정규화되었거나 합성됨 |
| `unsupported` | 렌더러가 크기를 무시함: 인라인 이미지의 백분율(Marpit도 무시합니다). 배경 이미지는 받아들입니다 |
| `unsafe` | 편집이 요청한 대로 다시 읽히지 않음. 참조 이미지(`![a][r]`)처럼 |
| `stale` | 제스처를 요청의 다른 버전(소스, 파일 또는 레이아웃)에서 읽었거나, ID가 더 이상 텍스트와 맞지 않음: 다시 렌더링한 뒤 계획 |
| `parse` | 슬라이드를 파싱할 수 없음. `Diagnostics`가 위치를 알려 줌 |

메시지는 고정된 텍스트이며, 파서나 템플릿이 말하거나 읽은 내용이 아닙니다.

계획은 렌더러와 대조하여 검사됩니다. 편집된 요소는 템플릿을 끄고 파일 접근 없이 다시
파싱되며, 이미지가 요청한 대로 다시 읽히지 않으면 거부됩니다. 대체 텍스트가 크기
키워드와 평범한 단어로만 이루어져 있고 그 대상이 단순한 `(url)`(공백, 괄호, 꺾쇠괄호가
없음. 참조 이미지는 항상 검사됨)일 때는 그 안의 어떤 것도 텍스트의 파싱 방식을 바꿀 수
없으므로 이 검사는 생략됩니다. 슬라이드 100장짜리 덱에서 측정하면,
이미 파싱된 덱에 대한 `edit.Plan`은 할당 9회입니다. 호출마다 덱을 파싱하는
`editor.Plan`은 약 6313회입니다.

그 뒤에 있는 `edit` 패키지는 렌더러 없는 순수 Go입니다:
`edit.Plan(source, deck, edit.Resize{...})`, `edit.Apply`, `edit.Inverse`.
덱은 `deck.Options{SpanMap: true}`로 파싱되어 있어야 하며, 그렇지 않으면
`edit.Plan`은 `edit.ErrNoSpanMap`을 반환합니다.
