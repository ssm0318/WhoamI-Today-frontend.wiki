**2026-04-22** 전수 코드 감사 결과. 모든 Django 앱과 모든 프론트엔드 라우트를 체계적으로 검토했습니다.
파일 경로는 각 프로젝트 루트(`WhoamI-Today-backend/` 또는 `WhoamI-Today-frontend/`) 기준 상대 경로입니다.

---

## 평가 체계

모든 항목에 두 가지 독립적인 평가가 붙습니다:

**Detection Confidence (탐지 확신도)** — 해당 항목이 지정된 심각도에 해당하는 실제 버그라는 확신도.
- **H (높음)** — 실제 라인을 읽어 확인했고, 동작이 명백히 잘못됨. "의도된 것"으로 볼 여지 없음.
- **M (중간)** — 증거는 강하지만 *의도된* 동작일 수 있거나, 재현에 특정 조건이 필요함.
- **L (낮음)** — 추론 기반; 프로덕트/오너의 확인이 필요.

**Fix Confidence (수정 확신도)** — Claude가 최소한의 가이드로 주변 코드를 망가뜨리지 않고 자율적으로 수정 가능한 수준. 과거 자율 수정이 근본 원인을 놓치거나 주변을 깨뜨렸던 경험 때문에 의도적으로 보수적으로 부여.
- **🟢 안전** — 자체 완결적, 기계적, 부작용 가능성 거의 없음; 자율 수정 가능.
- **🟡 초안 후 검토** — 수정 패턴은 명확하지만 의미론/API 표면/공유 코드에 닿음; 커밋 전 사람 확인 필요.
- **🔴 자율 수정 금지** — 아키텍처, 프로덕트 결정, 인프라, 시크릿 로테이션, 또는 영향 범위 큼; Claude는 멈추고 물어야 함.

### 요약 표

| Fix Confidence | 항목 |
|---|---|
| 🟢 안전 | C5, C13, C17, C18, C21, C26, I25, I44, I46, I50, M3, M9, M16, M29, M1/M2 일부 — **~14개** |
| 🟡 초안 후 검토 | C1, C2, C16, C23, C25, I2, I3, I11, I12, I13, I14, I15, I16, I17, I20, I24, I27, I29, I42, I43, I45, I47, I52, I54, M1, M2, M4, M5, M8, M10, M11, M12, M14, M17, M18, M19, M22, M25, M26, M32, M33, M34 — **~42개** |
| 🔴 자율 수정 금지 | C3, C4, C6–C12, C14, C15, C19, C20, C22, C24, C27, C28, C29, C30, **C31, C32, C33, C34**, I1, I4, I5, I6, I7, I8, I9, I10, I18, I19, I21, I22, I23, I26, I28, I30, I31, I32, I33, I34, I35, I36, I37, I38, I39, I40, I41, I48, I49, I51, I53, I55, M6, M7, M13, M15, M20, M21, M23, M24, M27, M28, M30, M31 — **~67개** |

총 고유 항목: 약 123건 (critical 34개, 그중 4개는 버전 분기 관련 신규).

---

## 🔴 심각 (Critical)

### C1. 인증된 모든 사용자가 다른 사용자의 알림 읽음 처리 가능
- **파일:** `adoorback/notification/views.py:74-80`
- **내용:** `NotificationDetail.patch`가 `Notification.objects.filter(id__in=ids).update(is_read=True)` 실행 — `user=request.user` 필터 없음. 남의 알림 읽음 처리 + PATCH 응답에 내용 반환.
- **Detection:** H — 필터 부재 확인.
- **Fix Confidence:** 🟡 초안 후 검토 — `user=request.user` 필터 추가. 기계적이지만 관리자 툴이 cross-user 업데이트에 의존하지 않음을 확인 필요.

### C2. 번역 엔드포인트 인증 없음 (비용/DoS)
- **파일:** `adoorback/translate/views.py:10-32`
- **Detection:** H — `permission_classes` 부재 확인.
- **Fix Confidence:** 🟡 초안 후 검토 — `[IsAuthenticated]` + 길이 제한 + throttle 추가. 익명 플로우 없음을 확인 필요.

### C3. JWT 액세스 토큰 쿠키가 HttpOnly 아님
- **파일:** `adoorback/account/views.py:224-227, 409-412` + `settings/base.py:54`
- **Detection:** H — FIXME 주석 + 하드코딩 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 의도적으로 비활성화됨. 프론트엔드가 쿠키를 JS로 읽을 가능성 있음. JS 사용처 감사 후 secure 플래그와 함께 켜야 함.

