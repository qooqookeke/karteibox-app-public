# Development Log (상세 개발 일지)

프로젝트 기획부터 아키텍처 결정, 데이터 파이프라인, UI/기능 구현, 테스트, 스토어 출시 준비까지의 모든 개발 의사결정과 변경 이력을 상세히 기록합니다.

---

## 2026-12-14 — Day 1: 기획 확정, 글로벌 아키텍처 설계 및 환경 점검

### 1. 제품 요구사항 및 핵심 의사결정
- **학습 방법론**: 독일 카타이 카르텐(Karteikarten / Leitner 5-Box) 간격 반복 학습법 채택
  - 탭(클릭) → 3D 플립(단어 ↔ 뜻/예문)
  - 왼쪽 스와이프(모름) → Box 1 리셋(내일 재복습) + **당일 세션 끝 재출제**
  - 오른쪽 스와이프(앎) → 상위 박스 승급 (`1d → 2d → 4d → 7d → 14d → 30d`)
  - 일일 목표 단어 수(`20 / 30 / 50` + 커스텀) 설정, 복습 카드 우선 배정
  - 월간 캘린더 학습 완료 표시 및 날짜별 출제 단어 이력 조회
  - 카드 상단 별표(★) 토글 및 별표 단어 전용 집중 복습 모드
- **플랫폼 전략 변경 (Android 전용 → Android + iOS 동시 출시)**:
  - 초기 Android 네이티브(Kotlin + Jetpack Compose + Room DB) 계획을 수립했으나, 회사 개발자 계정을 통해 **Google Play & Apple App Store 양대 마켓 동시 런칭**을 목표로 확정하면서 **Flutter (Dart)** 단일 코드베이스 + **Drift (SQLite)**로 전환.
