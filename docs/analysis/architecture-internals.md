# 내부 구현 심화 노트 (SpringBootTemplate)

> `CLAUDE.md`의 "아키텍처(큰 그림)" 섹션이 참조하는 상세 문서입니다. CLAUDE.md에는 핵심, 관례, 함정만 두고, 자주 보지는 않지만 해당 영역을 고칠 때 반드시 알아야 하는 구현 디테일과 **전체 패키지 트리**를 여기에 모읍니다.
>
> - 모든 항목은 `master` 소스와 대조해 확인했습니다(2026-12-02).
> - 줄 번호는 코드가 바뀌면 쉽게 어긋나므로 적지 않았습니다. **파일명이나 심볼명으로 grep** 하세요.
> - 알려진 보안·품질 문제의 전체 목록과 위치는 [`project-analysis-2026-12-02.md`](project-analysis-2026-12-02.md) 8장에 있고, 여기서는 구현을 이해하는 데 필요한 만큼만 언급합니다.

---

## 1. 패키지 구조 (전체 트리)

`src/main/java/kr/co/jaehoon/springboottemplate/`

```
├── SpringBootTemplateApplication.java   # @SpringBootApplication + @EnableScheduling
├── ServletInitializer.java              # SpringBootServletInitializer (외부 Tomcat WAR 배포 대비)
│
├── config/
│   ├── SecurityConfig.java              # 필터 체인·URL 권한 규칙(§4)·BCrypt·STATELESS·JwtRequestFilter 등록
│   ├── WebConfig.java                   # CORS(www.jaehoon.link, localhost:8181, credentials 허용) + /profiles/** 리소스 핸들러(미사용)
│   └── OpenApiConfig.java               # Swagger: bearerAuth(HTTP bearer, JWT) 보안 스키마
│
├── security/
│   ├── JwtRequestFilter.java            # OncePerRequestFilter — 토큰 추출·블랙리스트·JTI·인증 설정(§3)
│   ├── JwtUtil.java                     # 토큰 생성·파싱(HS256, jti 클레임), 만료시간 getter
│   ├── JwtBlacklistService.java         # DB 블랙리스트 add/check (+ 미사용 메모리 블랙리스트)
│   ├── CustomAuthenticationEntryPoint.java  # 401 — JSON 또는 "/" 리다이렉트(§2)
│   └── CustomAccessDeniedHandler.java       # 403 — JSON 또는 /error 포워드(§2)
│
├── controller/
│   ├── HomeController.java              # 화면: / → login, /dashboard, /contents/{name} → 조각 JSP(§9)
│   ├── CustomErrorController.java       # /error → error/error.jsp, 에러 테스트용 엔드포인트
│   ├── AuthRestController.java          # /api/auth — 가입·관리자 목록·계정 찾기·웹/모바일 로그인·로그아웃·check-token
│   ├── UserRestController.java          # /api/user — 프로필 조회·수정, 프로필 사진 업로드·조회, 탈퇴
│   ├── AdminRestController.java         # /api/admin — 담당 USER 승인 대기 목록·승인
│   ├── SystemRestController.java        # /api/system — ADMIN 승인 대기 목록·승인
│   ├── ParticipantRestController.java   # /api/participants — 등록·목록·엑셀·녹음 상세·등급 변경
│   ├── RecordRestController.java        # /api/records — 녹음 업로드·재생
│   ├── AppInfoRestController.java       # /api/app-info/version — app.version 반환(모바일)
│   └── MemberController.java            # /member — 데드 코드(§13)
│
├── service/
│   ├── AuthRestService.java             # 계정 찾기 → 임시 비밀번호 재설정 + 메일
│   ├── EmailService.java                # JavaMailSender 텍스트/HTML 메일
│   ├── ParticipantCrudService.java      # 참가자 업무 로직·역할별 접근 판정·엑셀 생성(POI)
│   ├── RecordCrudService.java           # 녹음 업로드 순서 검증·파일 저장·덮어쓰기
│   ├── UserService / ParticipantService / RecordService / MemberService   # 인터페이스
│   └── impl/
│       ├── UserServiceImpl / ParticipantServiceImpl / RecordServiceImpl / MemberServiceImpl  # @Transactional, DAO·Repository 위임
│       └── UserDetailsServiceImpl.java  # Spring Security 사용자 로드 + 승인·탈퇴 검사
│
├── repository/
│   ├── dao/        UserDAO · ParticipantDAO · RecordDAO · BlacklistedTokenDAO · MemberDAO   # @Mapper 인터페이스(조회)
│   └── (루트)      UserRepository · ParticipantRepository · RecordRepository ·
│                   BlacklistedTokenRepository · MemberRepository                         # SqlSessionTemplate(변경)
│
├── dto/
│   ├── UserDTO · ParticipantDTO · RecordDTO · ApprovalRequestDTO · LoginApprovalDTO ·
│   │   BlacklistedTokenDTO · MemberDTO · CustomUserDetails(UserDetails 구현, ROLE_{rolename})
│   ├── network/    BasicResponse(success/failure 래퍼) · ErrorResponse · Result ·
│   │               MobileAuthRequest/Response · ParticipantResponse · ParticipantListResponse(+RecordInfo) · RecordResponse
│   └── validation/ RegistrationRequest · UserUpdateRequest · FindAccountRequest · ParticipantRequest ·
│                   GradeUpdateRequest · RecordRequest · PasswordChangeGroup · enum Gender · enum Grade
│
├── scheduler/  BlacklistCleanupScheduler.java   # @Scheduled(cron "0 0 0 * * *") 만료 토큰 삭제
└── utils/      GlobalExceptionHandler.java      # @ControllerAdvice — 검증 오류·JSON 파싱 오류(§2)
```

