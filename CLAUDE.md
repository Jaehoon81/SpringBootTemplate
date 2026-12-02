# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

SpringBootTemplate (`kr.co.jaehoon.springboottemplate`) — **JWT 인증 + 3단계 계정 승인(SYSTEM → ADMIN → USER) + 웹/모바일 동시 지원** Spring Boot 웹앱 **템플릿(데모 소스)**. 샘플 도메인으로 "참가자 등록 → 음성녹음 3회 업로드 → 관리자 등급(GOLD/SILVER/BRONZE/NONE) 부여"가 구현되어 있다. 웹(JSP)은 ADMIN/SYSTEM의 승인·통계·마이 페이지, 모바일 앱(REST)은 USER의 참가자 등록·녹음 업로드 용도. 운영 도메인 `www.jaehoon.link`.

> **알려진 보안·품질 문제는 수정하지 않고 문서로만 관리한다**(데모 소스, 2026-12-02 결정). 목록은 [`docs/analysis/project-analysis-2026-12-02.md`](docs/analysis/project-analysis-2026-12-02.md) 8장. 사용자가 요청하기 전에는 수정을 먼저 제안·진행하지 말 것.

## 빌드 / 실행 / 검증 명령

```bash
./gradlew compileJava compileTestJava   # 컴파일 검증 (환경변수 불필요)
./gradlew bootWar                        # build/libs/springboot-template.war (jar 빌드는 비활성)
./gradlew test                           # 환경변수 필요 (아래)
./gradlew cleanTest test                 # 강제 재실행 (입력이 같으면 test가 UP-TO-DATE로 건너뜀)
./gradlew test --tests "kr.co.jaehoon.springboottemplate.SpringBootTemplateApplicationTests"   # 단일 테스트
./gradlew bootRun                        # 환경변수 필요, 기본 프로파일 local → http://localhost:8181
```

- Java 21 toolchain, Gradle 8.14 (wrapper). 기본 프로파일은 `local`(`application.yml`) → 포트 **8181**, 운영(`prod`)은 8080.
- **`.env`는 Spring/Gradle이 직접 읽지 않는다** (IntelliJ 실행 구성이 `envFilePaths`로 주입).
  - CLI의 `test`·`bootRun`은 환경변수가 없으면 `Could not resolve placeholder 'JWT_SECRET'`로 컨텍스트 로딩부터 실패한다.
  - `.env`가 **CRLF + 값 뒤 인라인 주석(`  # ...`)** 형식이라 `source .env`는 값이 오염된다. 같은 셸에서 아래로 주입한 뒤 실행할 것:
  ```bash
  set -a; eval "$(sed -e 's/\r$//' -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' -e 's/[[:space:]][[:space:]]*#.*$//' -e "s/=\(.*\)$/='\1'/" .env)"; set +a
  ```
- 테스트는 `contextLoads` 1개뿐. 동작 검증은 실제 실행(로그인 → 사용자 관리 승인 → 데이터 통계 필터·엑셀·녹음 재생 → 마이 페이지)과 Swagger(`/swagger-ui.html`)로 한다.
- 로컬 DB: MySQL `localhost:3306/springboottemplate`. 스키마·초기 데이터(roles 3건 + `system` 계정, 비밀번호는 BCrypt 해시)는 [`docs/db/ddl.sql`](docs/db/ddl.sql). FULLTEXT `WITH PARSER ngram` 인덱스를 쓰므로 MySQL이어야 한다.

## 환경변수 (`.env`, git 미추적)

`MAIL_USERNAME`, `MAIL_PASSWORD`(Gmail 앱 비밀번호), `DATABASE_URL`(`jdbc:log4jdbc:mysql://...` — log4jdbc 드라이버 경유), `DB_USERNAME`, `DB_PASSWORD`, `FILE_UPLOAD_DIR`(절대 경로), `FILE_LOG_DIR`, `JWT_SECRET`(**Base64** 인코딩된 HS256 키). 운영은 `docker-compose.yml`이 같은 이름으로 주입. `.env`에는 운영 값이 주석으로 남아 있으므로 **내용을 출력하지 말 것**(키 이름만 다룰 것).

## 아키텍처 (큰 그림)

**계층**: `controller` → `service/*CrudService`(업무 로직·권한 범위 판정) → `service/*Service` 인터페이스 → `service/impl`(`@Transactional`) → **조회는 `repository/dao/*DAO`(`@Mapper` 인터페이스 ↔ `mappers/*DaoMapper.xml`)**, **변경은 `repository/*Repository`(`SqlSessionTemplate`로 `"User.saveUser"` 같은 네임스페이스 문자열 호출 ↔ `mappers/*RepoMapper.xml`)**. Repository 쪽 statement ID는 문자열이라 컴파일 타임 검증이 없다.

