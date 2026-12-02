# SpringBootTemplate 프로젝트 분석 보고서

| 항목 | 내용 |
|---|---|
| 작성일 | 2026-12-02 |
| 분석 기준 | `master` 브랜치, 커밋 `daf8d61` |
| 문서 성격 | 데모(템플릿) 소스의 현황 기록. **소스는 수정하지 않았으며**, 발견한 문제점은 템플릿을 실서비스 기반으로 재사용할 때 참고하기 위해 기록함 |
| 분석 범위 | Java 소스 70개, MyBatis 매퍼 10개, JSP/JS/CSS, 설정 파일, Docker·Jenkins·Nginx 구성 |

> 이 문서에는 보안 취약점의 위치와 원리가 포함되어 있습니다. 저장소 소유자가 검토한 뒤 공개 저장소에 올려도 된다고 확인했습니다(2026-12-02).

---

## 0. 저장소·깃 정보

| 항목 | 내용 |
|---|---|
| 원격 저장소 | https://github.com/Jaehoon81/SpringBootTemplate.git |
| 기본 브랜치 | `master` (원격 `origin/master`) |
| 커밋/푸시 계정 | GitHub **Jaehoon81** 계정 (GitHub에 표시되는 이름) |
| 커밋 작성자 | `jungjh0519` — 기존 커밋 5개의 작성자·커미터와 동일 |
| 작성자 설정 방식 | 이 프로젝트의 로컬 설정(`.git/config`)에 `user.name`=`jungjh0519`, `user.email`=기존 커밋과 같은 이메일을 지정함(2026-12-02). PC 전역 설정(`~/.gitconfig`, 이름 `jaehoon`)보다 우선 적용됨. 다른 PC에서 클론하면 `git config --local`로 같은 값을 다시 지정해야 함 |
| 릴리스 이력 | `docs/releasenote` (0.001.000 ~ 1.000.000) |

**최근 커밋**

| 커밋 | 날짜 | 메시지 |
|---|---|---|
| `daf8d61` | 2025-11-15 | Build, Ci: AWS EC2, Ubuntu 환경에 배포를 위한 준비 작업2 |
| `ca74a3d` | 2025-11-15 | Build, Ci: AWS EC2, Ubuntu 환경에 배포를 위한 준비 작업 |
| `18a935c` | 2025-11-14 | Fix: 로그 및 업로드 파일이 커밋/푸시되지 않도록 .gitignore 수정 |
| `8ebd982` | 2025-11-14 | SpringBootTemplate 개발완료 |
| `1db990e` | 2025-11-14 | add .gitignore |

**추적 상태 주의**: `.gitignore`에 `logs/`, `uploads/`가 들어 있지만, 그 전에 커밋된 파일 5개(로그 1개, 녹음 mp4 3개, 프로필 jpg 1개)는 계속 추적되고 있습니다. `.env`는 추적되지 않으며 커밋 이력에도 없습니다.

---

## 1. 어떤 애플리케이션인가

**JWT 인증, 3단계 계정 승인, 웹·모바일 동시 지원을 갖춘 Spring Boot 웹 애플리케이션 템플릿**입니다. 운영 도메인은 `www.jaehoon.link`입니다.

템플릿 위에 샘플 업무 도메인이 하나 구현되어 있습니다: **"참가자 등록 → 음성녹음 3회 업로드 → 관리자가 등급 매기기"**. README의 릴리스 1.000.000 설명은 "더미 데이터 통계 및 페이징 리스트, 검색 기능 구현"입니다.

- **모바일 앱(USER)**: 참가자를 등록하고 음성녹음을 업로드합니다.
- **웹 브라우저(ADMIN/SYSTEM)**: 계정을 승인하고, 데이터 통계를 조회하고, 녹음을 재생하고, 등급을 변경하고, 엑셀로 내려받습니다.

## 2. 기술 스택

