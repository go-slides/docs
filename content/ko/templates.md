---
title: "템플릿"
weight: 30
description: "프레젠테이션 안의 Go text/template 치환: 값, 생성된 슬라이드, 페이지 번호, 포함."
tags: [templates]
---

프레젠테이션은 Go [`text/template`](https://pkg.go.dev/text/template)이며,
Markdown을 파싱하기 **전에** 평가됩니다. 액션, 파이프라인, `if`, `range`,
`with`, 변수 등 Go 템플릿 언어의 모든 기능을 프레젠테이션에서 쓸 수 있습니다.

## 데이터 {#data}

템플릿의 점(dot)에는 프런트 매터의 키, 그다음 `data:` 매핑의 키, 그다음
명령줄이나 `slides.yaml`에서 넘긴 데이터가 차례로 담기며, 뒤의 것이 앞의 것을
덮어씁니다.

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

명령줄에서는 다음과 같이 넘깁니다.

| 플래그 | 넘기는 값 |
| --- | --- |
| `--data file.yaml` | 데이터를 담은 YAML 또는 JSON 파일(여러 번 지정 가능) |
| `--set key=value` | 값 하나(여러 번 지정 가능) |

## 슬라이드 생성하기 {#generating-slides}

본문 전체가 하나의 템플릿이므로, `---`를 출력하는 `range`는 슬라이드를 만들어
냅니다.

```markdown
{{ range .releases }}
---

# {{ .version }}

{{ range .changes }}- {{ . }}
{{ end }}
{{ end }}
```

## 페이지 번호와 전체 수 {#page-and-total}

`{{ page }}`와 `{{ total }}`은 슬라이드의 번호와 전체 슬라이드 수입니다. 이 값은
프레젠테이션을 슬라이드로 나눈 뒤에야 알 수 있으므로 그때 채워집니다. 따라서
생성된 프레젠테이션도 자신이 생성한 슬라이드를 정확히 셉니다.

```markdown
<!-- footer: "{{ page }} / {{ total }}" -->
```

## 포함 {#include}

`{{ include "parts/agenda.md" }}`는 프레젠테이션 기준 상대 경로의 다른 파일을
삽입합니다.

## 코드는 건드리지 않음 {#code-is-left-alone}

펜스 코드 블록과 인라인 코드는 템플릿을 실행하기 전에 따로 빼 두었다가 그대로
되돌려 놓습니다. 그래서 Go 템플릿을 다루는 슬라이드에서도 이스케이프 없이
`{{ .Name }}`을 보여 줄 수 있습니다.

## 덱의 버전 출력하기 {#printing-the-decks-version}

`{{ git "describe" }}`는 덱을 빌드한 태그와 커밋을 출력하므로, PDF가 자신이 만들어지지 않은 버전을 내세울 수 없습니다.

```markdown
<!-- footer: '{{ git "describe" }}' -->
```

| 동사 | 결과 |
| --- | --- |
| `describe` | `git describe --tags`와 같으며, 작업 트리가 다르면 `-dirty`가 붙음 |
| `tag` | HEAD의 태그 |
| `commit` | 7자 커밋 이름 |
| `dirty` | `true` 또는 `false`. `{{ if git "dirty" }}`로 사용 가능 |

HCL 프런트 매터에서는 `git("describe")`입니다. 이 함수는 작업 디렉터리가 아니라 덱 **파일**의 저장소를 읽습니다. 포함된 파일은 자신의 저장소를 조회합니다.

저장소나 태그가 없으면 빌드는 파일과 줄을 알려 주며 `git.norepo` 또는 `git.notag`로 실패합니다. 두 번째 인자는 명시적 대체값입니다: `{{ git "describe" "unversioned" }}` (`dirty`에는 쓸 수 없음). 그 밖의 동사는 `git.verb`, 손상되었거나 한계를 넘은 저장소는 `git.unreadable` 또는 `git.limit`, WebAssembly 빌드(브라우저)는 `git.unavailable`을 반환합니다.

덱은 신뢰할 수 없으며, 그 주변의 저장소도 마찬가지입니다. **git 바이너리는 절대 실행되지 않습니다.** `.git/config`가 `git status`로 프로그램을 실행하게 만들 수 있기 때문입니다(`core.fsmonitor`). 참조, 패킹된 ref, 주석 태그, `.git` 파일(worktree), 인덱스는 Go로 읽습니다. 작업 트리가 dirty인 경우는 인덱스가 HEAD와 다르거나, 경로가 충돌 상태이거나 `-N`으로 추가되었거나, 추적 중인 파일이 인덱스와 다른 때입니다. 먼저 stat 데이터(크기, mtime, 모드)로 판단하고, 그것으로 결정되지 않거나 항목이 racily clean이면 필터나 훅을 전혀 적용하지 않고 파일을 해시합니다. 그래서 줄 바꿈을 변환하는 저장소는 dirty로 읽히며, 그렇지 않은데 clean으로 읽히는 일은 없습니다. 작업 트리 밖으로 나가는 심볼릭 링크를 거치는 추적 경로는 변경된 것으로 칩니다. 추적되지 않는 파일은 `git describe --dirty`처럼 세지 않습니다.

한계: 경로 200,000개, 64 MiB 인덱스, 객체당 16 MiB, 탐색하는 커밋 200,000개, 태그 100,000개, 해시하는 파일 256 MiB, 템플릿의 10초 제한. v0.30.0부터.

## 한계 {#limits}

템플릿 실행에는 단계 예산이 있어서, 큰 데이터 목록에 `range`를 중첩한 템플릿이
들어 있는 프레젠테이션이 렌더러를 몇 분씩 붙잡아 두지 못합니다. 1,048,576단계
(반복문 순회와 템플릿 호출, 한 번의 확장에서는 `include`와 합산)나 10초를
넘으면 프레젠테이션은 멈춰 있는 대신 진단 `template.limit`과 함께 거부됩니다.
한 단계는 약 260 ns가 들므로 일반적인 프레젠테이션은 이 한도에 한참 못 미칩니다.
v0.17.1부터 적용됩니다.

## 끄기 {#turning-it-off}

`--no-template`을 쓰면 프레젠테이션을 일반 Marp로 읽으며, `{{`는 텍스트로
취급됩니다.