**리소스·웹 자원**

```
src/main/resources/
├── application.yml / application-local.yml / application-prod.yml   # §10
├── logback-spring.xml · log4jdbc.log4j2.properties                   # §10
├── mybatis-config.xml                                                # §7
├── mappers/  {user,participant,record,blacklistedToken,member}{Dao,Repo}Mapper.xml   # §7
├── static/   (구버전 css/js — 미사용)   templates/ (Thymeleaf 잔재 — 미사용)
src/main/webapp/
├── WEB-INF/views/  login.jsp · dashboard.jsp · contents/*_content.jsp · contents/old/(미사용) ·
│                   error/error.jsp(실사용) · error/4xx·500.jsp(미사용) · member/(미사용)
├── static/         css/ · js/ · include/layout/(_header·_sidebar·_footer.jsp) · images/ · libs/daterangepicker/
└── favicon_01~05.ico
docs/  db/ddl.sql · releasenote · analysis/
루트: Dockerfile · docker-compose.yml · Jenkinsfile · nginx/nginx.conf · .env(미추적)
```

---

## 2. 요청 판별과 응답 형식 (4곳 복제)

`JwtRequestFilter`, `CustomAuthenticationEntryPoint`, `CustomAccessDeniedHandler`, `GlobalExceptionHandler`가 **같은 판별 로직을 각자 갖고 있습니다.**

```
isApiRequest          = URI가 "/api/"로 시작
expectsJsonExplicitly = Accept 헤더에 "application/json" 포함
isAjaxRequest         = X-Requested-With == "XMLHttpRequest"
shouldSendJson        = isApiRequest || expectsJsonExplicitly || isAjaxRequest
isWebBrowser          = !expectsJsonExplicitly && isAjaxRequest
```

| 조건 | 응답 |
|---|---|
| `shouldSendJson` + 웹(XHR, 명시적 JSON Accept 없음) | 단순 Map `{status, error, message, exceptionMessage}` |
| `shouldSendJson` + 그 외(모바일: `Accept: application/json`) | `BasicResponse.failure(ErrorResponse.from(status, error, message, exceptionMessage))` |
| 페이지 요청, 401 (EntryPoint) | `response.sendRedirect("/")` |
| 페이지 요청, 401 (JwtRequestFilter) / 403 | 상태 코드와 `RequestDispatcher.ERROR_*` 속성을 설정한 뒤 `/error`로 포워드 → `CustomErrorController` → `error/error.jsp` |

- jQuery `$.ajax`는 같은 출처 요청에 `X-Requested-With`를 자동으로 붙이므로 웹 AJAX는 Map 형식을 받습니다. 모바일 클라이언트는 `Accept: application/json`을 보내고 XHR 헤더는 보내지 않는다는 가정입니다.
- 성공 응답도 채널마다 다릅니다. 웹용 엔드포인트는 문자열이나 Map을, 모바일용(`mobile-login`, `participants/register`, `records/upload` 등)은 `BasicResponse.success(...)`를 돌려줍니다.
- `GlobalExceptionHandler`가 처리하는 예외는 `MethodArgumentNotValidException`과 `HttpMessageNotReadableException` 두 가지입니다. 전체 `Exception` 처리기는 주석 처리돼 있습니다. 많은 컨트롤러가 `BindingResult`를 직접 받아 400을 만들기 때문에 이 핸들러까지 오지 않는 경우가 많습니다.

---

## 3. 인증·토큰 상세

### 토큰 (`JwtUtil`)
- HS256으로 서명하고 키는 `Decoders.BASE64.decode(jwt.secret)`입니다. **`JWT_SECRET`은 Base64 문자열이어야 합니다.**
- 클레임: `sub`=username, `jti`=UUID(발급할 때마다 새로 생성), `iat`, `exp`
- 만료: `jwt.expiration.web` 3600000ms(1시간), `jwt.expiration.mobile` 86400000ms(1일). 필드 주석의 "10분"은 실제 값과 다릅니다.
- JJWT 0.11.5 구 API(`Jwts.parserBuilder()`, `parseClaimsJws`)를 씁니다. `validateToken`은 사용자 이름 일치와 만료 여부만 봅니다.

### `JwtRequestFilter` 흐름
1. `Authorization: Bearer ` 헤더가 있으면 거기서, 없으면 `jwtToken` 쿠키에서 토큰을 꺼냅니다.
2. `jwtBlacklistService.isTokenBlacklisted(jwt)`가 참이면 401로 끝냅니다(토큰 전체를 WARN 로그에 남김).
3. 파싱 예외 — `ExpiredJwtException`, `SignatureException`(구 패키지 `io.jsonwebtoken.SignatureException`), `MalformedJwtException`, 그 밖의 예외 — 는 각각 다른 메시지로 401을 반환합니다. **permitAll 경로라도 토큰이 잘못돼 있으면 401**입니다.
4. `loadUserByUsername`. 실패하면 인증 정보 없이 다음 필터로 넘어가고, 결국 EntryPoint가 처리합니다.
5. **헤더 토큰(모바일)일 때만** DB의 `active_session_jti`와 대조합니다. 다르면 "다른 기기에서 로그인", DB 값이 null이면 "세션 만료"로 401입니다.
6. `validateToken`이 통과하면 `SecurityContextHolder`에 `UsernamePasswordAuthenticationToken`을 설정합니다.