> **전체 패키지 트리 + 심화 구현 노트(요청 판별·응답 형식, JWT·블랙리스트, URL 권한 규칙 순서, 승인 흐름, 참가자·녹음 도메인 규칙, 매퍼 구성, DB 스키마, 화면 로딩 구조, 설정·로깅, 빌드·배포, 데드 코드)는 [`docs/analysis/architecture-internals.md`](docs/analysis/architecture-internals.md) 참조.**

### 두 클라이언트 채널 (웹 / 모바일)
- **웹**: `POST /api/auth/web-login` → JWT를 **HttpOnly·Secure 쿠키 `jwtToken`**(1시간)으로 발급. 브라우저가 자동 전송.
- **모바일**: `POST /api/auth/mobile-login`(USER만) → 응답 본문으로 JWT(1일) → `Authorization: Bearer`. `users.active_session_jti`로 **단일 기기 로그인** 강제.
- `JwtRequestFilter`는 헤더 → 쿠키 순으로 토큰을 찾고, 로그아웃된 토큰은 DB `blacklisted_tokens`로 차단(매일 0시 `BlacklistCleanupScheduler`가 정리).
- **응답 형식 판별 규칙이 4곳에 복제되어 있다**: `JwtRequestFilter`, `CustomAuthenticationEntryPoint`(401), `CustomAccessDeniedHandler`(403), `GlobalExceptionHandler`.
  - `/api/` 경로·`Accept: application/json`·`X-Requested-With: XMLHttpRequest` 중 하나면 JSON으로 응답.
  - 그중 **XHR(웹)은 단순 Map**, **명시적 JSON Accept(모바일)는 `BasicResponse` 래퍼**. 일반 페이지 요청은 `/` 리다이렉트 또는 `/error` 포워드.
  - 규칙을 바꾸면 4곳을 함께 맞출 것.

### 권한·데이터 범위
- 가입: ADMIN은 SYSTEM 승인, USER는 가입 시 고른 담당 ADMIN의 승인 필요(`approval_requests`). 미승인·탈퇴(`is_deleted`) 계정은 `UserDetailsServiceImpl`에서 로그인 거부.
- 조회 범위: **USER = 자기 참가자, ADMIN = 담당 USER의 참가자, SYSTEM = 전체**. `ParticipantCrudService`의 역할 분기와 `participantDaoMapper.xml`의 `rolename` 조건 양쪽에서 걸러진다.

### 화면 (JSP, SPA 방식)
- 실제 페이지는 `login.jsp`(`/`)와 `dashboard.jsp`(`/dashboard`) 2개. 메뉴 클릭 시 `dashboard.js`의 `loadContent()`가 `/contents/{name}` HTML 조각을 AJAX로 끼워 넣고 화면별 초기화 함수(`loadPendingAdmins`/`loadPendingUsers`/`initDataStatistics`/`initProfileEdit`)를 호출.
- 새 화면 추가 = `WEB-INF/views/contents/*_content.jsp` + `HomeController.getContent()`의 `switch` case + `SecurityConfig` 규칙 + `_sidebar.jsp` 메뉴(`data-content-url`) + `dashboard.js` 초기화 분기 + `dashboard.jsp`의 JS/CSS 로드.
- 정적 리소스는 **`src/main/webapp/static/`**(URL `/static/**`)이 실사용. `src/main/resources/static/`·`templates/`는 구버전 잔재(미사용).

## 프로젝트 특이점 / 함정

