# 1. AI CLI 도구 비교
|도구|작업 범위|독립성|특화 분야|
|---|---|---|---|
|OpenAI Codex CLI|프로젝트 전체|**장시간 독립 작업**|에이전틱 코딩|
|GitHub Copilot CLI|개별 명령어|즉시 응답|명령어 제안|
|Claude Code|프로젝트 수준|대화형 작업|컨텍스트 이해|

# 2. OpenAI
- Codex CLI
  - 터미널에서 실행되는 경량 코딩 에이전트
  - 2025년 9월 코딩 특화 모델인 GPT-5-Codex 출시 (2026년 2월 GPT-5.3-Codex)
  - Codex Cloud를 통해 장시간 독립적으로 작업을 위임할 수 있음
- Codex CLI 작동 방식
```
1. 프로젝트 디렉토리에서 codex 명령어 실행
2. 자연어로 작업 요청 (예: "이 버그를 고쳐줘")
3. 코드 베이스 전체를 읽고 이해
4. 필요한 파일들을 수정하고 테스트 실행
5. 결과를 검증하고 추가 개선 제안
```
- OS 환경
  - 안정적인 사용을 위해 WSL(Windows Subsystem for Linux) 환경을 권장+
  - 2025년 11월 업데이트: Windows Agent 모드 도입
    - 네이티브 Windows에서의 사용이 크게 개선됨
    - 파일 읽기/쓰기, 명령어 실행이 승인 없이 가능 (작업 폴더 내에서)