### 로그인·로그아웃
| | 웹 | 모바일 |
|---|---|---|
| 로그인 | `AuthenticationManager.authenticate` → 쿠키 `jwtToken`(HttpOnly, Secure, Path=/, Max-Age=토큰 만료와 같음, **SameSite 미지정**) | USER가 아니면 403(`BasicResponse`). 토큰의 jti를 `users.active_session_jti`에 저장한 뒤 `MobileAuthResponse` 반환 |
| 로그아웃 | 쿠키의 토큰을 블랙리스트에 넣고 쿠키 삭제(Max-Age=0) | 헤더의 토큰을 블랙리스트에 넣고 `active_session_jti`=null. 인증 주체가 없으면 500 응답(이미 만료된 경우) |
| 공통 | `performLogout()` — 블랙리스트 추가 실패(이미 만료 등)는 경고 로그만 남기고 계속 진행 | |

- USER의 웹 로그인 차단 코드는 주석 처리돼 있어 USER도 웹에 로그인됩니다. 웹 사이드바는 USER에게 '사용자 관리' 메뉴를 숨깁니다.
- `GET /api/auth/check-token`은 인증이 필요하고, 통과하면 username을 돌려줍니다(모바일 세션 확인용).
- **`UserDetailsServiceImpl`**:
  - 사용자가 없으면 `UsernameNotFoundException`
  - `is_deleted`이면 `BadCredentialsException`("탈퇴 처리된 계정")
  - 승인 요청이 있는데 미승인이면 역할별 안내 메시지와 함께 거부합니다. ADMIN은 "시스템 관리자에게 문의", USER는 "'{담당 관리자 이름}'에게 문의"입니다.
  - 승인 요청 행 자체가 없으면 통과합니다(초기 `system` 계정은 `approval_requests`에 승인 완료 행이 있음).
- 권한은 `CustomUserDetails.getAuthorities()` = `ROLE_` + `users`·`roles` 조인으로 얻은 `rolename` 1개입니다. `isEnabled()` 등은 항상 true이고, 상태 검사는 위 서비스에서 합니다.

### 블랙리스트
- DB 테이블 `blacklisted_tokens(token UNIQUE, expires_at)`을 씁니다. 조회는 `findByTokenAndNotExpired`(아직 만료되지 않은 행만)이고, 정리는 `BlacklistCleanupScheduler`가 매일 0시에 `deleteExpiredTokens`로 합니다.
- `JwtBlacklistService` 안의 `Set` + `ScheduledExecutorService` 기반 메모리 블랙리스트(`addTokenToBlacklist(String, long)`)는 호출하는 곳이 없습니다. 스레드 풀은 만들어지지만 종료되지 않습니다.

---

## 4. URL 권한 규칙 (`SecurityConfig.securityFilterChain`)

**Spring Security는 먼저 매칭된 규칙을 적용합니다.** 선언 순서는 다음과 같습니다.

| 순서 | 매처 | 규칙 | 비고 |
|---|---|---|---|
| 1 | `/static/**`, `/WEB-INF/views/**`, `/favicon_0{1..5}.ico`, `/`, `/error` | permitAll | |
| 2 | `/api/auth/{register, admins, find-account, web-login, web-logout, mobile-login, mobile-logout}`, `/api/user/profile-picture/**`, `/api/records/play/{recordId}` | permitAll | 로그아웃은 만료된 토큰에서도 호출할 수 있게 공개. 프로필 사진과 녹음 재생은 공개 |
| 3 | `/swagger-ui.html`, `/swagger-ui/**`, `/v3/api-docs/**` | permitAll | |
| 4 | `/dashboard`, `/contents/**` | authenticated | ⚠️ 아래 7번을 가림 |
| 5 | `/api/auth/check-token`, `/api/app-info/version`, `/api/user/{profile, profile-picture, deactivate}` | authenticated | `profile-picture` 정확 일치(업로드)는 인증 필요, 하위 경로(조회)는 2번에서 공개 |
| 6 | `/api/participants/**`, `/api/records/**` | authenticated | `records/play`는 2번이 먼저 매칭 |
| 7 | `/contents/system-approval`(SYSTEM), `/contents/admin-approval`(ADMIN), `/contents/secure`(USER), `/contents/{statistics,notice,profile}` | hasRole / hasAnyRole | **4번에 가려 적용되지 않음** |
| 8 | `/api/system/**` SYSTEM, `/api/admin/**` ADMIN, `/api/auth/admin-only` ADMIN | hasRole | 컨트롤러 `@PreAuthorize`와 rolename 재검사로 삼중 보호 |
| 9 | `/api/auth/test-error`, `/trigger-error-page` | permitAll | 에러 테스트용 |
| 10 | 그 밖의 모든 요청 | authenticated | `/member/**`, `/secure-page` 등 |

- 그 밖의 설정: `csrf` 비활성, `SessionCreationPolicy.STATELESS`, `JwtRequestFilter`를 `UsernamePasswordAuthenticationFilter` 앞에 배치, `@EnableMethodSecurity`.
- 역할별 콘텐츠 분기는 사실상 `HomeController.getContent()`와 사이드바·JS 분기가 맡습니다. `approval`이 들어오면 역할에 따라 system/admin/secure 조각을 반환합니다. `system-approval`·`admin-approval`로 직접 들어오면 역할을 다시 확인하지 않습니다.

---

## 5. 계정·승인 흐름