### C4. ChatConsumer 멤버십 검증 안 함
- **파일:** `adoorback/chat/consumers.py:86-99`
- **Detection:** H — GroupChatConsumer와 비교하여 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 인증 중요 경로. 테스트 커버리지가 없음; 먼저 테스트 작성.

### C5. JwtAuthMiddleware NameError → WS 500
- **파일:** `adoorback/adoorback/middleware.py:56-58`
- **Detection:** H — Python 스코프 규칙.
- **Fix Confidence:** 🟢 안전 — print에서 `e` 제거 (또는 print 전체 삭제). 순수 데드코드 정리.

### C6. 프로덕션이 `runserver`로 실행 — WS 동작 불가
- **파일:** `docker-compose.production.yml:17-22` + `start.sh`
- **Detection:** H — compose + start.sh 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕션 배포 변경. 스테이징 스모크 테스트 + nginx 타임아웃 검증 필요.

### C7. Firebase `serviceAccountKey.json` 커밋됨
- **파일:** `adoorback/adoorback/serviceAccountKey.json` + `.gitignore:36`
- **Detection:** H — 파일 존재 + gitignore 경로 불일치.
- **Fix Confidence:** 🔴 자율 수정 금지 — Firebase 콘솔에서 키 로테이션 필요; git 히스토리 스크럽은 파괴적이며 당신의 조율 필요.

### C8. Dockerfile에 슈퍼유저 `admin/adminpassword` 하드코딩
- **파일:** `Dockerfile:52-54` + `start.sh:10-13`
- **Detection:** M — `.env` override 여부에 의존.
- **Fix Confidence:** 🔴 자율 수정 금지 — 혹시라도 해당 기본값이 프로덕션에 사용되었는지, 관리자 비밀번호 로테이션 필요.

### C9. Spotify 클라이언트 시크릿이 브라우저 번들에 포함
- **파일:** `src/key.ts:2-3` + `src/libs/SpotifyManager.ts`
- **Detection:** H — import 체인 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — (1) 시크릿 로테이션, (2) 백엔드 프록시 엔드포인트, (3) SpotifyManager 리팩터 필요.

### C10. 친한친구 체크인이 일반 친구에게 유출
- **파일:** `adoorback/account/serializers.py:550-559`
- **Detection:** H — 라인 읽음, 로직 명시적.
- **Fix Confidence:** 🔴 자율 수정 금지 — 데이터 가시성 의미론. 4 컴포넌트 × 4 가시성 × 3 뷰어 유형 조합에 대한 테스트 필요.

### C11. 차단한/차단된 사용자 서로 프로필 열람 가능
- **파일:** `adoorback/account/views.py:636-643` + `serializers.py:404-425`
- **Detection:** H — 필터 부재 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정 필요 (hard-404, 편집된 뷰, 또는 "사용자 이용 불가"?).

### C12. Like/Comment/Reaction 생성에서 audience 검사 없음
- **파일:** `adoorback/like/views.py:14-38`, `adoorback/comment/views.py:17-40`, `adoorback/reaction/views.py:44-54`
- **Detection:** H — 3개 뷰 모두 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 3개 뷰 × 5개 콘텐츠 타입. 패턴은 명확하지만 per-type 회귀 커버리지 필요.

### C13. 응답 생성 NameError (`_` 미import)
- **파일:** `adoorback/qna/serializers.py:57`
- **Detection:** H — grep으로 import 부재 확인.
- **Fix Confidence:** 🟢 안전 — import 추가. 순수 추가. (only_me를 실제로 허용할지는 별개 프로덕트 결정 — 🔴.)

### C14. 프론트엔드가 `/default/` 친구 요청 엔드포인트 호출 (404)
- **파일:** `src/utils/apis/user.ts:341, 406, 439` + `FriendStatus.tsx:99, 181`
- **Detection:** H — 양쪽 urls.py 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정: 백엔드 구현 vs 프론트 브랜치 삭제?

### C15. `/notes/<id>/default/` 및 `/likes/` 없음 (404)
- **파일:** `src/utils/apis/note.ts:25, 117-123`, `routes/notes/NoteDetail.tsx:39`, `routes/Likes.tsx:35`
- **Detection:** H — 테스트 단언으로 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정.

### C16. 메시지 카운터 파싱 — 10개 이상에서 첫 자리만
- **파일:** `adoorback/chat/models.py:247-251`
- **Detection:** H — 문자열 슬라이싱 명확.
- **Fix Confidence:** 🟡 초안 후 검토 — 빠른 수정은 regex `\d+`; 올바른 수정은 Notification에 integer 필드 + 마이그레이션. 전략 선택 필요.

### C17. `timezone.timedelta` AttributeError
- **파일:** `adoorback/notification/models.py:113-122`
- **Detection:** H — Django 문서 확인.
- **Fix Confidence:** 🟢 안전 — `datetime.timedelta(...)`로 교체 + import 추가. 단, C16 코드 경로를 재활성화하므로 같은 PR에서 C16도 수정.