| 구분 | 내용 |
|---|---|
| 언어·런타임 | Java 21 (Gradle toolchain), Gradle 8.14 |
| 프레임워크 | Spring Boot 3.3.12 (Web, Security, Validation, Mail, DevTools) |
| 인증 | Spring Security + JJWT 0.11.5 (HS256), BCrypt |
| 데이터 | MyBatis 3.0.4 (mybatis-spring-boot-starter), MySQL (mysql-connector-j), log4jdbc-log4j2 1.16 |
| 화면 | JSP + JSTL (tomcat-embed-jasper), jQuery 3.7.1 (CDN, SRI), Font Awesome 6.7.2 (CDN), daterangepicker 3.1 + moment 2.24.0 (로컬) |
| 부가 기능 | SpringDoc OpenAPI 2.3.0 (Swagger UI), Apache POI 5.4.0 (엑셀), OpenCSV 5.10, Gmail SMTP |
| 빌드 산출물 | 실행형 WAR (`springboot-template.war`, 내장 Tomcat 포함, jar 빌드 비활성) |
| 배포 | Docker (amazoncorretto:21 멀티스테이지) → Jenkins → AWS EC2, Nginx 1.29.3 (SSL), DB는 AWS RDS (MySQL) |

## 3. 사용자·권한 모델

```
SYSTEM (docs/db/ddl.sql로 1명 생성: username 'system')
  └─ ADMIN 가입 신청 승인     ← ADMIN은 스스로 가입하고 SYSTEM 승인을 기다림
       └─ USER 가입 신청 승인 ← USER는 가입할 때 담당 ADMIN을 고르고, 그 ADMIN의 승인을 기다림
```

| 역할 | 로그인 채널 | 데이터 접근 범위 | 주요 권한 |
|---|---|---|---|
| SYSTEM | 웹 | 전체 참가자 | ADMIN 가입 승인, 등급 변경 |
| ADMIN | 웹 | 자신이 담당하는 USER의 참가자 | USER 가입 승인, 등급 변경 |
| USER | 모바일 (웹도 가능 — 차단 코드가 주석 처리됨) | 자기 참가자 | 참가자 등록, 녹음 업로드, 회원 탈퇴 |

- 데이터 범위는 서비스 계층(`ParticipantCrudService`)과 SQL(`participantDaoMapper.xml:121-125`) 양쪽에서 걸러집니다.
- 가입 승인 여부와 탈퇴 여부는 로그인할 때 `UserDetailsServiceImpl.loadUserByUsername`이 검사합니다. 미승인 계정은 담당자 이름이 들어간 안내 메시지와 함께 거부됩니다.
- 권한은 `CustomUserDetails.getAuthorities()`가 `ROLE_{rolename}` 하나로 만듭니다.

## 4. 인증·세션 흐름

| 구분 | 웹 | 모바일 |
|---|---|---|
| 로그인 API | `POST /api/auth/web-login` | `POST /api/auth/mobile-login` (USER만 허용, 그 외 403) |
| 토큰 전달 | HttpOnly·Secure 쿠키 `jwtToken` (`AuthRestController.java:262-267`) | 응답 본문 → 이후 `Authorization: Bearer` 헤더 |
| 유효시간 | 1시간 (`jwt.expiration.web`) | 1일 (`jwt.expiration.mobile`) |
| 중복 로그인 방지 | 없음 | `users.active_session_jti`에 최신 토큰 ID를 저장하고, 불일치하면 401 (`JwtRequestFilter.java:176-191`) |
| 로그아웃 | `POST /api/auth/web-logout`: 토큰을 블랙리스트에 넣고 쿠키 삭제 | `POST /api/auth/mobile-logout`: 블랙리스트 + JTI 초기화 |

**`JwtRequestFilter` 처리 순서** (`security/JwtRequestFilter.java`)

1. `Authorization: Bearer` 헤더 → 없으면 `jwtToken` 쿠키에서 토큰을 꺼냅니다 (80-99행).
2. 블랙리스트에 있으면 401 (103-117행).
3. 파싱 예외(만료, 서명 오류, 형식 오류)는 각각 다른 메시지로 401 (121-151행).
4. 모바일(헤더) 토큰이면 JTI를 대조합니다 (176-191행).
5. 사용자 이름과 만료 시각을 검증한 뒤 `SecurityContext`에 인증 정보를 설정합니다 (194-199행).

401 응답 형식은 요청 성격에 따라 달라집니다 (62-73행, 215-256행).
- `/api/` 경로, `Accept: application/json`, AJAX 요청이면 JSON으로 응답합니다. 모바일은 `BasicResponse` 래퍼, 웹 AJAX는 단순 Map입니다.
- 일반 페이지 요청이면 `/error`로 포워드합니다.

**토큰 블랙리스트**: DB 테이블 `blacklisted_tokens`에 저장합니다. `BlacklistCleanupScheduler`가 매일 0시(`cron 0 0 0 * * *`)에 만료된 토큰을 삭제합니다. `@EnableScheduling`은 `SpringBootTemplateApplication`에 있습니다.

