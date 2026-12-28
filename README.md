# AI Git 초안 생성기

Git 변경 사항으로 한국어 변경 요약, 커밋 제목, Pull Request 제목과 본문을 만드는 Python CLI입니다.

## 설치 및 실행

Python 3.10 이상과 Git이 필요합니다. Python 표준 라이브러리를 사용하므로 별도 패키지 설치가 필요 없습니다. 이 프로젝트의 Git 루트에서 실행하세요. 다른 저장소에 적용하려면 해당 저장소 루트에서 이 프로젝트의 `main.py`를 절대 경로로 실행할 수 있습니다.

OpenAI API 키를 현재 셸의 `AI_API_KEY` 환경변수에 설정합니다. 실제 키를 파일에 저장하거나 Git에 추가하지 마세요.

PowerShell

```powershell
$env:AI_API_KEY = Read-Host 'OpenAI API Key' -MaskInput
```

Bash

```bash
read -rsp 'OpenAI API Key: ' AI_API_KEY
export AI_API_KEY
printf '\n'
```

PowerShell의 `-MaskInput`은 PowerShell 7.2 이상에서 사용할 수 있습니다.

```sh
python main.py commit --safe-mode
python main.py pr --safe-mode --context "리뷰어가 변경 의도와 확인 방법을 쉽게 파악해야 함"
python main.py pr --safe-mode --model gpt-4o-mini --temperature 0.3 --max-tokens 900
```

`git status`는 새 파일도 표시합니다. 새 파일의 내용까지 전달하려면 검토 후 `git add <파일>`로 스테이징하세요. PR 초안은 현재 로컬의 스테이징된 변경과 스테이징되지 않은 변경을 사용합니다. 다른 브랜치와 이미 커밋된 변경을 비교하는 기능은 제공 범위 밖입니다.

## 출력 예시

```text
--- 변경 요약 ---
API 요청 전에 Git 상태를 확인하고 변경이 있을 때만 초안을 생성합니다.

--- Commit Message ---
feat: Git 변경을 바탕으로 초안 생성
```

```text
--- 변경 요약 ---
변경 요약과 PR 본문 양식을 추가했습니다.

--- PR Title ---
feat: Git 변경 기반 PR 초안 생성

--- PR Body ---

## Why
- 리뷰어가 변경 의도를 빠르게 파악할 수 있게 합니다.

## What
- 로컬 Git 변경을 수집해 PR 제목과 본문을 작성합니다.

## How to Test
- 변경이 있는 저장소에서 python main.py pr --safe-mode를 실행하고 세 섹션을 확인합니다.
```

## API 요청과 출력 규칙

Git 수집은 `git status --porcelain`, `git diff --cached`, `git diff`를 사용합니다. 변경이 없으면 API 요청 없이 종료합니다. REST 요청은 모델, 생성 파라미터, 지시문, Git 데이터와 변경 맥락을 JSON으로 전송합니다. 응답에서 모델이 반환한 JSON을 읽고 제목과 본문을 검사합니다. 인증, 사용량 한도, 네트워크 오류 등은 터미널에 표시합니다.

- `--temperature` 기본값 0.2는 초안의 표현과 형식을 일관되게 유지하기 위한 값입니다. 높은 값에서는 표현이 더 다양해질 수 있습니다.
- `--max-tokens` 기본값 600은 요약과 짧은 PR 본문을 위한 출력 상한입니다. API의 `max_completion_tokens`로 전달합니다. 너무 작으면 응답이 잘릴 수 있으므로 이 경우 값을 높여 다시 실행하세요.
- 커밋 제목은 50자를 권장하고 72자로 제한합니다. PR 제목은 80자로 제한합니다. 긴 제목은 말줄임표로 정리하고, PR 본문은 Why, What, How to Test 섹션마다 불릿을 확인합니다.
- 실행당 API 요청은 최대 1회입니다. 요청 전에 터미널에 횟수를 표시하며 응답 형식 오류 시 자동 재호출 없이 종료합니다.

## 전송 전 확인

`--safe-mode`는 상태, diff, 사용자 맥락에 포함된 이메일, 대표적인 키 패턴, 토큰·비밀번호 대입 및 개인키 블록을 마스킹합니다. 각 입력은 최대 200줄과 16,000자로 제한합니다. 마스킹은 패턴 기반이므로 실행 전에 diff와 `--context`의 민감정보를 검토하세요.

터미널에서 변경 배경, 변경 범위, 테스트 절차를 확인한 뒤 필요한 부분을 고쳐 커밋 또는 PR에 적용하세요.