### C18. `NotificationSerializer`가 null `message_en`에서 크래시
- **파일:** `adoorback/notification/serializers.py:42`
- **Detection:** H — 모델 마이그레이션 + 코드 읽음.
- **Fix Confidence:** 🟢 안전 — `(obj.message_en or '').endswith(...)`. 방어적 하위 호환.

### C19. Ver.Q가 Ver.W 기능 URL로 접근 가능
- **파일:** `src/index.tsx:87-106` + `constants/featureFlag.ts:42, 60`
- **Detection:** H — 라우트 등록 확인 + 가드 부재 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 아키텍처: `<FeatureFlagGuard>` 래퍼 + 백엔드 permission class. 회귀 영역 넓음.

### C20. WS 재연결 루프
- **파일:** `Chat.tsx:141-159, 181-186`, `GroupChat.tsx:103-151`, `useChatSocketProvider.ts:47-107`
- **Detection:** H — 의존성 체인 추적.
- **Fix Confidence:** 🔴 자율 수정 금지 — 채팅 provider는 미묘함; 이전의 메시지 순서/타이핑/리액션 수정이 이에 의존. 회귀 위험 높음.

### C21. 첫 로그인 리다이렉트 no-op
- **파일:** `src/utils/apis/user.ts:67-69`
- **Detection:** H — React Router 문서 + 라인 검사.
- **Fix Confidence:** 🟢 안전 — `return` 추가. 한 단어 변경.

### C22. `CheckInEdit`가 thought+mood 가시성 묶음
- **파일:** `src/routes/check-in/CheckInEdit.tsx:84-86, 123, 241`
- **Detection:** H — 라인 읽음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정: `/check-in/edit` 삭제(M2에 따르면 dead일 수 있음) vs 토글 분리?

### C23. Content report — unknown type 500 / 누락 시 조용한 201
- **파일:** `adoorback/content_report/views.py:21-29`
- **Detection:** H — 로직 추적.
- **Fix Confidence:** 🟡 초안 후 검토 — DRF serializer 검증 추가. API 계약 확인 필요.

### C24. 자기 자신 신고 가능
- **파일:** `adoorback/user_report/views.py:22-28` + `models.py:42-60`
- **Detection:** H — 가드 부재.
- **Fix Confidence:** 🔴 자율 수정 금지 — 테스터의 self-report 데이터가 이미 있을 수 있음. 가드 + 클린업 마이그레이션 계획 필요.

### C25. 댓글/응답 시그널이 한 참여자에 막힘
- **파일:** `comment/models.py:138-139, 182-183`, `qna/models.py:262`
- **Detection:** H — 루프 의미론 명확.
- **Fix Confidence:** 🟡 초안 후 검토 — `return` → `continue`가 명백히 옳지만 알림 전달이 중요 기능이라 두번째 확인 원함.

### C26. 사용자 태그 파서 `@!` 크래시
- **파일:** `adoorback/utils/helpers.py:23`
- **Detection:** H — 정규식 API 지식.
- **Fix Confidence:** 🟢 안전 — `if match := ...:` 가드 추가. 유효 입력에 대한 동작 변화 없음.

### C27. 누구나 `@tag` 가능 (친구 관계 검사 없음)
- **파일:** `adoorback/utils/helpers.py:11-30` + `comment/views.py:29-36`
- **Detection:** H — 뷰 + 헬퍼 읽음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정 (비친구 태그 허용?).

### C28. CORS/보안 쿠키 플래그 주석 처리됨
- **파일:** `adoorback/adoorback/settings/production.py:32-38`
- **Detection:** H — 설정 읽음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 잘못된 값이면 모든 사용자 로그아웃. 스테이징 먼저.

### C29. 되돌릴 수 없는 `0002_cleanup_old_apps.py`
- **파일:** `adoorback/chat/migrations/0002_cleanup_old_apps.py:39-55`
- **Detection:** H — SQL 읽음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 이미 프로덕션에 적용됨; 지금 수정은 위험 (Django가 재적용 안 함). 문서 + 향후 가드가 최선.

### C30. Redis/Postgres/web 포트 공개
- **파일:** `docker-compose.production.yml:10-11, 57, 77`
- **Detection:** M — AWS 보안 그룹 상태에 의존.
- **Fix Confidence:** 🔴 자율 수정 금지 — `expose:`로 전환 시 호스트 측 툴(백업, SSH psql)이 깨질 수 있음. 먼저 검증.

