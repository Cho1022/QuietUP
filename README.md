# QuietUp

익명 알림으로 층간소음 문제를 전달하고 대응 이력을 관리하는 아파트 커뮤니티 서비스

QuietUp은 대면 갈등 없이 층간소음 상황을 알리고, 당사자와 관리 주체가 대응 이력을 확인할 수 있도록 만드는 것을 목표로 합니다. Android는 Firebase 레거시와 비핵심 기능을 제거하고 REST API 연결 전 최소 실행 셸만 유지하며, 서버에는 인증·거주 인증, 공동체 경계 기반 익명 소음 알림·정형 응답·대응 이력과 사건 참여자 제한형 REST 채팅이 구현되어 있습니다.

## 개발 기간

- 초기 Android MVP: 2025.10 ~ 2026.01.31
- 서비스 전면 개편: 2026.08 ~

## Android 범위 축소 상태

운영이 종료된 Firebase 환경에 결합된 기존 MVP와 핵심 흐름 밖의 게시판·광고 기능을 제거했습니다. 현재 Android 앱은 앱 아이콘·시스템 스플래시와 서버 API 연결 준비 화면만 제공하며, 실제 로그인과 핵심 사용자 흐름은 아직 구현하지 않았습니다.

- 제거: Firebase 인증·사용자 프로필·게시판·광고·전역 채팅·소음 CRUD
- 유지: Java·XML 기반 최소 실행 셸과 Debug APK 빌드 기준선
- 불변: `applicationId`, `namespace`, Java 패키지
- 다음 단계: Spring Boot REST API 기반 로그인과 핵심 사용자 흐름 구현

결정 근거와 전후 수치는 [Android 범위 축소 기록](docs/refactoring/android-scope-reduction.md)에서 확인할 수 있습니다.

## 개편 핵심 흐름

1. 입주민이 아파트·동·호 정보를 등록합니다.
2. 소음 발생 위치와 시간대를 선택해 익명 알림을 보냅니다.
3. 대상 세대는 알림을 확인하고 대응 상태를 남깁니다.
4. 반복 발생과 대응 이력은 권한에 따라 입주민 또는 관리 주체에게 제공됩니다.
5. 회원가입·로그인·거주 인증·소음 알림·응답/해결·제한형 익명 채팅을 Android REST API 화면으로 연결합니다.

## 현재 및 목표 아키텍처

> **구현 상태 기준:** Android는 Firebase를 제거한 최소 실행 셸이고, Spring Boot 서버와 로컬 MySQL 실행 기반은 구현되어 있습니다. 아래 AWS 구성은 전환을 위한 **목표 구조**이며 AWS 리소스는 아직 생성하거나 배포하지 않았습니다.

### 현재 구현 구조 — Android 최소 셸과 Spring Boot 서버

```text
Android 앱 (Java · XML)
  └─ REST API 연결 전 최소 실행 셸

Spring Boot 서버 (Java 21)
  ├─ 인증·토큰
  ├─ 아파트·세대·거주 인증
  ├─ 익명 소음 알림·정형 응답·대응 이력
  ├─ 사건 참여자 제한형 익명 채팅
  └─ Spring Data JPA → 로컬 MySQL 8.4
```

연결되어 있던 Firebase 프로젝트 환경은 더 이상 운영되지 않으며 Android 코드와 SDK 의존성에서 제거했습니다.

### 배포 목표 구조 — AWS 기반 서버 분리 (미구현)

<p align="center">
  <strong>Android 앱 (Java · XML)</strong><br>
  <sub>HTTPS REST API</sub><br>
  ↓<br>
  <img src="docs/assets/aws/Arch_Amazon-EC2_48.svg" width="48" alt="Amazon EC2" /><br>
  <strong>Amazon EC2</strong><br>
  <sub>Spring Boot · Spring Security · Spring Data JPA</sub><br>
  ↓<br>
  <img src="docs/assets/aws/Arch_Amazon-RDS_48.svg" width="48" alt="Amazon RDS" /><br>
  <strong>Amazon RDS for MySQL</strong><br>
  <sub>비공개 네트워크의 데이터베이스</sub>
</p>

<p align="center">
  <img src="docs/assets/aws/Arch_Amazon-CloudWatch_48.svg" width="48" alt="Amazon CloudWatch" /><br>
  <strong>Amazon CloudWatch</strong><br>
  <sub>EC2 애플리케이션의 로그·모니터링 (목표)</sub>
</p>

#### 전환 처리 흐름 (텍스트)

```text
Android(Java)
  → HTTPS REST API
  → Spring Boot
  → Spring Data JPA
  → Amazon RDS for MySQL
```

목표 아키텍처의 서버 애플리케이션과 로컬 MySQL 기반은 구현됐지만 AWS 배포는 아직 구현되지 않았습니다. 현재는 서버 인증 API, 거주 인증 도메인, 익명 소음 알림·정형 응답·대응 이력과 제한형 REST 채팅 API까지 구성되어 있으며 Android REST 연동은 아직 구현하지 않았습니다. 다음 원칙을 기준으로 전환합니다.

