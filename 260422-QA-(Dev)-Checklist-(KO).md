**2026-04-22** 전수 코드 감사 기반.
기능 영역별 end-to-end 검증 단계로 구성.
⚠️ 표시는 이미 알려진 버그 — 자세한 내용은 `CURRENT-ERRORS-KO.md` (괄호 안 ID 참조).

---

## 0. 커밋/배포 전 위생

### 빌드
- [ ] `source ~/.nvm/nvm.sh && nvm use 18 && npx craco build` 통과
- [ ] 변경된 파일에 `npx prettier --write` 실행
- [ ] 백엔드: `python manage.py makemigrations --check` (미반영 모델 변경 없음)
- [ ] 백엔드: `python manage.py migrate` 성공
- [ ] 프로덕션 경로에 `console.log` / `print` 추가된 것 없음 (커밋 전 grep)

### API 동기화
- [ ] 새 프론트엔드 API 호출마다 백엔드 URL+view 존재
- [ ] Serializer 필드 이름/타입이 TypeScript interface와 일치
- [ ] 선택 필드는 `null=True, blank=True` 또는 프론트가 전송
- [ ] DRF `read_only_fields`를 서버 생성 필드(id, user, timestamp)에 설정

### 상태 관리
- [ ] 렌더 경로 스토어 접근은 반응형 셀렉터 사용, `.getState()` 금지
- [ ] 객체 반환 셀렉터는 `useShallow(...)`로 래핑 (I41 참조)
- [ ] ID 비교는 `Number(a) === Number(b)` (API가 문자열 반환할 수 있음)
- [ ] WebSocket `useEffect` deps에 전체 프로필 객체 금지 (`.id` 사용)

### 레이아웃
- [ ] 고정 위치 요소는 `left: 50%; transform: translateX(-50%); max-width: 500px`
- [ ] `Typo` 클릭은 `<button>`으로 래핑 (Typo는 onClick/style 미지원)
- [ ] `SCREEN_WIDTH`/`SCREEN_HEIGHT` 소비자가 리사이즈 시 업데이트된다고 가정하지 않음 (I53)

---

## 1. 인증 & 회원가입

### 회원가입 플로우
- [ ] 이메일 인증이 end-to-end 동작
- [ ] 이메일 중복 확인 (`POST /api/user/signup/email/`)
- [ ] 유저네임 중복 확인 (`POST /api/user/signup/username/`)
- [ ] 비밀번호 유효성 검증 (`POST /api/user/signup/password/`)
- [ ] 생년월일 입력
- [ ] 초대자 생년월일 입력
- [ ] 가입 후 신규 유저 레코드의 `current_ver`/`user_group`이 할당된 코호트에 맞게 설정됨
- [ ] ⚠️ 비밀번호 검증이 숫자+대문자+소문자+심볼 모두 요구 (I26) — 스펙과 정렬 (최소 4자 요청)
- [ ] ⚠️ 가입 → 프로필 편집 → 위젯 설치 가이드 (I27 — 현재 `/friends` 또는 `/feed`로 이동, 위젯 가이드 없음)
- [ ] "완료" 버튼 즉시 활성화 (프로덕트 요청)
- [ ] `has_changed_pw=false` 신규 사용자는 `/settings/reset-password?first_login=true`로 리다이렉트 (⚠️ C21 — 리다이렉트가 no-op)

### 로그인 / 세션
- [ ] 로그인 시 `access_token` 쿠키 세팅
- [ ] ⚠️ 쿠키가 HttpOnly 아님 (C3 FIXME) — JS가 토큰 읽을 수 있어 XSS = 완전 탈취
- [ ] WebSocket 인증에 JWT 사용 (`?token=` 쿼리 파라미터)
- [ ] 잘못된/만료 토큰: WS가 403으로 닫힘, 500 NameError 아님 (⚠️ C5)
- [ ] 새로고침 후 세션 유지
- [ ] 로그아웃이 쿠키 제거하고 `/signin`으로 이동
- [ ] 어떤 API 호출에서 401: 전역 인터셉터가 `/signin`으로 이동 (⚠️ I39 — 현재 글로벌 핸들러 없음)

### 비밀번호 재설정
- [ ] `/settings/reset-password?first_login=true` (인증) 동작
- [ ] `/reset-password/:id/:token` (비인증) 동작
- [ ] 약한 비밀번호가 필드 오류 반환, 500 아님

---

## 2. 계정 & 프로필

- [ ] `/me/` 엔드포인트: 쿼리 카운트 확인 (현재 칩 7개 + 프로필 8-10개 — I11, M11)
- [ ] 프로필 이미지 업로드가 이전 파일 삭제; 새 해시 저장
- [ ] 사용자명 편집: `username_history` 업데이트, 기존 알림의 `redirect_url` 재작성
- [ ] 사용자명 편집이 `@` / `.` / 20자 이상 거부
- [ ] `interests_friends_only` / `persona_friends_only` / `pronouns_friends_only` / `bio_friends_only`가 타인에게 숨김
- [ ] ⚠️ 차단한 사용자(UserReport)가 상대 프로필 열람 불가 (C11 — 현재 가능)
- [ ] ⚠️ 차단 사용자가 `UserSearch` 결과에서 제외 (C11 연장)
- [ ] `/me/chips/` 카테고리 업데이트가 해당 카테고리만 교체
- [ ] 커스텀 칩 제한: 카테고리당 최대 5개
- [ ] 계정 삭제가 쿠키 무효화 + 사용자명 재등록 가능 (I29 — 이메일 충돌 가능)
- [ ] Version W 사용자는 `chips_by_category` / `custom_chips` 표시; Ver.Q는 `views_q.QCurrentUserDetail` 사용

---

## 3. 친구 요청 & 연결