## 5. 기능 목록

### 5.1 웹 화면

| 화면 | 진입 | 기능 |
|---|---|---|
| 로그인 (`login.jsp`) | `/` | 로그인, Enter 키 로그인, CapsLock 경고, 아이디 기억하기(쿠키 `savedUsername` 30일), 회원가입 모달(클라이언트 검증, USER면 담당 관리자 선택 필수), 아이디/비밀번호 찾기 모달 |
| 대시보드 (`dashboard.jsp`) | `/dashboard` | 헤더·사이드바·푸터 레이아웃, 메뉴 클릭 시 `/contents/{name}` HTML 조각을 AJAX로 불러오는 SPA 방식, 마지막으로 연 메뉴를 localStorage에 기억, 사이드바 프로필 사진 업로드 |
| 사용자 관리 | `/contents/system-approval` (SYSTEM), `/contents/admin-approval` (ADMIN) | 승인 대기 목록, 요청 메시지 30자 말줄임과 클릭 시 전문 팝업, 승인 버튼 (거부 기능 없음) |
| 데이터 통계 | `/contents/statistics` | 등급 필터(전체/GOLD/SILVER/BRONZE/NONE), 기간 필터(첫 녹음일 기준), 검색(이름·담당관리자 FULLTEXT, 성별 LIKE), 서버 페이징(페이지당 5건), 행 안에서 등급 변경, 녹음 3트랙 재생 모달, 엑셀 다운로드, 공지 화면 전환(pushState) |
| 마이 페이지 | `/contents/profile` | 정보 조회·수정(현재 비밀번호 필수), 비밀번호 변경(확인 입력), 회원 탈퇴(USER만, '탈퇴' 직접 입력) |

### 5.2 API 목록

| 영역 | 메서드·경로 | 접근 | 설명 |
|---|---|---|---|
| 인증 | `POST /api/auth/register` | 공개 | 회원가입 (USER/ADMIN), 승인 요청 생성 |
| | `GET /api/auth/admins` | 공개 | 승인된 ADMIN 이름 목록 (가입 화면용) |
| | `POST /api/auth/find-account` | 공개 | 이름+이메일로 계정 조회 → 임시 비밀번호로 재설정 → 메일 발송 |
| | `POST /api/auth/web-login` / `web-logout` | 공개 | 웹 로그인/로그아웃 |
| | `POST /api/auth/mobile-login` / `mobile-logout` | 공개 | 모바일 로그인/로그아웃 |
| | `GET /api/auth/check-token` | 인증 | 모바일 세션 유효성 확인 |
| 사용자 | `GET`/`PUT /api/user/profile` | 인증 | 프로필 조회/수정 |
| | `POST /api/user/profile-picture` | 인증 | 프로필 사진 업로드 (multipart) |
| | `GET /api/user/profile-picture/{username}/{filename}` | 공개 | 프로필 사진 조회 |
| | `POST /api/user/deactivate` | 인증 | 회원 탈퇴 (`is_deleted=1`, 소프트 삭제) |
| 관리자 | `GET /api/admin/pending-users`, `POST /api/admin/approve-user` | ADMIN | 담당 USER 승인 |
| 시스템 | `GET /api/system/pending-admins`, `POST /api/system/approve-admin` | SYSTEM | ADMIN 승인 |
| 참가자 | `POST /api/participants/register` | 인증 | 참가자 등록 (모바일) |
| | `GET /api/participants/paginated-list` | 인증 | 필터·검색·페이징 목록 |
| | `GET /api/participants/export-excel` | 인증 | 필터 결과 전체를 엑셀로 |
| | `GET /api/participants/{id}/record-details` | 인증 | 참가자 정보 + 녹음 목록 |
| | `PUT /api/participants/grade` | 인증 (USER 불가) | 등급 변경 |
| 녹음 | `POST /api/records/upload` | 인증 (참가자 소유자만) | Base64 JSON 업로드, 1→2→3 순서 강제, 같은 순서는 덮어씀 |
| | `GET /api/records/play/{recordId}` | **공개** | 녹음 스트리밍 (`inline`) |
| 앱 정보 | `GET /api/app-info/version` | 인증 | 앱 버전 조회 (모바일) |
| 문서 | `/swagger-ui.html`, `/v3/api-docs/**` | 공개 | Swagger UI / OpenAPI 문서 |
| 테스트·미사용 | `/trigger-error-page`, `/api/auth/test-error`, `/api/auth/admin-only`, `/secure-page`, `/system-page`, `/admin-page`, `/member/**` | — | 에러 테스트용 또는 미사용 (9장 참고) |

