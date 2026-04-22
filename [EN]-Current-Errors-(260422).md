Full-stack code audit produced on **2026-04-22** by systematic review of every Django app and every frontend route.
File paths are relative to the respective project roots (`WhoamI-Today-backend/` or `WhoamI-Today-frontend/`).

---

## Rating System

Every entry carries two independent ratings:

**Detection Confidence** — how sure we are this is actually a bug at the stated severity.
- **H (High)** — lines read, mechanics obviously wrong, no plausible "this is intentional" reading.
- **M (Medium)** — strong evidence but the behavior *could* be product-intentional, or the fault requires specific runtime conditions we didn't reproduce.
- **L (Low)** — plausible but partially inferred; would benefit from product/owner confirmation.

**Fix Confidence** — how safely Claude can fix it autonomously with minimal guidance, without breaking adjacent code. Deliberately conservative given prior sessions where autonomous fixes missed root cause or broke neighbors.
- **🟢 Safe** — self-contained, mechanical, near-zero chance of side effects; fine to auto-fix.
- **🟡 Draft, then review** — clear fix pattern but touches semantics / API surface / shared code; want human sign-off before commit.
- **🔴 Do not auto-fix** — architectural, product decision, infra, secret rotation, or high blast radius; Claude should stop and ask.

### Summary Matrix

| Fix Confidence | Items |
|---|---|
| 🟢 Safe | C5, C13, C17, C18, C21, C26, I25, I44, I46, I50, M3, M9, M16, M29, plus parts of M1/M2 — **~14** |
| 🟡 Draft, then review | C1, C2, C16, C23, C25, I2, I3, I11, I12, I13, I14, I15, I16, I17, I20, I24, I27, I29, I42, I43, I45, I47, I52, I54, M1, M2, M4, M5, M8, M10, M11, M12, M14, M17, M18, M19, M22, M25, M26, M32, M33, M34 — **~42** |
| 🔴 Do not auto-fix | C3, C4, C6–C12, C14, C15, C19, C20, C22, C24, C27, C28, C29, C30, **C31, C32, C33, C34**, I1, I4, I5, I6, I7, I8, I9, I10, I18, I19, I21, I22, I23, I26, I28, I30, I31, I32, I33, I34, I35, I36, I37, I38, I39, I40, I41, I48, I49, I51, I53, I55, M6, M7, M13, M15, M20, M21, M23, M24, M27, M28, M30, M31 — **~67** |

Grand total: ~123 distinct findings (34 critical including 4 new on version branching).

---

## 🔴 CRITICAL (data leak, auth bypass, crash, or production-blocker)

### C1. Any authenticated user can mark anyone's notifications as read
- **File:** `adoorback/notification/views.py:74-80`
- **Issue:** `NotificationDetail.patch` runs `Notification.objects.filter(id__in=ids).update(is_read=True)` — never filtered by `user=request.user`. Any list of IDs marks another user's notifications read; PATCH response returns their content.
- **Detection:** H — lines read, filter literally missing.
- **Fix Confidence:** 🟡 Draft, then review — add `user=request.user` filter. Mechanical, but want confirmation no admin tool relies on cross-user update.

### C2. Translate endpoint has NO authentication (cost / DoS vector)
- **File:** `adoorback/translate/views.py:10-32`
- **Issue:** `TranslateV2(APIView)` has no `permission_classes`. Anonymous requests bill Google Cloud Translate with no rate limit or length cap.
- **Detection:** H — no permission class, no throttle.
- **Fix Confidence:** 🟡 Draft, then review — add `permission_classes = [IsAuthenticated]` + length cap + basic throttle. Want confirmation no anonymous flow exists.

### C3. JWT access-token cookie is NOT HttpOnly — XSS = full account takeover
- **File:** `adoorback/account/views.py:224-227, 409-412` + `settings/base.py:54`
- **Issue:** Both login and signup comment out `httponly=...` with a FIXME. Token lifetime is 365 days.
- **Detection:** H — FIXME present in code, settings hardcode `AUTH_COOKIE_SECURE=False`.
- **Fix Confidence:** 🔴 Do not auto-fix — was intentionally disabled. Frontend may read the cookie from JS somewhere (e.g. SW link handler). Needs JS-usage audit, then flipped together with secure-flag.

### C4. ChatConsumer does not validate membership (1-on-1 WS eavesdropping)
- **File:** `adoorback/chat/consumers.py:86-99`
- **Issue:** `ChatConsumer.connect()` joins the deterministic group `chat_<min>_<max>` for any authenticated user. No check that caller is user1/user2.
- **Detection:** H — compared with `GroupChatConsumer` which does validate.
- **Fix Confidence:** 🔴 Do not auto-fix — auth-critical path; want integration test coverage first (no test currently hits this).

### C5. JwtAuthMiddleware NameError on anonymous user → WS 500 crash
- **File:** `adoorback/adoorback/middleware.py:56-58`
- **Issue:** else-branch references `e` from a preceding `except` block.
- **Detection:** H — Python scope rules.
- **Fix Confidence:** 🟢 Safe — remove `e` from the print (or delete the print). Pure dead-code cleanup.

### C6. Production runs `python manage.py runserver` — WebSockets broken
- **File:** `WhoamI-Today-backend/docker-compose.production.yml:17-22` + `start.sh`
- **Issue:** `runserver` is WSGI-only; can't serve `/ws/*`. `daphne` is installed but never invoked.
- **Detection:** H — verified in compose file + start.sh.
- **Fix Confidence:** 🔴 Do not auto-fix — production deploy change; needs staging smoke test with nginx proxy timeouts and restart semantics.

### C7. `serviceAccountKey.json` (Firebase) committed to repo
- **File:** `adoorback/adoorback/serviceAccountKey.json` + `.gitignore:36`
- **Issue:** `.gitignore` path wrong by one directory; file is tracked.
- **Detection:** H — file present, gitignore path mismatch.
- **Fix Confidence:** 🔴 Do not auto-fix — key rotation must happen in Firebase console; `git filter-repo`/BFG to scrub history is destructive and needs your coordination.