### C31. Ver.Q feature flag가 스펙에서 ON이어야 하는데 OFF
- **파일:** `WhoamI-Today-frontend/src/constants/featureFlag.ts`
- **내용:** Ver.Q2 스펙(사용자 제공)상 `CHECK_IN`, `PERSONA`, `QUESTION_RESPONSE_FEATURE`, `POST_VISIBILITY_DEFAULT_CLOSE_FRIEND` 모두 Ver.Q에서 TRUE여야 하지만 코드는 FALSE. `FRIEND_LIST` vs `FRIEND_FEED`도 스펙의 "modified profile-list feed" 표현 기준 불명확. C19의 *반대*: C19는 "Ver.Q가 URL로 Ver.W 기능 접근", C31은 "Ver.Q가 원래 가져야 할 기능을 사용 못 함".
- **Detection:** M — 제공된 스펙이 권위 있다는 전제; 코드 확인은 H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 최종 플래그 매트릭스는 프로덕트 결정. 또한 Ver.Q 백엔드가 실제로 해당 기능을 서빙하는지, 프론트엔드 데이터 shape이 일치하는지 확인 필요.

### C32. 프론트엔드가 `/api/q/`를 전혀 호출 안 함 — Ver.Q가 Ver.W shape 데이터 수신
- **파일:** `src/utils/apis/user.ts`, `note.ts`, `responses.ts` 등 모든 API 모듈.
- **내용:** 백엔드는 `/api/q/user/`, `/api/q/notes/`, `/api/q/qna/`에 단순화된 shape(리액션 없음, `share_type` 없음) 제공. 프론트 axios는 항상 `/api/` 호출. 올바르게 게이트된 Ver.Q 사용자도 Ver.W 응답 shape 수신.
- **Detection:** H — grep으로 프론트 `/api/q/` 미사용 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 크로스 커팅: `currentUser.current_ver`에 따라 엔드포인트 선택하는 axios/API 레이어 필요 + 버전별 TS 타입 변형. 대규모 리팩터.

### C33. 백엔드가 엔드포인트에서 `current_ver` 강제하는 경우 거의 없음
- **파일:** 거의 모든 `views.py`. 강제 사이트 2곳만 발견: `adoorback/check_in/views.py:40-47` (subscribe `version_w` 게이트), `adoorback/account/serializers.py:687-690` (크로스 버전 친구 요청 차단).
- **내용:** Ver.Q 유저가 Ver.W 뷰에 도달(C19 통해) 또는 curl 호출 시 서버 버전 체크 없이 Ver.W 응답 수신. 권한은 UI 라우팅뿐 아니라 서버에서도 강제 필요.
- **Detection:** H — 백엔드 `views*.py`에 `current_ver` / `version_w` / `version_q` grep 결과 거의 없음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 아키텍처: DRF permission class `IsVersion('version_w')` 추가 후 뷰별 적용. 잘못 구성 시 정당한 Ver.W 트래픽 차단 위험.

### C34. `swap_versions` 관리 커맨드 미감사
- **파일:** 추정 `WhoamI-Today-backend/adoorback/account/management/commands/swap_versions.py` (사용자 QA 리스트 언급; 이번 감사에서 읽지 않음).
- **내용:** 이 커맨드는 라이브 유저의 `current_ver`를 변경하고 `ver_changed_at`를 설정. 다음 사항 미확인: (a) 모든 유저에 `ver_changed_at` 설정, (b) 스왑 후 알림 필터 올바른지, (c) 친구 관계 유지, (d) 게시물/체크인 유지, (e) superuser 제외, (f) 캐시된 feature 플래그가 클라이언트에서 업데이트. 위험도 높은 데이터 마이그레이션.
- **Detection:** L — "미감사"로 플래그; 확정된 버그 아님. 영향 범위 때문에 다음 실행 전 검토 필요.
- **Fix Confidence:** 🔴 자율 수정 금지 — 먼저 커맨드 자체 감사. 실행이 파괴적; 자율 시도 금지.

---

## 🟠 중요 (Important)

### I1. `/chat/requests` 프론트엔드 화면 없음
- **파일:** `adoorback/chat/models.py:291` + `src/index.tsx`
- **Detection:** H — grep 확인.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 스코프.

### I2. 중복 FriendRequest → 500
- **파일:** `adoorback/account/views.py:1708-1718`
- **Detection:** H — unique 제약 + try/except 부재.
- **Fix Confidence:** 🟡 초안 후 검토 — `try/except IntegrityError` 또는 `get_or_create`. 기계적.

### I3. 없는 요청 삭제 500
- **파일:** `adoorback/account/views.py:1741-1744, 1759-1761`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `get_object_or_404`로 교체. 기계적.

