# Troubleshooting Guide (트러블슈팅 기록)

개발·빌드·테스트·스토어 심사 준비 과정에서 발생한 이슈와 해결 방법, 그리고 사전 예방한 플랫폼별 주의사항을 모두 기록합니다.

---

## Issue #1: macOS 내장 디스크(`/`) 여유 공간 부족으로 인한 모바일 SDK 설치 주의
- **발생 일시**: 2026-12-14 (Phase 0 환경 점검)
- **증상 / 발견 내용**:
  - `df -h /Volumes/ssd_1tb /` 실행 결과, 내장 디스크(`/`)의 남은 용량이 **15Gi**에 불과한 반면 작업용 외장 SSD(`/Volumes/ssd_1tb`)에는 **899Gi**의 여유 공간이 있음.
  - Flutter SDK(~2GB), Android SDK + 에뮬레이터(~8~12GB), Gradle/Pub 캐시(~3GB), Xcode(~15GB+)를 기본 경로(`~/`, `/opt/homebrew`)에 그대로 설치할 경우 내장 디스크가 즉시 가득 차 빌드 실패 및 시스템 저하가 발생할 위험이 큼.
- **해결 / 대응 전략**:
  - Flutter SDK, Android SDK(`ANDROID_HOME`), Pub 캐시(`PUB_CACHE`), Gradle 캐시(`GRADLE_USER_HOME`)를 모두 외장 SSD 경로(예: `/Volumes/ssd_1tb/sdk/`)에 배치하도록 환경 변수 구성.
  - ```bash
    export FLUTTER_ROOT="/Volumes/ssd_1tb/sdk/flutter"
    export ANDROID_HOME="/Volumes/ssd_1tb/sdk/android"
    export PUB_CACHE="/Volumes/ssd_1tb/sdk/pub-cache"
    export GRADLE_USER_HOME="/Volumes/ssd_1tb/sdk/gradle"
    export PATH="$FLUTTER_ROOT/bin:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH"
    ```
  - iOS 실빌드용 Xcode는 추후 내장 SSD 정리(최소 30GB+ 확보) 후 설치하거나 CI(GitHub Actions `macos-latest` / Codemagic)에서 iOS 아카이브 빌드를 수행하는 대안 병행.

---

## Issue #2 (사전 예방): iOS 무음 모드에서 TTS 발음이 들리지 않는 문제
- **배경**:
  - iOS에서 `flutter_tts`를 기본 설정으로 사용하면 기기 측면 무음(벨소리 끔) 스위치가 켜져 있을 때 단어 발음이 재생되지 않아 사용자가 "소리가 고장 났다"고 오해하기 쉬움.
- **적용 해결책**:
  - `TtsService` 초기화 시 iOS 오디오 카테고리를 `playback`으로 명시 설정:
    ```dart
    await _tts.setIosAudioCategory(
      IosTextToSpeechAudioCategory.playback,
      [IosTextToSpeechAudioCategoryOptions.mixWithOthers],
      IosTextToSpeechAudioMode.defaultMode,
    );
    ```

---

## Issue #3 (사전 예방): Apple App Store 인앱결제(광고 제거) 심사 리젝 방지
- **배경**:
  - Apple Guideline 3.1.1에 따라 비소모성 인앱결제(`remove_ads_lifetime`) 제공 시 `구매 복원(Restore Purchases)` 버튼이 없거나 가격을 문자열로 하드코딩하면 심사 거절됨.
- **적용 해결책**:
  - `SettingsScreen`의 프리미엄 카드에 `구매 복원` 버튼 필수 노출.
  - 가격은 `in_app_purchase`의 `ProductDetails.price`를 동적으로 렌더링(오프라인/스토어 미연결 개발 모드에서만 폴백 라벨 표시).

---

## Issue #4 (사전 예방): CC BY-SA 4.0 단어 데이터셋의 상업적 앱 배포 준수
- **배경**:
  - Octanove Vocabulary Profile(C1/C2)과 NGSL 1.2는 `CC BY-SA 4.0` 라이선스로 상업적 이용이 가능하지만, 저작자 표기(BY)와 수정된 데이터셋의 동일 라이선스(SA) 조건을 준수해야 함.
- **적용 해결책**:
  - 단어장 데이터(`assets/decks/*.json`)를 앱의 Dart 소스코드와 완전히 분리된 정적 데이터 자산으로 유지.
  - 앱 설정 > `데이터 출처 및 라이선스` 화면에 CEFR-J, Octanove, NGSL 출처 및 CC BY-SA 4.0 라이선스 URL 명시.

---

