# Kartei — System Architecture

> 독일의 **카타이 카르텐(Karteikarten / Leitner System)** 간격 반복 암기법을 기반으로 한 글로벌 멀티플랫폼(Android · iOS) 어휘 학습 앱 아키텍처 문서입니다.

---

## 1. 아키텍처 개요 (Clean Layering + Feature-First)

앱은 유지보수성과 다국어·수익화 확장성을 극대화하기 위해 **Presentation (UI) → Domain (Leitner 엔진) → Data (Drift SQLite + Assets + Prefs)** 3계층과 기능별 Feature 모듈 구조를 결합합니다.

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer (Flutter + shadcn/ui Zinc Theme)"]
        Home["HomeScreen (5-Box & Daily Goal)"]
        Study["StudyScreen (3D Flip & Swipe Card)"]
        Cal["CalendarScreen (Monthly Grid & Daily Log)"]
        Vocab["VocabScreen (Search, Starred ★, Cram)"]
        Settings["SettingsScreen (i18n, TTS, Backup, IAP)"]
    end

    subgraph Domain["Domain Layer (Pure Dart — 100% Unit Testable)"]
        Leitner["LeitnerScheduler (5-Box Intervals)"]
        Session["StudySessionController (Queue, Retry, Undo)"]
        Streak["StreakCalculator (Calendar Aggregation)"]
    end

    subgraph Core["Core Platform Services"]
        TTS["TtsService (Android/iOS Offline TTS)"]
        Notif["ReminderService (Daily Local Notifications)"]
        Ad["AdService (AdMob Banner / Post-Session Interstitial)"]
        Billing["BillingService (IAP Remove Ads + Restore)"]
        L10n["AppLocalizations (ARB: ko, en, ...)"]
    end

    subgraph Data["Data Layer (Offline-First)"]
        Drift["Drift (SQLite) — Languages, Words, Progress, Logs"]
        Seeder["DeckAssetSeeder (JSON -> SQLite)"]
        Prefs["SharedPreferences (Goal, Level, Theme, Entitlement)"]
        Backup["JsonBackupService (Export / Import)"]
    end

    Presentation --> Domain
    Presentation --> Core
    Domain --> Data
    Seeder --> Drift
```

---

## 2. 글로벌 양방향 언어쌍(Language-Pair) 데이터 모델

초기 버전은 **한국어 사용자 대상 영어 학습(`ko → en`, CEFR A1~C2)**으로 출시하지만, 추후 **글로벌 사용자 대상 한국어 학습(`en → ko`, TOPIK I/II)** 및 일본어(`JLPT`)·중국어(`HSK`)·스페인어(`DELE`)로 스키마 마이그레이션 없이 확장할 수 있도록 설계했습니다.

| 개념 | 필드명 | 영어 학습 (`ko → en`) 예시 | 한국어 학습 (`en → ko`) 예시 | 일본어 학습 (`ko → ja`) 예시 |
| :--- | :--- | :--- | :--- | :--- |
| 학습자 모국어 | `sourceLanguageCode` | `ko` | `en` | `ko` |
| 학습 대상어 | `targetLanguageCode` | `en` | `ko` | `ja` |
| 등급 체계 | `proficiencySystem` | `CEFR` (`A1`~`C2`) | `TOPIK` (`TOPIK1`~`6`) | `JLPT` (`N5`~`N1`) |
| 표제어 | `term` | `accomplish` | `감사하다` | `食べる` |
| 발음/읽기 | `reading` | `/əˈkɑːm.plɪʃ/` | `gam-sa-ha-da` | `たべる` |
| 뜻 | `meaning` | `성취하다, 완수하다` | `to thank, to be grateful` | `먹다` |
| 예문 | `exampleSentence` | `We can accomplish...` | `도와주셔서 감사합니다.` | `朝ごはんを食べる。` |
| 예문 해석 | `exampleTranslation` | `우리는 달성할 수 있다.` | `Thank you for helping me.` | `아침밥을 먹는다.` |

### 확장 방식 2가지 모두 지원
- **방식 A (단일 앱 확장)**: `assets/decks/`에 신규 언어팩 JSON을 추가하고 `deck_manifest.json`에 등록하면 앱 내 언어 전환으로 즉시 노출.
- **방식 B (언어별 독립 앱 — Flutter Flavor)**: 동일한 코드베이스에서 Flavor별 `defaultLanguagePair`, 앱 이름, 아이콘, 패키지 ID만 분기하여 별도 스토어 앱으로 빌드 가능.

---

## 3. Drift (SQLite) 로컬 데이터베이스 스키마

- **완전 오프라인**: 네트워크 없이 모든 학습·검색·캘린더 조회가 즉시 실행되며 서버 유지비가 0원입니다.
- **테이블 구성**:
  1. `deck_packs`: 설치된 언어팩 메타데이터 (`packId`, `sourceLanguageCode`, `targetLanguageCode`, `proficiencySystem`, `level`, `version`, `attribution`)
  2. `words`: 단어 원본 및 사용자 별표 상태 (`id`, `packId`, `sourceLanguageCode`, `targetLanguageCode`, `level`, `term`, `reading`, `partOfSpeech`, `meaning`, `exampleSentence`, `exampleTranslation`, `frequencyRank`, `isStarred`)
  3. `card_progress`: 단어별 카타이 카르텐 상태 (`wordId`, `box` [0=New, 1..5], `nextReviewEpochDay`, `totalReviews`, `correctCount`, `wrongCount`, `lastReviewedEpochDay`)
  4. `study_logs`: 일자별 학습 이력 (`id`, `wordId`, `studyEpochDay` [INDEX], `timestampMs`, `result` [`known` | `unknown`], `boxBefore`, `boxAfter`, `sessionType` [`daily` | `starred`])

---

## 4. 카타이 카르텐(Leitner 5-Box) 스케줄링 규칙

| 현재 박스 | 오른쪽 스와이프 (앎) | 다음 복습 주기 | 왼쪽 스와이프 (모름) |
| :--- | :--- | :--- | :--- |
| `Box 0` (신규) | `Box 1` | `+1일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |
| `Box 1` | `Box 2` | `+2일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |
| `Box 2` | `Box 3` | `+4일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |
| `Box 3` | `Box 4` | `+7일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |
| `Box 4` | `Box 5` | `+14일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |
| `Box 5` (마스터) | `Box 5` 유지 | `+30일` | `Box 1` (`+1일`) + **오늘 세션 끝 재출제** |