### I4. `MessageSearch` 그룹 메시지 제외
- **파일:** `adoorback/chat/views.py:454-458`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — `| Q(members=user)` 추가 + list()에서 `is_group` 처리; `opponent.id` 크래시 위험.

### I5. `MessageList.list` 이중 페이지네이션
- **파일:** `adoorback/chat/views.py:91-106`
- **Detection:** M — 현재 동작하지만 취약.
- **Fix Confidence:** 🔴 자율 수정 금지 — 페이지네이션 부작용 미묘; 집중 재작업 필요.

### I6. 채팅 목록 N+1
- **파일:** `adoorback/chat/serializers.py:121-155`, `views.py:47-50`, `account/models.py:493-514`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — annotation 재구성; 벤치마크 필요.

### I7. `get_or_create_chat_room` 역방향 쌍 경합
- **파일:** `adoorback/chat/models.py:212-217, 59-72`
- **Detection:** M — 재현 없음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 동시성; `select_for_update` + 테스트 필요.

### I8. `handleRequestChat`가 실패/auto_accepted 무시
- **파일:** `src/components/header/user-header/UserHeader.tsx:36-45`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 각 분기 UX 결정 필요.

### I9. 채팅 이미지 크기/MIME 검증 없음
- **파일:** `src/components/chat/chat-message-input/ChatMessageInput.tsx:181-192` + `adoorback/chat/models.py:90`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트: 크기 상한, MIME 화이트리스트 결정.

### I10. `MessageList.perform_create`가 요청 게이트 우회
- **파일:** `adoorback/chat/views.py:115-128`
- **Detection:** M — 의도적일 가능성.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정.

### I11. 이미지-only / 미션 노트가 프론트 버튼에 차단됨
- **파일:** `src/components/note/new-note-header/NewNoteHeader.tsx:73`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `canPost`에 이미지 존재도 포함. 미션 vs 사진 스펙 정렬 필요.

### I12. 응답 생성이 await 전에 `/my`로 이동
- **파일:** `src/routes/responses/NewResponse.tsx:108-137`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — NewNoteHeader 패턴으로 재정렬. 기계적이지만 제출 플로우에 닿음.

### I13. `CheckInDescription` 50자 vs 백엔드/ThoughtEditor 100자
- **파일:** `src/components/check-in/check-in-edit/check-in-description/CheckInDescription.tsx:46`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 100으로 변경. `/check-in/edit`이 데드일 수 있음에 주의.

### I14. Un-ping 알림 미삭제
- **파일:** `adoorback/check_in/views.py:395-413` + `models.py:236-273`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — CheckInReact 패턴 사용; KO+EN + GenericRelation 처리.

### I15. Ping `redirect_url` 항상 `/check-in/`
- **파일:** `adoorback/check_in/models.py:269-271`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 컴포넌트별 딥링크. 간단.

### I16. `CheckInEdit` mood 1개만
- **파일:** `src/routes/check-in/CheckInEdit.tsx:231-233, 64-66`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — C22 (라우트 유지 여부) 결정에 따름.

### I17. readers `.add()` + `.save()` 재귀 시그널
- **파일:** `note/models.py:172-173`, `qna/models.py:276-277`, `check_in/models.py:277-282`
- **Detection:** H — 시그널 체인 추적.
- **Fix Confidence:** 🟡 초안 후 검토 — 중복 `.save()` 제거. 재발화에 의존하는 코드 없음을 확인.

### I18. 응답 시그널 단락 — C25 참조.
- **Detection:** H.
- **Fix Confidence:** 🟡 C25 수정 배치의 일부.

### I19. `UserNoteList` O(N) `is_audience`
- **파일:** `adoorback/account/views.py:662-664, 680-682`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 벌크 체크로 재구성; 벤치 필요.

### I20. `get_like_reaction_user_sample` N+1
- **파일:** `note/serializers.py:120-123`, `qna/serializers.py:87-91`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `User.objects.filter(id__in=...)`로 벌크 조회. 직관적.

### I21. `NoteComments.list` nested union
- **파일:** `adoorback/note/views.py:66-85`, `qna/views.py:93-112`
- **Detection:** M.
- **Fix Confidence:** 🔴 자율 수정 금지 — 페이지네이션+union 재구조; 테스트 먼저.

### I22. `select_daily_questions` cron 매 분
- **파일:** `adoorback/qna/cron.py:9`, `algorithms/data_crawler.py:14-28`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — "항상 실행" 의도일 수 있음; 프로덕트 확인.

### I23. (C17과 동일)

### I24. `QNoteSerializer` 검증 누락
- **파일:** `adoorback/note/serializers_q.py:11-35`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `NoteSerializer`의 `validate` 복사.

### I25. `InteractionSerializer.get_type` return ValidationError
- **파일:** `adoorback/like/serializers.py:62`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — `return` → `raise`.

