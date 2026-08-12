# Android 범위 축소 기록

## 문서 목적

이 문서는 운영이 종료된 Firebase 환경에 결합된 Android MVP와 핵심 사용자 흐름 밖의 기능을 제거한 이유, 실제 제거 범위, 전후 정량 지표와 검증 결과를 기록합니다.

기준 커밋은 PR #8 병합 직후의 `main`인 `d59e7320f432bdc3d59668e8e286ef1304cc4655`입니다.

## 문제

기존 Android 앱은 Firebase Authentication과 Realtime Database에 직접 연결되어 있었습니다. 게시판·광고·전체 사용자 채팅·소음 기록 CRUD는 앞으로 유지할 핵심 사용자 흐름과도 일치하지 않았습니다. Firebase 프로젝트 환경은 더 이상 운영되지 않으므로 기존 코드를 보존하거나 Firebase 호출을 감싸는 방식은 실행 가능한 전환 경로가 아니었습니다.

## 결정

- Firebase 코드·SDK·Google Services 플러그인을 전부 제거합니다.
- 게시판·광고·전체 사용자 채팅·기존 소음 CRUD를 제거합니다.
- 의미 없는 샘플 단위 테스트와 빌드되지 않던 샘플 계측 테스트를 제거합니다.
- Android는 REST API 연결 전임을 표시하는 최소 실행 셸만 유지합니다.
- `applicationId`, `namespace`, Java 패키지는 변경하지 않습니다.
- 표시명 오타 `Quietp`만 `QuietUp`으로 수정합니다.
- 이번 변경에서는 Retrofit이나 REST API 호출을 구현하지 않습니다.

## 제거 범위

### 게시판·광고

- 게시판 홈·목록·작성·조회·수정 화면
- 게시글 모델과 Firebase 저장소
- 게시판 메뉴·행 레이아웃·아이콘
- 광고 화면과 게시판 데이터를 표시하던 홈 대시보드

### Firebase 채팅·소음 CRUD

- 전체 사용자 범위 채팅방·메시지 화면과 저장소
- 기존 소음 기록 작성·조회 화면과 저장소
- 관련 모델·행 레이아웃·하단 내비게이션

### Firebase 인증·사용자 프로필

- Firebase 이메일 회원가입·로그인
- Firebase 사용자 추가 정보 저장
- Firebase Authentication·Realtime Database·Storage·Analytics·Firestore 의존성
- Google Services 플러그인과 로컬 `google-services.json`
- Glide와 annotation processor

### 미사용 항목

- 사용되지 않는 스플래시 레이아웃·실험 이미지·버튼 배경
- 사용되지 않는 이전 런처 리소스와 FileProvider 설정
- 기본 예제 단위 테스트와 의존성 없는 계측 테스트

## 유지 범위

- Java·XML 기반 Android 앱 모듈과 Gradle Wrapper
- `com.example.quietp` applicationId·namespace·패키지
- AppCompat·Material 3·AndroidX Core SplashScreen
- `ic_quietup` 앱 아이콘
- 서버 API 연결 전임을 알리는 단일 실행 화면
- 기존 Spring Boot·MySQL 서버 전체

현재 실행 화면은 기능 구현을 가장하지 않습니다. 회원가입·로그인·거주 인증·소음 알림·이력·응답/해결·제한형 익명 채팅의 Android REST 연동은 아직 구현되지 않았습니다.

## 측정 방법

- Java 파일과 LOC: `android/app/src/main/java`의 `.java`만 집계한 물리 줄 수
- 레이아웃: `android/app/src/main/res/layout*`의 XML 파일 수
- 리소스: `android/app/src/main/res` 아래의 전체 파일 수
- Fragment: Java 소스의 `extends Fragment` 또는 `extends DialogFragment`
- Repository: 파일명이 `*Repository.java`인 Java 파일
- Gradle 의존성: `android/app/build.gradle`의 직접 의존성 선언 수
- Firebase 의존성: 직접 의존성 선언 중 Firebase 항목 수
- 디렉터리 크기: 전체 `android/` 크기와 `build/`, `.gradle/`, `.idea/`를 제외한 크기를 함께 기록
- Lint: `lint-results-debug.xml`의 이슈 ID와 심각도 집계