### 회원가입 (`AuthRestController.registerUser`, 공개)
1. `RegistrationRequest`를 검증합니다(`BindingResult`). 규칙:
   - 아이디: 영문·숫자 4~20자
   - 비밀번호: 10자 이상, 영문·숫자·특수문자 포함
   - 이름: 한글·영문·숫자·공백 10자 이하
   - 이메일 형식, 역할은 `USER|ADMIN`
   - `reqMessage`는 **검증 없음**
   - `adminname`의 `@Pattern`은 사실상 모든 값을 통과시킵니다.
2. 아이디 중복 → 이름(displayname, DB UNIQUE) 중복 → 역할 값 → `roles` 조회로 `roleId` 확인
3. `users` INSERT (BCrypt 해싱, `active_session_jti`=null)
4. USER이면 담당 관리자 이름 → `findAdminIdByDisplayname`(rolename ADMIN이면서 `is_approved=1`인 사용자만) → `countAdminByDisplayname`로 재확인합니다. 실패하면 **3단계에서 넣은 사용자를 `deleteUser`로 지워 수동 롤백**합니다(트랜잭션 아님).
5. `approval_requests` INSERT (`is_approved`=false, USER면 `assigned_admin_id` 지정)

담당 관리자는 **이름(displayname)으로 고릅니다.** `GET /api/auth/admins`가 승인된 ADMIN의 이름 목록을 돌려줍니다.

### 승인
- **SYSTEM**: `GET /api/system/pending-admins`(`findPendingAdmins`) → `POST /api/system/approve-admin {adminId}`
- **ADMIN**: `GET /api/admin/pending-users`(`findPendingUsersByAdminName(adminId)` — 이름과 달리 ID로 조회) → `POST /api/admin/approve-user {userId}`
- 두 경로 모두 `UserService.updateApprovalStatus(id, true)` → `UPDATE approval_requests SET is_approved=?, approved_at=CASE… WHERE user_id=?`로 끝납니다. **담당 관계나 대상 역할은 검증하지 않습니다.**
- 거부 API는 없습니다(화면 머리글은 '가·부').

### 계정 찾기 (`AuthRestService.findAccountAndResetPassword`, 공개)
1. 이름+이메일로 사용자를 찾습니다(`findUserByDisplaynameAndEmail`). 없으면 400(`general`)입니다.
2. 임시 비밀번호를 만듭니다. 12자이고 소문자·대문자·숫자·특수문자를 각 1자 이상 넣은 뒤 8자를 무작위로 더하고 섞습니다(`SecureRandom`).
3. **BCrypt로 해싱해 DB를 먼저 갱신**한 뒤 HTML 메일을 보냅니다. 메일에는 아이디의 앞 절반만 보이고 뒤 절반은 `*`로 가립니다(코드 주석 "앞자리 절반만 마스킹"과 반대). 메일 본문은 문자열을 이어 붙여 만듭니다.
4. `@Transactional`이지만 메일 발송 단계의 checked 예외(`MessagingException`)는 롤백 대상이 아닙니다. 런타임 `MailException`은 롤백됩니다.

### 프로필·탈퇴 (`UserRestController`)
- **`PUT /api/user/profile`**:
  - 현재 비밀번호가 일치해야 합니다(`passwordEncoder.matches`).
  - `newPassword`가 비어 있지 않으면 확인 입력과 비교한 뒤 BCrypt로 해싱해 함께 갱신합니다.
  - ⚠️ `@Validated({PasswordChangeGroup.class})`로 **검증 그룹을 지정했는데 `PasswordChangeGroup`이 `Default`를 상속하지 않습니다.** 그래서 그룹이 없는 `displayname`(`@NotBlank`/`@Size`/`@Pattern`), `email`(`@Email`), `currentPassword`(`@NotBlank`) 제약은 **서버에서 검사되지 않고** 클라이언트(`profile.js`) 검증만 남습니다.
  - JSP는 `${displayName}`을 이스케이프 없이 출력합니다(`_header.jsp`, `dashboard.jsp`의 data 속성).
- **`POST /api/user/profile-picture`** (multipart `file`):
  - 원본 파일명의 확장자를 그대로 써서 `FILE_UPLOAD_DIR/profiles/{username}/{uuid}.{ext}`로 저장합니다. 확장자와 내용 검증은 없습니다.
  - DB `profile_picture_path`에는 `/api/user/profile-picture/{username}/{file}` **URL 경로**를 저장합니다.
  - 조회(공개)는 `Files.probeContentType`으로 Content-Type을 정합니다.
- **`POST /api/user/deactivate`**: `is_deleted`=1(소프트 삭제) → 쿠키 토큰을 블랙리스트에 넣고 쿠키를 삭제합니다. 화면은 USER에게만 탈퇴 버튼을 보여 주지만, API는 역할을 가리지 않습니다.

---

## 6. 참가자·녹음 도메인

### 역할별 접근 판정 (`ParticipantCrudService`)
| 동작 | USER | ADMIN | SYSTEM |
|---|---|---|---|
| 목록·엑셀 | 자기 참가자 (`p.user_id = currentUserId`) | 담당 USER의 참가자 (`ar.assigned_admin_id = currentUserId`) | 전체 |
| 녹음 상세 (`getParticipantRecordDetails`) | 자기 참가자만 | `isAdminManagingUser(adminId, participant.userId)`가 참일 때만 | 전체 |
| 등급 변경 (`updateParticipantGrade`) | **불가**(컨트롤러와 서비스 양쪽에서 403) | 담당 USER의 참가자만 | 전체 |
| 참가자 등록 | 본인 소유로 등록 | (API상 가능, 본인 소유로 등록) | (API상 가능) |
| 녹음 업로드 | 자기 참가자만 (`isOwner`) | 자기 소유 참가자만 | 자기 소유 참가자만 |

