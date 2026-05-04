---
name: codereview-create-mr
description: >
  설계문서를 첨부하여 GitLab Merge Request를 생성한다.
  glab 설치 여부를 확인하고 없으면 자동 설치 후 진행한다.
  머지 담당자가 한눈에 파악할 수 있는 변경 요약을 상단에 작성하고,
  설계문서(design-intent, code-quality-guide, review-comments)는 접기 섹션으로 첨부한다.
license: MIT
allowed-tools: shell
---

# GitLab Merge Request 생성

## 산출물 경로

```
.review-artifacts/{branch-name}/mr-description.md
```

`{branch-name}`은 `git branch --show-current`로 resolve한다.

---

## 절차

### 1. glab 설치 확인 및 설치

`glab version` 명령으로 설치 여부를 확인한다.
**설치되어 있지 않으면 아래 OS별 방법으로 자동 설치를 진행하고 완료 후 다음 단계로 계속 진행한다.**
설치를 진행할 때 사용자에게 "glab이 설치되어 있지 않아 자동으로 설치합니다."를 알린다.

```
macOS     → brew install glab
Linux     → sudo apt install glab  (apt 없으면 snap: sudo snap install glab)
Windows   → winget install --id glab.glab  (winget 없으면 scoop: scoop install glab)
```

설치 후 `glab auth status`로 인증 상태를 확인한다.
인증이 안 되어 있으면 사용자에게 아래 명령 실행을 요청하고 대기한다:
```sh
glab auth login --hostname {GITLAB_HOST} --token {PERSONAL_ACCESS_TOKEN}
```

### 2. 사전 정보 수집

1. `git branch --show-current`로 현재 branch명을 확인한다.
2. `git config user.name`으로 작성자명을 확인한다.
3. 다음 산출물을 읽는다:
   - `.review-artifacts/{branch-name}/pr-body.md`
   - `.review-artifacts/{branch-name}/design-intent.md`
   - `.review-artifacts/{branch-name}/code-quality-guide.md`
   - `.review-artifacts/{branch-name}/review-comments.md`
4. 사용자에게 다음을 확인한다 (미입력 시 기본값 사용):
   - **base branch** (기본: `main`)
   - **MR 제목**: `pr-body.md` 첫 번째 H1에서 추출하여 제안. 사용자가 수정 가능.
   - **assignee**: MR에 할당할 GitLab 유저명 (선택)
   - **labels**: 붙일 레이블 (선택)

### 3. MR 본문 조합 및 저장

산출물을 분석하여 아래 구조로 `mr-description.md`를 작성한다.
**상단의 변경 요약은 머지 담당자가 30초 안에 전체 변경을 파악할 수 있도록 간결하게 작성한다.**
- 각 항목은 1~2줄 이내로 핵심만 기술한다.
- 없는 항목(이슈 수정이 없는 경우 등)은 해당 섹션을 생략한다.

```markdown
# {MR 제목}

**브랜치**: `{branch-name}` → `{base-branch}`
**작성자**: {git config user.name}

---

## 🐛 수정된 이슈
<!-- 버그, 오류, 비정상 동작 수정 항목만 작성 -->
- {이슈 항목}: {한 줄 설명}

## ✨ 개선사항
<!-- 기능 추가, 성능 개선, 리팩터링 등 작성 -->
- {개선 항목}: {한 줄 설명}

## 🖥️ 변경된 화면 / 기능
<!-- UI 변경, 신규 화면, 흐름 변경이 있을 경우만 작성 -->
- {화면/기능명}: {어떻게 바뀌었는지 한 줄}

## 📁 주요 변경 파일
| 파일 | 변경 유형 | 설명 |
|------|----------|------|
| `{파일경로}` | 추가/수정/삭제 | {한 줄 설명} |

---

> 아래는 코드리뷰 파이프라인 산출물입니다. 필요 시 펼쳐서 확인하세요.

<details>
<summary>📐 설계의도</summary>

{design-intent.md 전체 내용}

</details>

<details>
<summary>📋 평가기준</summary>

{code-quality-guide.md 전체 내용}

</details>

<details>
<summary>🔍 코드리뷰 코멘트</summary>

{review-comments.md 전체 내용}

</details>
```

### 4. 브랜치 Push

```sh
git push -u origin {branch-name}
```

push 실패 시 원인을 확인하고 사용자에게 보고한다.
force-push가 필요한 경우 반드시 사용자 확인 후 진행한다.

### 5. MR 생성

MR이 이미 존재하는지 먼저 확인한다:
```sh
glab mr list --source-branch {branch-name}
```
- 이미 존재하면 URL을 조회하여 보고하고 종료한다.

MR을 생성한다:
```sh
glab mr create \
  --title "{MR 제목}" \
  --description "$(cat .review-artifacts/{branch-name}/mr-description.md)" \
  --target-branch {base-branch} \
  --no-editor
```
- `assignee` 입력 시: `--assignee {assignee}` 플래그를 추가한다.
- `labels` 입력 시: `--label "{labels}"` 플래그를 추가한다.

### 6. 완료 보고

```
✅ Merge Request 생성 완료
   URL : {MR URL}
   제목: {MR 제목}
   From: {branch-name} → {base-branch}

머지 담당자는 위 URL에서 변경 요약을 확인한 후 머지할 수 있습니다.
```