## 2-1. 관련 링크
- 공식 문서 https://openai.com/index/introducing-upgrades-to-codex
- 공식 Github https://github.com/openai/codex
- 가격 https://developers.openai.com/codex/pricing
- CLI 설치 https://developers.openai.com/codex/cli
- [GPT5 Codex CLI 사용방법(설치방법) - OpenAI Codex CLI 시작하기](https://goddaehee.tistory.com/402)

## 2-2. Codex CLI 설치하기
- 확인사항
  - ChatGPT Plus, Pro, Business, Enterprise 구독 중 하나 보유
  - OS : macOS, Linux (공식 지원) / Windows (실험적, WSL 권장)
  - Node.js 22+ (npm으로 설치 시 필요. Homebrew나 바이너리 직접 다운로드 시 불필요)
  - Git (선택, 버전 관리 기능 활용 시 필요)
- Node.js 설치
  - Node.js 공식 사이트에서 Windows Installer 다운로드 https://nodejs.org/en/download/
  - `Get Node.js® v24.15.0 LTS for Windows using Docker with npm`
  - `.msi` 파일 다운로드 및 실행
  - `Next` > `Next` > 경로 `C:\Program Files\nodejs\` > 기본 설정으로 `Next` > 체크박스 해제(Chocolatey까지 같이 설치 X) > `Install`
  - 설치 확인
``` bash
PS C:\Users\YunJi> node -v
v24.15.0
PS C:\Users\YunJi> npm -v
npm : C:\Program Files\nodejs\npm.ps1 파일을 로드할 수 없습니다.

# PowerShell 보안 정책 때문에 npm 막힌 것 → RemoteSigned로 해결
# 사용자 범위 완화
PS C:\Users\YunJi> Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
PS C:\Users\YunJi> npm -v                                             
11.12.1
```
- 설치
``` bash
# 1. 설치
npm install -g @openai/codex
# added 2 packages in 6s (-> 성공)

# Windows Defender 예외 추가 (필요시)
# C:\Users\[사용자명]\AppData\Roaming\npm\node_modules\@openai\codex

# 2. 첫 실행 (자동으로 인증 프롬프트)
codex

# 3. 재인증이 필요한 경우
# (사실 /logout, 이후 /logint 하면 된다.)
rm ~/.codex/auth.json

# 문제 발생 시 관리자 권한으로 실행
```

## 2-3. Codex CLI 초기 설정
- 초기 설정
``` bash
# "Sign in with ChatGPT" 선택 -> ChatGPT 계정으로 로그인

# 인증 상태 확인
codex --version
# codex-cli 0.131.0

# 인증 파일 삭제 (재인증 필요시)
rm ~/.codex/auth.json
```
- Codex CLI에서 설정
``` bash
> /model # 모델 설정 (5.5 -> medium)
> /personality # 말투/스타일 변경 (Pragmatic)
```

## 2-4. Codex CLI 보안 설정
- Sandbox Policy 보안 설정
  - `--sandbox` 플래그, 파일시스템/네트워크 접근 범위 제어
  - `read-only` : 읽기만 가능
  - `workspace-write` : 워크스페이스 내 파일 편집/명령어 실행 가능 (네트워크 차단)
  - `danger-full-access` : 모든 제한 해제 (네트워크 포함) (클로드의 `claude --dangerously-skip-permissions`와 유사)
- Approval Policy 보안 설정
  - `--ask-for-approval` 플래그, 승인 시점 제어
  - `on-request` : 워크스페이스 외부 편집이나 네트워크 접근 시 승인 요청
  - `untrusted` : 안전한 읽기만 자동 실행, 상태 변경 시 승인 필요
  - `never` : 모든 승인 프롬프트 비활성화
- `workspace-write` + `on-request` 조합 => `codex --sandbox workspace-write --ask-for-approval on-request`
  - `workspace-write` : 현재 프로젝트 폴더 내부는 수정 가능, 네트워크는 차단
  - `on-request` : 위험 작업만 승인 요청, 일반 수정은 자동 진행
``` bash
# 보안 설정하여 실행
> codex --sandbox workspace-write --ask-for-approval on-request

# alias 등록 및 실행
> function cx {
  codex --sandbox workspace-write --ask-for-approval on-request
}
> cx
```

## 2-5. CLI 사용
- 2026 신규 명령어 & 플래그
  - `codex resume --last`를 사용하면 마지막 세션을 바로 이어서 작업할 수 있음
``` bash
# 세션 관리
codex resume              # 이전 세션 목록에서 선택하여 재개
codex resume --last       # 마지막 세션 바로 재개
codex fork                # 현재 세션에서 새 스레드 분기

# 비대화형 실행
codex exec "작업 지시"    # 비대화형으로 즉시 실행

# 클라우드 작업
codex cloud               # 클라우드 작업 관리 (chatgpt.com/codex 연동)

# 기능 관리
codex features list       # 사용 가능한 feature flag 목록
codex features enable <name>   # 특정 기능 활성화
codex features disable <name>  # 특정 기능 비활성화

# 셸 자동완성
codex completion bash     # bash 자동완성 스크립트 생성
codex completion zsh      # zsh 자동완성 스크립트 생성
codex completion fish     # fish 자동완성 스크립트 생성

# 패치 적용
codex apply <file>        # diff/patch 파일 적용

# 주요 신규 플래그
codex --full-auto         # Full Access 모드로 바로 시작
codex --profile <name>    # 특정 설정 프로필로 실행
codex --sandbox           # 샌드박스 환경에서 실행
codex --search            # 웹 검색 활성화
codex --add-dir <path>    # 추가 디렉토리를 컨텍스트에 포함
```
- Codex CLI에서 설정
``` bash
> /ide # VS Code 현재 상태를 Codex가 읽게 함
> /permissions # Codex 자동 실행 권한 설정

> /init # 프로젝트용 AI 지침 파일 AGENTS.md 생성

> /plan # 계획 모드 (바로 수정 안 하고 분석/변경 계획/영향 범위를 먼저 보여줘 대규모 수정 시 좋음)
> /review # 현재 변경사항 리뷰 (버그/타입 문제/보안 이슈/리팩토링 포인트 검사)

> /status # 세션 상태 확인 (현재 세션의 설정 정보와 토큰 사용량을 표시)
> /compact # 대화 요약 (컨텍스트 한계에 도달하기 전에 사용하여 토큰 사용량을 줄이면 대화를 계속 이어갈 수 있음)
> /new # 새 채팅 시작

> /diff # git diff 표시 (추적되지 않는(untracked) 파일도 포함)
```
- `AGENTS.md` 사용 예시
``` md
# AGENTS.md 예시 파일
## 프로젝트 개요
- React + TypeScript + Node.js 풀스택 앱
- PostgreSQL 데이터베이스 사용
- Jest + Cypress 테스트 환경

## 코딩 규칙
- ESLint + Prettier 사용
- 함수형 컴포넌트 + Hooks 선호
- API 에러는 try-catch로 처리

## 테스트 실행 방법
- npm run test        # 유닛 테스트
- npm run test:e2e    # E2E 테스트
- npm run test:watch  # 개발 중 테스트

## PR 메시지 형식
- feat: 새로운 기능
- fix: 버그 수정
- refactor: 리팩토링
```

## 2-6. OpenAI API KEY
- https://platform.openai.com/api-keys 접속 -> 로그인
- Create new secret key
- `You` -> `키 이름 설정` -> Project `Default project` -> Permissions `All`
- Create secret key 선택
- 생성된 키를 복사해서 api_key 값에 붙여넣기
- `.env` 파일에 저장
  - 프로젝트 루트에 `.env` 파일 생성 및 아래와 같이 입력
  - `.gitignore`에 `.env` 추가
``` env
OPENAI_API_KEY=sk-proj-xxxxxxxx
```
- Python 코드에서 사용 시 : `os.getenv("OPENAI_API_KEY")`
``` python
```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
print(api_key)
```
- KEY 는 Github 에 Commit 하지 않도록 주의

### 2-6-1. 비용 발생
- 비용 확인 : https://platform.openai.com/usage
- 사용량 기반 과금
  - 임베딩의 경우 문서 100개, 뉴스 1000개 정도는 몇백 원~몇천 원 수준 *(ex. text-embedding-3-small)*
  - GPT 답변 생성이 더 비쌈 (입력 토큰 + 출력 토큰 기준으로 과금)

| 기능           | 비용 발생 여부 |
| :------------: | :--------: |
| GPT 답변 생성    | O        |
| 문서 임베딩 생성    | O        |
| FAISS 검색     | X        |
| FastAPI 서버   | X        |
| 로컬 Python 실행 | X        |
- 데이터를 너무 많이 돌리지 않도록 주의, 개발 초기에는 샘플 데이터로 테스트 권장
``` py
# 아래와 같이 돌려서 비용이 많이 나오지 않도록 주의
for article in articles:
    gpt_call(article)
```
- 임베딩 최소화 : 문서 바뀔 때만 임베딩 다시 생성
- 질문 테스트 최소화 : 예시 3가지 정도만 테스트

### 2-6-2. Usage Limit 설정
- https://platform.openai.com/settings/organization/limits
- `Buy credits` -> 결제수단 등록 `Add payment details`
  - https://platform.openai.com/settings/organization/billing/overview
  - Initial credit purchase : `$10`
  - Auto recharge : `OFF`
- `Edit budget` -> `$5`
- `80% usage alert` 설정

## 2-7. 활용 시나리오
- 대화형/명령어 모드 사용
- 멀티모달 사용
``` bash
# 이미지와 함께 요청 (-i / --image 플래그)
codex "이 에러를 고쳐줘" -i error-screenshot.png
codex "이 UI를 개선해줘" --image design-mockup.webp

# 공식 지원 포맷: PNG, JPEG
```

## 2-8. 문제 발생 시 해결 방법
``` bash
# 인증 문제
문제: "401 AK/SK errors" 또는 인증 실패
해결: .env 파일의 OPENAI_API_KEY 삭제 또는 이름 변경
      codex login으로 다시 인증

# 모델 호환성 오류
문제: "404 This model is only supported in v1/responses"
해결: /model 명령어로 GPT-5.1-Codex로 변경

# 터미널 시작 실패
문제: "Terminal errored - An unexpected error occurred"
해결: npm i -g @openai/codex@latest 로 최신 버전 업데이트
      WSL 환경에서 실행 (Windows 사용자)

# PR 생성 실패
문제: GitHub PR 생성이 계속 실패
해결: GitHub 토큰 권한 확인
      Repository settings에서 Actions 권한 확인

# 성능 개선
문제: 응답이 너무 느림
해결: 로컬 프로젝트 크기 최적화 (.gitignore 확인)
      /model 명령어로 더 빠른 모델 선택
```

## 2-9. 채팅 기록 삭제
- VSCode 에서 대화한 내역 수동 삭제 
  - 일반적으로 AI 확장 프로그램은 사용자 편의를 위해 대화 기록을 기기에 로컬로 캐싱해 둠
  - 다음 문제 방지를 위해 수동으로 폴더에 접근해 캐시와 세션을 지워주는 것이 좋음
    - 컨텍스트 오류 해결: AI가 이전 프로젝트의 코드를 자꾸 참조하여 엉뚱한 답변을 내놓을 때
    - 보안 및 프라이버시: 외부에 유출되면 안 되는 중요 코드가 프롬프트 기록에 남아있을 때
    - 용량 확보: 오랜 기간 보관된(Archived) 세션 데이터가 쌓였을 때
- 사용 중인 운영체제(OS)에 따라 데이터가 저장되는 .codex 폴더의 위치가 다름
- Windows (윈도우) 환경
  - `Win` + `R` 로 실행창 열기
  - 입력창에 `%USERPROFILE%\.codex` 입력 -> 확인
  - 탐색기가 열리면 해당 폴더 안의 sessions 폴더를 삭제
  - (선택 사항) 과거에 보관 처리된 대화 기록까지 모두 지우고 싶다면 `archived_sessions` 폴더도 함께 삭제
- 출처 : https://ssha-pada.tistory.com/106#google_vignette

# 3. Claude
- Claude Code 2.0 (2025년 9월 말 출시)
  - 터미널 전용 도구에서 VS Code까지 확장
  - 체크포인트와 서브에이전트 기능 추가

## 3-1. 관련 링크
- Claude 코드 4.5 https://www.anthropic.com/news/claude-sonnet-4-5
- Claude 코드 활용법 https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- [Claude Code CLI (1) - 기본 사용 방법 (클로드 코드 기초 - 기본 명령어 사용 방법)](https://goddaehee.tistory.com/372)
- [Claude Code 사용방법(설치방법) - Claude Code 시작하기 (Windows 환경[wsl 미사용] - 클로드 코드 사용방법(설치방법))](https://goddaehee.tistory.com/370)
- [Claude Code 2.0(클로드 코드 2.0) 설치 - (Claude Code 1.0에서 2.0 업그레이드 하기)](https://goddaehee.tistory.com/407)

## 3-2. Claude Code 2.0 설치하기
- Native Installer
  - 자동 업데이트, 깔끔한 관리(/usr/local/bin에 설치되어 PATH 관리 쉬움)
  - Node.js 불필요(npm/bun 설치하지 않아도 됨)
  - 빠른 실행 속도
``` bash
# macOS / Linux
$ curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
PS> irm https://claude.ai/install.ps1 | iex

Setting up Claude Code...

✔ Claude Code successfully installed!        
                                                                                                                         
  Version: 2.1.126                                                                                

  Location: C:\Users\YunJi\.local\bin\claude.exe


  Next: Run claude --help to get started

⚠ Setup notes:
  ● Native installation exists but C:\Users\YunJi\.local\bin is not in your PATH. Add it by opening: System Properties →
    Environment Variables → Edit User PATH → New → Add the path above. Then restart your terminal.


✅ Installation complete!

# --------------------------------------------------------

# 설치 위치 확인
PS> Get-ChildItem -Path $HOME -Recurse -Filter claude.exe -ErrorAction SilentlyContinue
# C:\Users\YunJi\.local\bin

# PATH 수동 등록 (버전 확인이 안되어 수동 등록함)
[Environment]::SetEnvironmentVariable(
  "PATH",
  $env:PATH + ";C:\Users\YunJi\.local\bin",
  "User"
)

# 설치 확인
PS> claude --version
2.1.126 (Claude Code)
```
- 설치 후 첫 실행 및 인증
``` bash
# Claude Code 실행
$ claude

# Welcome to Claude Code v2.1.126
# 1. text style 설정
# 2. login method 설정 (Claude account with subscription - 유료 사용자)
```