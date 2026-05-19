# Claude
- Claude Code 2.0 (2025년 9월 말 출시)
  - 터미널 전용 도구에서 VS Code까지 확장
  - 체크포인트와 서브에이전트 기능 추가

## 관련 링크
- Claude 코드 4.5 https://www.anthropic.com/news/claude-sonnet-4-5
- Claude 코드 활용법 https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- [Claude Code CLI (1) - 기본 사용 방법 (클로드 코드 기초 - 기본 명령어 사용 방법)](https://goddaehee.tistory.com/372)
- [Claude Code 사용방법(설치방법) - Claude Code 시작하기 (Windows 환경[wsl 미사용] - 클로드 코드 사용방법(설치방법))](https://goddaehee.tistory.com/370)
- [Claude Code 2.0(클로드 코드 2.0) 설치 - (Claude Code 1.0에서 2.0 업그레이드 하기)](https://goddaehee.tistory.com/407)

## Claude Code 2.0 설치하기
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

# OpenAI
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

## 관련 링크
- 공식 문서 https://openai.com/index/introducing-upgrades-to-codex
- 공식 Github https://github.com/openai/codex
- 가격 https://developers.openai.com/codex/pricing
- CLI 설치 https://developers.openai.com/codex/cli
- [GPT5 Codex CLI 사용방법(설치방법) - OpenAI Codex CLI 시작하기](https://goddaehee.tistory.com/402)

## Codex CLI 설치하기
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

## Codex CLI 초기 설정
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
> /ide # VS Code 현재 상태를 Codex가 읽게 함
> /init # 프로젝트용 AI 지침 파일 AGENTS.md 생성
> /plan # 계획 모드 (바로 수정 안 하고 분석/변경 계획/영향 범위를 먼저 보여줘 대규모 수정 시 좋음)
> /review # 현재 변경사항 리뷰 (버그 / 타입 문제 / 보안 이슈 / 리팩토링 포인트 검사)
> /diff # git diff 표시
> /new # 새 채팅 시작
```

## Codex CLI 보안 설정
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

# AI CLI 도구 비교
|도구|작업 범위|독립성|특화 분야|
|---|---|---|---|
|OpenAI Codex CLI|프로젝트 전체|**장시간 독립 작업**|에이전틱 코딩|
|GitHub Copilot CLI|개별 명령어|즉시 응답|명령어 제안|
|Claude Code|프로젝트 수준|대화형 작업|컨텍스트 이해|