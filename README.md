# KarteiBox — 카타이 카르텐(Karteikarten) 어휘 학습 앱 포트폴리오 쇼케이스

> **Google Play (Android) & Apple App Store (iOS)** 상용 출시를 목표로 기획·설계·구현한 독일 **카타이 카르텐(Leitner 5-Box)** 기반 오프라인 어휘 학습 앱 **KarteiBox**의 아키텍처, 데이터 파이프라인, UX 개선 및 트러블슈팅 기술 포트폴리오 저장소입니다.
>
> *(본 저장소는 상용 앱의 지식재산권 및 서명/수익화 보안 보호를 위해 **소스코드(Private 저장소)와 분리된 Public 문서·아키텍처 쇼케이스**로 운영됩니다.)*

<!-- 공식 사이트 및 스토어 링크 -->
<p align="left">
  <a href="https://karteibox.pages.dev">
    <img src="https://img.shields.io/badge/Official_Website-karteibox.pages.dev-09090B?style=for-the-badge&logo=cloudflare-pages&logoColor=white" alt="Official Website" />
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.karteikarten.karteibox">
    <img src="https://img.shields.io/badge/Google_Play-Coming_Soon-18181B?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play" />
  </a>
  <a href="https://apps.apple.com/app/id0000000000">
    <img src="https://img.shields.io/badge/App_Store-Coming_Soon-18181B?style=for-the-badge&logo=apple&logoColor=white" alt="App Store" />
  </a>
  <img src="https://img.shields.io/badge/Flutter-3.50-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/SQLite-Drift-16A34A?style=for-the-badge" alt="Drift SQLite" />
  <img src="https://img.shields.io/badge/Design-shadcn%2Fui_Zinc-09090B?style=for-the-badge" alt="shadcn/ui" />
</p>

---

## 1. 프로젝트 핵심 요약 (At a Glance)