### C8. Hardcoded superuser `admin/adminpassword` in Dockerfile
- **File:** `WhoamI-Today-backend/Dockerfile:52-54` + `start.sh:10-13`
- **Issue:** ENV defaults for superuser; if `.env` doesn't override, `/api/secret/` is trivially compromised.
- **Detection:** M — critical *only* if `.env` fails to override; likely overridden in prod.
- **Fix Confidence:** 🔴 Do not auto-fix — need to rotate the admin password (if that exact default ever hit prod) and confirm `.env` is authoritative.

### C9. Spotify client secret shipped to browsers
- **File:** `WhoamI-Today-frontend/src/key.ts:2-3` + `src/libs/SpotifyManager.ts`
- **Issue:** `SPOTIFY_CLIENT_SECRET` imported by frontend; bundled into React build.
- **Detection:** H — secret in client code, confirmed import chain.
- **Fix Confidence:** 🔴 Do not auto-fix — requires (1) rotating Spotify creds, (2) new backend proxy endpoint, (3) SpotifyManager refactor.

### C10. Close-friend check-in components leak to regular friends (friend list feed)
- **File:** `adoorback/account/serializers.py:550-559`
- **Issue:** `_is_component_visible()` returns False only for `only_me`. Regular friend sees battery/mood/thought/track_id on components set to `close_friends`.
- **Detection:** H — lines read, logic explicit.
- **Fix Confidence:** 🔴 Do not auto-fix — data-visibility semantics; single-check-in path uses a different helper. Changing feed path needs tests for all 4 component × 4 visibility × 3 viewer-type combinations.

### C11. Blocked users (UserReport) can still view each other's profiles
- **File:** `adoorback/account/views.py:636-643` + `serializers.py:404-425`
- **Issue:** `UserProfile.RetrieveAPIView` doesn't consult `user_report_blocked_ids`; `UserSearch` only filters `block_recs`.
- **Detection:** H — views read, no filter present.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision: hard-404, redacted view, or "user unavailable"? Affects multiple endpoints.

### C12. Like / Comment / Reaction create bypass audience checks
- **File:** `adoorback/like/views.py:14-38`, `adoorback/comment/views.py:17-40`, `adoorback/reaction/views.py:44-54`
- **Issue:** None call `is_audience(target, request.user)`. Non-friend guessing a note ID can like/comment/react.
- **Detection:** H — three views read, no `is_audience` call.
- **Fix Confidence:** 🔴 Do not auto-fix — security logic across 3 views + 5 content types (Note, Response, Comment, CheckIn, Message). Pattern is clear but want per-type regression coverage.

### C13. Response create crashes (NameError) on non-single visibility
- **File:** `adoorback/qna/serializers.py:57`
- **Issue:** `_(...)` without importing `gettext_lazy`. UI at `NewResponse.tsx:202-207` offers `ONLY_ME` which triggers this path.
- **Detection:** H — import missing, grep-verified.
- **Fix Confidence:** 🟢 Safe — add the import. Purely additive. (Whether to actually accept `ONLY_ME` is a separate product decision — 🔴 for that.)

### C14. Frontend calls `/default/` friend-request endpoints that 404
- **File:** `src/utils/apis/user.ts:341, 406, 439` + `FriendStatus.tsx:99, 181`
- **Issue:** `isDefault=true` hits `/user/friend-requests/default/` — not defined in any urls file.
- **Detection:** H — grepped both urls.py.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision: implement backend "default" (auto-accept?) flow, or delete the frontend branch?

### C15. Frontend calls `/notes/<id>/default/` and `/notes/<id>/likes/` that 404
- **File:** `src/utils/apis/note.ts:25, 117-123`, `routes/notes/NoteDetail.tsx:39`, `routes/Likes.tsx:35`
- **Issue:** Endpoints don't exist; `tests_q.py:231-233` asserts `/default/` returns 404.
- **Detection:** H — confirmed by backend test assertion.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision: implement or remove callers?

### C16. Message-counter parsing truncates double-digit counts to first char
- **File:** `adoorback/chat/models.py:247-251`
- **Issue:** `[0]` takes first char; `"10"` → `"1"`. After 9 the counter collapses.
- **Detection:** H — string slicing obvious.
- **Fix Confidence:** 🟡 Draft, then review — quick fix is regex `\d+`; proper fix is an integer field on Notification + migration. Pick strategy first.

### C17. `NotificationManager.find_recent_message` crashes on `timezone.timedelta`
- **File:** `adoorback/notification/models.py:113-122`
- **Issue:** `django.utils.timezone.timedelta` doesn't exist. AttributeError on first same-sender repeat within 5 min.
- **Detection:** H — Django docs verified.
- **Fix Confidence:** 🟢 Safe — replace with `datetime.timedelta(...)` + add import. Note: re-activates the C16 code path — fix C16 in the same PR.

### C18. `NotificationSerializer.get_notification_type` crashes when `message_en` is NULL
- **File:** `adoorback/notification/serializers.py:42`
- **Issue:** `obj.message_en.endswith(...)` on a nullable field (migration 0008 made it nullable).
- **Detection:** H — model migration + code read.
- **Fix Confidence:** 🟢 Safe — `(obj.message_en or '').endswith(...)`. Backward-compatible defensive check.

### C19. Version Q users can reach Ver.W-only features via direct URL
- **Files:** `src/index.tsx:87-106` + `src/constants/featureFlag.ts:42, 60`
- **Issue:** Chat, Discover, Update, Questions, check-in/edit routes registered unconditionally. Backend endpoints lack `current_ver == 'version_w'` guard.
- **Detection:** H — verified route registration + lack of guards.
- **Fix Confidence:** 🔴 Do not auto-fix — architectural: need `<FeatureFlagGuard>` wrapper + backend permission class. Touching every flagged route has high regression surface.