- **SecurityConfig는 먼저 매칭되는 규칙이 이긴다**: `/contents/**` `authenticated()`가 역할별 `/contents/*-approval` 규칙보다 앞에 있어 후자는 사실상 무효. 규칙 추가 시 구체적 경로를 일반 경로보다 위에 둘 것. 데이터 API(`/api/system/**`, `/api/admin/**`)는 `@PreAuthorize`로도 이중 보호.
- **CSRF 비활성 + 쿠키 인증**(`SecurityConfig.java:59`). 주석은 "JWT라 불필요"지만 웹은 쿠키 기반이다.
- **JS의 토큰 헤더는 의미 없음**: `dashboard.js`의 `getJwtTokenFromCookie()`는 `jwt` 쿠키를 찾지만 실제 쿠키는 `jwtToken`이고 HttpOnly라 읽을 수 없다. 서버가 쿠키를 직접 읽어서 동작한다. JS에서 토큰을 읽도록 "수정"하지 말 것.
- **참가자 검색 WHERE 절이 3벌 복제**: `participantDaoMapper.xml`의 목록(`findPaginatedParticipantList`)·엑셀(`findAllFilteredParticipants`)·건수(`countParticipants`). 필터 변경 시 3곳 모두 수정.
- **회원가입은 트랜잭션이 아니다**: `AuthRestController.registerUser`가 여러 서비스 호출을 조합하고 실패 시 `deleteUser`로 수동 롤백.
- **`PUT /api/user/profile`은 `@Validated({PasswordChangeGroup.class})`**: `PasswordChangeGroup`이 `Default`를 상속하지 않아 이름·이메일·현재 비밀번호 제약은 서버에서 검사되지 않는다(클라이언트 검증만). 검증 그룹을 다룰 때 주의.
- **파일 저장 규칙**:
  - 녹음 업로드는 **Base64 JSON**(`RecordRequest`), 순서 1→2→3 강제, 같은 순서는 덮어쓰기(기존 파일 삭제 후 DB 갱신).
  - 녹음 파일은 `FILE_UPLOAD_DIR/audios/yyyy/MM/dd/{uuid}.{ext}`, DB `records.file_path`에는 **절대 경로** 저장.
  - 프로필 사진은 `FILE_UPLOAD_DIR/profiles/{username}/` 저장, DB에는 `/api/user/profile-picture/...` **URL 경로** 저장.
- **JJWT 0.11.5 구 API**(`parserBuilder`, `io.jsonwebtoken.SignatureException`) — 컴파일 시 deprecation Note 1건은 정상.
- **로깅**: `logback-spring.xml`의 `jdbc.sqltiming` DEBUG가 프로파일 밖에 있어 prod에서도 바인딩된 SQL이 남는다. local은 root DEBUG라 로그가 많다.
- **데드 코드**(수정 대상으로 착각 금지): `member` 기능(`member_table` 없음), `contents/old/*.jsp`와 `/secure-page`·`/system-page`·`/admin-page`, `JwtBlacklistService`의 메모리 블랙리스트, `static/libs/daterangepicker/`의 미참조 파일.

## 릴리스 · 버전

- 릴리스 이력은 [`docs/releasenote`](docs/releasenote)(0.001.000 ~ 1.000.000). 릴리스 시 `application.yml`·`application-local.yml`의 `springboot-template.release.version`을 함께 갱신(releasenote 머리말 규칙).
- `app.version`(1.0.0)은 별개 값으로, 모바일용 `GET /api/app-info/version`이 반환한다.

## 배포

Jenkins → Docker 이미지(`bootWar -x test`) → EC2에서 `docker compose up -d --no-deps web`(prod 프로파일). 앞단은 Nginx(SSL), DB는 AWS RDS(compose에 MySQL 없음). 상세는 [`architecture-internals.md`](docs/analysis/architecture-internals.md) 11장.

## 깃 / 커밋 관례

- 원격 `https://github.com/Jaehoon81/SpringBootTemplate.git`, 브랜치 `master`. GitHub 표시 이름은 Jaehoon81.
- **커밋 작성자는 기존 이력과 같은 `jungjh0519`** — 이 저장소의 로컬 설정(`.git/config`의 `user.name`/`user.email`)으로 지정되어 PC 전역 설정보다 우선한다. 새로 클론한 곳에서는 `git config --local`로 다시 지정.
- 커밋 메시지(이력에서 관찰): 타입 프리픽스 + 한국어 설명(`Fix: ...`, `Build, Ci: ...`).

## 관련 문서

- [`docs/analysis/architecture-internals.md`](docs/analysis/architecture-internals.md) — 내부 구현 심화 노트(전체 패키지 트리·요청 판별/응답 형식·인증·URL 권한·승인 흐름·도메인 규칙·매퍼·DB·화면 구조·설정/로깅·빌드/배포·테스트·데드 코드).
- [`docs/analysis/project-analysis-2026-12-02.md`](docs/analysis/project-analysis-2026-12-02.md) — 프로젝트 분석 보고서(기능·API 목록·알려진 문제점 32건과 위치·깃 정보). 2026-12-02 시점 스냅샷.
- [`docs/db/ddl.sql`](docs/db/ddl.sql) — DB 스키마·초기 데이터.
- [`docs/releasenote`](docs/releasenote) — 릴리스 이력.
