## Claude
- Claude Code 2.0 (2025년 9월 말 출시)
  - 터미널 전용 도구에서 VS Code까지 확장
  - 체크포인트와 서브에이전트 기능 추가

### 관련 링크
- Claude 코드 4.5 https://www.anthropic.com/news/claude-sonnet-4-5
- Claude 코드 활용법 https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- [Claude Code CLI (1) - 기본 사용 방법 (클로드 코드 기초 - 기본 명령어 사용 방법)](https://goddaehee.tistory.com/372)
- [Claude Code 사용방법(설치방법) - Claude Code 시작하기 (Windows 환경[wsl 미사용] - 클로드 코드 사용방법(설치방법))](https://goddaehee.tistory.com/370)
- [Claude Code 2.0(클로드 코드 2.0) 설치 - (Claude Code 1.0에서 2.0 업그레이드 하기)](https://goddaehee.tistory.com/407)

### Claude Code 2.0 설치하기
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

## OpenAI
- Codex CLI
  - 터미널에서 실행되는 경량 코딩 에이전트
  - 2025년 9월 코딩 특화 모델인 GPT-5-Codex 출시
  - Codex Cloud를 통해 장시간 독립적으로 작업을 위임할 수 있음
  - 작동 방식
```
1. 프로젝트 디렉토리에서 codex 명령어 실행
2. 자연어로 작업 요청 (예: "이 버그를 고쳐줘")
3. 코드 베이스 전체를 읽고 이해
4. 필요한 파일들을 수정하고 테스트 실행
5. 결과를 검증하고 추가 개선 제안
```

### 관련 링크
- 공식 문서 https://openai.com/index/introducing-upgrades-to-codex
- 공식 Github https://github.com/openai/codex
- [GPT5 Codex CLI 사용방법(설치방법) - OpenAI Codex CLI 시작하기](https://goddaehee.tistory.com/402)
- GPT-5.3-Codex (2026년 2월)



## AI CLI 도구 비교
|도구|작업 범위|독립성|특화 분야|
|---|---|---|---|
|OpenAI Codex CLI|프로젝트 전체|장시간 독립 작업|에이전틱 코딩|
|GitHub Copilot CLI|개별 명령어|즉시 응답|명령어 제안|
|Claude Code|프로젝트 수준|대화형 작업|컨텍스트 이해|
