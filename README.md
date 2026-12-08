# ROOTGIST

**영어 AI 논문과 업계 발표를 매일 아침 한국어로 정리해 주는 앱**

[App Store에서 받기](https://apps.apple.com/kr/app/id6827837648) · Google Play (출시 준비 중) · [개인정보처리방침](https://bapsange.github.io/ROOTGIST/privacy/) · [이용 안내](https://bapsange.github.io/ROOTGIST/terms/)

회원가입 없이 설치하면 바로 쓸 수 있고, 모든 기능이 무료입니다.

<p>
  <img src="screenshots/02_home.png" width="19%" alt="홈">
  <img src="screenshots/04_paper_detail.png" width="19%" alt="논문 상세">
  <img src="screenshots/05_reader.png" width="19%" alt="문장별 번역">
  <img src="screenshots/06_term_sheet.png" width="19%" alt="용어 설명">
  <img src="screenshots/10_dark.png" width="19%" alt="어두운 화면">
</p>

> 이 저장소는 ROOTGIST를 소개하는 공개 저장소입니다. 앱·서버 소스 코드는 비공개 저장소에서 관리합니다.

**English summary** — ROOTGIST is a Korean-language AI research digest app, built and shipped solo. Every morning a Python batch picks the top 10 papers from Hugging Face Daily Papers plus official AI lab announcements, and uses an LLM to produce Korean summaries, sentence-by-sentence translations and a term glossary. Each key point links back to the exact source sentence, so readers can verify the AI output. Stack: Flutter (iOS/Android), Supabase (Postgres, RPC, pg_cron), Python + GitHub Actions, Next.js admin on Vercel. Live on the App Store; Google Play in closed testing.

## 숫자로 보기 (2026-12 기준)

| 항목 | 값 |
|---|---|
| 개발 | 1인 개발. 기획·디자인·앱·서버·운영 전부 |
| 기간 | 2026-10-14 시작 → 2026-11 App Store 출시(현재 1.0.1) |
| 코드 | Flutter 약 15,500줄, Python 배치 약 5,000줄, 관리자 웹(TypeScript) 약 5,500줄 |
| DB | Supabase 마이그레이션 31개 |
| 테스트 | Flutter 120여 개, Python 80여 개 |
| 운영 | 매일 자동 수집 배치 5종(논문, 공식 소식, X 글, 주제 재분류, 누락 감시) |

---

## 무엇을 하나요

| 기능 | 설명 |
|---|---|
| **오늘의 논문 10편** | Hugging Face Daily Papers에서 그날 반응이 가장 많은 논문 10편을 골라 한 줄 요약과 핵심 내용으로 정리합니다. |
| **문장별 나란히 번역** | 초록을 문장 단위로 원문과 번역을 함께 보여 줍니다. 어려운 용어는 형광펜으로 표시되고, 누르면 뜻과 예시가 나옵니다. |
| **근거를 보여 주는 요약** | 핵심 내용마다 「근거」를 누르면 원문의 해당 문장으로 이동합니다. AI 요약이 맞는지 직접 확인할 수 있습니다. |
| **회사 공식 발표** | OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA 공식 블로그와 개발 도구 릴리스 노트를 요약해 모읍니다. |
| **개발자들이 보는 화제** | Hacker News 인기 AI 글, GitHub에서 뜨는 AI 저장소, AI 회사·관계자의 X 글을 번역과 원문으로 함께 보여 줍니다. |
| **뜨는 모델** | Hugging Face 트렌딩 모델을 하는 일·크기·라이선스와 함께 정리합니다. |
| **읽기 설정** | 번역만 / 원문과 함께 / 원문만, 글자 크기 4단계, 어두운 화면, 기기에만 저장되는 보관함. |

### 화면

| 온보딩 | 홈 | 오늘의 논문 | 논문 상세 | 문장별 번역 |
|---|---|---|---|---|
| ![](screenshots/01_onboarding.png) | ![](screenshots/02_home.png) | ![](screenshots/03_papers.png) | ![](screenshots/04_paper_detail.png) | ![](screenshots/05_reader.png) |
| **용어 설명** | **공식 소식** | **커뮤니티 화제** | **도구·모델** | **어두운 화면** |
| ![](screenshots/06_term_sheet.png) | ![](screenshots/07_news.png) | ![](screenshots/08_community.png) | ![](screenshots/09_models.png) | ![](screenshots/10_dark.png) |

화면은 안드로이드 릴리스 빌드(Pixel 8 에뮬레이터)에서 실제 데이터로 찍었습니다. 요약·번역은 AI가 만든 결과입니다.

## 어떻게 만들어지나요

```mermaid
flowchart LR
  A[HF Daily Papers<br/>공식 블로그·릴리스 노트<br/>HN·GitHub·X] -->|매일 KST 05:00| B[수집·요약 배치<br/>Python]
  B -->|LLM 요약·번역·용어 추출| C[(Supabase<br/>Postgres)]
  D[관리자 웹<br/>용어 검수] --> C
  C -->|읽기 전용 RPC| E[ROOTGIST 앱<br/>Flutter iOS·Android]
```

- **배치**: 매일 새벽 논문·소식을 모아 LLM으로 요약·번역하고, 결과를 형식 검사(JSON Schema)한 뒤 DB에 넣습니다. 근거 문장 위치를 함께 저장해 앱에서 원문으로 바로 이동할 수 있게 합니다.
- **정시 실행**: GitHub Actions 예약 실행은 몇 시간씩 늦을 때가 있어, Supabase `pg_cron`이 정해진 시각에 워크플로를 직접 시작합니다. GitHub 예약은 예비로 둡니다. 다음 날 아침 다이제스트가 비어 있으면 감시 작업이 실패로 알려 줍니다.
- **용어 검수**: 자동으로 뽑은 용어와 대응어는 관리자 웹에서 사람이 검수합니다. 앱에 많이 나오는 용어부터 검수하도록 정렬합니다.
- **앱**: 서버의 읽기 전용 함수만 호출합니다. 응답을 캐시해 오프라인에서도 마지막으로 받은 내용을 볼 수 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 앱 | Flutter (iOS·Android), go_router |
| 백엔드 | Supabase (Postgres, RPC, pg_cron, Vault), 마이그레이션 자동 적용 |
| 배치 | Python, GitHub Actions |
| 관리자 웹 | Next.js, React, Vercel |
| 분석·오류 | PostHog EU (사용자가 켠 경우에만 수집) |

## 풀었던 문제들

- **AI 요약을 믿을 수 있게**: LLM에 초록만 근거로 쓰게 하고, 핵심 내용마다 근거 문장 번호를 함께 내게 했습니다. 배치가 JSON Schema로 결과를 검사해 형식이 틀리거나 근거가 없는 결과는 넣지 않습니다. 앱에서는 「근거」를 누르면 그 원문 문장으로 이동합니다.
- **예약 실행이 몇 시간씩 늦는 문제**: GitHub Actions 예약은 혼잡하면 크게 늦습니다. Supabase `pg_cron`이 정시에 `workflow_dispatch`를 호출하게 바꾸고 GitHub 예약은 예비로 남겼습니다. 감시 작업은 배치 시각을 고려해 「어느 날짜의 다이제스트를 봐야 하는지」 계산하도록 고쳐 잘못된 실패 알림을 없앴습니다.
- **DB 자동 적용이 조용히 멈춘 문제**: 운영 DB에 함수를 직접 만든 적이 있어, 같은 내용의 마이그레이션이 「이미 있음」으로 실패하면서 그 뒤 마이그레이션이 2주 가까이 적용되지 않았습니다. 다시 실행해도 되는 형태(`create or replace` 등)로 고치고, 구조 변경은 마이그레이션 파일로만 한다는 규칙과 확인 방법을 문서로 남겼습니다.
- **안드로이드 릴리스 빌드만 첫 화면에서 멈춘 문제**: 디버그에서는 멀쩡하고 릴리스에서만 멈췄습니다. 로그를 따라가 보니 R8 코드 축소가 JNI로 이름을 찾아 부르는 플러그인 클래스와 Kotlin 코루틴 클래스를 지운 것이었습니다. 필요한 클래스만 남기는 keep 규칙으로 고쳤습니다.
- **출시 뒤에도 앱을 고칠 수 있게**: 서버에서 최신·최소 버전을 내려 업데이트를 권하거나 막을 수 있게 했고, 공지·AI 대응어 표시 같은 것을 앱 업데이트 없이 끄고 켤 수 있게 했습니다. 옛 버전 앱이 깨지지 않도록 API 응답은 필드를 더하기만 합니다.
- **권리 검토**: 출처별 약관과 라이선스를 직접 읽고 정리해, 원문 그대로 보여 줄 것(arXiv CC0 초록)과 요약·링크만 보여 줄 것(블로그)을 나눴습니다.

## 원칙

- **원문 확인 가능**: 모든 요약·번역에 원문 링크를 붙이고, 핵심 내용에는 근거 문장 위치를 붙입니다.
- **권리 존중**: 논문은 arXiv가 CC0으로 공개한 제목·저자·초록만 씁니다. 블로그 글은 원문 문장을 옮기지 않고 요약과 링크만 보여 줍니다. 논문 그림·회사 로고는 쓰지 않습니다.
- **최소 수집**: 계정이 없고, 보관함은 기기에만 저장됩니다. 사용 분석은 기본으로 꺼져 있고, 켠 사람의 익명 사용 기록만 모읍니다. 위치 정보는 수집하지 않습니다.
- **AI 결과 안내**: 요약·번역·용어 설명은 AI가 만든 것이라 틀릴 수 있습니다. 중요한 내용은 원문에서 확인해 주세요.

## 문의·제보

- 버그나 제안: 이 저장소의 [Issues](../../issues)에 남겨 주세요. 앱 버전과 기기(예: iPhone 16, iOS 26.1)를 적어 주시면 빨리 확인할 수 있습니다.
- 메일: help.rootgist@gmail.com (앱 설정 › 문의하기에서 보내면 앱 버전과 기기 정보가 자동으로 붙습니다)
- 잘못된 번역이나 권리 문제가 있는 내용은 메일로 알려 주시면 바로 확인합니다.

---

표시된 회사·제품 이름은 각 소유자의 상표이며, ROOTGIST는 이 회사들과 제휴하지 않았습니다.