### 목록 조회 (`GET /api/participants/paginated-list`)
- **파라미터**:
  - `page`(기본 1), `size`(기본 5). 상한·하한 검증 없음.
  - `grade`(enum `GOLD/SILVER/BRONZE/NONE`), `startDate`·`endDate`(ISO 날짜), `searchKeyword`
- **SQL** (`participantDaoMapper.xml`):
  - **기간 필터는 "첫 녹음일" 기준**입니다. 첫 녹음일은 **`record_sequence = 1`인 녹음의 `created_at`**이고, 행마다 상관 서브쿼리(`LIMIT 1`)로 구합니다. SELECT(표시용 `%Y/%m/%d`)와 WHERE(`BETWEEN startDate AND CONCAT(endDate,' 23:59:59.999')`)에서 각각 계산합니다. 1번 녹음이 없는 참가자는 기간 필터를 걸면 빠집니다.
  - 검색: 참가자 이름은 `MATCH(p.participant_name) AGAINST(? IN BOOLEAN MODE)`(FULLTEXT ngram), 성별은 한글 라벨 `CASE … END LIKE '%?%'`, 담당 관리자 이름은 `MATCH(u_admin.displayname) AGAINST(...)`입니다. 예전 `LIKE` 방식은 주석으로 남아 있습니다.
  - 역할 조건은 위 표와 같습니다. `ORDER BY p.participant_id DESC` 뒤 `LIMIT #{offset}, #{limit}`
  - **같은 WHERE 블록이 `findPaginatedParticipantList`·`findAllFilteredParticipants`(엑셀, LIMIT 없음)·`countParticipants` 3곳에 복사**돼 있습니다(`<sql>` 조각 미사용).
- **번호 계산**: 서비스가 `listNumber = totalCount - (offset + i)`로 역순 번호를 붙입니다.
- **응답 Map**: `participants`, `totalCount`, `currentPage`, `pageSize`, `totalPages`

### 엑셀 (`GET /api/participants/export-excel`)
- Apache POI `XSSFWorkbook`, 시트 이름 "데이터 통계 및 리스트"
- 열: 번호, 이름, 출생연월, 성별, 등급, 담당관리자, 녹음일자. Arial, 테두리, 머리글은 회색 배경과 굵은 글씨, 열 너비 10 고정
- 파일명: `{username}_data-statistics-list_{yyyy-MM-dd_HH-mm-ss}.xlsx`. 메모리(`ByteArrayOutputStream`)에서 만들어 바로 응답합니다.

### 녹음 상세 (`GET /api/participants/{id}/record-details`)
`participantInfo`(이름, `YYYY/MM` 출생연월, 성별 한글, 등급, 담당 관리자 이름 또는 `-`)와 `audioRecords`(`ParticipantListResponse.RecordInfo` 목록)를 돌려줍니다. 화면은 `recordId`로 `/api/records/play/{id}`를 `<audio src>`에 넣어 재생합니다.

### 녹음 업로드 (`RecordCrudService.uploadAudioRecord`)
1. 소유권 확인: `isOwner(participantId, currentUserId)`. 아니면 403(`BasicResponse`)입니다.
2. **순서 규칙**: `recordSequence`는 1~3(`@Min`/`@Max`)이고, 2 이상이면 바로 앞 순서의 녹음이 있어야 합니다. 없으면 400("1번부터 순차적으로").
3. `base64Audio`가 `data:{mime};base64,`로 시작하면 **MIME을 data URI에서 꺼내** `mimeType` 필드를 덮어씁니다. MIME 값을 검증하지 않습니다.
4. 확장자 매핑: `audio/mpeg`→.mp3, `audio/wav`→.wav, `audio/ogg`→.ogg, `audio/mp4`·`video/mp4`·그 밖의 값→.mp4
5. 저장 위치: `FILE_UPLOAD_DIR/audios/{yyyy}/{MM}/{dd}/{uuid}{ext}`. 디렉터리는 자동 생성하고 `FileOutputStream`으로 기록합니다.
6. 같은 순서의 녹음이 이미 있으면 **기존 파일을 먼저 지우고** `updateRecord`(record_id 유지), 없으면 `saveRecord`입니다. DB `file_path`에는 **절대 경로**를 저장합니다.
- 요청 본문 크기 제한은 앱에 없습니다. 운영 Nginx는 `client_max_body_size`가 없어 기본 1MB가 적용됩니다(Base64는 약 33% 커짐).

### 녹음 재생 (`GET /api/records/play/{recordId}`, 공개)
DB의 `file_path`로 `UrlResource`를 만들고, `Content-Type`=DB `mime_type`, `Content-Disposition: inline`으로 응답합니다. 소유권 검사는 없습니다. 파일이 없으면 404, 그 밖의 오류는 본문 없는 500입니다.

---

## 7. 데이터 접근 계층 (MyBatis)