- **디자인 방향 확정**:
  - [ui.shadcn.com](https://ui.shadcn.com/)의 미니멀 Zinc 모노크롬 + 1px 보더 중심 디자인 시스템 채택.
  - 외부 `shadcn_ui` 커뮤니티 패키지의 0.x 브레이킹 체인지 리스크를 피하기 위해, shadcn/ui의 디자인 토큰을 자체 `ShadcnTheme` (`ThemeExtension`) + 순수 Flutter 컴포넌트로 정교하게 구현하기로 결정.
- **영어 단계 확장 (`A1~B2` → `A1~C2` 전 단계)**:
  - 오픈 라이선스 상업 이용 검증 완료:
    - `A1 ~ B2`: **CEFR-J Wordlist** (TUFS 토노 연구실, 연구·상업적 이용 무료, 출처 표기 필수)
    - `C1 ~ C2`: **Octanove Vocabulary Profile C1/C2** (`CC BY-SA 4.0`, 상업적 이용 허용, 출처 표기 + 데이터 분리 유지)
    - 고빈도 정렬: **NGSL 1.2** (`CC BY-SA 4.0`)
  - 런타임 API 비용 0원을 위해 앱 실행 중에는 외부 API를 호출하지 않고, 개발 시 Python 파이프라인(`tools/vocab_pipeline/`)으로 사전 가공한 정적 JSON 덱(`assets/decks/*.json`)을 번들링하는 오프라인 구조 채택.
- **글로벌 확장성(한국어 학습 포함) 선반영**:
  - 추후 한국어(TOPIK)를 포함한 글로벌 시장 진출을 위해 DB와 JSON 스키마에서 `meaningKo` 같은 언어 고정 필드를 제거하고 **`sourceLanguageCode` ↔ `targetLanguageCode` 양방향 언어쌍 스키마**(`meaning`, `exampleTranslation`, `reading`) 및 Flutter `l10n`(ARB 다국어 UI) 적용 결정.
- **수익화 아키텍처**:
  - 무료(AdMob) + 단건 결제(`평생 광고 제거`) 모델 채택.
  - 학습 화면(`StudyScreen`)은 **완전 무광고**로 유지하고, 세션 완료 직후 전면 광고(일일 빈도 제한) 및 홈/캘린더/단어장 하단 배너로 사용자 경험 보호.
  - Apple App Store 심사 필수 요건(`Restore Purchases`, 동적 현지 가격 표시, ATT/UMP 대응)을 설계 단계부터 반영.

### 2. 로컬 개발 환경 점검 결과
- OS / Arch: macOS Apple Silicon (`arm64`)
- 기설치 확인: `Homebrew 7.0.13`, `python@3.14`, `sqlite`, `adb (android-platform-tools)`, `scrcpy`, `gh`
- 미설치 확인: `Flutter SDK`, `JDK 17`, `Android SDK`, `Xcode`
- **중요 발견 (디스크 용량)**: 내장 디스크(`/`) 여유 공간이 **15GB**로 매우 적고, 외장 SSD(`/Volumes/ssd_1tb`)에 **899GB** 여유 공간이 존재함 → 상세 내용은 `docs/TROUBLESHOOTING.md` Issue #1에 기록하고, SDK 및 캐시를 외장 SSD에 배치하는 전략 수립.

### 3. 문서화 및 파이프라인 착수
- `docs/ARCHITECTURE.md`, `docs/DEVELOPMENT_LOG.md`, `docs/TROUBLESHOOTING.md` 생성 완료.
- `tools/vocab_pipeline/` 구축 완료:
  - `schema.json`: 글로벌 양방향 언어쌍(`sourceLanguageCode` ↔ `targetLanguageCode`) 표준 JSON 스키마 정의.
  - `starter_corpus.py`: CEFR A1~C2 레벨별 50단어(총 300단어) 고품질 스타터 코퍼스 작성 (IPA 발음기호, 품사, 자연스러운 한국어 뜻, 예문 및 해석 포함).
  - `build_decks.py`: `seed`(스타터 덱 생성), `fetch`(CEFR-J/Octanove CSV 수집), `enrich-gemini`(빌드 타임 배치 가공), `validate`(스키마·ID·IPA·교차 팩 중복 검사) CLI 구현.
  - 실행 결과: `assets/decks/ko_en_cefr_a1.json` ~ `ko_en_cefr_c2.json` 및 `assets/decks/deck_manifest.json` 생성 후 `VALIDATION PASSED: 6 packs, 300 words, 300 unique IDs.` 통과.
- 다음 작업: 외장 SSD(`/Volumes/ssd_1tb/sdk/`)에 Flutter SDK 구성 확인 후 Flutter 앱 스캐폴딩 및 `ShadcnTheme` 구축.

---

## 2026-12-14 — Day 1 (계속): 외장 SSD Flutter 구축, 핵심 앱 구현 및 전체 테스트 통과

### 4. 외장 SSD 전용 Flutter 툴체인 구성 (내장 디스크 0 사용 원칙 준수)
- 내장 디스크(`/`) 15GB 잔여 공간 보호를 위해 모든 SDK/캐시를 `/Volumes/ssd_1tb/sdk/` 하위에 격리 설치:
  - Flutter SDK (`stable` shallow clone): `/Volumes/ssd_1tb/sdk/flutter` (**Flutter 3.50.3 / Dart 3.14.3**)
  - Pub 캐시: `/Volumes/ssd_1tb/sdk/pub-cache`
  - Gradle / Android SDK 예약 경로: `/Volumes/ssd_1tb/sdk/gradle`, `/Volumes/ssd_1tb/sdk/android`
- 개발자 편의 스크립트 `scripts/env.sh` 생성.
- `flutter create --org com.karteikarten --project-name kartei --platforms=android,ios --no-pub .`로 Android + iOS 프로젝트 초기화.

### 5. 의존성 및 글로벌 다국어(`l10n`) 세팅
- `pubspec.yaml` 확정: `material_ui: ^1.1.0` (Flutter 3.50 분리 패키지), `drift` + `drift_flutter`, `shared_preferences`, `flutter_tts`, `flutter_local_notifications` + `timezone`, `google_mobile_ads`, `in_app_purchase`, `flutter_localizations`.
- `l10n.yaml` + `lib/l10n/app_ko.arb` + `lib/l10n/app_en.arb` 구성 및 `flutter gen-l10n`으로 `AppLocalizations` 자동 생성.

### 6. 디자인 시스템 (`shadcn/ui` Zinc Light & Dark)
- `lib/core/theme/shadcn_theme.dart`: `ShadcnColors` (`ThemeExtension`)로 Light/Dark Zinc 토큰 + Semantic 컬러(Known Emerald, Unknown Rose, Star Amber) 정의.
- `lib/ui/widgets/shadcn_components.dart`: `ShadcnCard`(`Material` 기반 1px 보더), `ShadcnButton`(5종 variant), `ShadcnBadge`(6종 variant), `ShadcnSegmentedControl`, `ShadcnSectionHeader` 구현.

### 7. 도메인 엔진 & Drift(SQLite) 데이터 계층
- `lib/domain/leitner/leitner_scheduler.dart`: 순수 Dart 5-Box 간격 스케줄러(`1, 2, 4, 7, 14, 30일`), 로컬 날짜 기반 `epochDay` 변환기, `StreakCalculator` 구현.
- `lib/data/db/kartei_database.dart`: `DeckPacks`, `Words`, `CardProgresses(@DataClassName('CardProgress'))`, `StudyLogs` 테이블 및 일일 큐 빌더(복습 우선 + 신규 채움), 원자적 리뷰 기록/Undo 트랜잭션, 월간 캘린더 집계, 검색/필터, JSON 백업/복원 메서드 구현 (`build_runner`로 `kartei_database.g.dart` 생성 완료).
- `lib/data/seed/deck_asset_seeder.dart`: `deck_manifest.json` 기반 멱등적 시딩 + 덱 버전 업그레이드 시 기존 `isStarred` 보존 처리.
- `lib/domain/leitner/study_session_controller.dart`: 세션 진행률, 1차 시도 정답률, 왼쪽 스와이프 오답 세션 끝 재출제(`isRetry`), 원자적 Undo 스택, 현재 카드 별표 토글 구현.

### 8. 플랫폼 서비스 & 수익화 레이어
- `lib/core/tts/tts_service.dart`: Android/iOS 오프라인 TTS + iOS 무음 스위치 대응(`AVAudioSessionCategory.playback`).
- `lib/core/notifications/reminder_service.dart`: 매일 지정 시각 반복 로컬 알림 스케줄링.
- `lib/core/monetization/monetization_service.dart`: AdMob 공식 테스트 ID, 세션 종료 후 전면 광고 일일 상한(2회/일), 학습 화면 무광고 원칙, `in_app_purchase` 단건 결제(`remove_ads_lifetime`) + Apple 필수 `Restore Purchases` 구현.
- `android/app/src/main/AndroidManifest.xml` (POST_NOTIFICATIONS, AdMob 테스트 App ID, TTS `<queries>`) 및 `ios/Runner/Info.plist` (`GADApplicationIdentifier`, `NSUserTrackingUsageDescription`) 설정 완료.

### 9. 5개 핵심 화면 구현
- `HomeScreen`: CEFR `A1~C2` 6단계 진척도 그리드, `20/30/50` + 커스텀 일일 목표, 5-Box 분포 차트, 연속 학습일(Streak), 다크/라이트 퀵 토글.
- `StudyScreen`: 3D Y축 플립 애니메이션, 물리 드래그 좌/우 스와이프(Rose/Emerald 틴트 & 상태 뱃지), 하단 원핸드 버튼 + Undo, 카드 상단 ★ 별표 토글, TTS 듣기, 완료 요약 화면.
- `CalendarScreen`: shadcn 월간 달력(학습일 인디케이터) + 날짜 탭 시 출제 단어 리스트, `전체/모름/앎/별표` 필터, 단어 상세 바텀시트.
- `VocabScreen`: 단어/뜻 실시간 검색, `전체/별표 ★/상자별` 세그먼트, `A1~C2` 필터, `별표 단어 집중 복습` 세션 실행.
- `SettingsScreen`: 일일 목표, 앱 표시 언어(`한국어`/`English` 실시간 전환), 글로벌 학습 언어팩 로드맵(한국어 TOPIK·일본어·중국어·스페인어), TTS 억양/속도/자동재생, 일일 알림, 테마, 광고 제거 구매/복원, JSON 백업/복원, 데이터 출처/개인정보처리방침.

### 10. 정적 분석 및 자동화 테스트 검증 결과
- `python3 tools/vocab_pipeline/build_decks.py validate`: **PASS** (6 packs, 300 words, 300 unique IDs, cross-pack duplicate 0)
- `flutter analyze`: **PASS** (`No issues found!`)
- `flutter test`: **PASS** (10/10 전체 통과 — `leitner_scheduler_test.dart`, `database_and_session_test.dart`, `widget_test.dart`)

### 11. CEFR A1~C2 정식 규모 대량 확장 (5,986단어, 100% 오픈 라이선스)
- `tools/vocab_pipeline/fetch_open_lexicon.py` 및 `build_decks.py build-open` 추가:
  - 오픈 라이선스 원본 수집: `CEFR-J 1.5 (A1~B2)`, `Octanove C1/C2`, `ipa-dict en_US (MIT, 125,927개)`, `Kaikki Korean Wiktionary (CC BY-SA 4.0, 15,173개 영한 엔트리)`, `Tatoeba (CC BY 2.0 FR, 5,443개 영한 예문 쌍)`.
  - 품사 엄격 매칭(`(word, pos)`) 및 위키 마크업/괄호 정제 적용으로 오역·품사 불일치 원천 차단.
  - 최종 생성 결과 (`assets/decks/`, 총 **1.8MB**):
    - `A1`: 920단어 (예문 765) · `A2`: 1,028단어 (예문 531) · `B1`: 1,648단어 (예문 536) · `B2`: 1,594단어 (예문 289) · `C1`: 475단어 (예문 81) · `C2`: 321단어 (예문 61)
    - **합계: 5,986단어 (영한 예문 2,263개)** — `build_decks.py validate` 통과 (`VALIDATION PASSED`).

### 12. 외장 SSD 전용 JDK 17 + Android SDK 설치 및 실제 APK 빌드 완료
- `scripts/setup_android_sdk_external.sh` 작성 및 실행 (내장 디스크 미사용, 100% `/Volumes/ssd_1tb/sdk/`):
  - Eclipse Temurin JDK `17.0.21.1` (macOS arm64) → `/Volumes/ssd_1tb/sdk/jdk17`
  - Android SDK Command-Line Tools + `platform-tools` + `platforms;android-35/36` + `build-tools;35.0.0/36.0.0` + `CMake 3.22.1` → `/Volumes/ssd_1tb/sdk/android`
- `android/app/build.gradle.kts`에 `isCoreLibraryDesugaringEnabled = true` (`desugar_jdk_libs:2.1.4`) 및 `minSdk = maxOf(flutter.minSdkVersion, 23)` 반영.
- 첫 Gradle 빌드에서 발견된 `google_mobile_ads 6.0.0`의 Gradle 9 비호환 에러를 `9.3.0` 업그레이드로 해결.
- `scripts/build_android_apk.sh` 실행 완료: **`build/app/outputs/flutter-apk/app-debug.apk` 빌드 성공** (내장 `/` 잔여 14Gi 유지, 외장 SSD 884Gi 잔여).
- 5,986단어 정식 덱 기준 `flutter test` 전체 **10/10 통과** (2초 소요).

### 13. 실기기 피드백 기반 카드 학습 UX 개선 및 온보딩 추가
- 실기기 사용 테스트 피드백을 반영하여 카드 학습 경험을 전면 다듬음:
  - **하단 스와이프 버튼 제거**: 버튼이 스와이프 가능성을 가리는 문제를 해결해 카드 중심 풀포커스 UI로 전환.
  - **카드 상단 대칭 레이아웃**: `좌측 상단 되돌리기(↩)` · `중앙 레벨/박스 뱃지` · `우측 상단 별표(★)` 구조로 단순화.
  - **최초 1회 3장 온보딩(`OnboardingScreen`) + 설정 '사용법 가이드 다시 보기'**: ① 카타이 카르텐 5-Box 원리, ② 탭 플립 & 좌/우 스와이프 조작법, ③ 별표 & 캘린더 루틴을 미니멀 shadcn 일러스트로 안내.
  - **첫 카드 스와이프 넛지(Peek Nudge) + 임계점 햅틱**: 최초 1회 학습 진입 시 카드가 부드럽게 좌우로 까딱 움직여 스와이프 제스처를 체감시키고, 드래그가 임계점(95px)을 넘을 때 `HapticFeedback.selectionClick()`으로 촉각 피드백 제공.
  - **학습 용어 톤 개선**: 딱딱한 `앎 / 모름` 표현을 복습 친화적인 **`외웠어요` / `다시 보기`** (`Got it` / `Again`)로 전체 화면(카드 스탬프·캘린더 필터·요약) 통일.
- `flutter gen-l10n`, `flutter analyze` (`No issues found!`), `flutter test` (`10/10 passed` — 온보딩·실제 드래그 스와이프·카드 좌상단 Undo 포함) 및 `build_android_apk.sh` 재빌드 통과.

### 14. 배포 인프라, 정적 웹(랜딩·개인정보처리방침), Public 포트폴리오 분리 구축
- **저장소 보안 분리 전략 적용**:
  - 본 앱 저장소는 **Private**으로 유지하고 `.gitignore`에 Keystore(`.jks`, `.keystore`, `key.properties`), Apple 인증서(`.p12`, `.mobileprovision`), Firebase/환경 설정 파일 차단 규칙 추가.
  - 회사 IP 보호와 포트폴리오 활용을 동시에 만족시키기 위해 코드/시크릿을 제외한 **Public 포트폴리오 쇼케이스 패키지(`portfolio_public/`)** 및 원클릭 동기화 스크립트(`scripts/sync_portfolio_public.sh`) 구축.
- **스토어 심사 필수 정적 웹(`site/`) 제작** (GitHub Pages / Cloudflare Pages 무료 배포용):
  - `site/index.html`: shadcn/ui Zinc 스타일 한/영·라이트/다크 랜딩 페이지 + Google Play / App Store 런칭 링크 자리.
  - `site/privacy.html`: 로컬 SQLite + Google AdMob(ATT/UMP) + 인앱결제/구매복원 준수 한/영 개인정보처리방침.
  - `site/app-ads.txt`: Google AdMob 인증 템플릿.
- **GitHub Actions CI/CD (`.github/workflows/`)**:
  - `ci_release.yml`: 단어팩 검증 → `flutter analyze` → `flutter test` → Android APK/AAB 빌드(`ubuntu-latest`) → **클라우드 iOS 빌드(`macos-latest`, 로컬 Xcode 없이 검증)**.
  - `deploy_site.yml`: `site/` 변경 시 GitHub Pages 자동 배포.
- **외장 SSD(`/Volumes/ssd_1tb`) Xcode 설치 가능성 점검**:
  - 파일시스템이 **APFS**(`mount | grep ssd_1tb`)임을 확인해 외장 설치 자체는 가능하나 `noowners` 옵션 및 `CoreSimulator` 내장 디스크 기본 경로 이슈가 있어 상세 대응책을 `docs/TROUBLESHOOTING.md` Issue #13에 정리.

### 15. 스토어 출시 패키지 완성 (앱 아이콘/스플래시, 실제 AdMob 배너, Release AAB 빌드, 스와이프 반전)
- **브랜드 네이밍 스토어 중복 점검**:
  - Apple App Store에 기존 플래시카드 앱 `Kartei: AI Flashcard Maker`가 존재함을 확인 → App Store 충돌 방지를 위해 `Kertei` 또는 독자 브랜드명 채택 검토. 아이콘은 **텍스트 없는 순수 기하학 미니멀 심볼**로 제작해 앱 이름 변경 시에도 재작업 없이 호환되도록 설계.
- **전용 앱 아이콘 & 런치 스플래시 적용**:
  - shadcn/ui Zinc 다크(`#09090B`) 배경 + 겹쳐진 화이트/그레이 플래시카드 + 절제된 에메랄드 포인트 점 심볼 아이콘(`assets/branding/app_icon_1024.png`) 제작.
  - `scripts/generate_app_icons.sh`로 Android `mipmap-*` 5종, iOS `AppIcon.appiconset` 15종, Android/iOS 런치 스플래시, `site/` 파비콘 일괄 생성 적용.
- **실제 Google AdMob `BannerAd` 프로덕션 연동**:
  - `AdBannerSlot`을 `StatefulWidget`으로 전환하여 Android/iOS 실기기에서 `BannerAd` + `AdWidget`이 실제 로드·렌더링되며, `광고 영구 제거` 구매 시 즉시 dispose 및 0px 축소되도록 완성.
- **스와이프 감도 개선 & 방향 반전 설정**:
  - `StudyScreen` 스와이프 임계 거리를 `95px → 75px`, 속도 임계치를 `700 → 550`으로 조정해 오른손 한 손 조작감을 개선하고, `설정 > 스와이프 방향 반전` 토글(`invertSwipeDirection`) 추가.
- **Android Release 서명 구조 & R8 AAB 빌드 검증 완료**:
  - `android/app/build.gradle.kts`에 `android/key.properties` 연동 서명 구조 + `isMinifyEnabled = true` + `isShrinkResources = true` + `android/app/proguard-rules.pro` 적용 (`android/key.properties.example`, `scripts/build_android_release.sh` 생성).
  - R8 Play Core 경고(`Issue #14`) 및 AGP 9 Lint JDK 21 호환 이슈(`Issue #15`) 해결 후 **`build/app/outputs/bundle/release/app-release.aab` (61MB, 기기별 분할 시 ~20MB)** 빌드 성공 및 `flutter analyze` 0건, `flutter test` 10/10 통과.

### 16. 스토어 제출용 목업 디자인 & 등록 문구 패키지(`store_assets/`) 구축
- `store_assets/feature_graphic_1024x500.png` (Google Play 필수 1024×500 규격) 및 `feature_graphic_16x9.png` 생성.
- `store_assets/mockups.html`: 한/영 전환 및 앱 이름 실시간 변경이 가능한 5장 스토어 스크린샷 목업 스튜디오 + Feature Graphic 텍스트 합성 템플릿 제작.
- `store_assets/STORE_LISTING_COPY.md`: Google Play·App Store 한/영 등록 문구, ASO 키워드, 데이터 보안 설문 답변, Apple 심사 메모 작성.

### 17. 최종 앱명 `KarteiBox` 확정, 환불 권한 자동 해제 동기화 & 완성본 PNG 목업 6종 렌더링
- **전체 리브랜딩 (`KarteiBox`)**: 앱 표시명(`AndroidManifest.xml`, `Info.plist`, `l10n`), 패키지/번들 ID(`com.karteikarten.karteibox`), 정적 웹(`site/`), 스토어 등록 문구, `README.md`, `portfolio_public/` 일괄 통일.
- **광고 제거 가격 ₩2,900 ($1.99) 기준 및 환불/취소 자동 회수 보강**:
  - `MonetizationService.syncEntitlementWithStore()` 및 `reconcileOwnedProductIds()` 구현 + `KarteiApp` `WidgetsBindingObserver` 앱 복귀(`resumed`) 시 자동 동기화 연결.
  - Android `InAppPurchaseAndroidPlatformAddition.queryPastPurchases()`가 온라인 성공 응답 시 `remove_ads_lifetime`이 활성 구매 목록에서 사라졌으면(환불/취소) 즉시 `isAdFree = false`로 되돌리고 광고를 재활성화. 오프라인/일시 오류 시에는 기존 유료 권한을 안전하게 보존(단위 테스트 검증 완료).
- **완성본 스토어 PNG 목업 6종 자동 렌더링(`scripts/render_store_assets.sh`)**:
  - 기존 빈 여백 배경만 있던 `feature_graphic_1024x500.png`를 **`KarteiBox` 로고·타이틀·설명 합성 완성본(1024×500)**으로 교체하고, 5장 스토어 스크린샷 PNG(`1080×1920`, `store_assets/screenshots/01~05.png`)를 헤드리스 브라우저로 2x 레티나 렌더링 및 시각 검수 완료 (`portfolio_public/assets/screenshots/`에도 반영).

### 18. GitHub Private/Public 분리 배포, 실 AdMob 연동, 정식 서명 Release AAB & 클라우드 iOS CI 통과
- **GitHub 이중 저장소 구축 완료**:
  - Private 앱 저장소: `https://github.com/qooqookeke/karteibox-app-private`
  - Public 포트폴리오 쇼케이스: `https://github.com/qooqookeke/karteibox-app-public`
- **Changyoung Co., Ltd. (`kokanut.cy@gmail.com`)** 개인정보처리방침·랜딩 반영 및 실제 Google AdMob 앱 ID(2)·광고 단위 ID(4)·게시자 ID(`app-ads.txt`) 프로덕션 반영 완료.
- **정식 Android Upload Keystore 생성 & 서명 Release AAB 검증**:
  - 외장 SSD `/Volumes/ssd_1tb/sdk/keystore/karteibox-upload-keystore.jks` (`RSA 2048bit`, 10,000일, `CN=KarteiBox, O=Changyoung Co Ltd`) 생성 및 gitignored `android/key.properties` 연동 (`chmod 600`).
  - `scripts/build_android_release.sh` 실행 → **`build/app/outputs/bundle/release/app-release.aab` (61MB)** 생성 및 `jarsigner -verify`로 `Changyoung Co Ltd` 정식 서명 확인 완료.

### 19. Cloudflare Pages 공식 사이트 배포, Google Search Console 인증 & CI 디스크 최적화 검증
- **Cloudflare Pages 무료 정적 호스팅 연동 완료**:
  - 공식 웹사이트: `https://karteibox.pages.dev`
  - 개인정보처리방침: `https://karteibox.pages.dev/privacy`
  - AdMob 판매자 인증: `https://karteibox.pages.dev/app-ads.txt`
  - GitHub `main` 브랜치와 자동 연동하여 `site/` 변경 시 20~30초 내 자동 재배포되도록 구성.
- **트러블슈팅 해결 및 반영**:
  - GitHub Actions `ubuntu-latest` Android AAB 빌드 디스크 부족(`Issue #16`)을 미사용 러너 패키지 정리 및 중복 Debug 빌드 제거로 해결 → 3개 Job(검증 · Android Release AAB · iOS macOS 빌드) 100% 통과 확인.
  - Cloudflare Pages `_redirects`와 내장 Pretty URL 충돌로 발생한 `/privacy` HTTP 308 무한 루프(`Issue #17`)를 `_redirects` 제거 및 깔끔한 `/privacy` 경로 통일로 해결.
- **스토어 계정 심사 준비**:
  - Google Search Console URL 접두어 소유권 확인 HTML 메타 태그 반영 완료.
  - Google Play Console 조직 계정 인증 신청 완료 및 Apple Developer 조직 심사 접수 준비 완료.

### 20. 스토어 런칭 남은 단계
1. Google Play Console / Apple Developer 조직 계정 심사 승인 완료.
2. Google Play Console에 서명된 `app-release.aab` 업로드, 스토어 등록 문구·PNG 목업 6종 등록, 인앱결제 상품(`remove_ads_lifetime`, ₩2,900) 생성 후 출시.
3. Apple App Store Connect 앱 등록, iOS 아카이브 배포 및 인앱결제·AdMob 연동 최종 검수.
4. 글로벌 확장용 한국어(TOPIK) 덱(`en → ko`) 추가.