- [ ] 친구 요청 전송 → 수신자 목록에 표시
- [ ] 친구 요청 payload에 `requester_choice` (friend / close_friend) 포함
- [ ] 친구 요청 타입 UI가 friend/close_friend 선택기 표시 (`FRIEND_REQUEST_TYPE` 플래그, Ver.W)
- [ ] 추천 차단 엔드포인트 (`POST /api/user/block-recommendation/`)가 해당 유저를 추천 피드에서 제거
- [ ] ⚠️ 중복 친구 요청이 4xx 반환, 500 아님 (I2)
- [ ] ⚠️ 존재하지 않는 요청 취소가 404 반환, 500 아님 (I3)
- [ ] ⚠️ `isDefault=true` 친구 요청 경로 동작 (C14 — 현재 404)
- [ ] 친구 제한 35명 수락 시 강제
- [ ] 친한친구 제한 15명 강제
- [ ] 다른 버전 친구 요청이 토스트로 거부
- [ ] 친구 요청 수락: Connection + 채팅방 생성; 친한친구(version_w)는 체크인 구독자로 등록
- [ ] 친구 해제가 Connection, 알림, 채팅방 구독, 즐겨찾기, 숨김 목록 제거
- [ ] ⚠️ 친한친구 업그레이드: `user1_upgrade_time` / `user2_upgrade_time`이 올바른 쪽에 설정 (I28 — ID 스왑으로 잘못 바인딩 가능)
- [ ] 비친구에 대한 FriendFriendList 403

---

## 4. 알림

### 목록 & 읽음 처리
- [ ] `/notifications/`가 호출자의 알림만 반환
- [ ] `ver_changed_at`보다 오래된 항목 숨김 (버전 스왑 후 필터)
- [ ] ⚠️ 다른 사용자의 임의 `ids`로 PATCH `/notifications/read/` 차단 (C1 — 현재 읽음 처리됨)
- [ ] `/notifications/mark-all-read/`가 호출자에게만 영향
- [ ] ⚠️ `message_en=NULL` 레거시 행이 목록 크래시시키지 않음 (C18)
- [ ] FCM 푸시 tap-through: 각 알림 타입별로 올바른 앱 내 라우트로 이동

### 그룹핑 & 카운트
- [ ] ⚠️ "X님이 N개의 메시지를..." 카운터가 10, 15, 20에서 정확 (C16 — 현재 9 이후 붕괴)
- [ ] ⚠️ `NotificationManager.find_recent_message` 첫 호출에서 AttributeError 없음 (C17)
- [ ] 친구 요청 알림이 수락/거절 시 자동 숨김
- [ ] 다중 작성자 좋아요/댓글: "A, B 외 N명이 좋아합니다..." 올바르게 생성
- [ ] 좋아요 해제가 알림 업데이트/제거
- [ ] 사용자명 변경이 기존 알림의 `redirect_url` 재작성

### FCM / 푸시
- [ ] Firebase 푸시 본문이 앱 내 메시지 로케일과 일치
- [ ] 알림 삭제가 FCM 전송 취소
- [ ] ⚠️ 그룹 채팅 메시지는 푸시 트리거 안 함 (M7) — 프로덕트 의도 확인
- [ ] 자격증명 경로 확인 (⚠️ C7 — `serviceAccountKey.json` 커밋됨; 로테이션 + 경로 변경)

---

## 5. 체크인 시스템

### 컴포넌트별 가시성
- [ ] 각 컴포넌트(배터리, 기분, 생각, 노래)가 독립 설정
- [ ] `public`이 최상위 가시성이 public일 때만 타인에게 표시
- [ ] `friends`가 연결된 사용자에게만 표시
- [ ] ⚠️ `close_friends`가 일반 친구 피드에 누출되지 않음 (C10 — 현재 누출)
- [ ] `only_me`가 친구 포함 모든 뷰어에게 숨김
- [ ] 자동 아카이브: `*_updated_at > 12h` 컴포넌트가 비소유자에게 `only_me` + null 데이터로 직렬화
- [ ] 아카이브된 컴포넌트: 소유자는 원본 값, 비소유자는 null
- [ ] `*_updated_at`이 null인 컴포넌트는 아카이브로 처리 안 됨
- [ ] ⚠️ 최초 액티브 체크인 전에 만든 Song 자동 아카이브 (M34)

### 컴포넌트 제약
- [ ] 배터리: 이모지, 친구 카드는 테두리 없음, 프로필은 테두리
- [ ] 기분: 최대 5개 이모지 (백엔드 JSONField 배열)
- [ ] ⚠️ `CheckInEdit`의 기분은 1개만 허용 (I16) — `UpdateCheckin`과 불일치
- [ ] 생각: ⚠️ `CheckInDescription`이 50자, 백엔드와 `ThoughtEditor`는 100자 (I13) — 정렬
- [ ] 노래: 별도 API (`POST /check_in/song/`); Spotify oEmbed 폴백 동작

### 체크인 편집
- [ ] `/update` (`UpdateCheckin`)가 각 사분면 독립 저장
- [ ] ⚠️ `/check-in/edit`이 thought + mood 가시성을 한 토글에 묶음 (C22) — 라우트 제거 또는 수정
- [ ] 저장이 백엔드에 반영 (Django shell로 확인)
- [ ] 친구 피드 체크인 편집 → 체크인 탭
- [ ] 생각 스니펫이 친구 목록에서 업데이트 (SWR revalidation)
- [ ] `UpdateCheckin.tsx`가 아카이브된 사분면에 아카이브 배지 표시
- [ ] 딥링크 `/update?editor=mood|battery|song|thought`가 올바른 에디터 오픈

### 핑 (구 Nudge)
- [ ] 모든 UI 텍스트가 "Ping" (not "Nudge")
- [ ] 4가지 타입: battery / mood / thought / song (NOT "status")
- [ ] 일일 핑 제한 5개; 6번째 429
- [ ] 같은 (수신자, 컴포넌트) 하루 2회 → 400
- [ ] 자기 자신에게 핑 불가
- [ ] Un-ping 다이얼로그: "Un-ping?" / "This will remove your ping."
- [ ] ⚠️ Un-ping이 수신자 알림 삭제 (I14 — 현재 안 됨)
- [ ] 알림 텍스트: 한/영 변형 매칭
- [ ] ⚠️ 알림 `redirect_url`이 `/update?editor=<type>` 딥링크 (I15 — 현재 정적 `/check-in/`)

