<div align="center">

# ROOTGIST

### AI 논문과 업계 발표를, 매일 아침 한국어로

*The day's most-discussed AI research, distilled into a five-minute read in Korean.*

<br>

[![App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/kr/app/id6827837648)
![Google Play](https://img.shields.io/badge/Google_Play-Coming_Soon-34A853?style=for-the-badgeGoogle_Play-Coming_Soon-34A853?style=for-the-badge&logo=googleplay&logoColor=whitelogo=androidGoogle_Play-Coming_Soon-34A853?style=for-the-badge&logo=googleplay&logoColor=whitelogoColor=white)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostHog](https://img.shields.io/badge/PostHog-F54E00?style=flat-square&logo=posthog&logoColor=white)

<br>

<img src="screenshots/02_home.png" width="18%" alt="홈">&nbsp;
<img src="screenshots/04_paper_detail.png" width="18%" alt="논문 상세">&nbsp;
<img src="screenshots/05_reader.png" width="18%" alt="문장별 번역">&nbsp;
<img src="screenshots/06_term_sheet.png" width="18%" alt="용어 설명">&nbsp;
<img src="screenshots/10_dark.png" width="18%" alt="어두운 화면">

</div>

<br>

## Overview

ROOTGIST is a Korean-language reading app for AI research. Every morning, an automated pipeline selects the ten most-discussed papers on Hugging Face Daily Papers, alongside official announcements from the major AI labs, and uses an LLM to produce Korean summaries, sentence-aligned translations and a glossary of key terms.

What sets it apart is **verifiability**. Every key point is grounded in a specific sentence of the source, and the app takes you straight to it — so readers can check the AI's work instead of taking it on faith.

Designed, built and shipped by a single developer in about five weeks: a Flutter client for iOS and Android, a Supabase backend, a Python batch pipeline on GitHub Actions, and a Next.js console for human review of terminology.

> 영어 AI 논문을 끝까지 읽기 벅찬 사람을 위해 만들었습니다. 오늘 화제인 논문 10편과 AI 회사들의 공식 발표를 아침마다 한국어로 정리하고, 요약마다 근거가 된 원문 문장을 짚어 줍니다. 회원가입 없이 무료로 쓸 수 있습니다.

<br>

## At a glance

<table>
  <tr>
    <td align="center"><b>1인</b><br><sub>기획 · 디자인 · 개발 · 운영</sub></td>
    <td align="center"><b>약 5주</b><br><sub>첫 커밋부터 App Store 출시까지</sub></td>
    <td align="center"><b>26,000+</b><br><sub>줄 (Dart · Python · TypeScript)</sub></td>
    <td align="center"><b>200+</b><br><sub>자동 테스트</sub></td>
    <td align="center"><b>5</b><br><sub>매일 도는 자동 배치</sub></td>
  </tr>
</table>

<br>

## Features

- **오늘의 논문 10편** — Hugging Face Daily Papers에서 반응이 가장 많은 논문을 골라 한 줄 요약과 핵심 내용으로 정리합니다.
- **문장별 나란히 번역** — 초록을 문장 단위로 원문과 번역을 함께 읽습니다. 형광펜이 칠해진 용어는 누르면 뜻과 예시가 나옵니다.
- **근거가 보이는 요약** — 핵심 내용 옆 「근거」를 누르면 원문의 해당 문장으로 이동합니다.
- **AI 회사 공식 발표** — OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA의 블로그와 개발 도구 릴리스 노트를 요약해 모읍니다.
- **개발자 커뮤니티 화제** — Hacker News, GitHub 트렌딩, AI 업계 X 글을 번역과 원문으로 함께 봅니다.
- **뜨는 모델** — Hugging Face 트렌딩 모델을 하는 일 · 크기 · 라이선스와 함께 정리합니다.
- **읽기 설정** — 번역만 / 원문과 함께 / 원문만, 글자 크기 4단계, 어두운 화면, 기기에만 저장되는 보관함.

<br>

## Screens

<table>
  <tr>
    <td align="center"><img src="screenshots/01_onboarding.png" width="150"><br><sub>온보딩</sub></td>
    <td align="center"><img src="screenshots/02_home.png" width="150"><br><sub>홈</sub></td>
    <td align="center"><img src="screenshots/03_papers.png" width="150"><br><sub>오늘의 논문</sub></td>
    <td align="center"><img src="screenshots/04_paper_detail.png" width="150"><br><sub>논문 상세</sub></td>
    <td align="center"><img src="screenshots/05_reader.png" width="150"><br><sub>문장별 번역</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/06_term_sheet.png" width="150"><br><sub>용어 설명</sub></td>
    <td align="center"><img src="screenshots/07_news.png" width="150"><br><sub>공식 소식</sub></td>
    <td align="center"><img src="screenshots/08_community.png" width="150"><br><sub>커뮤니티 화제</sub></td>
    <td align="center"><img src="screenshots/09_models.png" width="150"><br><sub>도구 · 모델</sub></td>
    <td align="center"><img src="screenshots/10_dark.png" width="150"><br><sub>어두운 화면</sub></td>
  </tr>
</table>

<sub>안드로이드 릴리스 빌드에서 실제 데이터로 촬영했습니다. 요약과 번역은 AI가 생성한 결과입니다.</sub>

<br>

## Architecture

```mermaid
flowchart LR
  subgraph Sources
    A1[HF Daily Papers]
    A2[AI lab blogs<br/>release notes]
    A3[Hacker News · GitHub · X]
  end
  Sources -->|daily 05:00 KST| B[Batch pipeline<br/>Python · GitHub Actions]
  B -->|summaries · translations · glossary<br/>schema-validated| C[(Supabase<br/>Postgres)]
  D[Admin console<br/>Next.js · term review] --> C
  C -->|read-only RPC| E[ROOTGIST app<br/>Flutter · iOS / Android]
  F[pg_cron] -.->|on-time dispatch| B
```

| Layer | Stack |
|---|---|
| **App** | Flutter (iOS · Android), go_router, 응답 캐시로 오프라인 읽기 |
| **Backend** | Supabase — Postgres, RPC, pg_cron, Vault, 마이그레이션 자동 적용 |
| **Pipeline** | Python, LLM API, JSON Schema 검증, GitHub Actions |
| **Admin** | Next.js, React, Vercel |
| **Analytics** | PostHog EU — 사용자가 켠 경우에만 수집 |

<br>

## Engineering notes

실제로 부딪히고 해결한 문제들입니다.

<details open>
<summary><b>AI 요약을 검증할 수 있게 만들기</b></summary>
<br>

LLM이 초록만 근거로 쓰고, 핵심 내용마다 근거 문장 ID를 함께 내도록 했습니다. 배치는 결과를 JSON Schema로 검사하고, 실제로 없는 문장을 가리키는 근거는 받지 않습니다. 앱은 이 ID로 원문의 해당 문장까지 바로 이동합니다.
</details>

<details>
<summary><b>몇 시간씩 늦는 예약 실행</b></summary>
<br>

GitHub Actions 예약 실행은 혼잡할 때 크게 늦습니다. Supabase `pg_cron`이 정시에 `workflow_dispatch`를 호출하게 하고, GitHub 예약은 예비로 남겼습니다. 다이제스트 누락 감시도 배치 시각을 고려해 확인할 날짜를 계산하도록 바꿔 잘못된 실패 알림을 없앴습니다.
</details>

<details>
<summary><b>조용히 멈춘 DB 마이그레이션</b></summary>
<br>

운영 DB에 함수를 직접 만든 탓에 같은 내용의 마이그레이션이 「이미 있음」으로 실패했고, 그 뒤 마이그레이션이 2주 가까이 적용되지 않았습니다. 다시 실행해도 안전한 형태로 고치고, 구조 변경은 마이그레이션으로만 한다는 운영 규칙과 확인 절차를 만들었습니다.
</details>

<details>
<summary><b>릴리스 빌드에서만 멈추는 안드로이드 앱</b></summary>
<br>

디버그 빌드는 정상이고 릴리스 빌드만 첫 화면에서 멈췄습니다. 원인은 R8 코드 축소였습니다. JNI가 이름으로 찾는 플러그인 클래스와 Kotlin 코루틴 클래스가 지워져 있었습니다. 필요한 클래스만 남기는 keep 규칙으로 해결했습니다.
</details>

<details>
<summary><b>출시 뒤에도 고칠 수 있는 앱</b></summary>
<br>

서버에서 최신 · 최소 버전을 내려 업데이트를 권하거나 막을 수 있게 했습니다. 공지와 일부 기능은 앱 업데이트 없이 켜고 끕니다. 옛 버전 앱이 깨지지 않도록 API 응답에는 필드를 더하기만 합니다.
</details>

<details>
<summary><b>콘텐츠 권리 검토</b></summary>
<br>

출처별 약관과 라이선스를 직접 검토했습니다. 원문을 그대로 보여 주는 것(arXiv가 CC0으로 공개한 초록)과 요약 · 링크만 보여 주는 것(블로그 글)을 나눴고, 논문 그림과 회사 로고는 쓰지 않습니다.
</details>

<br>

## Principles

| | |
|---|---|
| **검증 가능** | 모든 요약에 원문 링크를, 핵심 내용에는 근거 문장을 붙입니다. |
| **권리 존중** | 공개 라이선스 범위 안에서만 원문을 보여 줍니다. |
| **최소 수집** | 계정이 없고, 보관함은 기기에만 저장됩니다. 사용 분석은 기본으로 꺼져 있습니다. |
| **AI 결과 고지** | 요약 · 번역 · 용어 설명은 AI가 만든 것이라 틀릴 수 있다고 앱 안에서 알립니다. |

<br>

## Contact

- 버그 · 제안 — [Issues](../../issues)에 남겨 주세요. 앱 버전과 기기를 적어 주시면 빨리 확인할 수 있습니다.
- 메일 — help.rootgist@gmail.com
- [개인정보처리방침](https://bapsange.github.io/ROOTGIST/privacy/) · [이용 안내](https://bapsange.github.io/ROOTGIST/terms/)

<br>

<div align="center">
<sub>앱 · 서버 소스 코드는 비공개 저장소에서 관리합니다.<br>표시된 회사 · 제품 이름은 각 소유자의 상표이며, ROOTGIST는 이 회사들과 제휴하지 않았습니다.</sub>
</div>