### 일일 큐(Daily Queue) 우선순위
1. 사용자가 설정한 `dailyWordLimit` (기본 20 / 30 / 50 / 커스텀) 내에서 **오늘 복습 기한이 도래한 카드(`nextReviewEpochDay <= today`)**를 `box ASC, nextReviewEpochDay ASC` 순으로 우선 배정합니다.
2. 남은 할당량은 선택된 레벨 필터(`A1`~`C2`)의 **신규 카드(`box == 0`)**를 `frequencyRank ASC` 순으로 채웁니다.
3. 세션 중 실수로 넘긴 카드는 **Undo 스택**으로 직전 DB 상태와 큐 위치까지 원자적으로 복원합니다.

---

## 5. shadcn/ui 디자인 시스템 (Flutter 구현 원칙)

[ui.shadcn.com](https://ui.shadcn.com/)의 Zinc 모노크롬 철학을 유지하되 외부 패키지 버전 변동 리스크를 줄이기 위해 자체 `ShadcnTheme` (`ThemeExtension`) 토큰과 순수 Flutter 위젯 조합으로 구성합니다.

- **Light (Zinc)**: Background `#FFFFFF`, Foreground `#09090B`, Muted `#F4F4F5`, MutedForeground `#71717A`, Border `#E4E4E7`, Primary `#18181B`
- **Dark (Zinc)**: Background `#09090B`, Foreground `#FAFAFA`, Muted `#27272A`, MutedForeground `#A1A1AA`, Border `#27272A`, Primary `#FAFAFA`
- **Semantic Accents**: Known(Emerald `#16A34A` / `#4ADE80`), Unknown(Rose `#DC2626` / `#F87171`), Star(Amber `#D97706` / `#FBBF24`)
- **Surface Rule**: 과도한 그림자(Elevation) 대신 `1px` crisp Border, 일관된 Radius(`8/12/16/999`), 숫자 고정폭(`tabularFigures`) 적용

---

## 6. 수익화 & 스토어 준수 아키텍처

- **학습 화면 무광고 원칙**: `StudyScreen`에는 배너·전면 광고를 일절 배치하지 않아 학습 몰입과 평점을 보호합니다.
- **광고 노출 지점**:
  - 홈/캘린더/단어장 하단 적응형 배너(`AdaptiveBanner`)
  - 일일 학습 세션 완료 후 요약 닫기 시 전면 광고(`Interstitial`, 일일 빈도 제한 적용)
- **광고 제거 결제 (`in_app_purchase`)**:
  - 비소모성 단건 결제(`remove_ads_lifetime`) + iOS 심사 필수 요건인 **구매 복원(`Restore Purchases`)** 지원
  - `EntitlementProvider`가 `isAdFree == true`가 되는 즉시 앱 전역의 모든 광고 위젯이 렌더링에서 제거됨