## 6. 소스 구성 (설계 특징)

> 전체 패키지 트리·DB 스키마·프런트엔드 구조·설정 파일은 [`architecture-internals.md`](architecture-internals.md) 1·8·9·10장에 상세히 있습니다. 여기서는 설계상의 특징만 적습니다.

- **조회와 변경을 나눈 데이터 접근 구조(CQRS 비슷함)**: 조회는 `@Mapper` 인터페이스(DAO ↔ `*DaoMapper.xml`), 변경은 `SqlSessionTemplate`으로 네임스페이스 문자열(`"User.saveUser"` 등)을 호출하는 Repository(↔ `*RepoMapper.xml`)가 담당합니다. 후자는 컴파일 타임 검증이 없습니다.
- **계층**: `controller` → `*CrudService`(업무 로직·권한 범위 판정) → `*Service` → `impl`(`@Transactional`). 트랜잭션 경계는 주로 `service/impl` 메서드 단위이고, 여러 메서드를 묶는 흐름(회원가입)은 컨트롤러에서 조합합니다(단일 트랜잭션 아님).
- **응답 형식이 둘로 나뉩니다**: 웹은 문자열·Map, 모바일은 `BasicResponse.success/failure` 래퍼. 판별 로직이 4곳에 복제돼 있습니다(internals 2장).
- **SQL은 모두 `#{}` 바인딩**(`${}` 없음)이라 인젝션 표면은 작습니다. log4jdbc로 SQL을 로그에 남깁니다.
- **화면은 SPA 비슷**: `login.jsp`·`dashboard.jsp` 2개와 `/contents/{name}`이 돌려주는 조각 JSP. 정적 리소스는 `webapp/static/`이 실사용(`resources/static`·`templates`는 미사용).

## 7. 배포·인프라 (요약)

> 상세는 [`architecture-internals.md`](architecture-internals.md) 11장.

Jenkins가 Docker 이미지(`bootWar -x test`)를 빌드해 `docker save`→scp→EC2에서 `docker load`→`docker compose up -d --no-deps web`(prod 프로파일)로 배포합니다. EC2에는 Nginx(80→443, `www.jaehoon.link`→`web:8080`, `jenkins.jaehoon.link`→`jenkins:8080`, TLS·HSTS·gzip) + 앱 컨테이너 + Jenkins 컨테이너(privileged, 호스트 docker.sock)가 뜹니다. 운영 DB는 AWS RDS(compose에 MySQL 없음), 업로드·로그는 호스트 `../share/` 마운트. 테스트 단계는 CI·Docker 모두 없습니다.

---

## 8. 발견된 문제점

> **표기**: 🔴 높음, 🟠 중간, 🟡 버그·품질. 아래 항목은 2026-12-02에 일회용 MySQL·로컬 실행(포트 18181)으로 주요 보안 항목을 실측 확인했습니다. 남은 "(추정)"은 코드 정적 분석만으로 판단해 실행 재현은 하지 않은 항목입니다.
> 현재는 데모 소스이므로 수정하지 않기로 했습니다(2026-12-02). 이 템플릿을 실서비스 기반으로 재사용한다면 🔴 1~3번을 먼저 조치하길 권장합니다.

### 🔴 높음 (보안)

**1. 녹음 재생 API: 인증·소유권 검사가 없고, 클라이언트가 보낸 MIME 타입을 그대로 사용**
- `GET /api/records/play/{recordId}`는 `permitAll`입니다 (`SecurityConfig.java:80`). 소유권 검사도 없어서 순차 ID만 바꿔 가며 누구나 모든 녹음을 받을 수 있습니다. **실측**: 쿠키 없이 요청해도 401이 아니라 404(파일 없음)가 나와 인증을 거치지 않음을 확인했습니다.
- 업로드 때 받은 `mimeType`을 검증 없이 저장합니다. data URI에서 꺼낸 값도 마찬가지입니다 (`RecordCrudService.java:66-72`, `:95`).
- 재생할 때 그 값을 `Content-Type`으로 쓰고 `inline`으로 응답합니다 (`RecordRestController.java:169-172`).
- 그래서 USER가 `text/html`로 올린 데이터가 같은 도메인에서 HTML로 실행될 수 있습니다.
- 프로필 사진도 같은 위험이 있습니다. 업로드할 때 원본 파일명의 확장자를 그대로 쓰고 (`UserRestController.java:79-83`), 조회는 공개이며 `Files.probeContentType`으로 타입을 정합니다 (`:128`). **실측**: `probeContentType("x.html")`이 Windows JDK와 운영 이미지(amazoncorretto:21) 양쪽에서 `text/html`을 반환해, `.html` 확장자로 올린 프로필 사진이 HTML로 서빙됨을 확인했습니다.