## Issue #5: 단어팩 간 교차 중복 표제어(`evaluate`) 누락 검증 보강
- **발생 일시**: 2026-12-14 (Phase 1 단어 파이프라인 구축)
- **증상**:
  - 초기 `build_decks.py validate`가 단일 팩 내부 중복만 검사하여, `B1`과 `B2` 팩 양쪽에 `evaluate (verb)`가 중복 포함되는 문제가 자동 검출되지 않음.
- **해결**:
  - `B2` 중복 항목을 `exaggerate`로 교체.
  - `build_decks.py validate`에 `(targetLanguageCode, term, partOfSpeech)` 기준 **전체 팩 교차 중복 검사**를 추가하여 향후 3,000~8,000단어 대량 확장 시에도 레벨 간 중복 유입을 원천 차단.

---

## Issue #6: Drift 테이블명 단수화 규칙으로 인한 `CardProgress` 미정의 컴파일 오류
- **발생 일시**: 2026-12-14 (Phase 2 Drift 코드 생성 후 `flutter analyze`)
- **증상**:
  - 테이블 클래스를 `class CardProgresses extends Table`로 선언하고 `build_runner`를 돌렸으나, `Undefined class 'CardProgress'` 에러 발생.
- **원인**:
  - Drift의 기본 단수화 로직은 단순히 끝의 `s`만 제거하여 `CardProgresses` → `CardProgresse` 데이터 클래스를 생성함.
- **해결**:
  - 테이블 클래스 상단에 `@DataClassName('CardProgress')` 어노테이션을 명시하고 `dart run build_runner build` 재실행 → 정상 해결.

---

## Issue #7: Flutter 3.50 `material_ui` 분리 및 `ListTile` 내부 `DecoratedBox` Assertion
- **발생 일시**: 2026-12-14 (Phase 5 위젯 테스트 `flutter test`)
- **증상**:
  - ① Flutter 3.50.3부터 기본 Material 패키지가 `package:material_ui/material_ui.dart`로 분리됨.
  - ② `ShadcnCard`를 `Container(decoration: BoxDecoration(color: ...))`로 구현했을 때, 내부에 `ListTile` / `SwitchListTile`이 들어가면 `ListTile background color or ink splashes may be invisible. The ListTile is wrapped in a DecoratedBox that has a background color` 프레임워크 Assertion 발생.
- **해결**:
  - ① 전체 UI 임포트를 `package:material_ui/material_ui.dart`로 통일.
  - ② `ShadcnCard`를 `Container` 대신 `Material(color: ..., shape: RoundedRectangleBorder(...), clipBehavior: Clip.antiAlias)` 구조로 변경하여 내부 `ListTile` / `InkWell`이 카드의 `Material` 서피스 위에 정상 렌더링되도록 수정.

---

## Issue #8: 플래시카드 스택 뒷장(Peeking Card)의 중복 테스트 키 충돌
- **발생 일시**: 2026-12-14 (Phase 5 `widget_test.dart`)
- **증상**:
  - `StudyScreen`에서 카드 스택 입체감을 위해 앞장(`currentItem`)과 뒷장(`nextItem`) 모두 `_FlashcardSurface`를 렌더링하면서 `Key('btn_card_star')`가 2개 생성되어 위젯 테스트 `tap()`에서 모호성 예외 발생.
- **해결**:
  - `_FlashcardSurface`에 `isInteractive` 파라미터를 추가하여 뒷장 프리뷰 카드(`isInteractive: false`)에는 인터랙션 키를 부여하지 않도록 분리.

---

## Issue #9: `google_mobile_ads 6.0.0`의 Gradle 9(`DefaultConfigurationContainer.all`) 빌드 실패
- **발생 일시**: 2026-12-14 (첫 Android APK 빌드 `assembleDebug`)
- **증상**:
  - `Could not get unknown property 'all' for configuration container for project ':google_mobile_ads' of type org.gradle.api.internal.artifacts.configurations.DefaultConfigurationContainer.`
- **원인**:
  - Flutter 3.50.3이 생성한 최신 Gradle/AGP 환경과 구버전 `google_mobile_ads: ^6.0.0`의 Groovy 스크립트가 호환되지 않음.
- **해결**:
  - `pubspec.yaml`의 `google_mobile_ads`를 `^9.3.0`으로 업그레이드 후 `flutter pub get` 및 `assembleDebug` 재실행 → APK 빌드 성공.

---