### 체크인 구독 (Ver.W)
- [ ] 친한친구 요청 수락 시 양쪽이 자동으로 체크인 구독자로 등록
- [ ] `POST /api/user/friends/check-in-subscribe/`로 구독 토글
- [ ] 구독자는 대상이 체크인 컴포넌트를 업데이트할 때 푸시 + 앱 내 알림 수신
- [ ] 5분 배칭 알림: 5분 내 3번 업데이트 시 구독자는 집계된 알림 1개만 수신 (3개 아님)
- [ ] 구독 해제가 한 번의 cron tick 내에 전달 중지
- [ ] Ver.Q 유저: subscribe 엔드포인트가 403 반환 (✅ check_in/views.py:40-47 강제)

---

## 6. 채팅 시스템 — 1:1

### 메시지 전송
- [ ] 텍스트 → Enter → 본인 우측(cyan), 상대 좌측(회색)
- [ ] 빈 메시지 전송 불가
- [ ] 이모지 피커: 이모지 삽입, 자동 전송 안 됨
- [ ] 이모지 피커가 카테고리, 검색, 스킨톤, 최근 사용 표시
- [ ] 이미지 첨부: 선택 → 미리보기 → 전송 → 채팅에 표시
- [ ] ⚠️ 이미지 첨부: 프론트엔드가 최대 크기 + MIME 검증 (I9 — 현재 미검증)
- [ ] 채팅 이미지 탭: 500px 앱 범위 내 전체화면 팝업 → 탭으로 닫기

### 실시간
- [ ] 페이지 진입 시 WebSocket 연결
- [ ] 상대방의 새 메시지가 즉시 표시
- [ ] 타이핑 인디케이터: 상대 뷰에 2초 내 "{name}이 입력 중..." 표시
- [ ] 타이핑이 메시지 수신 시 또는 3초 후 사라짐
- [ ] ⚠️ `ChatConsumer`가 호출자가 방의 user1 또는 user2인지 검증 (C4 — 현재 안 함)
- [ ] ⚠️ 오픈된 소켓이 새 메시지마다 연결 끊고 재연결 안 함 (C20)

### 읽지 않음 추적
- [ ] 채팅 탭 배지가 메시지 수신 시 업데이트
- [ ] 채팅 열면 읽지 않음 제거
- [ ] `markMessagesRead` API가 200 반환 (500 아님)
- [ ] 읽음 처리 후 `getMyProfile()` 새로고침이 탭 배지 업데이트
- [ ] ⚠️ Slack 리포트: 1:1 채팅 탭 배지 새 메시지에 업데이트 안 됨 — 검증

### 네비게이션
- [ ] 헤더 상대방 이름 탭 → 프로필
- [ ] 뒤로가기 → 채팅 목록 (루프 없음)
- [ ] 친구 프로필 채팅 아이콘 → 채팅 열기
- [ ] 비친구 프로필 "Chat" 버튼 → ChatRequest 전송

### 답장 & 리액션
- [ ] 메시지 우측 스와이프 → 입력창에 답장 바
- [ ] 답장 인용이 전송 메시지에 표시 (`parent_preview`)
- [ ] 더블 탭 → 하트 리액션
- [ ] 롱프레스 → 이모지 피커
- [ ] ⚠️ 리액션 피커가 키보드/입력바/헤더에 가려지지 않음 (I54)
- [ ] 메시지 아래 리액션 배지 표시

### 컨텐츠 공유 → 채팅
- [ ] 노트 상세에서 "채팅으로 공유" → 채팅 픽커 시트 오픈
- [ ] 응답 상세에서 동일 플로우
- [ ] 질문 상세에서 동일 플로우
- [ ] 수신 측: 공유된 컨텐츠가 채팅에 임베디드 프리뷰 카드로 표시, 탭 → 상세 페이지
- [ ] 공유 컨텐츠가 audience 존중: 수신자가 audience 아니면 임베드가 플레이스홀더 표시 (데이터 아님)

---

## 7. 채팅 시스템 — 그룹

### 생성
- [ ] 채팅 목록 "+" → 새 채팅
- [ ] 친구 1명 탭 → 1:1 (그룹 아님)
- [ ] "새 그룹 채팅" → 체크박스 모드
- [ ] ⚠️ UI는 총 3+ 요구, 백엔드는 2+ 허용 (M20) — 정렬
- [ ] 최대 10명 멤버 강제 (초과 시 토스트)
- [ ] 2+ 선택 시 그룹 이름 입력 표시
- [ ] 취소가 선택 제거하고 그룹 모드 종료

### 메시징
- [ ] 본인 메시지 우측, 타인 좌측
- [ ] 비본인 메시지 상단에 발신자 username 표시
- [ ] 텍스트/이모지/이미지 전송 동작
- [ ] 알림 시그널이 `receiver=None`에서 크래시 안 함 (✅ 처리됨)
- [ ] ⚠️ 그룹 메시지가 푸시 트리거 안 함 (M7 — 프로덕트 결정)

### 관리
- [ ] 헤더: 그룹명 중앙 + 연필 아이콘
- [ ] 연필 탭 → 인라인 편집 → Enter/blur 시 저장
- [ ] 헤더에 멤버 카운트 아이콘
- [ ] 멤버 드로어가 500px 범위 내
- [ ] 프로필 사진 탭 가능 → 프로필 페이지
- [ ] 멤버 추가 페이지가 기존 멤버 제외
- [ ] 그룹 나가기 → 확인 → 나감
- [ ] ⚠️ 나갈 때 생존 멤버의 채팅 목록이 실시간 업데이트 (M6 — 현재 stale)