| Java | 매퍼 XML | namespace | 용도 |
|---|---|---|---|
| `dao/UserDAO` | `userDaoMapper.xml` | `…repository.dao.UserDAO` | 사용자 조회, 역할·관리자 조회, 승인 대기 목록 |
| `UserRepository` | `userRepoMapper.xml` | `User` | 가입, 수정, 비밀번호, 탈퇴 플래그, 삭제, 승인 요청 저장·갱신, JTI, 프로필 경로 |
| `dao/ParticipantDAO` | `participantDaoMapper.xml` | `…dao.ParticipantDAO` | 단건, 목록, 엑셀, 건수, 녹음 정보, 첫 녹음일, 담당 여부, 관리자 이름 |
| `ParticipantRepository` | `participantRepoMapper.xml` | (문자열) | 참가자 저장, 등급 변경 |
| `dao/RecordDAO` / `RecordRepository` | `recordDaoMapper.xml` / `recordRepoMapper.xml` | | 녹음 조회 / 저장·갱신 |
| `dao/BlacklistedTokenDAO` / `BlacklistedTokenRepository` | `blacklistedToken{Dao,Repo}Mapper.xml` | | 미만료 토큰 조회 / 추가·만료분 삭제 |
| `dao/MemberDAO` / `MemberRepository` | `member{Dao,Repo}Mapper.xml` | `…MemberDAO` / `Member` | 데드 코드(`member_table` 없음) |

- **Repository는 `sqlSession.insert("User.saveUser", dto)` 같은 문자열 ID로 호출합니다.** 매퍼 XML의 namespace나 ID를 바꾸면 컴파일 오류 없이 실행 시점에 실패합니다.
- `mybatis-config.xml`: `mapUnderscoreToCamelCase=true`. typeAlias는 패키지 스캔(주석)이 아니라 **클래스별로 하나씩 등록**합니다. 새 DTO를 alias로 쓰려면 여기에 추가해야 합니다.
- `userDaoMapper.xml`의 `userResultMap`은 `users`, `roles`(rolename), `approval_requests`(`approvalRequestResultMap`, 담당 관리자 이름 조인)를 묶고, `participants` collection(`p_` 접두 컬럼)까지 한 번에 매핑합니다. `findByUsername`은 **인증된 요청마다 2번** 호출됩니다(`JwtRequestFilter`의 `loadUserByUsername`과 JTI 확인용 `userDAO.findByUsername`). 조인 비용을 염두에 두세요.
- 모든 파라미터는 `#{}` 바인딩입니다(`${}` 없음). 주석 처리된 `<select>`가 있어 `grep id=`로 세면 중복처럼 보이는 경우가 있습니다(예: `findPendingAdmins`).
- 트랜잭션: `service/impl` 메서드와 `*CrudService`의 일부 메서드에 `@Transactional`이 있습니다. 컨트롤러에서 여러 서비스 메서드를 조합하는 흐름(회원가입)은 하나의 트랜잭션이 아닙니다.

---

## 8. DB 스키마 상세 (`docs/db/ddl.sql`)

- **`roles`**(id, rolename UNIQUE, description): 초기 데이터 SYSTEM(1), ADMIN(2), USER(3)
- **`users`**:
  - 컬럼: username UNIQUE, password(BCrypt), displayname UNIQUE, profile_picture_path, email(기본 ''), role_id FK, active_session_jti, is_deleted, created_at·updated_at
  - FULLTEXT `idx_fulltext_displayname`(ngram)
  - 초기 데이터: `system` / 시스템 관리자 / role 1
- **`approval_requests`**(request_id, user_id **UNIQUE** FK CASCADE, req_message TEXT, assigned_admin_id FK→users, is_approved, requested_at, approved_at): 초기 데이터 (user 1, 승인 완료)
- **`blacklisted_tokens`**: token VARCHAR(512) UNIQUE, expires_at, blacklisted_at
- **`participants`**:
  - 컬럼: user_id FK **RESTRICT**(참가자가 있는 사용자는 물리 삭제 불가 → 탈퇴는 소프트 삭제), participant_name, birth_year SMALLINT, birth_month TINYINT CHECK 1~12, gender CHECK(MALE/FEMALE/OTHER), grade 기본 'NONE'
  - FULLTEXT `idx_fulltext_participant_name`(ngram)
- **`records`**: participant_id FK CASCADE, record_sequence TINYINT, file_path, mime_type VARCHAR(50), UNIQUE(participant_id, record_sequence)
- `CREATE DATABASE springboottemplate` 한 줄이 맨 위에 있습니다. 스크립트를 실행할 때는 DB를 선택한 뒤 실행해야 합니다.

---

## 9. 화면(프런트엔드) 구조

### 페이지와 조각
| URL | JSP | 비고 |
|---|---|---|
| `/` | `login.jsp` | `login.js`: 로그인, 아이디 기억하기 쿠키 `savedUsername`(30일), 가입·계정 찾기 모달 |
| `/dashboard` | `dashboard.jsp` | `_header`·`_sidebar`·`_footer` include(`jsp:param`으로 역할과 사진 경로 전달), 본문 `#main-content-area` |
| `/contents/approval` | 역할별 `system_content`/`admin_content`/`secure_content` | 사이드바의 '사용자 관리'. JS가 `system-approval`/`admin-approval`로 바꿔서 요청 |
| `/contents/statistics` | `statistics_content.jsp` | `initDataStatistics()` |
| `/contents/notice` | `notice_content.jsp` | 통계 화면 안의 링크로 진입. 하위 영역만 바꾸고 `pushState` |
| `/contents/profile` | `profile_content.jsp` | `initProfileEdit()` |
| `/contents/system-approval`, `/contents/admin-approval` | `system_content` / `admin_content` | `loadPendingAdmins()` / `loadPendingUsers()` |
| 그 밖의 name | `redirect:/dashboard` | |