- Android 앱은 MySQL에 직접 연결하지 않고 HTTPS API만 호출합니다.
- 인증과 권한 검증은 서버에서 수행합니다.
- RDS는 공개 노출을 피하고 비공개 네트워크에서 운영합니다.
- 파일 저장이 필요할 때만 Amazon S3를 도입합니다.
- AWS 자격 증명은 Android 앱과 Git 저장소에 넣지 않습니다.

## 기술 스택

### 현재 Android 기반

- Android
- Java
- XML View
- Gradle 8.13
- Android Gradle Plugin 8.12.3
- AppCompat·Material 3
- AndroidX Core SplashScreen
- Spring Boot REST API 연결 전 최소 실행 셸

### 현재 구현된 서버 기반

- Java 21
- Spring Boot 4.1.0
- Spring Web MVC·Validation·Spring Data JPA·Spring Security
- JWT Access Token·해시 저장형 Refresh Token
- 아파트 단지·동·세대와 거주 인증 모델
- SHA-256 해시 저장형 1회용 거주 인증 코드
- 공동체 경계 기반 익명 소음 알림·정형 응답·대응 이력
- 소음 사건 참여자 제한형 익명 REST 채팅
- MySQL 8.4·Flyway
- Docker Compose
- Actuator Health Check
- MySQL Testcontainers 통합 테스트

### 전환 목표(미구현)

- Android Java
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- MySQL
- Flyway
- Docker
- Amazon EC2
- Amazon RDS
- Amazon CloudWatch
- Amazon S3(필요 시)

## 현재 구현 상태

- Android의 Firebase 레거시와 비핵심 기능을 제거하고 최소 실행 셸만 유지합니다.
- Java 21 기반 Spring Boot 서버 실행 기반을 구성했습니다.
- 로컬 MySQL 8.4 Docker Compose 환경을 구성했습니다.
- `GET /actuator/health`로 서버와 DB 연결 상태를 확인할 수 있습니다.
- 이메일 회원가입·로그인과 BCrypt 비밀번호 저장을 구현했습니다.
- JWT Access Token 인증과 현재 사용자 조회를 구현했습니다.
- Refresh Token 해시 저장·회전과 멱등 로그아웃을 구현했습니다.
- 아파트 단지 검색과 단지별 동 조회를 구현했습니다.
- 아파트 단지·동·세대 기준정보와 한 사용자당 한 개의 인증된 거주 세대 관계를 구현했습니다.
- SHA-256 해시로 저장한 1회용 코드를 사용해 거주를 인증하고, 비관적 잠금과 DB unique 제약으로 동시 사용을 제어합니다.
- 다른 사용자에게 내부 사용자·거주·세대 식별정보와 실제 동·호수를 노출하지 않는 사용자 간 비식별 원칙을 적용합니다.
- 현재 세대의 동·층·라인과 `UP`·`DOWN` 방향으로 대상 세대를 서버가 계산하고, 대상 세대에 인증 거주자가 있을 때만 익명 소음 알림을 생성합니다.
- 발신·수신 이력, 대상 세대의 최초 정형 응답 1건과 발신자의 멱등 해결 처리를 구현했습니다.
- 비관적 잠금과 DB unique 제약으로 같은 알림에 대한 동시 응답을 1건으로 제한합니다.
- `REQUEST_CHAT` 최초 응답자와 알림 발신자만 참여하는 제한형 익명 채팅방, REST 메시지 커서 조회와 멱등 종료를 구현했습니다.
- 같은 대상 세대의 다른 거주자도 채팅에는 접근할 수 없으며 참여자는 역할 라벨로만 표현합니다.
- Testcontainers가 실제 MySQL 8.4에서 인증·거주·익명 소음 알림·제한형 채팅 API와 Flyway 스키마를 검증합니다.
- Android 앱은 아직 Spring Boot REST API에 연결되지 않았습니다.

MVP 거주 인증은 관리 주체가 사전에 발급한 1회용 코드의 해시가 DB에 적재되어 있다고 가정합니다. 행정기관이나 관리사무소 연동 및 코드 발급·관리 기능은 아직 구현하지 않았습니다.

### 아직 구현되지 않은 항목

- WebSocket·SSE 기반 실시간 채팅
- FCM 푸시 알림
- 게시판 REST 이전
- Android REST 연결
- 인증 코드 발급 관리자 기능
- AWS 배포
- AI·IoT

인증 API 계약과 보안 원칙은 [인증 API 문서](docs/api/authentication.md)에서, 거주 인증 정책은 [거주 인증 도메인 문서](docs/domain/residence-verification.md)에서, 알림의 공동체 경계는 [익명 소음 알림 도메인 문서](docs/domain/anonymous-noise-alert.md)에서, 채팅 참여자와 역할 기반 비식별 원칙은 [제한형 익명 채팅 도메인 문서](docs/domain/restricted-anonymous-chat.md)에서 확인할 수 있습니다.