### 읽지 않음
- [ ] `GroupReadCursor` 사용 (사용자별, 메시지별 `is_read` 아님)
- [ ] 그룹 읽지 않음이 탭 배지 합계에 포함
- [ ] 한 그룹에 보낸 메시지가 다른 그룹 미리보기에 영향 없음
- [ ] 진입 시 + 새 WS 메시지 시 읽음 처리
- [ ] ⚠️ 채팅 목록의 그룹 N+1 쿼리 (I6) — 모니터링

### WebSocket
- [ ] `GroupChatConsumer`가 연결 시 멤버십 검증 (✅ 정확)
- [ ] 타이핑이 "{name}이 입력 중..." 표시
- [ ] 리액션이 그룹 방으로 브로드캐스트 (1:1 아님)
- [ ] ⚠️ 소켓이 새 메시지마다 연결 끊고 재연결 안 함 (C20 — GroupChat 변형)

---

## 8. 채팅 목록

- [ ] 뒤로가기 없음 (최상위 탭)
- [ ] 프로필 사진 1:1; 그룹은 2x2 그리드
- [ ] 최근 메시지 순 정렬
- [ ] 최근 메시지 미리보기 표시
- [ ] 방별 읽지 않음 배지 (cyan pill)
- [ ] 상대방 이름 아래 타이핑 인디케이터
- [ ] 실시간: 새 메시지가 미리보기 + 순서 업데이트
- [ ] 탭 → 올바른 채팅 (1:1 vs 그룹)
- [ ] ⚠️ `/my/chats`가 `/chats` 중복 (M2)

### 검색
- [ ] 검색 아이콘 → 검색 페이지
- [ ] 디바운스 (300ms)
- [ ] 결과에 쿼리 하이라이트
- [ ] 결과 탭 → 채팅 열고 메시지로 스크롤 (purple 하이라이트)
- [ ] 뒤로가기 → 결과 + 스크롤 유지
- [ ] ⚠️ 그룹 메시지가 검색에 포함 (I4 — 현재 제외)

---

## 9. 채팅 요청

- [ ] 비친구 프로필이 "Chat" 버튼 표시 (purple)
- [ ] 탭이 `POST /chat/requests/` 전송
- [ ] 버튼이 "Requested" (회색, 비활성화)
- [ ] 재방문 시 "Requested" 표시 (영구)
- [ ] 중복 요청 → 400, 500 아님 (IntegrityError 처리)
- [ ] ⚠️ 수신자가 요청 수락/거절 UI 있음 (I1 — `/chat/requests` 라우트 누락)
- [ ] ⚠️ 카운터 요청 auto-accept: UI가 `/users/<id>/chat`으로 이동 (I8 — 현재 "Requested" 표시)
- [ ] ⚠️ 요청 실패가 "Requested" 표시 안 함 (I8)
- [ ] 친구 프로필은 채팅 아이콘, 요청 버튼 아님
- [ ] 본인 프로필은 둘 다 없음
- [ ] ⚠️ `MessageList.perform_create`가 요청 게이트 우회 안 함 (I10)

---

## 10. 노트 & 공유

### 생성
- [ ] 텍스트만 → 성공
- [ ] ⚠️ 이미지만 → 백엔드 성공이지만 UI가 Post 비활성 (I11) — 버튼 가드 수정
- [ ] 텍스트 + 이미지 → 성공
- [ ] 2+ 이미지: 프론트엔드가 현재 마지막만 유지 (스펙 확인)
- [ ] 각 가시성(only_me, close_friends, friends, public) 올바르게 저장
- [ ] 포스트 후 `/notes/<id>`로 리다이렉트 (NewNoteHeader 경로 정확)
- [ ] 기존 노트 편집: `is_edited`가 실제 내용 변경 시에만 flip
- [ ] ⚠️ 구독자가 정확히 한 번 알림 수신 (I17 — 재귀 저장으로 현재 중복)
- [ ] Ver.Q: `QNoteSerializer`가 content/이미지 검증 (I24 — 현재 안 함)

### 타입 (Photo / Mission / TMI)
- [ ] Photo of the Day: 이미지 필수 (백엔드 OK; UI ⚠️ I11)
- [ ] Photo of the Day: 이미지 없음 → 400
- [ ] Mission 모드: markMissionCompleted가 성공 시에만 실행 (NewNoteHeader:51-53)
- [ ] Mission 포스트 이미지-only: UI 버튼 가드로 차단 (⚠️ I11)
- [ ] TMI 모드: placeholder 확인 + 서버 규칙 필요 여부 (M32)

### 상세 & 좋아요
- [ ] ⚠️ `/notes/<id>/default/` 404 — 데드 호출 제거 (C15)
- [ ] ⚠️ `/notes/<id>/likes/` 404 — API 수정 또는 호출자 제거 (C15)
- [ ] 좋아요 팝업이 실제 엔드포인트 열기
- [ ] ⚠️ 비 audience가 friends-only/close-friends/only-me 노트에 좋아요/댓글/리액션 불가 (C12)

---

## 11. 질문 & 응답

### 질문 플로우
- [ ] 일일 질문이 사용자별 타임존 반영
- [ ] `QuestionList`가 최근 14개 반환; 미래 항목 없음
- [ ] ⚠️ `select_daily_questions` cron이 매 분 실행 안 됨 (I22 — 현재 매 분)
- [ ] ResponseRequest: 중복이 unique constraint로 처리
- [ ] ⚠️ 잘못된 requester/requestee ID → 400/404 (I20 — 현재 500)

### 응답 플로우
- [ ] `public` / `friends` / `close_friends`로 응답 생성
- [ ] ⚠️ UI에 `only_me` 제공 안 함 (C13 — 현재 제공, NameError 500 유발)
- [ ] ⚠️ 응답 생성이 성공 시에만 `/responses/<id>`로 이동 (I12 — 현재 `/my`로 선행 이동)
- [ ] ⚠️ `NewResponse`가 `myProfile`을 반응형으로 읽음 (C13 — 현재 `.getState()`)
- [ ] Response-answered 알림이 모든 요청자에게 전송 (⚠️ C25 — 루프 `return`)