**2. ADMIN 승인 API가 승인 대상을 검증하지 않음**
- `POST /api/admin/approve-user`는 요청받은 `userId`가 이 ADMIN이 담당하는 USER인지 확인하지 않습니다 (`AdminRestController.java:74`).
- SQL도 `WHERE user_id = #{userId}`뿐입니다 (`userRepoMapper.xml:49-53`).
- 결과적으로 ADMIN이 다른 관리자 소속 USER는 물론 **승인 대기 중인 ADMIN 계정까지 승인할 수 있어**, SYSTEM 승인 단계를 건너뛰게 됩니다.

**3. 저장형 XSS: 사용자 입력값을 이스케이프하지 않고 HTML에 삽입**
- 통계 화면의 참가자 이름이 템플릿 리터럴로 그대로 들어갑니다 (`statistics.js:66`, `:80`). 서버 검증은 `@Size(max=50)`뿐이고, USER가 모바일 API로 등록한 이름이 ADMIN/SYSTEM 화면에서 실행될 수 있습니다.
- 승인 화면의 요청 메시지(`reqMessage`)도 서버 검증이 없습니다. 30자로 잘린 값이 그대로 표에 들어갑니다 (`admin.js:33`, `system.js`도 같은 구조). 회원가입은 인증 없이 가능합니다.
- 전문 팝업은 `.text()`를 써서 안전합니다 (`dashboard.js:399`).
- 아이디·이름·이메일도 이스케이프 없이 삽입되지만 (`admin.js:29-31`), 서버의 `@Pattern`/`@Email` 검증으로 위험은 낮습니다.

**4. 로그인 화면에 실제 SYSTEM 계정 자격증명 노출**
- `login.jsp:79` 툴팁(`data-tooltip-text`)에 SYSTEM 계정의 아이디와 비밀번호가 평문으로 들어 있습니다. **실측 확정**: 툴팁의 아이디는 `system`과 일치하고, 비밀번호는 `docs/db/ddl.sql`의 BCrypt 해시와 `matches()`로 검증했을 때 일치합니다(값은 이 문서에 옮기지 않음). 데모 편의용으로 보이지만, 저장소가 공개이고 운영 사이트가 이 초기 계정을 쓰는 한 **누구나 SYSTEM으로 로그인할 수 있습니다.**
- `.gitignore` 대상인 녹음 mp4 3개, 프로필 jpg 1개, 로그 파일 1개가 이미 커밋되어 있습니다(0장 참고). 저장소가 공개이므로 외부에 노출된 상태입니다.

### 🟠 중간

**5. CSRF 노출**
- CSRF 보호를 껐는데 (`SecurityConfig.java:59`, 주석은 "JWT 사용 시 필요 없음") 웹 인증은 쿠키로 합니다. **실측**: 발급 쿠키는 `Secure; HttpOnly`뿐이고 **SameSite 속성이 없습니다** (`AuthRestController.java:262-267`).
- **실측**: 본문·CSRF 토큰 없이 `POST /api/auth/web-logout`을 쿠키만으로 호출했을 때 200이 반환됩니다. 같은 구조의 `POST /api/user/deactivate`(회원 탈퇴)도 다른 사이트에서 위조 요청을 보낼 수 있습니다. 브라우저 기본값이 Lax가 아닌 경우 해당합니다.
- JSON 본문이 필요한 API는 Content-Type 제약 때문에 사실상 막힙니다.

**6. 계정 찾기 API 남용 가능**
- 이름과 이메일만 맞으면 확인 절차 없이 바로 비밀번호를 바꾸고 메일을 보냅니다 (`AuthRestService.java:49`, `:79`).
- 제3자가 반복 요청해 계정 주인이 로그인하지 못하게 만들 수 있습니다. 요청 횟수 제한(rate limit)도 없습니다.