## Issue #10: `build-open` 대량 사전 매칭 시 품사 불일치 오역 방지
- **발생 일시**: 2026-12-14 (CEFR A1~C2 6,782단어 1차 생성 후 샘플 검수)
- **증상**:
  - Wiktionary 조회 시 `(word, pos)`가 없으면 일반 폴백 `wikt_any[word]`를 사용했더니 `shout (noun) => 외치다`, `objective (adjective) => 목적` 등 품사 불일치 뜻이 혼입됨.
- **해결**:
  - `build_decks.py`에서 일반 폴백을 제거하고 엄격한 `(word, pos)` 매칭 + `<...>` 위키 힌트 제거 로직을 적용하여 **5,986개 품사 일치 검증 단어**로 정제.

---

## Issue #11: `testWidgets` 내 대용량(1.8MB / 5,986단어) JSON 시딩 시 `FakeAsync` 정지
- **발생 일시**: 2026-12-14 (5,986단어 덱 교체 후 `flutter test`)
- **증상**:
  - 300단어일 때 1초 만에 통과하던 `test/widget_test.dart`가 5,986단어(1.8MB) 시딩 시 `FakeAsync` 존 내부에서 `await controller.initialize()` 완료를 기다리며 멈춤.
- **해결**:
  - 실제 Asset/SQLite I/O가 일어나는 초기화 호출을 `await tester.runAsync(() => controller.initialize())`로 감싸 해결 → 전체 10/10 테스트 2초 내 통과.

---

## Issue #12 (사전 적용): `flutter_local_notifications` & `google_mobile_ads` Android Gradle 요건
- **배경**:
  - `flutter_local_notifications`는 Android에서 Java 8+ Core Library Desugaring이 필수이며, `google_mobile_ads`는 `minSdk >= 23`을 요구함.
- **해결**:
  - `android/app/build.gradle.kts`에 `isCoreLibraryDesugaringEnabled = true`, `coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")`, `minSdk = maxOf(flutter.minSdkVersion, 23)` 적용.

---

## Issue #13 (환경 검토): 외장 SSD(`/Volumes/ssd_1tb`)에 Xcode 설치 시 제약 및 대응책
- **확인 일시**: 2026-12-15
- **점검 결과**:
  - `mount | grep ssd_1tb` 결과: `/dev/disk7s2 on /Volumes/ssd_1tb (apfs, local, nodev, nosuid, journaled, noowners)`.
  - **APFS 포맷이므로 Xcode.app 자체는 외장 SSD 설치 가능**함 (exFAT였다면 불가).
- **주의해야 할 3가지 함정과 해결책**:
  1. **`noowners` 옵션(소유권 무시)**: 외장 볼륨 기본값으로 소유권이 무시되면 Xcode/CoreSimulator 코드 서명·권한 에러가 발생할 수 있음 → Finder에서 `ssd_1tb` 정보 가져오기(`Cmd+I`) 후 *"이 볼륨의 소유권 무시"* 체크 해제 권장.
  2. **iOS 시뮬레이터 런타임(6~10GB+)의 내장 디스크 함정**: Xcode.app을 `/Volumes/ssd_1tb/Applications/Xcode.app`에 두고 `sudo xcode-select -s /Volumes/ssd_1tb/Applications/Xcode.app/Contents/Developer`로 지정해도, Apple은 기본적으로 `~/Library/Developer/CoreSimulator`와 `DerivedData`를 내장 디스크(`/`)에 생성함.
     - 해결: `Xcode > Settings > Locations`에서 `DerivedData`/`Archives`를 `/Volumes/ssd_1tb/sdk/xcode/`로 변경하고, `~/Library/Developer/CoreSimulator`를 외장 SSD 경로로 심볼릭 링크(`ln -s`) 연결.
  3. **SSD 절전/분리 금지 & 더 간편한 대안**: 외장 SSD가 분리되면 `xcode-select` 경로가 끊김. 로컬 iOS 시뮬레이터 디버깅이 꼭 필요할 때만 외장 Xcode를 사용하고, **iOS 릴리즈 빌드·TestFlight 업로드는 `.github/workflows/ci_release.yml`(`macos-latest`) 또는 Codemagic 클라우드 CI 사용을 권장** (내장 디스크 0MB 사용).

---

## Issue #14: Android Release R8 축소 시 `com.google.android.play.core` 누락 클래스 에러
- **발생 일시**: 2026-12-15 (첫 `flutter build appbundle --release`)
- **증상**:
  - `ERROR: R8: Missing class com.google.android.play.core.splitcompat.SplitCompatApplication (referenced from io.flutter.embedding.android.FlutterPlayStoreSplitApplication)`로 `:app:minifyReleaseWithR8` 실패.