### 댓글
- [ ] ⚠️ 비친구가 friends-only 노트에 댓글 POST 불가 (C12)
- [ ] 비친구가 비공개 댓글 볼 수 없음 (to_representation)
- [ ] ⚠️ 한 참여자의 content-report가 다른 참여자 알림을 침묵시키지 않음 (C25)
- [ ] 댓글 알림 `redirect_url` 정확
- [ ] ⚠️ `comment/models.py:222`에서 디버그 `print` 제거 (M1)

### 좋아요 & 리액션
- [ ] 같은 노트 2회 좋아요 → 400 `duplicate_like`
- [ ] 취소 후 재좋아요 동작 (soft-delete + 새 행)
- [ ] ⚠️ 비 audience가 제한 포스트에 좋아요 불가 (C12)
- [ ] 리액션: 같은 emoji+user+target 중복 → 400
- [ ] ⚠️ 비 audience가 제한 포스트에 리액션 불가 (C12)
- [ ] ⚠️ `InteractionSerializer`의 unknown 타입이 오류 반환 (I25)

### 사용자 태그
- [ ] 댓글에서 친구 태그 → 알림
- [ ] 차단한 사용자 태그 → `BlockedUserTag` 오류
- [ ] 나를 차단한 사용자 태그 → `BlockingUserTag` 오류
- [ ] ⚠️ 비친구(낯선 사람) 태그: 현재 성공 (C27) — 의도 확인
- [ ] ⚠️ content에 `@!`, `@ `, `@@`, `@-`: 현재 크래시 (C26)
- [ ] ⚠️ Note 본문 태그가 UserTag 행 생성 (I45 — 현재 Comment만)

---

## 12. Content & User 신고

### Content 신고
- [ ] Note / Response / Comment / Message / CheckIn 신고 — 모두 행 생성
- [ ] ⚠️ 알 수 없는 `target_type`이 400, 500 아님 (C23)
- [ ] ⚠️ `target_type` / `target_id` 누락이 400, 조용한 201 아님 (C23)
- [ ] 신고자 피드에서 대상 제외
- [ ] ⚠️ 레이트 리밋 (I47)

### User 신고 / 차단
- [ ] A가 B 신고 → 연결 삭제, 관련 요청 정리
- [ ] 신고 사용자의 포스트가 신고자 피드에서 제외
- [ ] 차단 사용자에게 친구 요청 전송 불가
- [ ] ⚠️ 자신 신고 불가 (C24)
- [ ] unique constraint로 재신고 멱등
- [ ] ⚠️ 신고된 사용자 프로필 접근 불가 (C11)

---

## 13. 번역

- [ ] ⚠️ 비인증 POST `/api/translate/`가 401 반환 (C2 — 현재 200)
- [ ] 다 MB 페이로드 거부 (현재 길이 제한 없음)
- [ ] 잘못된 `target_language`가 400 반환 (500 아님)
- [ ] ⚠️ 같은 노트 여러 번 번역이 캐시 사용 (I38 — 현재 N Google 호출)
- [ ] source == target 언어 시 버튼 숨김
- [ ] GOOGLE_APPLICATION_CREDENTIALS가 env 주입 (커밋 안 됨)

---

## 14. Playlist

- [ ] ⚠️ `playlist` 앱이 프론트엔드에서 고아 (I48). 결정: 연결 또는 `utils/apis/playlist.ts` + `models/playlist.ts` 삭제
- [ ] 연결 시: `shareSong` / `unshareSong` 백엔드 라우트 존재 (I48 현재 404/405)
- [ ] 피드가 카테고리 간 같은 노래 dedupe
- [ ] 피드가 신고된 + 친구 사용자 제외
- [ ] 로컬 자정에 피드 리셋
- [ ] 성능: 친구 500명 → 피드 생성 레이턴시 (I49 N+1)

---

## 15. 버전 분기 (W vs Q)

### Feature flag 매트릭스
- [ ] `featureFlag.ts`의 플래그 매트릭스가 Ver.W / Ver.Q 제품 스펙과 일치
- [ ] ⚠️ Ver.Q의 `CHECK_IN`, `PERSONA`, `QUESTION_RESPONSE_FEATURE`, `POST_VISIBILITY_DEFAULT_CLOSE_FRIEND`가 현재 FALSE지만 스펙은 TRUE (C31)
- [ ] `FRIEND_LIST` vs `FRIEND_FEED` — Ver.Q의 "modified profile-list feed"가 어느 것인지 확인

### 라우트 수준 가드
- [ ] Ver.Q에서 `CHAT_TAB` false → 탭바에서 숨김
- [ ] ⚠️ Ver.Q에 대해 채팅 라우트(`/chats/*`, `/users/:id/chat`) 403/리다이렉트 (C19 — 현재 접근 가능)
- [ ] ⚠️ Ver.Q에 대해 `/discover`, `/update`, `/questions`, `/check-in/edit`, `/settings/daily-noti-setting` 403/리다이렉트 (C19)
- [ ] Ver.Q의 직접 URL 시도 → 리다이렉트 (`<FeatureFlagGuard>` 또는 `useRedirectGuard` 필요, 현재 미사용)
- [ ] Ver.Q에서 Ver.W 전용 페이지로 가는 푸시 알림 딥링크 탭 → 우아하게 리다이렉트

### 백엔드 강제
- [ ] ⚠️ Ver.W 전용 백엔드 뷰 각각이 `current_ver == 'version_w'` 강제 — **현재는 `check_in/views.py:40-47`만** (C33)
- [ ] 체크인 구독 엔드포인트가 Ver.Q 유저에 403 반환 ✅
- [ ] 다른 버전 친구 요청 거부 (`account/serializers.py:687-690`) ✅
- [ ] Ver.W 전용 엔드포인트가 Ver.Q 직접 curl에서 403 반환 확인: `/api/discover/`, `/api/playlist/feed/`, `/api/check_in/poke/` 등