**7. 역할별 URL 규칙이 적용되지 않음**
- Spring Security는 먼저 매칭된 규칙을 적용합니다. `/contents/**` `authenticated()` 규칙(`SecurityConfig.java:91`)이 먼저 있어서 107~111행의 `hasRole` 규칙은 쓰이지 않습니다.
- **실측 확정**: SYSTEM 세션으로 ADMIN 전용이어야 할 `/contents/admin-approval`을 요청했을 때 200과 함께 admin 조각이 반환됐습니다(역할 규칙이 무력화됨). `HomeController`도 `system-approval`·`admin-approval`에서 역할을 다시 확인하지 않습니다 (`HomeController.java:62-65`). 그래서 권한이 맞지 않는 사용자도 화면 틀(JSP)을 받을 수 있습니다.
- 반면 데이터 API는 보호됩니다. **실측**: SYSTEM으로 `/api/admin/pending-users`를 호출하면 403입니다. URL 규칙과 `@PreAuthorize`가 함께 막아 실제 데이터 노출은 없습니다.

**8. 운영 로그에 민감 정보 기록**
- `jdbc.sqltiming` 로거가 `springProfile` 밖에서 DEBUG로 설정되어 있습니다 (`logback-spring.xml:14`). prod에서도 바인딩 값이 채워진 SQL 전문(비밀번호 해시, 토큰 포함)이 파일에 남습니다.
- 블랙리스트 토큰을 전체 그대로 WARN 로그에 남깁니다 (`JwtRequestFilter.java:104`).
- `jdbc.resultsettable` 로거가 두 번 정의되어 있고, 그중 하나는 유효하지 않은 레벨 `ON`을 씁니다 (`logback-spring.xml:17`, `:35`).
- 에러 응답 설정 `include-stacktrace: always`, `include-exception: true`(`application.yml:59-60`)가 prod에도 그대로 상속됩니다. 다만 whitelabel이 꺼져 있고 커스텀 에러 컨트롤러를 쓰므로 실제 영향은 제한적입니다.

**9. 업로드 용량**
- 설정이 모두 비어 있어 기본값이 적용됩니다. Nginx `client_max_body_size` 미설정 → 기본 1MB. Spring multipart 미설정 → 파일 1MB, 요청 10MB(프로필 사진에 적용).
- 녹음은 multipart가 아니라 Base64 JSON 본문(`RecordRequest`)으로 올립니다. Base64는 원본보다 약 33% 큽니다. 운영에서 1MB에 가까운 녹음은 Nginx 단계에서 막힐 수 있습니다.
- 반대로 애플리케이션 자체에는 JSON 본문 크기 제한이 없어, 프록시를 거치지 않는 환경에서는 큰 본문이 메모리를 과도하게 쓸 수 있습니다.

### 🟡 버그·품질