- **`dashboard.js`의 `loadContent(targetUrl, title)`**가 조각 HTML을 받아 넣은 뒤 URL에 따라 위 초기화 함수(전역 `window.*`)를 부릅니다. 받은 조각의 `<script>`도 실행합니다.
- **사이드바** `_sidebar.jsp`:
  - 메뉴는 `<a data-content-url="/contents/...">`입니다.
  - USER에게는 `<c:if test="${param.userRole ne 'USER'}">`로 '사용자 관리'를 숨깁니다.
  - 역할별 JS/CSS(`admin.*`/`system.*`)는 `dashboard.jsp`의 `c:if`로 하나만 불러옵니다.
- **localStorage 키**:
  - `lastActiveMenuId`: 마지막으로 연 메뉴 복원
  - 통계 필터 `gradeFilter`/`startDate`/`endDate`/`searchKeyword`/`backPressed`: 공지 화면에서 뒤로 갔을 때 필터 복원
- **토큰**:
  - 브라우저가 HttpOnly 쿠키를 자동으로 보냅니다.
  - JS의 `getJwtTokenFromCookie()`는 `jwt=` 쿠키를 찾으므로 항상 빈 값이고, 그래서 헤더가 `Bearer `(빈 토큰)로 나갑니다. XHR이 헤더 값 끝의 공백을 잘라 `Bearer`만 전송되므로 `startsWith("Bearer ")` 조건에 걸리지 않고 쿠키 경로로 인증됩니다.
  - 401을 한곳에서 처리하는 코드가 없습니다. 각 error 콜백이 alert를 띄웁니다.
- **라이브러리**:
  - jQuery 3.7.1(CDN, SRI), Font Awesome 6.7.2(CDN)
  - `static/libs/daterangepicker/`에서 실제로 쓰는 것은 `moment.min.js`(2.24.0), `daterangepicker.js`, `daterangepicker.css`뿐입니다.
- **스타일**: 다크모드와 `@media` 반응형이 없습니다. 콘텐츠는 `1200px / max-width 90%`, 사이드바는 250px 고정, viewport는 `user-scalable=no`입니다.
- **XSS 관련**: 승인 목록(`admin.js`/`system.js`)과 통계 표(`statistics.js`)는 문자열을 이어 붙이거나 템플릿 리터럴로 HTML을 만들며 이스케이프하지 않습니다. 요청 메시지 전문 팝업만 `.text()`를 씁니다.

---

## 10. 설정·프로파일·로깅

| 키 | base (`application.yml`) | local | prod |
|---|---|---|---|
| `spring.profiles.active` | `local` | — | 실행 인자와 compose 환경변수로 지정 |
| `server.port` | 8080 | **8181** | (base) 8080 |
| 로그 레벨 | root INFO | root·패키지 DEBUG | (base) INFO |
| 메일·DB·업로드·로그·JWT | — | `${ENV}` 플레이스홀더 | `${ENV}` 플레이스홀더 |
| `jwt.expiration.web/mobile` | — | 3600000 / 86400000 | 같음 |
| `server.error.include-*` | exception true, stacktrace always | 같음 | (base) 상속 |
| `app.version` | 1.0.0 | 1.0.0 | (base) 1.0.0 |
| `springboot-template.release.version` | 1.000.000 | 1.000.000 | (base) 1.000.000 |

- **DB 드라이버**는 `net.sf.log4jdbc.sql.jdbcapi.DriverSpy`이고 URL은 `jdbc:log4jdbc:mysql://...` 형식입니다(`log4jdbc.log4j2.properties`). 주석 처리된 일반 `com.mysql.cj.jdbc.Driver` 설정도 남아 있습니다.
- **`logback-spring.xml`**:
  - 경로는 `FILE_LOG_DIR`, 없으면 `/tmp/logs/app`입니다.
  - 날짜와 10MB 단위로 롤링하고, gz 압축하며, 60일 보관합니다. `totalSizeCap`은 없습니다.
  - `springProfile` local/prod로 root 레벨과 appender를 나눕니다.
  - ⚠️ `jdbc.*` 로거는 프로파일 밖에 있습니다. `jdbc.sqltiming`=DEBUG라 prod에서도 바인딩된 SQL이 남습니다. `jdbc.resultsettable`은 두 번 정의돼 있고 그중 하나는 레벨 `ON`(유효하지 않음)입니다.
- **업로드 크기**: `spring.servlet.multipart.*` 설정이 없어 기본 1MB입니다(프로필 사진).
- **CORS** (`WebConfig`): `https://www.jaehoon.link`, `http://localhost:8181`, GET/POST/PUT/DELETE/OPTIONS, credentials 허용, maxAge 3600
- **Swagger**: `/swagger-ui.html`, `/v3/api-docs`, 인증 없이 열람 가능합니다. 모바일 API에만 `@Operation`/`@ApiResponse` 문서화가 붙어 있습니다.

---

## 11. 빌드·배포

### Gradle (`build.gradle`)
- 플러그인: `java`, `war`, Spring Boot 3.3.12, dependency-management 1.1.7. Java 21(source·target·toolchain)
- `bootWar { archiveFileName = 'springboot-template.war' }`, `jar { enabled = false }`. 내장 Tomcat을 `implementation`으로 포함한 실행형 WAR입니다(외부 Tomcat용 `providedRuntime`은 주석).
- Lombok과 configuration-processor는 `annotationProcessor`입니다. `compileOnly`가 `annotationProcessor`를 상속합니다.
- 테스트는 JUnit Platform입니다. `testImplementation 'ch.qos.logback:logback-classic:1.5.13'`을 명시적으로 추가했습니다.