### API 엔드포인트 선택
- [ ] ⚠️ 프론트 axios가 Ver.Q 유저에 `/api/q/…` 사용 (C32 — 현재 항상 `/api/` 사용)
- [ ] Ver.Q에서 `note.reactions` 필드 응답에 부재 (`/api/q/notes/` 형태)
- [ ] Ver.Q에서 `note.share_type` 필드 부재
- [ ] TS 타입이 Ver.Q 변형을 가지거나, 공유 타입이 W 전용 필드를 optional로 표시

### Ver.W 긍정 확인 (Ver.W에서 동작해야 함)
- [ ] Shared Playlist 피드 (`GET /api/playlist/feed/`)가 친구 공유 트랙 렌더
- [ ] 4개 탭 노출: Friends / Update / Share / Discover
- [ ] 친구 카드의 핑 전송 UI
- [ ] Poke/Ping 5개/일 제한
- [ ] `/update`로 체크인 편집 (컴포넌트별 가시성, 12시간 아카이브)
- [ ] Discover 피드 4개 카테고리: `mutual_friends`, `mutual_traits`, `anonymous`, `random`
- [ ] Discover 음악 카드 노출
- [ ] Mission Prompt Card + Profile Suggestion Card가 Discover에 노출
- [ ] 노트/응답에 이모지 리액션 (좋아요만이 아님)
- [ ] `like_reaction_user_sample` (좋아요+리액션 통합 샘플) 노출
- [ ] 프로필 칩: 7개 카테고리 (music_entertainment, hobbies_activities, on_my_mind, as_a_friend, online_persona, favorite_platform, least_favorite_platform)
- [ ] 커스텀 칩 제한: 카테고리당 최대 5개, 25자 이하
- [ ] 칩 검색 (`GET /api/user/interests/search/`)
- [ ] 칩 추천 (`GET /api/user/recommendations/interests/`)
- [ ] 상대 프로필에 `mutual_interests`, `mutual_personas` 표시
- [ ] 새 게시물 작성 시 기본 가시성 = `close_friends`
- [ ] 위젯: 체크인 데이터가 네이티브 위젯에 동기화
- [ ] 위젯: Spotify 크레덴셜 동기화
- [ ] 위젯: 공유 플레이리스트 트랙 동기화
- [ ] 위젯: 수동 새로고침 동작 (Slack 리포트 — "위젯 하나만 검정색" 재현 필요)
- [ ] Share Tab (`/share`): TMI of the Day 이미지 필수 검증
- [ ] Share Tab: `share_type` 선택기가 `regular`, `tmi_of_the_day`, `photo_of_the_day` 제공

### Ver.Q 긍정 확인 (스펙상 동작해야 하나 현재 비활성화 — C31 참조)
- [ ] Feed 탭(단일 탭 네비: Feed만) 노출
- [ ] 노트 생성/조회 동작 (리액션/share_type 제외)
- [ ] Q&A 응답 생성/조회 동작
- [ ] 체크인 동작 (스펙상 — 현재 `CHECK_IN=false`로 차단)
- [ ] 페르소나 필드 편집/프로필 표시 가능
- [ ] 프로필 & 체크인 가시성 옵션 Ver.W와 동일
- [ ] Ver.Q 유저에 대해 프론트가 실제로 `/api/q/notes/` 호출

### Ver.Q 부정 확인 (노출/접근 금지)
- [ ] Shared Playlist 탭 숨김; 직접 URL 차단
- [ ] Poke/Ping UI 숨김; `POST /api/check_in/poke/` 403 반환
- [ ] Share Tab 숨김; `/share` 라우트 차단
- [ ] 위젯 통합 엔드포인트 403 반환
- [ ] Discover 탭 숨김; `/discover` 차단
- [ ] 이모지 리액션 UI 숨김 (좋아요만)
- [ ] 리액션 카운트는 여전히 노출 (스펙상 `REACTION_COUNT` true)

---

## 16. 버전 스왑 (`swap_versions` 관리 커맨드)

⚠️ **C34: 이 커맨드는 감사되지 않았습니다. 다음 실행 전 검증 필요.**

### 커맨드 실행
- [ ] `python manage.py swap_versions`가 오류 없이 완료
- [ ] Dry-run / 프리뷰 모드 존재 (또는 추가)
- [ ] superuser 계정 스킵 (스왑 안 됨)
- [ ] 비활성/소프트 삭제된 유저 스킵

### 유저별 사후 조건
- [ ] `current_ver`가 타깃 버전으로 변경
- [ ] `ver_changed_at`이 `timezone.now()`로 설정 (스왑 후 non-null)
- [ ] `user_group`이 버전 의미론에 따라 업데이트

### 스왑 후 데이터 무결성
- [ ] 친구 연결 보존
- [ ] 친한친구 상태 보존 (friend로 리셋 안 됨)
- [ ] 기존 노트/응답/체크인이 소유자에게 여전히 접근 가능
- [ ] 기존 채팅방 + 메시지 보존
- [ ] FCM 디바이스 토큰 보존

### 스왑 후 클라이언트 측 효과
- [ ] 다음 `/me/` 패치 시 클라이언트가 업데이트된 `myProfile` 수신 (stale 플래그 캐시 없음)
- [ ] 탭바가 한 번의 프로필 새로고침 주기 내 업데이트 (기본 60초 폴링)
- [ ] Feature 플래그 의존 UI (채팅 탭, discover 등)가 하드 리로드 없이 전환
- [ ] `ver_changed_at` 이전 알림이 알림 목록에 더 이상 표시 안 됨
- [ ] 기존 WebSocket 연결이 적절히 닫히거나 새 버전에 맞게 계속 동작

### 스왑 후 리그레션
- [ ] Ver.W → Ver.Q 스왑: 데이터 손실 없음, 크래시 없음
- [ ] Ver.Q → Ver.W 스왑: 데이터 손실 없음, 크래시 없음
- [ ] 이중 스왑 (W → Q → W): 유저가 올바른 플래그로 끝남, `ver_changed_at` 매번 업데이트