| # | 내용 | 위치 |
|---|---|---|
| 10 | 회원가입이 여러 단계의 서비스 호출로 이뤄지는데 트랜잭션으로 묶여 있지 않아, 실패하면 `deleteUser`로 직접 되돌림 | `AuthRestController.java:130-175` (146, 155, 165행) |
| 11 | 녹음 덮어쓰기 때 기존 파일을 먼저 지우고 DB를 고침. 파일은 DB 반영 전에 기록됨. 중간에 실패하면 파일과 DB가 어긋남 | `RecordCrudService.java:87-88`, `:103-105` |
| 12 | JS가 쿠키 `jwt`를 찾아 `Bearer` 헤더에 붙이지만, 실제 쿠키 이름은 `jwtToken`이고 HttpOnly라 읽을 수 없음. 서버가 쿠키를 직접 읽어서 우연히 동작함 | `dashboard.js:90` |
| 13 | 참가자 검색 WHERE 절이 목록·엑셀·건수 쿼리 3곳에 복사되어 있음 (`<sql>` 조각 미사용). 한 곳만 고치면 서로 어긋날 위험 | `participantDaoMapper.xml` |
| 14 | 첫 녹음일(`record_sequence=1`의 `created_at`)을 행마다 상관 서브쿼리(`LIMIT 1`)로 구해 SELECT·WHERE에서 반복. 데이터가 많아지면 성능 저하 | `participantDaoMapper.xml` |
| 15 | 페이징 `size` 상한과 `page` 하한 검증이 없음 | `ParticipantRestController.java:132-133` |
| 16 | 엑셀 생성 중 예외가 나면 `Workbook`이 닫히지 않음 (try-with-resources 미사용) | `ParticipantCrudService.java:116-200` |
| 17 | 비밀번호 규칙이 가입(특수문자 범위 넓음)과 정보 수정(`@$!%*?&`만 허용)에서 다름 | `RegistrationRequest`, `UserUpdateRequest` |
| 18 | `adminname`의 `@Pattern("^(?!USER$).*\|(.+)")`은 사실상 모든 값을 허용해서 의미가 없음 | `RegistrationRequest` |
| 19 | 프런트엔드: 콘텐츠를 다시 열 때마다 init 함수가 `$(window).on('resize')`·`$contentWrapper.on('scroll')`·`$(window).click()`을 `off` 없이 다시 등록하고, daterangepicker는 `body`에 달력 DOM을 새로 붙임(파괴 시에만 `remove`) → 핸들러·DOM 누적 | `statistics.js`, `profile.js`, `admin.js`, `system.js` |
| 20 | 프런트엔드: `.html(response)`가 이미 조각의 `<script>`를 실행했는데 `$(response).filter('script')`+`globalEval`로 또 실행함. 각 `*_content.jsp`에 `<script>`가 1개씩 있어 초기화가 두 번 돈다 | `dashboard.js:329-337`, `statistics.js:480-488` |
| 21 | 프런트엔드: 공지 화면에서 `pushState`로 주소를 `/contents/notice`로 바꾸는데, 그 조각 JSP는 `<html>`이 없는 부분 문서다. 이 상태에서 새로고침하면 레이아웃 없이 조각만 렌더링됨 | `statistics.js:501`, `notice_content.jsp` |
| 22 | 프런트엔드: 엑셀 다운로드를 `responseType:'blob'`로 받는데, 오류 핸들러 첫 줄이 `xhr.responseText`를 참조함. blob 응답에서는 `responseJSON`이 없고 `responseText` 접근도 신뢰할 수 없어, 서버 오류 메시지가 제대로 뜨지 않을 수 있음(내부 FileReader 폴백 분기는 있으나 선행 참조에서 막힘) | `statistics.js:236-262` |
| 23 | 프런트엔드: 오류 응답이 JSON이 아니면 `JSON.parse`가 예외를 던져 오류 표시가 안 됨(try 밖) | `profile.js:172`, `login.js:386` |
| 24 | 프런트엔드: 401을 한곳에서 처리하지 않아 토큰이 만료되면 alert만 뜨고 로그인 화면으로 이동하지 않음. `ajaxError`/`ajaxSetup` 같은 전역 처리기 없음. 토큰 갱신 로직도 없음 | `dashboard.js:365-373` 등 |
| 25 | 프런트엔드: viewport가 `user-scalable=no, maximum-scale=1.0`이라 화면 확대가 막힘 (접근성). `login.jsp`·`dashboard.jsp` 공통 | JSP 공통 |
| 26 | `ports: - "8080"`은 호스트의 임의 포트로 앱을 공개함(단일 포트 매핑). 주석("호스트에 노출하지 않음")과 어긋나며 `expose`가 맞다 | `docker-compose.yml:16` |
| 27 | Nginx `proxy_pass http://web:8080`은 리터럴 호스트명이라 기동 시 한 번만 해석됨. `resolver 127.0.0.11`이 있어도 변수 형태가 아니면 적용되지 않으므로, `--no-deps web` 재생성으로 IP가 바뀌면 502 가능 | `nginx/nginx.conf:57,61` |
| 28 | Jenkins: 자격증명 ID를 echo로 출력(`Jenkinsfile:104`), EC2 호스트·사용자 하드코딩(`:18-19`), 정의만 하고 활성 단계에서 쓰지 않는 변수(`GIT_REPO_URL`·`GIT_BRANCH`, 주석 처리된 Checkout 단계에서만 참조), 테스트 단계 없음 | `Jenkinsfile` |
| 29 | Docker 실행 이미지가 JDK 전체(`amazoncorretto:21`)이고 `USER` 미지정(root), `HEALTHCHECK` 없음. `.dockerignore`에 `.env`·uploads·logs·.git이 없어 빌드 컨텍스트로 전송됨(단 `COPY`는 gradle 파일·`src`·war만 가져가므로 이미지에는 포함 안 됨) | `Dockerfile`, `.dockerignore` |
| 30 | 테스트가 `contextLoads` 1개뿐이고, CI와 Dockerfile(`bootWar -x test`) 모두 테스트를 건너뜀 | `src/test`, `Dockerfile`, `Jenkinsfile` |
| 31 | `JwtUtil`의 모바일 만료시간 주석은 "10분"이지만 실제 설정은 1일 | `JwtUtil.java:28` |
| 32 | `PUT /api/user/profile`이 `@Validated({PasswordChangeGroup.class})`인데 `PasswordChangeGroup`이 `Default`를 상속하지 않음. 그래서 그룹 없는 제약(이름 `@NotBlank`/`@Size`/`@Pattern`, 이메일 `@Email`, 현재 비밀번호 `@NotBlank`)이 서버에서 검사되지 않고 클라이언트 검증에만 의존함 | `UserRestController.java:166`, `UserUpdateRequest`, `PasswordChangeGroup` |