### Docker (`Dockerfile`)
- **1단계**: `amazoncorretto:21`에서 gradle wrapper와 빌드 파일을 먼저 복사하고 `dependencies || true`로 캐시층을 만듭니다. 그다음 `src`를 복사하고 `bootWar -x test`를 실행합니다.
- **2단계**: `amazoncorretto:21`(JDK 전체)에 WAR만 복사하고, `EXPOSE 8080`, prod 프로파일, `Asia/Seoul`로 `java -jar app.war`를 실행합니다. `USER`와 `HEALTHCHECK`는 없습니다.

### Compose (`docker-compose.yml`)
- **`web`**:
  - 이미지 `${DOCKER_IMAGE_NAME}:${DOCKER_IMAGE_TAG}`, `SPRING_PROFILES_ACTIVE=prod`. 비밀값은 전부 `${VAR}`로 주입합니다.
  - 볼륨 `../share/uploads:/share/uploads`, `../share/logs/app:/share/logs/app`. 컨테이너 로그는 json-file 10m입니다.
  - `ports: - "8080"`은 호스트의 임의 포트로 공개됩니다(주석상 의도는 `expose`).
- **`nginx`**(1.29.3): 80/443을 열고 `nginx/nginx.conf`와 `ssl_certs/{도메인}/{fullchain,privkey}.pem`을 읽기 전용으로 마운트합니다.
- **`jenkins`**(`jenkins/jenkins:lts-jdk21`): privileged, root로 실행하고, 8081:8080과 50000 포트를 열며, `./jenkins_home`, 호스트 `docker.sock`, docker CLI를 마운트합니다.
- 공통 네트워크는 `app-network`(bridge)입니다. MySQL 서비스는 없습니다(운영은 AWS RDS).

### Jenkins (`Jenkinsfile`)
`docker build -t springboot-template:${BUILD_NUMBER}` → `docker save`로 tar 생성 → Secret text에서 SSH 자격증명 ID를 꺼내 `sshagent` → scp(StrictHostKeyChecking=no) → EC2에서 `docker load` → `docker compose up -d --no-deps web` → tar 삭제. 테스트 단계는 없습니다. `GIT_REPO_URL`·`GIT_BRANCH` 변수는 쓰이지 않습니다.

### Nginx (`nginx/nginx.conf`)
- 80 → 443 301 리다이렉트
- `www.jaehoon.link` → `http://web:8080`, `jenkins.jaehoon.link` → `http://jenkins:8080`(웹소켓, 타임아웃 900초)
- TLS 1.2/1.3, HSTS, `X-Frame-Options DENY`, `nosniff`, gzip. 로그는 stdout/stderr로 보냅니다.
- `client_max_body_size`가 없어 기본 1MB입니다.
- 앱은 `server.forward-headers-strategy: native`로 X-Forwarded 헤더를 반영합니다.

---

## 12. 테스트 현황

- 테스트는 `SpringBootTemplateApplicationTests.contextLoads()`(`@SpringBootTest`) 1건뿐입니다.
- **환경변수가 없으면 `Could not resolve placeholder 'JWT_SECRET'`로 실패**합니다. `.env`의 8개 변수를 주입하면 통과합니다(2026-12-02 확인, 로컬 MySQL 실행 중 상태).
- 단일 실행: `./gradlew test --tests "kr.co.jaehoon.springboottemplate.SpringBootTemplateApplicationTests"`
- 서비스 로직, 권한 판정, 매퍼 SQL, 화면 흐름은 자동 검증이 없습니다. CI(Jenkins)와 Dockerfile(`-x test`) 모두 테스트를 실행하지 않습니다.

---

## 13. 데드 코드 (수정 대상으로 착각하지 말 것)

| 대상 | 이유 |
|---|---|
| `MemberController`·`MemberService(Impl)`·`MemberDAO`·`MemberRepository`·`member*Mapper.xml`·`views/member/*.jsp` | `member_table`이 스키마에 없음. 학습용 샘플 잔재 |
| `HomeController`의 `/secure-page`·`/system-page`·`/admin-page` | 반환하는 뷰(`contents/*_page`)와 실제 파일 위치(`contents/old/`)가 달라 렌더링 불가 |
| `src/main/resources/static/**`, `src/main/resources/templates/**`, `views/error/4xx.jsp`·`500.jsp` | 참조 없음, Thymeleaf 미사용, 에러 화면은 `error/error.jsp`만 사용 |
| `JwtBlacklistService`의 메모리 블랙리스트 | DB 방식으로 대체됨 |
| `WebConfig`의 `/profiles/**` 리소스 핸들러 | `UserRestController`가 직접 파일을 응답(클래스 주석상 미사용) |
| `AuthRestController`의 주석 처리된 구 `mobileLogin`, `AuthenticationResponse` 클래스 | 현재 구현으로 대체됨 |
| `GlobalExceptionHandler`의 전체 예외 처리기 | 주석 처리됨 |
| `static/libs/daterangepicker/`의 `jquery.daterangepicker.min.js`·`moment.js`·`moment-with-locales*.js`·`daterangepicker.min.css` | 어떤 JSP도 참조하지 않음 |
| `dashboard.js`의 `checkScrollbarAndAdjustWidth` | 호출부가 모두 주석 |