### I26. 비밀번호 검증 너무 엄격
- **파일:** `adoorback/adoorback/settings/base.py:191-198`
- **Detection:** M — 프로덕트 판단.
- **Fix Confidence:** 🔴 자율 수정 금지 — 최종 정책 프로덕트 결정.

### I27. 회원가입 → 프로필 편집 → 위젯 가이드 부재
- **파일:** `src/routes/sign-up/NotiSettings.tsx:58-63`
- **Detection:** M — 위젯 가이드 페이지 구현 여부 불명확.
- **Fix Confidence:** 🟡 초안 후 검토 — 디자인 있으면 중간 리다이렉트; 페이지 새로 빌드해야 하면 🔴.

### I28. Connection upgrade_time 잘못된 쪽
- **파일:** `adoorback/account/models.py:939-948` + `Connection.save`
- **Detection:** M — 일반적 케이스(requester.id < requestee.id)에선 문제없을 수 있음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 동시성+순서; 먼저 테스트.

### I29. 계정 삭제 이메일 충돌
- **파일:** `adoorback/account/views.py:1096-1104`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `uuid` 접미사 사용; 과거 행 정규화 시 마이그레이션 필요.

### I30. 파일시스템 세션, 볼륨 없음
- **파일:** `adoorback/adoorback/settings/base.py:270-271`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 세션 백엔드 변경은 프로덕션 동작 변화.

### I31. Nginx `whoami.gina-park.site` 인증서/블록 부재
- **파일:** `docker/nginx/conf.d/whoami.conf:19, 46`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — LE 발급 + DNS 필요; 배포 측.

### I32. `/media/` autoindex + HTTP 서빙
- **파일:** `docker/nginx/conf.d/whoami.conf:32-35, 67-71`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 인프라 설정.

### I33. `collectstatic` 미실행
- **파일:** `start.sh`, `urls.py:56-59`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 배포 측 변경 + nginx alias.

### I34. base.py `CHANNEL_LAYERS` None 주입
- **파일:** `adoorback/adoorback/settings/base.py:174-186`
- **Detection:** M.
- **Fix Confidence:** 🔴 자율 수정 금지 — base/prod의 dict vs list 폼 통일 필요.

### I35. `requirements.txt` `>=` 사용
- **파일:** `adoorback/requirements.txt`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — `==` 핀은 그래프 해결 + pip-audit + 테스트 필요.

### I36. Dockerfile `COPY .env*`
- **파일:** `Dockerfile:34`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — `env_file:`이 모든 곳에 연결되었는지 확인 필요.

### I37. Visitor IP/UA 영구 저장
- **파일:** `adoorback/tracking/middleware.py:88-113`, `models.py:20-38`
- **Detection:** M — GDPR 리스크.
- **Fix Confidence:** 🔴 자율 수정 금지 — 정책 결정.

### I38. 번역 캐시/디바운스 없음
- **파일:** `src/components/_common/content-translation/ContentTranslation.tsx:19-31`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 백엔드/프론트 캐시 전략 먼저.

### I39. Axios 401/언어 인터셉터 없음
- **파일:** `src/utils/apis/axios.ts:1-34`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 모든 요청에 닿음; 영향 범위 큼.

### I40. `PROD_BASE_URL` 하드코딩
- **파일:** `src/utils/apis/axios.ts:5`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — craco + Docker env 플러밍; 배포 조율.

### I41. `useBoundStore` `useShallow` 없이 (78곳)
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 다수 파일 리팩터; 렌더링 의미 변화.

### I42. `search.svg` 누락
- **파일:** `src/components/_common/search-input/SearchInput.tsx:58`, `check-in-spotify-search-input/CheckInSpotifySearchInput.tsx:21`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `search_black`로 교체 또는 신규 에셋 추가.

### I43. `Share.tsx` 하드코딩 hex + 영어 라벨
- **파일:** `src/routes/share/Share.tsx:68, 70, 77, 90, 92, 100, 130`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 토큰 + i18n 변환; 간단하지만 시각에 영향.

### I44. `Header.tsx` `/my/pings` case
- **파일:** `src/components/header/Header.tsx:29-30`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — case 삭제.

### I45. UserTag Note 미지원
- **파일:** `adoorback/user_tag/models.py:72-87` + `comment/models.py:197`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — Note로 시그널 확장; 의미 결정 필요.

### I46. `UserTagSerializer.validate` 크래시 (잠재)
- **파일:** `adoorback/user_tag/serializers.py:12-17`
- **Detection:** H — 현재 read-only라 잠재.
- **Fix Confidence:** 🟢 안전 — 깨진 `len(...)` 체크 제거; 프로덕션 영향 없음.