전체 디렉터리 크기는 로컬 빌드 산출물과 캐시의 영향을 받습니다. 소스 범위 비교에는 생성 디렉터리를 제외한 크기가 더 안정적인 지표입니다.

## 전후 지표

| 항목 | 변경 전 | 변경 후 | 차이 |
|---|---:|---:|---:|
| Java 파일 | 29개 | 1개 | -28개 |
| Java 물리 LOC | 2,702 | 12 | -2,690 (-99.56%) |
| Fragment | 15개 | 0개 | -15개 |
| Repository | 4개 | 0개 | -4개 |
| 레이아웃 XML | 23개 | 1개 | -22개 (-95.65%) |
| 전체 리소스 파일 | 66개 | 10개 | -56개 (-84.85%) |
| Firebase 직접 의존성 | 6개 | 0개 | -6개 |
| 전체 직접 Gradle 의존성 | 14개 | 3개 | -11개 (-78.57%) |
| Debug APK | 31,474,703 bytes | 13,547,906 bytes | -17,926,797 bytes (-56.96%) |
| 전체 `android/` 크기 | 94,596,715 bytes | 46,669,387 bytes | -47,927,328 bytes (-50.66%) |
| 생성 디렉터리 제외 크기 | 2,078,125 bytes | 283,830 bytes | -1,794,295 bytes (-86.34%) |
| Lint `UnusedResources` | 14건 | 0건 | -14건 |
| Lint 전체 경고 | 185건 | 12건 | -173건 |
| JVM 단위 테스트 | 예제 1건 | 0건 (`NO-SOURCE`) | 예제 테스트 제거 |

## 검증 방법과 결과

Android에서 다음 명령을 실행했습니다.

```powershell
cd android
.\gradlew.bat clean :app:assembleDebug :app:testDebugUnitTest :app:lintDebug --stacktrace
.\gradlew.bat :app:dependencies --configuration debugRuntimeClasspath
```

결과:

- `:app:assembleDebug`: 성공
- `:app:testDebugUnitTest`: `NO-SOURCE`로 정상 종료
- `:app:lintDebug`: 성공, Error 0건, `UnusedResources` 0건
- Android 소스·Gradle Firebase 참조: 0건
- Debug 런타임 Firebase 의존성: 0건
- `android/app/google-services.json`: 없음
- Debug APK: `android/app/build/outputs/apk/debug/app-debug.apk`

서버에서 다음 명령을 실행했습니다.

```powershell
cd server
.\gradlew.bat test bootJar --stacktrace
```

결과:

- 서버 테스트 53건 성공, 실패·오류·건너뜀 0건
- `bootJar` 성공
- 서버 추적 파일 변경 0개

## 다음 Android 사용자 흐름

다음 PR에서는 현재 최소 실행 셸 위에 아래 흐름을 Spring Boot REST API로 연결합니다.

```text
회원가입·로그인
  → 거주 인증
  → 소음 알림 전송
  → 수신·발신 이력
  → 정형 응답·해결
  → 사건 참여자 제한형 익명 채팅
  → 로그아웃
```

게시판·광고·전체 사용자 채팅과 기존 Firebase 소음 CRUD는 다시 추가하지 않습니다.

## 주의사항

- 현재 Android는 기능 완성본이 아니라 REST 연동을 위한 빌드 가능한 최소 기준선입니다.
- 테스트가 0건인 것은 샘플 테스트 제거에 따른 의도된 상태입니다. REST 클라이언트 구현과 함께 의미 있는 테스트를 추가해야 합니다.
- SDK XML 버전 불일치와 Java 8 source/target 폐기 예정 경고는 빌드를 막지 않으며 이번 범위에서 Gradle 설정을 확장하지 않았습니다.
