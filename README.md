# AI Git 초안 생성기

Git 변경 사항으로 한국어 변경 요약, 커밋 제목, Pull Request 제목과 본문을 만드는 Python CLI입니다.

## 설치 및 실행

Python 3.10 이상과 Git이 필요합니다. Python 표준 라이브러리를 사용하므로 별도 패키지 설치가 필요 없습니다. 이 프로젝트의 Git 루트에서 실행하세요. 다른 저장소에 적용하려면 해당 저장소 루트에서 이 프로젝트의 `main.py`를 절대 경로로 실행할 수 있습니다.

OpenAI API 키 또는 코디세이 콘솔에서 발급한 **OpenAI 호환 키**를 현재 셸의 `AI_API_KEY` 환경변수에 설정합니다. 실제 키를 파일에 저장하거나 Git에 추가하지 마세요.

PowerShell

```powershell
$apiKeyInput = Read-Host 'API Key' -AsSecureString
$env:AI_API_KEY = [System.Net.NetworkCredential]::new('', $apiKeyInput).Password
```

Bash

```bash
read -rsp 'OpenAI API Key: ' AI_API_KEY
export AI_API_KEY
printf '\n'
```

기본 제공자는 OpenAI이며 기본 모델은 `gpt-4o-mini`입니다. 코디세이 키를 쓸 때는 각 명령에 `--provider codyssey`를 붙이세요. 코디세이 API 주소는 `https://copa.codyssey.kr/v1`이고 기본 모델은 `gpt-5.4-mini`입니다.

```sh
git add README.md
python main.py commit --safe-mode
python main.py commit --provider codyssey --safe-mode
```

`commit`은 다음 커밋에 들어갈 변경만 읽습니다. 원하는 파일을 `git add <파일>`로 스테이징하세요. 스테이징 범위는 `git diff --cached`로 확인할 수 있습니다. 스테이징된 변경이 없으면 안내 후 종료합니다.

PR 초안은 작업 브랜치에 변경을 커밋한 뒤 생성하세요.

```sh
python main.py pr --base main --safe-mode --context "README 실행 안내 보완"
python main.py pr --provider codyssey --base main --safe-mode
```

`pr`의 기본 기준 브랜치는 `main`입니다. `--base`에 로컬 브랜치(예: `develop`)나 로컬에서 사용할 수 있는 원격 추적 브랜치(예: `origin/main`)를 지정할 수 있습니다. `git diff <기준 브랜치>...HEAD`로 두 브랜치의 공통 조상부터 현재 `HEAD`까지의 변경을 수집합니다. 스테이징 및 작업 디렉터리의 미커밋 변경은 PR 입력에서 제외됩니다.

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
- 작업 브랜치에 변경을 커밋한 뒤 python main.py pr --base main --safe-mode를 실행하고 세 섹션을 확인합니다.
```

## API 요청과 출력 규칙

커밋 초안에는 `git status --porcelain`의 스테이징 항목과 `git diff --cached`를 사용합니다. PR 초안에는 기준 브랜치와 `HEAD`의 비교에서 얻은 파일 목록과 diff를 사용합니다. 선택한 범위에 변경이 없으면 API 요청 없이 종료합니다. REST 요청은 모델, 생성 파라미터, 지시문, Git 데이터와 변경 맥락을 JSON으로 전송합니다. 응답에서 모델이 반환한 JSON을 읽고 제목과 본문을 검사합니다. 인증, 사용량 한도, 네트워크 오류 등은 터미널에 표시합니다.

- OpenAI에 직접 요청할 때 기본 `temperature`는 0.2입니다. 코디세이 요청에서는 `--temperature`를 지정하지 않으면 모델 기본값을 사용합니다. 이 옵션은 선택한 모델이 지원할 때 지정하세요. 높은 값에서는 표현이 더 다양해질 수 있습니다.
- `--max-tokens`는 API의 `max_completion_tokens`로 전달됩니다. OpenAI 직접 호출의 기본값은 600입니다. 코디세이는 옵션을 생략하면 서버 기본값을 사용합니다. 선택한 모델이 이 파라미터를 지원하는 경우 응답이 잘렸을 때 값을 높여 다시 실행하세요.
- 커밋 제목은 50자를 권장하고 72자로 제한합니다. PR 제목은 80자로 제한합니다. 긴 제목은 말줄임표로 정리하고, PR 본문은 Why, What, How to Test 섹션마다 불릿을 확인합니다.
- 실행당 API 요청은 최대 1회입니다. 요청 전에 터미널에 횟수를 표시하며 응답 형식 오류 시 자동 재호출 없이 종료합니다.

## 전송 전 확인

`--safe-mode`는 상태, diff, 사용자 맥락에 포함된 이메일, 대표적인 키 패턴, 토큰·비밀번호 대입 및 개인키 블록을 마스킹합니다. 각 입력은 최대 200줄과 16,000자로 제한합니다. 마스킹은 패턴 기반이므로 실행 전에 diff와 `--context`의 민감정보를 검토하세요.

터미널에서 변경 배경, 변경 범위, 테스트 절차를 확인한 뒤 필요한 부분을 고쳐 커밋 또는 PR에 적용하세요.