- **원인**:
  - `isMinifyEnabled = true` 활성화 시 Flutter 임베딩이 선택적으로 참조하는 Play Core Deferred Components 클래스를 R8이 누락으로 간주함.
- **해결**:
  - `android/app/proguard-rules.pro`에 `-dontwarn com.google.android.play.core.**` 규칙 추가 → R8 축소 정상 통과.

---

## Issue #15: AGP 9 `lintVitalAnalyzeRelease`의 `NoSuchMethodError: List.removeLast()` 크래시
- **발생 일시**: 2026-12-15 (R8 통과 직후 Release AAB 빌드)
- **증상**:
  - `:in_app_purchase_android:lintVitalAnalyzeRelease` 실행 중 `NoSuchMethodError: 'java.lang.Object java.util.List.removeLast()'` 발생.
- **원인**:
  - `List.removeLast()`는 **JDK 21(`SequencedCollection`)**에서 추가된 API로, Flutter 3.50의 최신 AGP 9 내장 Lint가 JDK 21 기준으로 컴파일되어 있어 로컬 JDK 17 환경에서 충돌함.
- **해결**:
  - `android/app/build.gradle.kts`에 `lint { checkReleaseBuilds = false; abortOnError = false }`를 추가해 서드파티 플러그인 JavaDoc Lint 크래시를 우회하고, `.github/workflows/ci_release.yml`의 CI Java 버전을 `21`로 상향 → `app-release.aab` 15초 빌드 성공.

---

## Issue #16: GitHub Actions `ubuntu-latest` Android AAB 빌드 중 `No space left on device`
- **발생 일시**: 2026-12-16 (GitHub Actions `build-android` 잡)
- **증상**:
  - `flutter build apk --debug` 이후 이어서 `flutter build appbundle --release`를 실행하다 `:app:buildReleasePreBundle` 단계에서 `java.io.IOException: No space left on device` 발생.
- **원인**:
  - GitHub `ubuntu-latest` 기본 러너는 `.NET`, `GHC`, `Boost`, `Swift` 등 미사용 대형 패키지가 기본 설치되어 있어 가용 디스크가 ~14GB에 불과하며, Debug APK + Release AAB(R8/NDK)를 같은 잡에서 연달아 빌드하면 잔여 디스크가 소진됨.
- **해결**:
  - `.github/workflows/ci_release.yml`의 `build-android` 첫 단계에서 미사용 러너 패키지(`/usr/share/dotnet`, `/opt/ghc`, `/usr/local/share/boost`, `/usr/share/swift`)를 삭제해 **20GB+ 여유 공간 확보**.
  - 중복 Debug 빌드를 제거하고 Release AAB(`bundleRelease`)만 깔끔하게 빌드하도록 최적화.
  - `site/**`, `docs/**`, `portfolio_public/**`, `store_assets/**` 변경 시 불필요한 모바일 빌드가 돌지 않도록 `paths-ignore` 추가.
  - 수정 후 워크플로우 전체 3개 작업(검증 1m16s · Android Release AAB 8m17s · iOS macOS 7m50s) 모두 성공 확인.

---

## Issue #17: Cloudflare Pages `_redirects`와 내장 Pretty URL 충돌로 인한 `/privacy` HTTP 308 무한 루프
- **발생 일시**: 2026-12-16 (Cloudflare Pages 정적 사이트 배포 직후)
- **증상**:
  - `https://karteibox.pages.dev/privacy.html` 및 `/privacy` 요청 시 둘 다 `HTTP/2 308` (`location: /privacy`) 응답이 반복되어 브라우저에서 페이지가 열리지 않음 (`app-ads.txt`는 `HTTP 200` 정상).
- **원인**:
  - Cloudflare Pages는 기본적으로 `.html` 확장자를 숨긴 Pretty URL(`/privacy` → `privacy.html`)을 자동 서빙하고 `/privacy.html`을 `/privacy`로 `308` 리디렉션함.
  - 이때 `site/_redirects`에 `/privacy /privacy.html 200` 규칙이 공존하면 내부 리라이트와 자동 Pretty URL 리디렉션이 충돌해 자기 자신을 가리키는 무한 `308` 루프가 발생함.
- **해결**:
  - `site/_redirects` 파일을 제거하여 Cloudflare Pages 내장 Pretty URL만 사용하도록 정리하고, `site/index.html` 및 `site/privacy.html` 내부 링크를 `/privacy`·`/`로 통일 → `/privacy` 정상 `HTTP 200` 복구.

---

*(향후 실기기 테스트 및 스토어 심사 과정에서 발생하는 이슈도 이 문서에 계속 추가합니다.)*