### I47. 신고 엔드포인트 rate limit 없음
- **파일:** `adoorback/content_report/views.py`, `user_report/views.py`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — DRF `UserRateThrottle` 추가. 속도 값 결정 필요.

### I48. Playlist POST/DELETE 부재
- **파일:** `adoorback/playlist/urls.py:4-6`, `src/utils/apis/playlist.ts:17-26`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트: playlist 앱 연결 vs 삭제?

### I49. Playlist 피드 N+1 + random
- **파일:** `adoorback/playlist/views.py:83-87, 154`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — I48에 의존.

### I50. `ALLOWED_HOSTS` 정규식 문자열
- **파일:** `adoorback/adoorback/settings/production.py:56`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — 정규식 문자열 제거 (`.gina-park.site` 와일드카드가 이미 있음).

### I51. Ver.Q가 Discover/Update/Questions 접근 — C19 참조.
- **Detection:** H.
- **Fix Confidence:** 🔴 C19 수정의 일부.

### I52. `FriendsFeed` 비-shallow 셀렉터
- **파일:** `src/routes/friends/FriendsFeed.tsx:22-25`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `useShallow` 래핑 또는 미사용 `myProfile` 제거. 로컬 수정.

### I53. `SCREEN_WIDTH` 모듈 로드 시 캡처
- **파일:** `src/constants/layout.ts:6-7`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 훅으로 전환은 모든 `FixedFullScreen` 소비자에 영향; 집중 마이그레이션 원함.

### I54. 이모지 리액션 피커 클립
- **파일:** `src/components/chat/chat-message-item/ChatMessageItem.tsx:61-79`
- **Detection:** M — 첫 메시지 + 키보드 시 재현.
- **Fix Confidence:** 🟡 초안 후 검토 — 뷰포트 clamp 추가; iOS+Android 키보드에서 수동 검증 필요.

### I55. Slack 리포트 미해결 이슈들
- 미션 포스팅 텍스트(I11), 1:1 탭 배지 stale, 푸시 텍스트+이미지, 리액션 팝업 clipped (I54), 위젯 검정/단일, 더보기 handle, 사이드바 깨짐.
- **Detection:** 항목별 다양.
- **Fix Confidence:** 🔴 자율 수정 금지 — 각각 개별 조사 필요.

---

## 🟡 사소 (Minor)

### M1. 디버그 `print`/`console.log`
- **위치:** 여러 곳 (영문판 참조).
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 대부분 안전하게 삭제 가능; `ChatMessageInput:165`(오류 브랜치)는 의도적 텔레메트리일 수 있어 유지/로거 전환 결정. cron print는 "job ran" 마커일 가능성.

### M2. 데드 라우트/고아 코드
- 프론트 11개 라우트, 아이콘 export, `useRedirectGuard`, 빈 `user_tag/admin.py`, 주석 처리 URL, 미사용 `TranslateResponse`, 중복 `return qs`.
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 삭제는 기계적이나 QR 코드/푸시/딥링크 확인 필요. 한줄 정리(중복 `return qs`)는 🟢.

### M3. `ChatRoomOpponent.unread_count` 미사용
- **파일:** `src/models/chat.ts:3-10`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — optional 또는 제거.

### M4. `ChatList` 중복 close 리스너
- **파일:** `src/routes/chat/_hooks/useChatListSocket.ts:51-70`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 하나 제거; 재연결 경로에 닿음.

### M5. `UserHeader.unreadCount` 미전달
- **파일:** `src/components/header/user-header/UserHeader.tsx:62-77`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — prop 제거 또는 스토어에서 연결.

### M6. 그룹 handleLeave WS 브로드캐스트 없음
- **파일:** `adoorback/chat/views.py:569-585`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — consumer 메시지 계약에 닿음.

### M7. 그룹 푸시 알림 미발송
- **파일:** `adoorback/chat/models.py:237-239`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정.

### M8. NoteImage HARD vs Note SOFT
- **파일:** `adoorback/note/models.py:158, 176-179`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — 삭제 의미 정렬.

### M9. `Note.visibility` TS 단수
- **파일:** `src/models/post.ts:117`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — 타입을 배열로 변경.

### M10. `ReactionList.get_queryset` audience 없음
- **파일:** `adoorback/reaction/views.py:40-42`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — C12 배치에 포함.

### M11. `/me/` chips N+1
- **파일:** `adoorback/account/serializers.py:126-132, 305-402`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — Python 그룹화 패턴; 벤치 원함.

### M12. 벌크 읽음이 per-note `.add()`
- **파일:** `adoorback/account/views.py:1949-1953, 1976-1979`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `add(*notes)`. 기계적.

