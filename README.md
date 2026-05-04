# Code-Review Harness

코드리뷰 자동화 파이프라인 플러그인. **GitHub Copilot CLI**와 **Claude Code** 모두 지원합니다.

설계의도 문서화 → 평가기준 수립 → PR 본문 생성 → 근거 기반 코드리뷰 → 리뷰 반영 → GitLab MR 생성을 자동화합니다.

> feature 브랜치에서 구현을 완료한 뒤 실행하세요.

---

## Quick Start

### 1. 플러그인 설치

**GitHub Copilot CLI**
```sh
copilot plugin install https://github.com/jaeuk2274/codereview-harness.git
```

**Claude Code**
```sh
# claude 실행 후
/plugin marketplace add https://github.com/jaeuk2274/codereview-harness.git
/plugin install codereview
```

### 2. 프로젝트 문서 준비

플러그인 내 `docs/` 샘플 파일을 프로젝트 루트에 복사한 뒤 팀 상황에 맞게 수정합니다.

```sh
# 예시
cp .copilot/plugins/codereview/docs/code-convention.yaml ./docs/
cp .copilot/plugins/codereview/docs/adr.yaml ./docs/
```

`.review-artifacts/`를 `.gitignore`에 추가합니다:
```
.review-artifacts/
```

### 3. 파이프라인 실행

feature 브랜치에서 아래 커맨드를 실행합니다.

**GitHub Copilot CLI / Claude Code 공통**
```
/codereview:auto
```

---

## 업데이트

저장소에 변경이 반영되면 아래 커맨드로 업데이트합니다.

**GitHub Copilot CLI**
```sh
copilot plugin update codereview

# update 명령이 없으면 재설치
copilot plugin uninstall codereview
copilot plugin install https://github.com/jaeuk2274/codereview-harness.git
```

**Claude Code**
```sh
/plugin update codereview

# update 명령이 없으면 재설치
/plugin uninstall codereview
/plugin marketplace add https://github.com/jaeuk2274/codereview-harness.git
/plugin install codereview
```

---

## 커맨드 목록

| 커맨드 | 설명 |
| ------ | ---- |
| `/codereview:auto` | 전체 파이프라인 (Step 1~7) |
| `/codereview:write-intent` | [Step 2] 설계의도 문서 작성 |
| `/codereview:gen-criteria` | [Step 3] 평가기준 생성 |
| `/codereview:create-pr-body` | [Step 4] PR 본문 생성 |
| `/codereview:review` | [Step 5] 코드리뷰 실행 |
| `/codereview:reflect-review` | [Step 6] 리뷰 반영 + QA |
| `/codereview:create-mr` | [Step 7] GitLab MR 생성 |
| `/codereview:update-docs` | 컨벤션 / ADR 문서 업데이트 |

---

## 파이프라인 흐름

```
/codereview:auto
  → [1] 상태 점검       현재 브랜치, 변경 파일 목록 확인
  → [2] 설계의도 작성   design-intent.md 초안 생성 → 사용자 확인
  → [3] 평가기준 수립   ADR + 컨벤션 병합 → code-quality-guide.md → 사용자 확인
  → [4] PR 본문 생성    git diff 기반 → pr-body.md → 사용자 확인
  → [5] 코드리뷰 실행   평가기준 근거 리뷰 → review-comments.md (자동)
  → [6] 리뷰 반영       ACCEPT/REJECT 판정 → 코드 수정 → QA → 사용자 확인
  → [7] MR 생성         mr-description.md 조합 → git push → glab mr create
```

---

## 산출물

모든 파일은 `.review-artifacts/{branch-name}/`에 저장됩니다.

| 파일 | 생성 단계 | 설명 |
| ---- | --------- | ---- |
| `design-intent.md` | Step 2 | 설계의도 문서 |
| `code-quality-guide.md` | Step 3 | 평가기준 문서 |
| `pr-body.md` | Step 4 | PR 본문 |
| `review-comments.md` | Step 5–6 | 코드리뷰 코멘트 + 판정 결과 |
| `mr-description.md` | Step 7 | GitLab MR 본문 (전체 통합) |

---

## GitLab MR 생성 — 최초 1회 설정

### glab CLI 설치
```sh
# Windows
winget install --id=glab --source=winget

# macOS
brew install glab

# Linux
sudo apt install glab
```

### GitLab 인증
```sh
glab auth login --hostname your-gitlab.com --token <PERSONAL_ACCESS_TOKEN>
```

> Personal Access Token: GitLab → User Settings → Access Tokens → `api` 스코프로 발급

### 인증 확인
```sh
glab auth status
```

---

## 머지 검토 절차

개발자가 MR을 생성하면, 리뷰어는 GitLab에서:

1. MR Description 상단 **변경 요약** 확인 (30초 이내 파악 가능)
2. `📐 설계의도` 펼쳐서 설계 결정 근거 확인
3. `📋 평가기준` 펼쳐서 적용된 컨벤션·ADR 확인
4. `🔍 코드리뷰 코멘트` 펼쳐서 AI 리뷰 결과 및 반영 여부 확인
5. Changes 탭에서 최종 코드 검토 후 **Merge**

---

## License

MIT