## 9. 데드 코드 (정리 후보)

| 대상 | 상태 |
|---|---|
| `MemberController`, `MemberService`, `member*Mapper.xml`, `views/member/*.jsp` | `member_table`이 DDL에 없어 동작하지 않음. 로그인한 사용자는 누구나 접근 가능. 목록 JSP는 비밀번호 컬럼을 그대로 출력 (`list.jsp:29`, `detail.jsp:18`) |
| `/secure-page`, `/system-page`, `/admin-page` | 컨트롤러는 `contents/*_page`를 반환하지만 실제 파일은 `contents/old/`에 있어 렌더링 불가 (`HomeController.java:79-112`) |
| `src/main/resources/static/**` | `webapp/static`의 옛 버전 JS·CSS. 참조하는 곳 없음 (.js 안에 JSP 태그가 남아 있음) |
| `src/main/resources/templates/*.html`, `views/error/4xx.jsp`·`500.jsp` | Thymeleaf 미사용. 커스텀 에러 컨트롤러가 항상 `error/error`를 반환 |
| `JwtBlacklistService`의 메모리 기반 블랙리스트 | `Set` + `ScheduledExecutorService`가 남아 있지만 쓰이지 않음 (`JwtBlacklistService.java:35-43`) |
| `WebConfig`의 `/profiles/**` 리소스 핸들러 | 주석상 미사용 (UserRestController가 직접 파일을 응답) |
| `static/libs/daterangepicker/` 일부 | `jquery.daterangepicker.min.js`, `moment.js`(2.30.1), `moment-with-locales*.js`, `daterangepicker.min.css` 미참조. 실제로 쓰는 것은 `moment.min.js`(2.24.0) |
| `secure_content.jsp` | USER는 사이드바 메뉴가 없고 저장된 메뉴도 통계로 강제되어 화면 조작으로 도달 불가 (`dashboard.js:213-219, 246-257`) |
| `dashboard.js`의 `checkScrollbarAndAdjustWidth` | 정의는 있으나 호출부가 모두 주석 (`dashboard.js:361-362, 464-465`, `admin.js:45-46`, `system.js:43-44`) |
| `GlobalExceptionHandler`의 전체 예외 처리기 | 주석 처리됨 |

## 10. 분석 방법과 한계

- **백엔드**(Java, 매퍼, 설정): 소스를 직접 읽고 분석했습니다.
- **프런트엔드와 인프라**: 분석 에이전트가 읽은 결과를 바탕으로, 주요 주장(쿠키 속성, XSS 삽입 지점, 엑셀 오류 처리, 핸들러 누적, pushState, nginx/Jenkins/Docker 설정)은 소스에서 직접 다시 확인했습니다.
- **빌드·테스트**: `./gradlew compileJava compileTestJava`·`bootWar` 성공. `cleanTest test`는 환경변수 주입 시 통과(`tests=1, failures=0`) (2026-12-02).
- **실측 검증** (2026-12-02): 일회용 MySQL 컨테이너(포트 3307)에 `ddl.sql`을 적재하고 앱을 포트 18181로 띄워 다음을 확인했습니다 — 녹음 재생 API 공개(#1), 프로필 사진 `probeContentType`의 `text/html` 반환(Windows·운영 이미지, #1), 로그인 툴팁 자격증명이 `ddl.sql` 해시와 일치(#4), 쿠키 SameSite 부재와 본문 없는 POST 200(#5), SYSTEM이 ADMIN 조각을 받고 ADMIN 데이터 API는 403(#7). 검증용 컨테이너·임시 파일은 종료 후 삭제했고, 기존 로컬 DB(`mysql-container-2`)에는 영향을 주지 않았습니다.
- 나머지 "(추정)" 없는 🟡 항목은 소스 정적 분석으로 확인했고, 브라우저에서 실제 렌더링까지 재현하지는 않았습니다.
- 비밀값(`.env` 값, 로그인 툴팁 문구, 호스트 주소 등)은 이 문서에 옮기지 않았습니다.