### M13. `TIME_ZONE='America/Los_Angeles'`
- **파일:** `adoorback/adoorback/settings/base.py:214`
- **Detection:** L — 의도적일 수 있음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정; cron 시간 영향.

### M14. `TimedRotatingFileHandler` backupCount 없음
- **파일:** `adoorback/adoorback/settings/base.py:307-338`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `backupCount=30` 추가.

### M15. 프론트 Dockerfile env ARG 없음
- **파일:** `WhoamI-Today-frontend/Dockerfile:1-25`
- **Detection:** M.
- **Fix Confidence:** 🔴 자율 수정 금지 — 배포 조율.

### M16. `UserFollowStatus` 미제공 필드
- **파일:** `src/models/user.ts:32-37`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — 4개 필드 제거 (또는 optional).

### M17. 채팅 라우팅 불일치
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — param 이름 변경 + 라우트 삭제; 외부 링크 확인.

### M18. `ChatMessageInput.userId`가 그룹에선 roomId
- **파일:** `src/components/chat/chat-message-input/ChatMessageInput.tsx:89, 156-157`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — prop 이름 변경; 호출자에 영향.

### M19. `EmojiReactionList` 임계/슬라이스 불일치
- **파일:** `src/components/reaction/emoji-reaction-list/EmojiReactionList.tsx:11-14, 32`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — 오버플로 동작 스펙 필요.

### M20. `CreateGroupChat` 3+ UI vs 2+ 백엔드
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트 결정.

### M21. Docker 위생
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — Python 업그레이드는 프로젝트 전반; non-root는 디렉토리 권한 확인.

### M22. `DB_HOST`=`localhost`
- **파일:** `adoorback/adoorback/settings/production.py:19`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — `'db'`로 변경. `.env` override 확인 먼저.

### M23. nginx unlock 키 커밋
- **파일:** `docker/nginx/conf.d/whoami.conf`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 키 로테이션 후 업데이트.

### M24. cron `--force`
- **파일:** `adoorback/cron/crontab_jobs:3-6`
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 스케줄링 의미 변화.

### M25. `UserReport.post_save` 두 쿼리
- **파일:** `adoorback/user_report/models.py:57-60`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — 마이너 perf; 기계적.

### M26. `Pageview` 인덱스 없음
- **파일:** `adoorback/tracking/models.py:77-93`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — `indexes = [...]` + 마이그레이션.

### M27. `get_ip_address` `X-Forwarded-For` 신뢰
- **파일:** `adoorback/tracking/utils.py:6-22`
- **Detection:** M.
- **Fix Confidence:** 🔴 자율 수정 금지 — 보안 민감; 인프라 지식 필요.

### M28. `@ts-ignore`/`as any` 10개 파일
- **Detection:** H.
- **Fix Confidence:** 🔴 자율 수정 금지 — 사이트별 분석 필요.

### M29. Tab 타입 `'my'` 미사용
- **파일:** `src/components/tab/Tab.tsx:13`
- **Detection:** H.
- **Fix Confidence:** 🟢 안전 — 타입 variant 제거.

### M30. 두 reset-password 경로
- **Detection:** M — 의도적일 수 있음.
- **Fix Confidence:** 🔴 자율 수정 금지 — 프로덕트.

### M31. `CreateGroupChat` 3+ (M20과 동일)

### M32. `TMI_OF_THE_DAY` 특수 검증 없음
- **파일:** `adoorback/note/serializers.py:86-91`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — 프로덕트 원할 경우 검증 추가.

### M33. `ContentReport.__str__` 삭제 target 크래시
- **파일:** `adoorback/content_report/models.py:28-29`
- **Detection:** H.
- **Fix Confidence:** 🟡 초안 후 검토 — null 가드 추가. Admin 전용 영향.

### M34. Song 아카이브 엣지 케이스
- **파일:** `adoorback/check_in/models.py:83`, `check_in/views.py:258-273`
- **Detection:** M.
- **Fix Confidence:** 🟡 초안 후 검토 — 첫 CheckIn에서 `song_updated_at` 초기화; 테스트 필요.

---

## 권장 Top-5 다음 조치

자율 수정을 시작하려면 🟢 세트부터:

**🟢 작은 PR로 배치 가능** (약 10개):
C5, C13, C17, C18, C21, C26, I25, I44, I50, M3 — 추가로 M9/M16/M29 + 중복 `return qs` (M2 일부).

그 후 🟡 — Claude가 초안 작성, 당신 검토 — 로 넘어가면 C16, C25, I2, I3, I11–I17, I42, M1–M2 정리에 영향.

🔴 세트는 당신의 손에 두거나 계획된 엔지니어링 이니셔티브로 — 자율 수정에는 안전하지 않습니다.