| 항목 | 내용 |
| :--- | :--- |
| **목표** | 독일 카타이 카르텐(Leitner 5-Box) 간격 반복 암기법을 모바일에 최적화하여 Android & iOS 동시 출시 |
| **핵심 기술** | Flutter 3.50 (Dart 3.14), Drift (SQLite), 자체 `ShadcnTheme` (Zinc Light/Dark), Flutter `l10n` (ARB), `flutter_tts`, `google_mobile_ads`, `in_app_purchase`, GitHub Actions CI/CD |
| **어휘 데이터** | **CEFR A1~C2 5,986단어** (영한 예문 2,263개, 1.8MB) — 100% 상업적 이용 가능한 오픈 라이선스 정제 파이프라인 구축 |
| **운영 비용** | **서버비 0원 (100% Offline-First)** + Cloudflare Pages 무료 정적 호스팅 ([karteibox.pages.dev](https://karteibox.pages.dev)) |
| **글로벌 확장성** | `sourceLanguageCode` ↔ `targetLanguageCode` 양방향 언어쌍 스키마로 향후 한국어(TOPIK)·일본어(JLPT)·중국어(HSK)·스페인어(DELE) 무중단 확장 설계 |

---

## 2. 스크린샷 (Screenshots)

![KarteiBox Feature Graphic](assets/screenshots/feature_graphic_1024x500.png)

| 홈 (5-Box & CEFR) | 순수 스와이프 카드 | 학습 캘린더 | 별표 단어장 | 설정 & 글로벌 |
| :---: | :---: | :---: | :---: | :---: |
| ![Home](assets/screenshots/01_home_5box.png) | ![Study](assets/screenshots/02_swipe_card.png) | ![Calendar](assets/screenshots/03_calendar.png) | ![Vocab](assets/screenshots/04_starred_vocab.png) | ![Settings](assets/screenshots/05_minimal_settings.png) |

---

## 3. 기술적 하이라이트 & 의사결정

### ① 오프라인 5,986단어 CEFR A1~C2 데이터 파이프라인 & 라이선스 준수
- 유료 API 런타임 의존성을 0으로 만들기 위해, 오픈 라이선스 데이터셋(**CEFR-J 1.5**, **Octanove C1/C2**, **Korean Wiktionary via Kaikki**, **ipa-dict**, **Tatoeba**)을 결합한 Python 정제·검증 파이프라인 구축.
- 초기 6,782단어 샘플 검수 중 품사 폴백으로 인한 오역(`shout(noun)→외치다`)을 발견하고, **엄격한 `(word, pos)` 매칭 + 교차 팩 중복 검사**를 도입해 5,986개 고품질 단어팩(1.8MB)으로 정제.
- `CC BY-SA 4.0` 상업 배포 요건을 준수하기 위해 단어 데이터(`JSON`)를 앱 소스코드와 분리 관리하고, 앱 설정 내 데이터 출처 및 라이선스 화면을 명시.

### ② 순수 Dart 카타이 카르텐 5-Box 스케줄러 & 원자적 Undo 트랜잭션
- `Box 1(1일) → Box 2(2일) → Box 3(4일) → Box 4(7일) → Box 5(14일) → 마스터(30일)` 주기 알고리즘과 일일 목표(`20/30/50`) 내 **복습 우선 배정(Due-First)** 큐 엔진 구현.
- 왼쪽 스와이프(`다시 보기`) 시 DB를 `Box 1`으로 리셋하는 동시에 **당일 세션 끝으로 재삽입**하고, 실수 스와이프 시 `StudyLog` 삭제 및 직전 `CardProgress`를 원자적 트랜잭션으로 복원하는 **Undo** 구현.

### ③ 실기기 피드백 기반 카드 UX 고도화
- **문제 발견**: 초기 버전의 하단 스와이프 버튼이 오히려 카드의 스와이프 가능성을 가리는 UX 마찰을 실기기 테스트에서 확인.
- **개선**: 하단 버튼 바를 과감히 제거하고, ① 최초 1회 3장 온보딩, ② 첫 카드 미세 스와이프 넛지(Peek Nudge) + 75px 임계점 햅틱 진동 및 `스와이프 방향 반전` 설정, ③ 카드 좌측 상단 `되돌리기(↩)` · 우측 상단 `별표(★)` 대칭 레이아웃, ④ `앎/모름` → **`외웠어요 / 다시 보기`** 톤 개편으로 몰입도를 극대화.

### ④ 양대 마켓 수익화, 환불 자동 회수 & 플랫폼 리스크 사전 대응
- 학습 몰입 보호를 위해 **학습 화면 무광고 원칙**을 세우고, 세션 완료 후 일일 빈도 제한(2회/일) 전면 광고 + 홈/캘린더/단어장 하단 배너 + 단건 `광고 영구 제거` 결제(₩2,900) 및 Apple 심사 필수 `구매 복원(Restore Purchases)` 구현.
- 앱 실행·복귀 시 스토어 활성 구매 목록을 동기화해 **환불/취소된 주문은 자동으로 광고 제거 권한이 회수**되고, 오프라인 상태에서는 기존 유료 권한을 안전하게 보존하도록 설계.
- iOS 무음 스위치 상태에서도 TTS 발음이 재생되도록 `AVAudioSessionCategory.playback` 설정 및 로컬 데이터 유실 대비 JSON 백업/복원 기능 탑재.

### ⑤ AI-Assisted 1인 프로덕트 엔지니어링 & 자동 검증 워크플로우
- **AI 코딩 에이전트 협업 + 검증 게이트**: 아키텍처 피벗(Kotlin→Flutter), 기능 구현, 빌드/CI 트러블슈팅(17건) 전반에 AI 코딩 에이전트를 적극 활용하되, `build_decks.py validate` · `flutter analyze(0건)` · `flutter test(10/10)` · 실기기 UX 검수를 통과해야만 반영하는 검증 루프로 품질 통제.
- **AI 비용 최적화 의사결정**: 런타임 LLM 호출 대신 **빌드 타임 Gemini 배치 파이프라인(`enrich-gemini`) + 오픈 라이선스 오프라인 ETL(`build-open`)** 구조를 설계해, 향후 신규 언어팩 확장 시 AI 활용 가능성을 열어두면서도 **런타임 API 비용 0원** 달성.
- **생성형 AI 브랜딩 & 에셋 자동화**: 이미지 생성 AI로 미니멀 앱 아이콘 원안을 제작하고, 셸 스크립트·헤드리스 브라우저 2x 렌더링 파이프라인과 결합해 Android/iOS 앱 아이콘 20종 및 스토어 제출용 PNG 목업 6종 자동 생성.

---

## 4. 상세 기술 문서 (Deep Dive Docs)

- **[시스템 아키텍처 (docs/ARCHITECTURE.md)](docs/ARCHITECTURE.md)**: 3계층 구조, 양방향 글로벌 언어쌍 DB 스키마, Leitner 5-Box 규칙, shadcn/ui Zinc 디자인 토큰, 수익화 구조
- **[상세 개발 일지 (docs/DEVELOPMENT_LOG.md)](docs/DEVELOPMENT_LOG.md)**: Day 1 기획부터 Kotlin→Flutter 전환, 5,986단어 파이프라인, 서명 Release AAB, 실기기 UX 개선, Cloudflare Pages 배포까지의 전체 타임라인
- **[트러블슈팅 기록 17선 (docs/TROUBLESHOOTING.md)](docs/TROUBLESHOOTING.md)**:
  - macOS 내장 디스크(15GB) 제약 돌파를 위한 외장 SSD 전용 SDK/Gradle/Keystore 격리 전략 (`Issue #1, #13`)
  - 오픈 사전 품사 폴백 오역 정제 및 교차 팩 중복 검증 파이프라인 구축 (`Issue #5, #10`)
  - `google_mobile_ads 6.0.0` Gradle 9 빌드 실패 해결(`9.3.0`), R8 Play Core 누락 & AGP 9 JDK 21 Lint 크래시 해결 (`Issue #9, #14, #15`)
  - GitHub Actions `ubuntu-latest` Android AAB 빌드 중 `No space left on device` 디스크 부족 해결 (`Issue #16`)
  - Cloudflare Pages `_redirects`와 내장 Pretty URL 충돌(`/privacy` HTTP 308 무한 루프) 해결 (`Issue #17`)
  - Flutter 3.50 `material_ui`, Drift `@DataClassName`, 대용량 JSON 시딩 `FakeAsync` 정지 해결 등 실전 이슈 17건 전량 수록