### C20. WebSocket reconnect loop on every incoming message
- **Files:** `src/routes/chat/Chat.tsx:141-159, 181-186`, `GroupChat.tsx:103-151`, `_hooks/useChatSocketProvider.ts:47-107`
- **Issue:** `onSocketMessage` → `getMyProfile()` → `updateMyProfile({...data})` → new `myProfile` identity → `currentUser` dep changes → socket tears down + reopens.
- **Detection:** H — dependency chain traced.
- **Fix Confidence:** 🔴 Do not auto-fix — the chat provider is subtle; prior message-ordering/typing/reaction fixes depend on it. High regression risk; want focused task with manual test pass.

### C21. `first_login=true` password-reset redirect is a no-op
- **File:** `src/utils/apis/user.ts:67-69`
- **Issue:** `redirect(...)` return value discarded; React Router needs the Response returned.
- **Detection:** H — React Router docs + line inspection.
- **Fix Confidence:** 🟢 Safe — add `return`. One-word change.

### C22. `CheckInEdit` ties thought + mood visibility to one toggle
- **File:** `src/routes/check-in/CheckInEdit.tsx:84-86, 123, 241`
- **Issue:** `thought_visibility` overwritten by mood's value on save.
- **Detection:** H — lines read.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision: delete `/check-in/edit` (possibly dead per M2) or decouple the toggles?

### C23. Content report: unknown type → 500; missing fields → silent 201
- **File:** `adoorback/content_report/views.py:21-29`
- **Issue:** `get_generic_relation_type` returns None → AttributeError; `if content_type and object_id:` guard swallows missing-field case.
- **Detection:** H — logic traced.
- **Fix Confidence:** 🟡 Draft, then review — add DRF serializer validation. Mechanical but touches API contract.

### C24. User can report themselves
- **File:** `adoorback/user_report/views.py:22-28` + `models.py:42-60`
- **Issue:** No `user != reported_user` guard. Self-report adds own ID to `user_report_blocked_ids`.
- **Detection:** H — no guard present.
- **Fix Confidence:** 🔴 Do not auto-fix — fix is easy, but existing data may contain self-reports from testers that need a cleanup migration. Plan first.

### C25. Comment/Response notification signals exit early on content-report block
- **Files:** `adoorback/comment/models.py:138-139, 182-183`, `adoorback/qna/models.py:262`
- **Issue:** Participant loops use `return` where `continue` is correct.
- **Detection:** H — loop semantics clear.
- **Fix Confidence:** 🟡 Draft, then review — `return` → `continue` is obviously right, but notification delivery is load-bearing; want a second pair of eyes to confirm no batch-abort intent.

### C26. User tag parser crashes on malformed `@` tokens
- **File:** `adoorback/utils/helpers.py:23`
- **Issue:** `.match(...).group()` when match is None.
- **Detection:** H — regex API knowledge.
- **Fix Confidence:** 🟢 Safe — add `if match := ...:` guard. Skips unparseable tokens, no behavior change for valid input.

### C27. Anyone can `@tag` anyone (no friend gate)
- **File:** `adoorback/utils/helpers.py:11-30` + `adoorback/comment/views.py:29-36`
- **Issue:** Only `user_report_blocked_ids` checked; no friendship check. `UserTagSearch` view exists but URL commented out.
- **Detection:** H — views + helpers read.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision (should non-friends be taggable?).

### C28. `CORS_ALLOW_CREDENTIALS` / secure cookie flags commented out in production
- **File:** `adoorback/adoorback/settings/production.py:32-38`
- **Issue:** All cookie security settings disabled; `AUTH_COOKIE_SECURE=False` hardcoded in base.
- **Detection:** H — production settings read.
- **Fix Confidence:** 🔴 Do not auto-fix — wrong values log everyone out. Roll out with staging first.

