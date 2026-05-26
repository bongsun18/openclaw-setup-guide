# 🐶 OpenClaw 셋업 가이드

OpenClaw를 처음부터 설치하고, Telegram/Discord 등 채널 연동까지 완료하는 한국어 가이드입니다.

## 목차

1. [OpenClaw란?](#1-openclaw란)
2. [필수 준비물](#2-필수-준비물)
3. [설치](#3-설치)
4. [온보딩 (초기 설정)](#4-온보딩-초기-설정)
5. [게이트웨이 실행 및 확인](#5-게이트웨이-실행-및-확인)
6. [채널 연동 (Telegram 예시)](#6-채널-연동-telegram-예시)
7. [설정 파일 구조](#7-설정-파일-구조)
8. [워크스페이스 커스터마이징](#8-워크스페이스-커스터마이징)
9. [자주 겪는 문제 해결](#9-자주-겪는-문제-해결)
10. [업데이트 방법](#10-업데이트-방법)
11. [참고 자료](#참고-자료)

---

## 1. OpenClaw란?

OpenClaw는 개인 AI 어시스턴트 플랫폼입니다. 하나의 Gateway를 로컬에 띄워두고, Telegram, Discord, WhatsApp, Slack 등 다양한 채널을 통해 AI 어시스턴트와 대화할 수 있습니다.

**핵심 구성:**
- **Gateway** — AI 모델과 채널을 연결하는 서버 (로컬 실행)
- **Channels** — Telegram, Discord, WhatsApp 등 메시징 연동
- **Workspace** — `~/.openclaw/workspace/` 에 위치한 에이전트의 메모리/프롬프트/스킬
- **Config** — `~/.openclaw/openclaw.json` 설정 파일

---

## 2. 필수 준비물

| 항목 | 설명 |
|------|------|
| **Node.js** | v22.14+ 권장 (v24 추천). `node --version`으로 확인 |
| **API 키** | Anthropic, OpenAI, Google 등 LLM 제공자 중 하나의 API 키 |
| **macOS / Linux** | macOS 앱 또는 CLI 설치 지원. Windows는 WSL2 권장 |

> **선택:** Docker, pnpm, bun 등으로도 설치 가능

---

## 3. 설치

### macOS / Linux (권장)

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Windows (PowerShell)

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### npm으로 설치

```bash
npm install -g openclaw
```

### Homebrew (macOS)

```bash
brew install openclaw
```

---

## 4. 온보딩 (초기 설정)

설치 후 온보딩 마법사를 실행합니다:

```bash
openclaw onboard --install-daemon
```

온보딩에서 진행하는 항목:
1. **모델 제공자 선택** — Anthropic, OpenAI, Google 등
2. **API 키 입력** — 선택한 제공자의 키
3. **게이트웨이 설정** — 포트, 인증 방식
4. **데몬 등록** — 백그라운드 서비스로 자동 실행 (macOS: launchd, Linux: systemd)

> ⏱ 약 2~3분 소요

---

## 5. 게이트웨이 실행 및 확인

### 상태 확인

```bash
openclaw gateway status
```

기본 포트 `18789`에서 리스닝 중이면 정상입니다.

### 수동 시작

```bash
openclaw gateway start
```

### 대시보드 열기

```bash
openclaw dashboard
```

브라우저에서 Control UI가 열리면 설치 완료! 대시보드에서 바로 채팅 가능합니다.

### 헬스체크

```bash
openclaw health
```

---

## 6. 채널 연동 (Telegram 예시)

### 1) Telegram 봇 생성

1. Telegram에서 [@BotFather](https://t.me/BotFather) 에게 `/newbot` 메시지 전송
2. 봇 이름 설정
3. 발급받은 **Bot Token** 복사

### 2) 채널 로그인

```bash
openclaw channels login
```

마법사가 나오면 Telegram을 선택하고 Bot Token을 입력합니다.

### 3) 연동 확인

Telegram에서 생성한 봇에게 메시지를 보내면 AI 어시스턴트가 응답합니다.

### 다른 채널도 동일한 방식

```bash
openclaw channels login   # Discord, WhatsApp, Slack 등 모두 동일
```

---

## 7. 설정 파일 구조

```
~/.openclaw/
├── openclaw.json          # 메인 설정 파일
├── credentials/           # 채널 인증 정보
│   ├── telegram/
│   ├── whatsapp/
│   └── discord/
├── workspace/             # 에이전트 워크스페이스
│   ├── SOUL.md            # 에이전트 성격 정의
│   ├── USER.md            # 사용자 정보
│   ├── MEMORY.md          # 장기 기억
│   ├── AGENTS.md          # 행동 가이드라인
│   ├── TOOLS.md           # 도구 설정 노트
│   ├── HEARTBEAT.md       # 주기적 체크 항목
│   └── memory/            # 일일 메모 (YYYY-MM-DD.md)
└── agents/
    └── <agentId>/
        ├── agent/
        │   └── auth-profiles.json
        └── sessions/      # 대화 세션
```

### 주요 설정 (openclaw.json)

```jsonc
{
  "providers": {
    "anthropic": {
      "apiKey": "sk-ant-..."
    }
  },
  "agents": {
    "defaults": {
      "model": "anthropic/claude-sonnet-4-20250514"
    }
  },
  "channels": {
    "telegram": {
      "tokenFile": "~/.openclaw/credentials/telegram/bot-token"
    }
  },
  "gateway": {
    "port": 18789
  }
}
```

---

## 8. 워크스페이스 커스터마이징

### SOUL.md — 에이전트 성격

```markdown
# SOUL.md
- 친근하고 도움이 되는 톤
- 불필요한 인사말 생략, 바로 도움
- 의견을 가지고 솔직하게 대답
```

### USER.md — 사용자 정보

```markdown
# USER.md
- 이름: 홍길동
- 타임존: Asia/Seoul
- 주 언어: 한국어
```

### IDENTITY.md — 에이전트 정체성

```markdown
# IDENTITY.md
- 이름: 봉순
- 이모지: 🐶
- 한줄 소개: 친근한 AI 조수
```

> 💡 워크스페이스를 private Git 레포로 관리하면 백업과 이관이 편합니다.

---

## 9. 자주 겪는 문제 해결

### 게이트웨이가 안 켜져요

```bash
openclaw doctor --fix
```

### 포트 충돌

```bash
# 다른 포트로 실행
openclaw gateway --port 8080
```

### API 키 오류

설정 파일에서 키가 올바른지 확인:
```bash
cat ~/.openclaw/openclaw.json
```

### Linux에서 로그아웃 후 서비스가 꺼져요

```bash
sudo loginctl enable-linger $USER
```

### 채널 연결이 안 돼요

```bash
openclaw channels login  # 다시 로그인
openclaw health           # 상태 확인
```

---

## 10. 업데이트 방법

```bash
# npm으로 설치한 경우
npm update -g openclaw

# 설치 스크립트로 설치한 경우 (재실행)
curl -fsSL https://openclaw.ai/install.sh | bash

# Homebrew
brew upgrade openclaw
```

> ⚠️ `~/.openclaw/workspace/` 와 `~/.openclaw/openclaw.json` 은 업데이트해도 유지됩니다.

---

## 참고 자료

- [공식 문서](https://docs.openclaw.ai)
- [GitHub 저장소](https://github.com/openclaw/openclaw)
- [Discord 커뮤니티](https://discord.com/invite/clawd)
- [스킬 마켓플레이스](https://clawhub.ai)
- [설치 가이드](https://docs.openclaw.ai/install)
- [채널 설정](https://docs.openclaw.ai/channels)
- [게이트웨이 설정](https://docs.openclaw.ai/gateway/configuration)

---

## 라이선스

이 가이드는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 라이선스로 배포됩니다.

---

*마지막 업데이트: 2026-05-26*