---

## 17. 크로스 버전 & 엣지 케이스

- [ ] 크로스 버전 친구 요청이 명확한 토스트로 차단 (`account/serializers.py:687-690` 강제; UI가 오류 표시 확인)
- [ ] 친구 요청 수락 후: 친한친구 업그레이드가 `update_past_posts` 플래그 존중 — 유저가 opt-in한 경우에만 과거 노트/응답 가시화
- [ ] 체크인 컴포넌트가 12시간 후 자동 아카이브 → 유저가 그 컴포넌트를 재업데이트하면 가시성이 아카이브 전 값으로 복귀 (`only_me`에 고정 안 됨)
- [ ] 동시 WS 채팅 안정성: 두 탭을 열고 양쪽에서 전송, 양쪽에서 수신 — 중복 없음, 드롭 없음
- [ ] 중복 친구 요청 수락 (빠른 두 번 탭) → 멱등 (하나의 Connection, 하나의 알림)
- [ ] 친구 해제 후 빠른 재친구 → 깨끗한 상태 (고아 알림 없음, 오래된 멤버의 부활한 채팅방 없음)
- [ ] 전송 중 네트워크 오프라인 → 동작 큐잉 또는 명확한 오류 토스트 (조용한 드롭 없음)

---

## 18. 인프라 & 프로덕션

### Django 설정
- [ ] ⚠️ 프로덕션에 `CORS_ALLOW_CREDENTIALS`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SAMESITE=None` 활성화 (C28)
- [ ] 프로덕션에 `SIMPLE_JWT.AUTH_COOKIE_SECURE=True` 오버라이드 (base.py에 False 하드코딩)
- [ ] `SIMPLE_JWT.AUTH_COOKIE_HTTP_ONLY=True` 활성화 + 로그인/가입에 `httponly=True` 복원 (⚠️ C3)
- [ ] `ALLOWED_HOSTS`의 무의미한 정규식 항목 제거 (I50)
- [ ] `os.environ['SECRET_KEY']`를 `ImproperlyConfigured` 발생 체크로 교체
- [ ] `base.py`의 `CHANNEL_LAYERS`가 `None` 주소 주입하지 않도록 수정 (I34)
- [ ] Redis/DB 세션으로 전환 (I30)
- [ ] `.env`에 `DJANGO_SETTINGS_MODULE=adoorback.settings.production` 확인
- [ ] TIME_ZONE (LA vs KST) 의도 확인 (M13)

### Docker / Compose
- [ ] ⚠️ db/redis/web의 공개 `ports:` 제거 — `expose:` 사용 (C30)
- [ ] ⚠️ 백엔드 Dockerfile의 `COPY .env* ./` 제거 (I36)
- [ ] ⚠️ 하드코딩 `DJANGO_SUPERUSER_*` env 기본값 제거 (C8)
- [ ] 베이스 이미지를 digest 또는 patch 버전 pin
- [ ] Python 3.9에서 마이그레이션 (EOL 2025/10) (M21)
- [ ] 모든 Dockerfile에 `USER` directive 추가
- [ ] Redis 비밀번호 설정; `channels_redis`가 사용하도록 구성
- [ ] 저장소가 공개된 적 있으면 Redis/DB 자격증명 로테이션
- [ ] cron 로그를 보존 정책 있는 회전 볼륨으로 마운트
- [ ] Dockerfile ARG로 `REACT_APP_*` 주입 (M15)

### Nginx
- [ ] ⚠️ `runserver`를 `daphne -b 0.0.0.0 -p 8000 adoorback.asgi:application`으로 교체 (C6)
- [ ] ⚠️ `whoami.gina-park.site` 서버 블록 + 인증서 추가 (I31)
- [ ] ⚠️ `/media/`의 `autoindex on` 제거 (I32)
- [ ] 80 포트 `/media/`를 HTTPS로 리다이렉트
- [ ] Django admin을 위한 `/static/` alias + `collectstatic` 실행 (I33)
- [ ] `/ws/` 블록에 `proxy_send_timeout` / `proxy_connect_timeout` 추가
- [ ] `/unlock` 바이패스 키 로테이션 (M23)

### 마이그레이션
- [ ] ⚠️ `chat/0002_cleanup_old_apps.py` 감사 — reverse / 가드 추가 (C29)
- [ ] `0007_ensure_chatrequest_table.py`, `0008_drop_legacy_message_columns.py`, `0009_ensure_all_tables_and_columns.py` 감사 (hot-fix 마이그레이션)
- [ ] `start.sh`가 `collectstatic` 실행 (⚠️ I33)
- [ ] `noop` reverse를 쓰는 `RunPython` 마이그레이션에 reverse 함수 추가

### WebSocket / ASGI
- [ ] ⚠️ middleware NameError 수정 (else 분기의 `e`) (C5)
- [ ] daphne가 실제 프로덕션 서버인지 확인
- [ ] 통합 테스트: `/ws/chat/list/`, `/ws/chat/<id>/`, `/ws/chat/group/<id>/`
- [ ] `AllowedHostsOriginValidator`가 모든 프로덕션 도메인 수용 확인
- [ ] ⚠️ `ChatConsumer`가 호출자가 방의 user1 또는 user2인지 확인 (C4)

### Cron / 스케줄 작업
- [ ] `AutoCloseSessionsCronJob`(매 분)에 락 파일 추가
- [ ] ⚠️ `select_daily_questions` 주기 수정 (I22)
- [ ] `DailyQuestionCronJob` 15:00 LA 의도 확인
- [ ] cron 로그에 보존 정책 추가

### 보안
- [ ] ⚠️ Firebase `serviceAccountKey.json` 로테이션 + git 히스토리에서 제거 (C7)
- [ ] ⚠️ Spotify 클라이언트 시크릿 로테이션; 백엔드 프록시로 이관 (C9)
- [ ] `requirements.txt` 정확히 pin; `pip-audit` 실행 (I35)
- [ ] 신고 엔드포인트에 DRF throttle 클래스 추가 (I47)
- [ ] CI에 `pip-audit` / `safety` 추가
- [ ] PII 보존 감사 (tracking 모듈) (I37)

### 로깅 / 모니터링
- [ ] `TimedRotatingFileHandler`에 `backupCount` 추가 (M14)
- [ ] Sentry 연결 (`production.py`에 주석 처리)
- [ ] cron + 프론트엔드 Dockerfile에 `HEALTHCHECK` 추가
- [ ] 로그를 외부로 전달
- [ ] 프로덕션에서 `i18n.debug=true`와 `console.debug('featureFlags')` 비활성화 (M1)

---

## 19. 프론트엔드 cross-cutting

### 라우팅
- [ ] 데드 라우트 감사 및 제거 또는 복원: `/research-intro`, `/my/chats`, `/my/friends/list`, `/users/:username/friends/list`, `/friends/edit`, `/friends/:username/new-posts`, `/check-in/edit`, `/users/:username/:responseId/likes`, `/notes/:noteId/likes`, `/responses/:noteId/likes`, `/comments/:commentId/likes`
- [ ] `/responses/:responseId/likes`가 `:responseId` 파라미터 사용, `:noteId` 아님 (M17)
- [ ] 고아 Header switch case `/my/pings` 제거 (I44)
- [ ] ⚠️ `checkIfSignIn` 로더의 첫 로그인 리다이렉트 수정 (C21)

### 상태 관리
- [ ] `useBoundStore((s) => ({...}))`를 `useShallow` 래핑 (⚠️ I41) — 78+ 사이트 전체
- [ ] 렌더 본문에 `useBoundStore.getState()` 없음 (⚠️ C13 `NewResponse`, `SendPromptModal:91`)
- [ ] `index.tsx`의 `App()`이 shallow 셀렉터 사용

### 디자인 시스템
- [ ] `public/icons/`에 `search.svg` 추가 (⚠️ I42)
- [ ] 고아 아이콘 export 제거 (`edit_outline`, `moment_*` 등) (M2)
- [ ] `Share.tsx`의 하드코딩 hex를 토큰으로 교체 (I43)
- [ ] raw `#xxxxxx`가 있는 29개 파일 감사해서 디자인 토큰 사용
- [ ] 미사용 Tab 타입 `'my'` 제거 또는 누락된 `TabItem` 추가 (M29)