## 로컬 빌드 기준선

### 확인된 환경

- JDK: 21.0.11
- Gradle Wrapper: 8.13
- Android Gradle Plugin: 8.12.3
- compileSdk / targetSdk / minSdk: 34 / 34 / 33
- Android SDK Platform: 34
- Android SDK Build Tools: 35.0.0

로컬 `android/local.properties`에 실제 Android SDK 경로를 설정하고 `android/` 디렉터리에서 실행합니다.

```powershell
cd android
.\gradlew.bat :app:clean :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

기준선 확인 결과:

- Debug APK 생성 성공
- JVM 단위 테스트: 테스트 소스 없음(`NO-SOURCE`)
- lint: 오류 0건, 경고 12건, 미사용 리소스 0건
- Android 기기 또는 에뮬레이터가 없어 설치·초기 실행은 확인하지 못함

## 저장소 구조

```text
QuietUP/
├─ android/             # REST 연동 전 Android Java 최소 실행 셸
├─ server/              # Spring Boot 서버 실행 기반
├─ docs/
├─ docker-compose.yml   # 로컬 MySQL 8.4
├─ .env.example
└─ README.md
```

## 서버 실행 방법

Windows PowerShell 기준입니다.

1. 저장소 루트에서 환경변수 예시를 로컬 파일로 복사합니다.

```powershell
Copy-Item .env.example .env
```

2. `.env`의 DB 비밀번호를 로컬 개발용 값으로 변경하고, `JWT_SECRET_BASE64`에는 Base64로 인코딩한 32바이트 이상의 임의 키를 설정합니다. `.env`는 Git에서 제외됩니다.
3. 로컬 MySQL을 시작합니다.

```powershell
docker compose --env-file .env up -d --wait mysql
```

4. `.env`의 DB 연결값을 현재 PowerShell 프로세스에 주입하고 서버를 실행합니다.

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -match '^(DB_URL|DB_USERNAME|DB_PASSWORD|JWT_SECRET_BASE64|JWT_ACCESS_EXPIRATION_SECONDS|JWT_REFRESH_EXPIRATION_DAYS)=(.*)$') {
        Set-Item "Env:$($matches[1])" $matches[2]
    }
}

cd server
.\gradlew.bat bootRun --args="--spring.profiles.active=local"
```

5. 다른 PowerShell 창에서 Health Check를 확인합니다.

```powershell
Invoke-RestMethod http://localhost:8080/actuator/health
```

정상 응답은 HTTP 200과 `{"status":"UP"}`입니다. 종료 후 MySQL 컨테이너만 내릴 때는 저장소 루트에서 `docker compose --env-file .env down`을 실행합니다. named volume은 삭제하지 않습니다.

## 서버 테스트

Testcontainers 통합 테스트는 로컬 Docker Engine이 실행 중이어야 합니다. 로컬 Compose MySQL은 실행하지 않아도 됩니다.

```powershell
cd server
.\gradlew.bat clean test
.\gradlew.bat bootJar
```

## 전환 로드맵

1. 기존 Android 빌드 기준선과 Git 이력 보존
2. Android와 서버 디렉터리 경계 정의
3. Spring Boot 기본 프로젝트와 로컬 실행 환경 구성
4. MySQL 스키마와 Flyway 마이그레이션 설계
5. 서버 인증·인가와 사용자 도메인 구현
6. 아파트·세대 등록 및 권한 모델 구현
7. 익명 소음 알림·대응 이력과 사건 참여자 제한형 채팅 API 구현
8. Firebase 의존성과 비핵심 Android 레거시 제거 및 회귀 검증
9. Android 핵심 사용자 흐름을 REST API 호출로 구현
10. EC2·RDS·CloudWatch 기반 배포 및 운영 설정

## 보안 고려사항

- `local.properties`, 키스토어, 환경 변수 파일, AWS 자격 증명은 Git에서 제외합니다.
- Android 앱에 데이터베이스 비밀번호나 AWS 액세스 키를 포함하지 않습니다.
- 서버 비밀값은 배포 환경의 비밀 관리 수단으로 주입합니다.
- 인증·권한·입력 검증은 서버 경계에서 적용합니다.
- 개인정보와 대응 이력의 조회 범위를 최소 권한 원칙으로 제한합니다.

## Firebase 제거 결과

운영이 종료된 Firebase 환경은 이관 대상으로 사용하지 않습니다. Android의 Firebase Authentication·Realtime Database·Storage·Analytics·Firestore 코드와 SDK, Google Services 플러그인 및 로컬 `google-services.json`을 제거했습니다. 앞으로 Android는 Spring Boot REST API만 호출합니다.

자세한 배경은 [프로젝트 이력](docs/project-history.md), 제거 범위와 검증 결과는 [Android 범위 축소 기록](docs/refactoring/android-scope-reduction.md)에서 확인할 수 있습니다.