### C29. Irreversible `chat/migrations/0002_cleanup_old_apps.py`
- **File:** `adoorback/chat/migrations/0002_cleanup_old_apps.py:39-55`
- **Issue:** `DROP TABLE IF EXISTS ... CASCADE` + `DELETE FROM django_migrations` with `RunPython.noop` reverse.
- **Detection:** H — SQL read.
- **Fix Confidence:** 🔴 Do not auto-fix — already applied in prod; editing now is risky (Django won't re-apply). Best path: doc + guard on future similar migrations.

### C30. Redis / Postgres / web ports publicly published
- **File:** `WhoamI-Today-backend/docker-compose.production.yml:10-11, 57, 77`
- **Issue:** All three use `ports:` not `expose:`. No Redis password.
- **Detection:** M — critical *if* EC2 security group is permissive; unknown without access to AWS console.
- **Fix Confidence:** 🔴 Do not auto-fix — switching to `expose:` may break host-side tooling (backups, SSH psql). Verify first.

### C31. Ver.Q feature flags OFF that the product spec says should be ON
- **File:** `WhoamI-Today-frontend/src/constants/featureFlag.ts`
- **Issue:** Per Ver.Q2 spec (user-provided), `CHECK_IN`, `PERSONA`, `QUESTION_RESPONSE_FEATURE`, `POST_VISIBILITY_DEFAULT_CLOSE_FRIEND` should all be TRUE for Ver.Q. Code sets all FALSE. `FRIEND_LIST` vs `FRIEND_FEED` also debatable per "modified profile-list feed" language in the spec. This is the *complement* of C19: C19 = Ver.Q can reach Ver.W features via URL; C31 = Ver.Q users *can't* reach features they're supposed to have.
- **Detection:** M — depends on the provided spec being authoritative; code read is H.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision on the final flag matrix; also requires verifying backend Ver.Q endpoints actually serve these features and data shapes line up.

### C32. Frontend never hits `/api/q/` endpoints — Ver.Q users receive Ver.W-shaped data
- **Files:** `src/utils/apis/user.ts`, `note.ts`, `responses.ts`, and all other API modules.
- **Issue:** Backend exposes `/api/q/user/`, `/api/q/notes/`, `/api/q/qna/` with simplified shapes (no reactions, no `share_type`). Frontend axios always hits `/api/`. A Ver.Q user — even one gated correctly — receives Ver.W response shapes.
- **Detection:** H — grep confirms no `/api/q/` usage in frontend.
- **Fix Confidence:** 🔴 Do not auto-fix — cross-cutting: need axios/API layer that chooses endpoint by `currentUser.current_ver`, plus TS type variants per version. Major refactor surface.

### C33. Backend rarely enforces `current_ver` on endpoints
- **Files:** Almost every `views.py`. Only two enforcement sites found: `adoorback/check_in/views.py:40-47` (subscribe gated `version_w`), `adoorback/account/serializers.py:687-690` (cross-version friend-request blocked).
- **Issue:** Ver.Q user reaching a Ver.W view (via C19) or curl'ing gets the Ver.W response with no server-side version check. Permissions must be enforced on the server too.
- **Detection:** H — grep over backend `views*.py` for `current_ver` / `version_w` / `version_q` comes up nearly empty.
- **Fix Confidence:** 🔴 Do not auto-fix — architectural: add DRF permission class `IsVersion('version_w')` and apply per view. Risk of locking out Ver.W traffic if misconfigured.

### C34. `swap_versions` management command not audited
- **File:** Presumed `WhoamI-Today-backend/adoorback/account/management/commands/swap_versions.py` (per user's QA list; not read in this audit).
- **Issue:** This command mutates `current_ver` on live users and sets `ver_changed_at`. Unverified whether: (a) `ver_changed_at` is set on every user, (b) notifications filter correctly after swap, (c) friend relationships survive, (d) posts/check-ins survive, (e) superuser is excluded, (f) cached feature flags update client-side. High-risk data migration.
- **Detection:** L — flagged as "not audited", not confirmed bug. Blast radius means it should be inspected before next use.
- **Fix Confidence:** 🔴 Do not auto-fix — must audit the command itself first. Running it is destructive; don't trial-run autonomously.

---

## 🟠 IMPORTANT (broken functionality, regressions, N+1, incorrect behavior)

### I1. `/chat/requests` has no frontend UI
- **File:** `adoorback/chat/models.py:291` + `src/index.tsx` (no matching route)
- **Detection:** H — grep confirms no route.
- **Fix Confidence:** 🔴 Do not auto-fix — product scope: build the page or change the redirect target?

### I2. Duplicate `UserFriendRequest` → 500 instead of 4xx
- **File:** `adoorback/account/views.py:1708-1718`
- **Detection:** H — unique constraint + no try/except.
- **Fix Confidence:** 🟡 Draft, then review — wrap in `try/except IntegrityError` or use `get_or_create`. Mechanical but touches user-facing error path.

### I3. `UserFriendRequestDestroy` 500s on missing request
- **File:** `adoorback/account/views.py:1741-1744, 1759-1761`
- **Detection:** H — `.get()` without guard.
- **Fix Confidence:** 🟡 Draft, then review — swap to `get_object_or_404`. Mechanical.

### I4. `MessageSearch` excludes all group messages
- **File:** `adoorback/chat/views.py:454-458`
- **Detection:** H — filter read.
- **Fix Confidence:** 🔴 Do not auto-fix — need to add `| Q(members=user)` AND handle `is_group` in list(); `opponent.id` crash risk if not careful.

### I5. `MessageList.list` double pagination
- **File:** `adoorback/chat/views.py:91-106`
- **Detection:** M — works today; fragile with paginator swaps.
- **Fix Confidence:** 🔴 Do not auto-fix — subtle pagination side-effects; want focused rework.

### I6. N+1 on chat list serializer (unread/request-status/last-message)
- **Files:** `adoorback/chat/serializers.py:121-155`, `views.py:47-50`, `account/models.py:493-514`
- **Detection:** H — queries counted manually.
- **Fix Confidence:** 🔴 Do not auto-fix — N+1 fix needs annotation restructuring; want benchmark before/after.

### I7. `get_or_create_chat_room` / reverse-pair race
- **File:** `adoorback/chat/models.py:212-217, 59-72`
- **Detection:** M — race window is narrow; not reproduced.
- **Fix Confidence:** 🔴 Do not auto-fix — concurrency; want proper `select_for_update` + test.

### I8. `handleRequestChat` ignores failures + auto_accepted
- **File:** `src/components/header/user-header/UserHeader.tsx:36-45`
- **Detection:** H — lines read.
- **Fix Confidence:** 🔴 Do not auto-fix — need to distinguish 4xx/5xx, handle `auto_accepted`, and route accordingly; UX decision for each branch.

### I9. No image size/MIME/dimension validation for chat
- **Files:** `src/components/chat/chat-message-input/ChatMessageInput.tsx:181-192` + `adoorback/chat/models.py:90`
- **Detection:** H — no validation code present.
- **Fix Confidence:** 🔴 Do not auto-fix — product: pick size cap, MIME whitelist; backend validator too.

### I10. `MessageList.perform_create` auto-creates ChatRequest, bypasses gate
- **File:** `adoorback/chat/views.py:115-128`
- **Detection:** M — behavior is explicit in code; likely intentional but contradicts stated "request first" model.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision.

### I11. Image-only / mission note blocked by frontend button
- **File:** `src/components/note/new-note-header/NewNoteHeader.tsx:73`
- **Detection:** H — `canPost = !!noteInfo.content`.
- **Fix Confidence:** 🟡 Draft, then review — relax to `canPost = !!noteInfo.content || noteInfo.images?.length > 0`. Needs spec alignment for Mission vs Photo of the Day.

### I12. Response create redirects before awaiting POST
- **File:** `src/routes/responses/NewResponse.tsx:108-137`
- **Detection:** H — navigate order wrong.
- **Fix Confidence:** 🟡 Draft, then review — reorder to match NewNoteHeader pattern. Mechanical but touches submission flow (loading state).

### I13. `CheckInDescription` caps at 50; backend/ThoughtEditor at 100
- **File:** `src/components/check-in/check-in-edit/check-in-description/CheckInDescription.tsx:46`
- **Detection:** H — constants read.
- **Fix Confidence:** 🟡 Draft, then review — change to 100. Only affects `/check-in/edit` which may itself be dead (see C22/M2).

### I14. Un-ping doesn't delete the notification
- **File:** `adoorback/check_in/views.py:395-413` + `models.py:236-273`
- **Detection:** H — no delete in PokeDelete.
- **Fix Confidence:** 🟡 Draft, then review — pattern from CheckInReact is clear; handle KO + EN and GenericRelation.

### I15. Ping `redirect_url` always `/check-in/`
- **File:** `adoorback/check_in/models.py:269-271`
- **Detection:** H — static string.
- **Fix Confidence:** 🟡 Draft, then review — per-component deep link to `/update?editor=<type>`. Simple change.

### I16. `CheckInEdit` mood allows only 1 emoji
- **File:** `src/routes/check-in/CheckInEdit.tsx:231-233, 64-66`
- **Detection:** H — `as any` cast to single element array.
- **Fix Confidence:** 🟡 Draft, then review — but contingent on C22 (whether to keep this route at all).

### I17. Author-readers M2M `.add()` + `.save()` triggers recursive signal
- **Files:** `adoorback/note/models.py:172-173`, `qna/models.py:276-277`, `check_in/models.py:277-282`
- **Detection:** H — signal + save chain traced.
- **Fix Confidence:** 🟡 Draft, then review — remove the redundant `instance.save()`. But need to confirm nothing else relied on the re-fire.

### I18. Response signal `return` short-circuits answered notifications — see C25.
- **Detection:** H.
- **Fix Confidence:** 🟡 Part of C25 fix batch.

### I19. `UserNoteList` / `UserResponseList` O(N) `is_audience` queries
- **File:** `adoorback/account/views.py:662-664, 680-682`
- **Detection:** H — loop read.
- **Fix Confidence:** 🔴 Do not auto-fix — restructuring to bulk-check is non-trivial; want benchmark.

### I20. `get_like_reaction_user_sample` N+1 per sample
- **Files:** `adoorback/note/serializers.py:120-123`, `qna/serializers.py:87-91`
- **Detection:** H — `User.objects.get(id=...)` in comprehension.
- **Fix Confidence:** 🟡 Draft, then review — swap to bulk `User.objects.filter(id__in=...)` with dict lookup. Straightforward.

### I21. `NoteComments.list` nested `union` + wrong count
- **File:** `adoorback/note/views.py:66-85`, `qna/views.py:93-112`
- **Detection:** M — behavior is wrong in some pagination edge cases.
- **Fix Confidence:** 🔴 Do not auto-fix — pagination+union restructuring; want tests first.

### I22. `select_daily_questions` cron runs every minute, selects globally
- **Files:** `adoorback/qna/cron.py:9`, `qna/algorithms/data_crawler.py:14-28`
- **Detection:** H — `run_every_mins=0`.
- **Fix Confidence:** 🔴 Do not auto-fix — may be deliberate "run constantly"; need product confirmation.

### I23. (duplicate of C17)

### I24. `QNoteSerializer` missing content/image validation
- **File:** `adoorback/note/serializers_q.py:11-35`
- **Detection:** H — no `validate` method.
- **Fix Confidence:** 🟡 Draft, then review — copy the `validate` from `NoteSerializer`.

### I25. `InteractionSerializer.get_type` returns ValidationError
- **File:** `adoorback/like/serializers.py:62`
- **Detection:** H — `return` not `raise`.
- **Fix Confidence:** 🟢 Safe — flip `return` → `raise`.

### I26. Password validator stack too strict
- **File:** `adoorback/adoorback/settings/base.py:191-198`
- **Detection:** M — "too strict" is product, not bug. Clearly user-reported though.
- **Fix Confidence:** 🔴 Do not auto-fix — product decision on final policy.

### I27. Sign-up doesn't route to profile edit → widget guide
- **File:** `src/routes/sign-up/NotiSettings.tsx:58-63`
- **Detection:** M — current code goes to `/friends`/`/feed`; whether widget guide was ever implemented is unclear.
- **Fix Confidence:** 🟡 Draft, then review — add intermediate redirect IF you have designs; 🔴 if widget-guide page needs to be built.

### I28. Connection upgrade_time bound to wrong side after ID swap
- **File:** `adoorback/account/models.py:939-948` + `Connection.save`
- **Detection:** M — requires reading save() + signal handler carefully; behavior is off but may not bite in the common case (requester.id < requestee.id).
- **Fix Confidence:** 🔴 Do not auto-fix — concurrency + ordering; write test first.

### I29. Account delete causes email collision on reuse
- **File:** `adoorback/account/views.py:1096-1104`
- **Detection:** H — unique constraint + dummy-email pattern.
- **Fix Confidence:** 🟡 Draft, then review — use `uuid` suffix on email; needs migration if historical rows should be normalized.

### I30. Filesystem session backend, no volume
- **File:** `adoorback/adoorback/settings/base.py:270-271` + compose
- **Detection:** H — verified.
- **Fix Confidence:** 🔴 Do not auto-fix — session backend change (to db/redis) is a production behavior change.

### I31. Nginx missing `whoami.gina-park.site` cert/block
- **File:** `WhoamI-Today-frontend/docker/nginx/conf.d/whoami.conf:19, 46`
- **Detection:** H — conf read.
- **Fix Confidence:** 🔴 Do not auto-fix — needs Let's Encrypt issuance + DNS; deploy-side task.

### I32. Nginx `/media/` `autoindex on` + served over HTTP
- **File:** `WhoamI-Today-frontend/docker/nginx/conf.d/whoami.conf:32-35, 67-71`
- **Detection:** H — conf read.
- **Fix Confidence:** 🔴 Do not auto-fix — infra config.

### I33. `collectstatic` never runs; Django serves static in DEBUG=False
- **Files:** `start.sh`, `adoorback/adoorback/urls.py:56-59`
- **Detection:** H — read scripts + urls.py.
- **Fix Confidence:** 🔴 Do not auto-fix — deploy-side change + nginx alias addition.

### I34. base.py `CHANNEL_LAYERS` uses `None` address without REDIS_URL
- **File:** `adoorback/adoorback/settings/base.py:174-186`
- **Detection:** M — only matters if base.py loaded standalone; production overrides.
- **Fix Confidence:** 🔴 Do not auto-fix — want to unify dict vs list form between base/prod.

### I35. `requirements.txt` uses `>=` — non-reproducible + CVE floor
- **File:** `adoorback/requirements.txt`
- **Detection:** H — file read.
- **Fix Confidence:** 🔴 Do not auto-fix — pinning to `==` requires resolving the full graph; pip-audit + testing required.

### I36. Dockerfile `COPY .env* ./` bakes secrets
- **File:** `WhoamI-Today-backend/Dockerfile:34`
- **Detection:** H — line read.
- **Fix Confidence:** 🔴 Do not auto-fix — removing it requires verifying `env_file:` is wired everywhere before image push.

### I37. `Visitor` stores IP + UA indefinitely (PII)
- **Files:** `adoorback/tracking/middleware.py:88-113`, `tracking/models.py:20-38`
- **Detection:** M — GDPR risk depends on data exposure + retention policy.
- **Fix Confidence:** 🔴 Do not auto-fix — policy + data-retention decision.

### I38. Translate: no caching, no debounce
- **File:** `src/components/_common/content-translation/ContentTranslation.tsx:19-31`
- **Detection:** H — verified by component read.
- **Fix Confidence:** 🔴 Do not auto-fix — want to decide backend-cache vs frontend-cache first.

### I39. Axios no 401 / lang interceptor
- **File:** `src/utils/apis/axios.ts:1-34`
- **Detection:** H — file read.
- **Fix Confidence:** 🔴 Do not auto-fix — global interceptor touches every request; high blast radius.

### I40. `PROD_BASE_URL` hardcoded
- **File:** `src/utils/apis/axios.ts:5`
- **Detection:** H — constant read.
- **Fix Confidence:** 🔴 Do not auto-fix — env plumbing through craco + Docker; coordinate with deploy.

### I41. `useBoundStore` selector without `useShallow` (78 sites)
- **Files:** `src/index.tsx:279-285` + widespread
- **Detection:** H — grep counted.
- **Fix Confidence:** 🔴 Do not auto-fix — refactor across many files; rendering semantics change risks unexpected breakage.

### I42. Missing `search.svg` asset
- **Files:** `src/components/_common/search-input/SearchInput.tsx:58`, `src/components/check-in/.../CheckInSpotifySearchInput.tsx:21`
- **Detection:** H — file not in `public/icons`.
- **Fix Confidence:** 🟡 Draft, then review — swap to `search_black` OR add real asset. Mechanical.

### I43. `Share.tsx` hardcoded hex + English-only labels
- **File:** `src/routes/share/Share.tsx:68, 70, 77, 90, 92, 100, 130`
- **Detection:** H — lines read.
- **Fix Confidence:** 🟡 Draft, then review — token + i18n conversion; simple but touches visual styling.

### I44. `Header.tsx` case for `/my/pings`
- **File:** `src/components/header/Header.tsx:29-30`
- **Detection:** H — route doesn't exist.
- **Fix Confidence:** 🟢 Safe — delete the case.

### I45. `UserTag` only supports Comments; Notes silently ignored
- **File:** `adoorback/user_tag/models.py:72-87` + `comment/models.py:197`
- **Detection:** H — signal read.
- **Fix Confidence:** 🟡 Draft, then review — extend signal to Note; need to decide semantics (tag in Note body creates notification to tagged user?).

### I46. `UserTagSerializer.validate` crashes if invoked
- **File:** `adoorback/user_tag/serializers.py:12-17`
- **Detection:** H — `len(int)` is TypeError; latent since serializer is read-only today.
- **Fix Confidence:** 🟢 Safe — remove the broken `len(...)` checks or replace with integer range checks; latent so no production impact.

### I47. Report endpoints have no rate limit
- **Files:** `adoorback/content_report/views.py`, `user_report/views.py`
- **Detection:** H — no throttle class.
- **Fix Confidence:** 🟡 Draft, then review — add DRF `UserRateThrottle` per endpoint. Needs throttle rates decided.

### I48. Playlist POST/DELETE routes don't exist
- **Files:** `adoorback/playlist/urls.py:4-6`, `src/utils/apis/playlist.ts:17-26`
- **Detection:** H — both sides verified dead.
- **Fix Confidence:** 🔴 Do not auto-fix — product: wire up the playlist app, or delete the FE/BE leftovers?

### I49. Playlist feed N+1 + `order_by('?')`
- **Files:** `adoorback/playlist/views.py:83-87, 154`
- **Detection:** H — loop read.
- **Fix Confidence:** 🔴 Do not auto-fix — depends on I48 (keep playlist at all?).

### I50. `ALLOWED_HOSTS` regex string
- **File:** `adoorback/adoorback/settings/production.py:56`
- **Detection:** H — Django behavior doc.
- **Fix Confidence:** 🟢 Safe — remove the regex string (`.gina-park.site` wildcard already present).

### I51. Ver.Q reaches Discover/Update/Questions — see C19.
- **Detection:** H.
- **Fix Confidence:** 🔴 Part of C19 fix.

### I52. `FriendsFeed` non-shallow selector
- **File:** `src/routes/friends/FriendsFeed.tsx:22-25`
- **Detection:** H — selector read.
- **Fix Confidence:** 🟡 Draft, then review — wrap in `useShallow` or drop unused `myProfile`. Local fix.

### I53. `SCREEN_WIDTH` captured at module load
- **File:** `src/constants/layout.ts:6-7`
- **Detection:** H — module-level `window.innerWidth`.
- **Fix Confidence:** 🔴 Do not auto-fix — switching to hook affects every `FixedFullScreen` consumer; want focused migration.

### I54. Emoji reaction picker clips on small viewports / keyboard
- **File:** `src/components/chat/chat-message-item/ChatMessageItem.tsx:61-79`
- **Detection:** M — reproduced only on first message + keyboard up.
- **Fix Confidence:** 🟡 Draft, then review — add viewport clamp; mechanical but needs manual verification on iOS + Android keyboards.

### I55. Slack-reported open bugs (misc)
- Mission posting text-required (I11), 1:1 tab badge stale, push w/ text+image, reaction popup clipped (I54), widget black/single, see-more-details handle, sidebar broken.
- **Detection:** Varies per item; some (I11, I54) are H-detected; widget + sidebar not investigated in this audit (out of scope).
- **Fix Confidence:** 🔴 Do not auto-fix — each needs individual investigation before Claude can fix.

---

## 🟡 MINOR (hygiene, tech debt, dead code, logging, UX polish)

### M1. Debug `print` / `console.log` in production code
- Listed locations: `adoorback/chat/views.py:173, 192`; `src/routes/chat/_hooks/useChatListSocket.ts:42, 47, 52, 56`; `src/components/chat/chat-message-input/ChatMessageInput.tsx:165`; `adoorback/user_tag/models.py:86`; `adoorback/comment/models.py:222`; `adoorback/qna/cron.py:14-18, 28-38`; `adoorback/account/models.py:1013`; `src/routes/Root.tsx:42-44`; `src/i18n/index.ts:18`.
- **Detection:** H — lines read.
- **Fix Confidence:** 🟡 Draft, then review — most are safe to delete; `ChatMessageInput:165` is on an error branch (might be intentional telemetry → keep or swap to logger); cron prints might be intentional "job ran" marker.

### M2. Dead routes / orphan code
- Listed items: 11 FE routes w/o nav source; orphan icon exports; orphan `useRedirectGuard`; empty `user_tag/admin.py`; commented `UserTagSearch` URL; unused `TranslateResponse`; duplicate `return qs` in `account/views.py:2836-2837`.
- **Detection:** H per the listed items (grep-verified).
- **Fix Confidence:** 🟡 Draft, then review — deletion is mechanical, but want you to confirm no QR codes / deep-links / push notif payloads point to these routes before I delete. The single-line cleanups (duplicate `return qs`) are 🟢.

### M3. `ChatRoomOpponent.unread_count` TS field unused
- **File:** `src/models/chat.ts:3-10`
- **Detection:** H — grep confirms no consumer.
- **Fix Confidence:** 🟢 Safe — make optional or remove.

### M4. `ChatList` socket duplicate `close` listener
- **File:** `src/routes/chat/_hooks/useChatListSocket.ts:51-70`
- **Detection:** H — lines read.
- **Fix Confidence:** 🟡 Draft, then review — remove one listener; touches the reconnect path (fragile contract).

### M5. `UserHeader.unreadCount` never passed
- **File:** `src/components/header/user-header/UserHeader.tsx:62-77`
- **Detection:** H — grep confirms.
- **Fix Confidence:** 🟡 Draft, then review — either remove the prop or wire it from unread store.

### M6. Group `handleLeave` no WS broadcast
- **File:** `adoorback/chat/views.py:569-585`
- **Detection:** H — lines read.
- **Fix Confidence:** 🔴 Do not auto-fix — adding a broadcast touches consumer message contract; want review.

### M7. Group push notifications silently not sent
- **File:** `adoorback/chat/models.py:237-239`
- **Detection:** H — early return on null receiver.
- **Fix Confidence:** 🔴 Do not auto-fix — product: ship per-member FCM for group chats, or not?

### M8. `NoteImage` HARD_DELETE vs Note SOFT_DELETE cascade
- **File:** `adoorback/note/models.py:158, 176-179`
- **Detection:** M — inconsistency; impact depends on whether undelete is actually used.
- **Fix Confidence:** 🟡 Draft, then review — align policies; simple but touches delete semantics.

### M9. `Note.visibility` TS singular; backend returns array
- **File:** `src/models/post.ts:117`
- **Detection:** H — confirmed by serializer.
- **Fix Confidence:** 🟢 Safe — change TS type to array. Type-only.

### M10. `ReactionList.get_queryset` audience gap
- **File:** `adoorback/reaction/views.py:40-42`
- **Detection:** M — unusual but not severe (emoji IDs only).
- **Fix Confidence:** 🟡 Draft, then review — add audience filter; tie-in with C12 fix batch.

### M11. N+1 on `/me/` chips + profile
- **File:** `adoorback/account/serializers.py:126-132, 305-402`
- **Detection:** H — queries counted.
- **Fix Confidence:** 🟡 Draft, then review — group-in-Python pattern; mechanical but want perf benchmark.

### M12. Bulk-read endpoints use per-note `.add()` loop
- **File:** `adoorback/account/views.py:1949-1953, 1976-1979`
- **Detection:** H — line read.
- **Fix Confidence:** 🟡 Draft, then review — `user.read_notes.add(*notes)`. Mechanical.

### M13. `TIME_ZONE = 'America/Los_Angeles'`
- **File:** `adoorback/adoorback/settings/base.py:214`
- **Detection:** L — might be intentional (origin of project).
- **Fix Confidence:** 🔴 Do not auto-fix — product: change to KST affects cron times across the system.

### M14. `TimedRotatingFileHandler` no `backupCount`
- **File:** `adoorback/adoorback/settings/base.py:307-338`
- **Detection:** H — logger config read.
- **Fix Confidence:** 🟡 Draft, then review — add `backupCount=30`. Trivial but operational.

### M15. Frontend Dockerfile no build-time env ARG
- **File:** `WhoamI-Today-frontend/Dockerfile:1-25`
- **Detection:** M — missing plumbing; depends on how `.env` is sourced today.
- **Fix Confidence:** 🔴 Do not auto-fix — coordinate with deploy.

### M16. `UserFollowStatus` TS declares unserved fields
- **File:** `src/models/user.ts:32-37`
- **Detection:** H — grep confirms.
- **Fix Confidence:** 🟢 Safe — remove the four unused fields (or mark optional).

### M17. Chat routing inconsistencies
- `/my/chats` duplicates `/chats`; `:responseId/likes` orphan; `:noteId` wrong param.
- **Detection:** H — verified.
- **Fix Confidence:** 🟡 Draft, then review — param rename + route deletion; confirm no external links first.

### M18. `ChatMessageInput userId` misnamed in group mode
- **File:** `src/components/chat/chat-message-input/ChatMessageInput.tsx:89, 156-157`
- **Detection:** H — behavior read.
- **Fix Confidence:** 🟡 Draft, then review — rename prop to `targetId`; touches call sites.

### M19. `EmojiReactionList` length/slice inconsistency
- **File:** `src/components/reaction/emoji-reaction-list/EmojiReactionList.tsx:11-14, 32`
- **Detection:** M — behavior with 4-5 emojis is off; may or may not match design intent.
- **Fix Confidence:** 🟡 Draft, then review — need spec for overflow behavior.

### M20. `CreateGroupChat` 3+ UI vs 2+ backend
- **File:** `src/routes/chat/CreateGroupChat.tsx:55, 95, 163` vs `adoorback/chat/views.py:490-505`
- **Detection:** H — both sides read.
- **Fix Confidence:** 🔴 Do not auto-fix — product: which is the correct minimum?

### M21. Docker hygiene (3.9 EOL, no USER, partial healthcheck)
- **Detection:** H — files read.
- **Fix Confidence:** 🔴 Do not auto-fix — Python upgrade is a project-wide task; non-root USER requires verifying file permissions in app dir.

### M22. `DB_HOST` default is `localhost`
- **File:** `adoorback/adoorback/settings/production.py:19`
- **Detection:** H — line read.
- **Fix Confidence:** 🟡 Draft, then review — default to `'db'` to match compose service. But check `.env` override first.

### M23. Unlock bypass key committed in nginx conf
- **File:** `WhoamI-Today-frontend/docker/nginx/conf.d/whoami.conf`
- **Detection:** H — conf read.
- **Fix Confidence:** 🔴 Do not auto-fix — rotate key out-of-band; then update.

### M24. Cron `runcrons --force` + CronJobBase.schedule inert
- **File:** `adoorback/cron/crontab_jobs:3-6`
- **Detection:** H — cron behavior verified.
- **Fix Confidence:** 🔴 Do not auto-fix — cron model change; affects scheduling semantics.

### M25. `UserReport.post_save` two queries instead of `Q() | Q()`
- **File:** `adoorback/user_report/models.py:57-60`
- **Detection:** H — lines read.
- **Fix Confidence:** 🟡 Draft, then review — minor perf fix; mechanical.

### M26. `Pageview` no index on `view_time` / `visitor`
- **File:** `adoorback/tracking/models.py:77-93`
- **Detection:** M — slowness appears only at scale.
- **Fix Confidence:** 🟡 Draft, then review — add `class Meta: indexes = [...]` + migration.

### M27. `get_ip_address` trusts `X-Forwarded-For`
- **File:** `adoorback/tracking/utils.py:6-22`
- **Detection:** M — security depends on whether a trusting proxy is in front.
- **Fix Confidence:** 🔴 Do not auto-fix — security-sensitive; need infra knowledge.

### M28. `@ts-ignore` / `as any` in 10 files
- **Detection:** H — grepped.
- **Fix Confidence:** 🔴 Do not auto-fix — each site needs per-case analysis; blanket removal risks masking real type problems.

### M29. Tab type `'my'` unused
- **File:** `src/components/tab/Tab.tsx:13`
- **Detection:** H.
- **Fix Confidence:** 🟢 Safe — remove the type variant.

### M30. Two reset-password paths
- **File:** `src/index.tsx:229, 264`
- **Detection:** M — arguably intentional (authed vs unauthed flow).
- **Fix Confidence:** 🔴 Do not auto-fix — product.

### M31. `CreateGroupChat` 3+ enforcement — same as M20.

### M32. `TMI_OF_THE_DAY` has no special validation
- **File:** `adoorback/note/serializers.py:86-91`
- **Detection:** M — may be intentional.
- **Fix Confidence:** 🟡 Draft, then review — add validation only if product wants it.

### M33. `ContentReport.__str__` crashes on deleted target
- **File:** `adoorback/content_report/models.py:28-29`
- **Detection:** H — line read.
- **Fix Confidence:** 🟡 Draft, then review — guard: `return self.target.type if self.target else '(deleted)'`. Admin-only impact.

### M34. Song archival edge case — first CheckIn with null `song_updated_at`
- **File:** `adoorback/check_in/models.py:83`, `check_in/views.py:258-273`
- **Detection:** M — edge case; not reproduced end-to-end.
- **Fix Confidence:** 🟡 Draft, then review — initialize `song_updated_at` on first CheckIn creation. Small but needs test.

---

## Top-5 Recommended Next Actions

Given the ratings, if you want Claude to fix things autonomously now, the low-risk set to start with is:

**🟢 Safe, batchable into one small PR** (~10 items):
C5, C13, C17, C18, C21, C26, I25, I44, I50, M3 — plus M9/M16/M29 and the duplicate `return qs` (M2 subset).

After you sign off on that, the next tier (🟡 — I draft, you review) starts making bigger dents in C16, C25, I2, I3, I11–I17, I42, M1–M2 cleanups.

The 🔴 set should stay on your plate / a planned engineering initiative — they're genuinely not safe for an autonomous pass.