### i18n
- [ ] "Photo of the Day", "Mission of the Day" 등에 한국어 키 추가 (I43)
- [ ] 프로덕션 빌드에서 `i18n.debug=true` 비활성 (M1)
- [ ] Axios `Accept-Language`가 요청마다 live `i18n.language` 읽음 (I39)

### API / Auth 셋업
- [ ] ⚠️ 두 axios instance에 전역 401 인터셉터 (I39)
- [ ] ⚠️ 하드코딩 `PROD_BASE_URL`을 `REACT_APP_API_URL` env로 교체 (I40)
- [ ] Firebase config가 env 주입 (M15)

---

## 피해야 할 Anti-Pattern (누적 학습)

| Anti-Pattern | 문제점 | 예방 |
|---|---|---|
| 렌더에서 `useBoundStore.getState().X` | null 캡처, 업데이트 안 됨 | 반응형 셀렉터 사용 |
| `useShallow` 없이 `useBoundStore((s) => ({...}))` | 어떤 스토어 변경이든 리렌더 | 셀렉터를 `useShallow`로 래핑 |
| `message.sender.id === currentUser.id` | 한쪽이 문자열이면 실패 | `Number(a) === Number(b)` |
| 스크롤 컨테이너 내 `position: fixed` | 위치 깨짐 | document.body로 `createPortal` |
| DRF view의 `generics.Response(...)` | 런타임 AttributeError | `from rest_framework.response import Response` |
| API body에 `emoji: ''` | DRF choices 검증 실패 | 빈 문자열 대신 `null` |
| WebSocket `useEffect`가 전체 프로필 객체 의존 | 새로고침마다 재연결 | `.id` 의존 또는 refs 사용 |
| Serializer 필드가 `read_only_fields`에 없음 | DRF가 POST body 요구 → 400 | 서버 설정 필드에 `read_only_fields` |
| 백엔드 변경 후 재시작 안 함 | 이전 consumer/view 코드 실행 중 | 백엔드 변경 후 항상 재시작 |
| 로더에서 `return` 없이 `redirect(...)` | React Router가 리다이렉트 무시 | `return redirect(...)` |
| M2M `.add()` 후 `instance.save()` | 재귀 `post_save` + 중복 알림 | `.add()`가 이미 persist함 |
| `_is_component_visible`이 unknown visibility에 True | 데이터 유출 | 컴포넌트별 명시적 가시성 검사 |
| Like/Comment/Reaction 생성에서 audience 검사 건너뜀 | 비친구가 비공개 포스트 존재 추론 | `perform_create`에서 `is_audience` 호출 |
| 참여자 루프가 `return`으로 종료 | 한 행의 문제가 이후 모든 알림 죽임 | `return` 대신 `continue` |
| django-cron의 `Schedule(run_every_mins=0)` | 매 틱(~매 분) 실행 | 명시적 정수 분 |
| 프론트엔드 번들에 하드코딩 API URL / 시크릿 | 모든 사용자에게 배포됨 | env 변수 + 백엔드 프록시 |
| Redis / Postgres 공개 포트 매핑 | 인터넷 노출 DB | `expose:`만, 엄격한 SG |
| 프로덕션 코드에 `print` 잔존 | 로그 스팸, PII 유출 | 제거 / DEBUG 수준 로거로 전환 |
| 기능 플래그 가드 없이 라우트 등록 | URL로 숨김 탭 기능 접근 가능 | UI뿐만 아니라 라우트 수준에서 게이트 |
