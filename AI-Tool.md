## Claude
- Claude Code 2.0 (2025년 9월 말 출시)
  - 터미널 전용 도구에서 VS Code까지 확장
  - 체크포인트와 서브에이전트 기능 추가
- Claude 코드 4.5 https://www.anthropic.com/news/claude-sonnet-4-5
- Claude 코드 활용법 https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously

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
```

