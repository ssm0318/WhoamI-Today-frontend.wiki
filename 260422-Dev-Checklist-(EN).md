# WhoAmI Today — QA Checklist

Derived from full-stack code audit on **2026-04-22**.
Organized by feature area with end-to-end verification steps.
⚠️ markers flag items where a bug is already known — see `CURRENT-ERRORS.md` (IDs in parentheses).

---

## 0. Pre-Commit / Pre-Deploy Hygiene

### Build
- [ ] `source ~/.nvm/nvm.sh && nvm use 18 && npx craco build` passes
- [ ] `npx prettier --write` on changed files
- [ ] Backend: `python manage.py makemigrations --check` (no unapplied model changes)
- [ ] Backend: `python manage.py migrate` succeeds
- [ ] No `console.log` / `print` added to production paths (grep before commit)

### API Sync
- [ ] Every new frontend API call has a matching backend URL+view
- [ ] Serializer field names & types match TypeScript interfaces
- [ ] Optional fields use `null=True, blank=True` or frontend sends them
- [ ] DRF `read_only_fields` set for server-populated fields (id, user, timestamps)

### State Management
- [ ] Render-path store access uses reactive selectors, never `.getState()`
- [ ] Store selectors that return objects are wrapped in `useShallow(...)` (see I41)
- [ ] ID comparisons use `Number(a) === Number(b)` (API may return string)
- [ ] WebSocket `useEffect` deps don't include full profile objects (use `.id`)

### Layout
- [ ] Fixed-position elements use `left: 50%; transform: translateX(-50%); max-width: 500px`
- [ ] `Typo` clicks wrapped in `<button>` (Typo doesn't accept onClick/style)
- [ ] `SCREEN_WIDTH` / `SCREEN_HEIGHT` consumers don't rely on them updating on resize (I53)

---

## 1. Authentication & Sign-up

### Sign-up Flow
- [ ] Email verification works end-to-end
- [ ] Email duplicate check (`POST /api/user/signup/email/`)
- [ ] Username duplicate check (`POST /api/user/signup/username/`)
- [ ] Password validation (`POST /api/user/signup/password/`)
- [ ] Birthday input accepted
- [ ] Inviter birthday input accepted (invite flow)
- [ ] After signup, new user row has `current_ver` and `user_group` set correctly per the cohort they were assigned
- [ ] ⚠️ Password validation currently requires number + upper + lower + symbol (I26) — align with product spec (user reported too strict, min 4 chars requested)
- [ ] ⚠️ After sign-up → profile edit page → widget installation guide (I27 — currently routes to `/friends` or `/feed`, no widget guide exists)
- [ ] "Done" button enabled immediately (product ask)
- [ ] New user with `has_changed_pw=false` redirects to `/settings/reset-password?first_login=true` (⚠️ C21 — redirect is a no-op; must fix)

### Login / Session
- [ ] Login sets `access_token` cookie
- [ ] ⚠️ Cookie is NOT HttpOnly (C3 FIXME) — JS can read token, XSS = full ATO
- [ ] JWT token used for WebSocket auth (`?token=` query param)
- [ ] Invalid / expired token: WS closes with 403, NOT a 500 NameError (⚠️ C5)
- [ ] Session persists across reloads
- [ ] Logout clears cookies and redirects to `/signin`
- [ ] 401 on any API call: global interceptor redirects to `/signin` (⚠️ I39 — currently no global handler)

### Password Reset
- [ ] `/settings/reset-password?first_login=true` (authed) works
- [ ] `/reset-password/:id/:token` (unauthed) works
- [ ] Weak password returns field error, not 500

---

## 2. Account & Profile

- [ ] `/me/` endpoint: check query count (currently 7 for chips + 8–10 for profile — I11, M11)
- [ ] Profile image upload deletes old file; new hash persisted
- [ ] Username edit: updates `username_history`, rewrites `redirect_url` on existing notifications
- [ ] Username edit rejects `@` / `.` / >20 chars
- [ ] `interests_friends_only` / `persona_friends_only` / `pronouns_friends_only` / `bio_friends_only` hide data from strangers
- [ ] ⚠️ Blocked user (UserReport) CANNOT view target's profile (C11 — currently CAN)
- [ ] ⚠️ Blocked user excluded from `UserSearch` results (C11 extension)
- [ ] `/me/chips/` category update replaces only that category
- [ ] Custom chip limit: max 5 per category
- [ ] Account delete invalidates cookie AND frees username for re-registration (I29 — email collision possible)
- [ ] Version W user sees `chips_by_category` / `custom_chips`; Ver.Q uses `views_q.QCurrentUserDetail`

---

## 3. Friend Requests & Connections

- [ ] Send friend request → appears in recipient's list
- [ ] Friend request payload carries `requester_choice` (friend / close_friend)
- [ ] Friend request type UI shows a friend/close_friend selector (`FRIEND_REQUEST_TYPE` flag, Ver.W)
- [ ] Block-recommendation endpoint (`POST /api/user/block-recommendation/`) removes that user from recommendation feed
- [ ] ⚠️ Duplicate friend request returns 4xx, NOT 500 (I2)
- [ ] ⚠️ Canceling a request that no longer exists returns 404, NOT 500 (I3)
- [ ] ⚠️ `isDefault=true` friend request path works (C14 — currently 404)
- [ ] Friend limit 35 enforced on accept
- [ ] Close-friend limit 15 enforced
- [ ] Different-version friend request rejected with toast
- [ ] Accepting a friend request: creates Connection + chat room; subscribes close-friends (version_w) as check-in subscribers
- [ ] Unfriend removes Connection, notifications, chat-room subscriptions, favorites, hidden lists
- [ ] ⚠️ Upgrade to close_friend: verify `user1_upgrade_time` / `user2_upgrade_time` are set on the correct side (I28 — swap by ID may mis-bind)
- [ ] FriendFriendList 403 for non-friends

---

## 4. Notifications

### List & Mark-read
- [ ] `/notifications/` returns only caller's notifications
- [ ] Items older than `ver_changed_at` hidden (post-version-swap filter)
- [ ] ⚠️ PATCH `/notifications/read/` with arbitrary `ids` from another user is blocked (C1 — currently marks them read)
- [ ] `/notifications/mark-all-read/` only affects caller
- [ ] ⚠️ Legacy row with `message_en=NULL` does NOT crash the list (C18)
- [ ] FCM push delivery: tap-through lands on correct in-app route for every notification type

### Grouping & Counts
- [ ] ⚠️ "X sent you N messages!" counter stays correct at 10, 15, 20 (C16 — currently collapses after 9)
- [ ] ⚠️ `NotificationManager.find_recent_message` doesn't `AttributeError` on first call (C17)
- [ ] Friend-request notification auto-hides on accept/reject
- [ ] Multi-actor like/comment: "A, B, and N others liked…" builds correctly
- [ ] Removing a like updates / removes its notification
- [ ] Username change rewrites existing notifications' `redirect_url`

### FCM / Push
- [ ] Firebase push body matches in-app message locale
- [ ] Deleting a notification cancels FCM delivery
- [ ] ⚠️ Group chat messages do NOT trigger push (M7) — confirm product intent
- [ ] Verify credentials path (⚠️ C7 — `serviceAccountKey.json` committed; rotate + re-path)

---

## 5. Check-In System

### Per-Component Visibility
- [ ] Each component (battery, mood, thought, song) has independent setting
- [ ] `public` visible to strangers IF top-level visibility also public
- [ ] `friends` visible only to connected users
- [ ] ⚠️ `close_friends`: verify NOT leaked to regular friends on friend-list feed (C10 — currently leaks)
- [ ] `only_me` hides from all viewers including friends
- [ ] Auto-archive: components with `*_updated_at > 12h` serialize as `only_me` + null data for non-owners
- [ ] Archived component: owner sees raw value; non-owner sees null
- [ ] Component with null `*_updated_at` is NOT treated as archived
- [ ] ⚠️ Song created before any active check-in auto-archives correctly (minor edge — M34)

### Component Constraints
- [ ] Battery: emoji display, borderless on friend cards, bordered on profile
- [ ] Mood: up to 5 emojis (backend JSONField array)
- [ ] ⚠️ `CheckInEdit` mood allows only 1 emoji (I16) — mismatch with `UpdateCheckin`
- [ ] Thought: ⚠️ `CheckInDescription` caps at 50 chars while backend and `ThoughtEditor` allow 100 (I13) — align
- [ ] Song: separate API (`POST /check_in/song/`); Spotify oEmbed fallback works

### Check-In Edit
- [ ] `/update` (`UpdateCheckin`) saves each quadrant independently
- [ ] ⚠️ `/check-in/edit` ties thought + mood visibility to one toggle (C22) — either remove this route or fix
- [ ] Save persists to backend (verify via Django shell)
- [ ] Friend feed check-in edit → Check-In tab
- [ ] Thought snippet updates on friend list when changed (SWR revalidation)
- [ ] `UpdateCheckin.tsx` shows archived badge on quadrants with archived data
- [ ] Deep-link `/update?editor=mood|battery|song|thought` opens the right editor

### Ping (formerly Nudge)
- [ ] All UI says "Ping" not "Nudge"
- [ ] 4 types: battery / mood / thought / song (NOT "status")
- [ ] Daily ping limit 5 total per sender; 6th returns 429
- [ ] Same (receiver, component) ping twice per day → 400
- [ ] Cannot ping self
- [ ] Un-ping dialog: "Un-ping?" / "This will remove your ping."
- [ ] ⚠️ Un-ping deletes the recipient's notification (I14 — currently does not)
- [ ] Notification text: Korean and English variants match
- [ ] ⚠️ Notification `redirect_url` deep-links to `/update?editor=<type>` (I15 — currently static `/check-in/`)

### Check-in Subscription (Ver.W)
- [ ] Accepting a close-friend request auto-subscribes both sides as check-in subscribers
- [ ] `POST /api/user/friends/check-in-subscribe/` toggles subscription
- [ ] Subscriber receives a push + in-app notification when the subject updates any check-in component
- [ ] 5-minute batched notifications: if the subject updates 3 times in 5 min, subscribers get one aggregated notification (not 3)
- [ ] Unsubscribing stops delivery within one cron tick
- [ ] Ver.Q user: subscribe endpoint returns 403 (✅ check_in/views.py:40-47 enforces this)

---

## 6. Chat System — 1-on-1

### Message Sending
- [ ] Text → Enter → right-aligned (cyan) for self, left (gray) for opponent
- [ ] Empty message cannot be sent
- [ ] Emoji picker: inserts emoji, doesn't auto-send
- [ ] Emoji picker shows categories, search, skin tones, recently used
- [ ] Image attachment: pick → preview → send → image in chat
- [ ] ⚠️ Image attachment: frontend validates max size (e.g. 5 MB) and MIME (I9 — currently unvalidated)
- [ ] Image in chat: tap → full-screen popup within 500px app bounds → tap dismisses

### Real-time
- [ ] WebSocket connects on page entry
- [ ] New messages from opponent appear instantly
- [ ] Typing indicator: "{name} is typing..." appears in opponent's view within 2s
- [ ] Typing indicator clears when message arrives or after 3s
- [ ] ⚠️ `ChatConsumer` validates that caller is user1 or user2 of room (C4 — currently does not)
- [ ] ⚠️ Open socket does NOT disconnect+reconnect on every new message (C20)

### Unread Tracking
- [ ] Chats-tab badge updates on received message
- [ ] Unread clears after opening chat
- [ ] `markMessagesRead` API returns 200 (not 500)
- [ ] `getMyProfile()` refresh after mark-read updates tab badge
- [ ] ⚠️ Slack report: 1:1 chat tab badge not updating on new messages — verify

### Navigation
- [ ] Tap opponent name in header → profile
- [ ] Back → chat list (no loop)
- [ ] Friend profile chat icon → opens chat
- [ ] Non-friend profile "Chat" button → sends ChatRequest

### Reply & Reactions
- [ ] Swipe right on message → reply bar appears in input
- [ ] Reply quote shows in sent message (`parent_preview`)
- [ ] Double-tap → heart reaction
- [ ] Long-press → emoji picker
- [ ] ⚠️ Reaction picker does NOT clip against keyboard / input bar / header (I54)
- [ ] Reaction badge shown below message

### Content Share into Chat
- [ ] From a note detail: "share to chat" opens a chat-picker sheet
- [ ] From a response detail: same flow
- [ ] From a question detail: same flow
- [ ] Receiving side: the shared content renders as an embedded preview card in the chat, tap → opens the detail page
- [ ] Shared content respects audience: if the receiver isn't an audience for that content, the embed shows a placeholder (not the data)

---

## 7. Chat System — Group

### Creation
- [ ] Chat list "+" → New Chat
- [ ] Tap single friend → 1-on-1 (not group)
- [ ] "New Group Chat" → checkbox mode
- [ ] ⚠️ UI requires 3+ total (self + 2); backend allows 2+ (M20) — align
- [ ] Max 10 members enforced (toast on exceed)
- [ ] Group name input appears when 2+ selected
- [ ] Cancel clears selection and exits group mode

### Messaging
- [ ] Own messages RIGHT, others LEFT
- [ ] Sender username shown above non-own messages
- [ ] Text / emoji / image send works
- [ ] Notification signal does NOT crash on `receiver=None` (✅ handled)
- [ ] ⚠️ Group messages do NOT trigger push notification (M7 — product decision)

### Management
- [ ] Header: group name centered with pencil icon
- [ ] Tap pencil → inline edit → save on Enter/blur
- [ ] Member count icon in header
- [ ] Member drawer stays within 500px bounds
- [ ] Profile pics tappable → profile page
- [ ] Add Member page excludes existing members
- [ ] Leave Group → confirmation → leaves
- [ ] ⚠️ Survivors' chat list updates in real-time on leave (M6 — currently stale)

### Unread
- [ ] Uses `GroupReadCursor` (per-user, not per-message `is_read`)
- [ ] Group unread included in tab badge total
- [ ] Messages sent to one group don't affect other groups' previews
- [ ] Mark-read fires on entry + new WS message
- [ ] ⚠️ N+1 queries on chat list for groups (I6) — monitor

### WebSocket
- [ ] `GroupChatConsumer` validates membership on connect (✅ correct)
- [ ] Typing shows "{name} is typing..."
- [ ] Reactions broadcast to group room (not 1-on-1)
- [ ] ⚠️ Socket does NOT disconnect+reconnect on every incoming message (C20 — GroupChat variant)

---

## 8. Chat List

- [ ] No back arrow (top-level tab)
- [ ] Profile pics 1-on-1; 2x2 grid for groups
- [ ] Rooms sorted by most recent message
- [ ] Last message preview shown
- [ ] Unread badge per room (cyan pill)
- [ ] Typing indicator under opponent name
- [ ] Real-time: new messages update preview + reorder
- [ ] Tap → correct chat (1-on-1 vs group)
- [ ] ⚠️ `/my/chats` duplicates `/chats` (M2)

### Search
- [ ] Search icon → search page
- [ ] Debounced (300ms)
- [ ] Query highlighted in results
- [ ] Tap result → opens chat, scrolls to message (purple highlight)
- [ ] Back → results + scroll preserved
- [ ] ⚠️ Group messages included in search (I4 — currently excluded)

---

## 9. Chat Requests

- [ ] Non-friend profile shows "Chat" button (purple)
- [ ] Tap sends `POST /chat/requests/`
- [ ] Button → "Requested" (gray, disabled)
- [ ] Revisiting shows "Requested" (persisted)
- [ ] Duplicate request → 400, not 500 (IntegrityError handled)
- [ ] ⚠️ Receiver has UI to accept/decline the incoming request (I1 — `/chat/requests` route missing)
- [ ] ⚠️ Counter-request auto-accept: UI navigates to `/users/<id>/chat` (I8 — currently shows "Requested")
- [ ] ⚠️ Failure of request does NOT show "Requested" (I8)
- [ ] Friend profiles show chat icon, not request button
- [ ] Own profile shows neither
- [ ] ⚠️ `MessageList.perform_create` should NOT bypass the request gate (I10)

---

## 10. Notes & Sharing

### Create
- [ ] Text only → success
- [ ] ⚠️ Image only → succeeds backend-side but UI disables Post (I11) — fix button guard
- [ ] Text + image → success
- [ ] 2+ images: frontend currently keeps only last one (clarify spec)
- [ ] Each visibility (only_me, close_friends, friends, public) saved correctly
- [ ] Redirect to `/notes/<id>` after post (NewNoteHeader path correct)
- [ ] Edit existing note: `is_edited` flips only when content actually changed
- [ ] ⚠️ Subscribers receive exactly ONE notification (I17 — currently duplicates via recursive save)
- [ ] Ver.Q: `QNoteSerializer` validates content/image (I24 — currently does not)

### Types (Photo / Mission / TMI)
- [ ] Photo of the Day: image required (backend OK; UI ⚠️ I11)
- [ ] Photo of the Day: no image → 400
- [ ] Mission mode: markMissionCompleted only fires on success (NewNoteHeader:51-53)
- [ ] Mission post with image-only: blocked by UI button guard (⚠️ I11)
- [ ] TMI mode: verify placeholder + whether any server-side rules should apply (M32)

### Detail & Likes
- [ ] ⚠️ `/notes/<id>/default/` 404 — remove dead call (C15)
- [ ] ⚠️ `/notes/<id>/likes/` 404 — fix API or remove caller (C15)
- [ ] Likes popup opens real endpoint
- [ ] ⚠️ Non-audience cannot like/comment/react on friends-only/close-friends/only-me notes (C12)

---

## 11. Questions & Responses

### Question Flow
- [ ] Daily questions are timezone-aware per user
- [ ] `QuestionList` returns 14 recent; no future items
- [ ] ⚠️ `select_daily_questions` cron doesn't run every minute (I22 — currently does)
- [ ] ResponseRequest: duplicate handled with unique constraint
- [ ] ⚠️ Invalid requester/requestee IDs → 400/404 (I20 — currently 500)

### Response Flow
- [ ] Create response with `public` / `friends` / `close_friends`
- [ ] ⚠️ `only_me` NOT offered in UI (C13 — currently offered, causes NameError 500)
- [ ] ⚠️ Response create redirects to `/responses/<id>` only on success (I12 — currently navigates to `/my` preemptively)
- [ ] ⚠️ `NewResponse` reads `myProfile` reactively (C13 — currently `.getState()`)
- [ ] Response-answered notification sent to ALL requesters (⚠️ C25 — loop uses `return`)

### Comments
- [ ] ⚠️ Non-friend cannot POST a comment on a friends-only note (C12)
- [ ] Non-friend cannot see private comments (to_representation)
- [ ] ⚠️ Content-report by one participant does NOT silence notifications for others (C25)
- [ ] Comment notification redirect_url correct
- [ ] ⚠️ Debug `print` removed from comment/models.py:222 (M1)

### Likes & Reactions
- [ ] Like same note twice → 400 `duplicate_like`
- [ ] Unlike then re-like works (soft-delete + new row)
- [ ] ⚠️ Non-audience cannot like a restricted post (C12)
- [ ] Reaction: same emoji+user+target duplicate → 400
- [ ] ⚠️ Non-audience cannot react on restricted post (C12)
- [ ] ⚠️ `InteractionSerializer` unknown type returns error correctly (I25)

### User Tagging
- [ ] Tag a friend in comment → notification
- [ ] Tag a blocked user → `BlockedUserTag` error
- [ ] Tag a user who blocked me → `BlockingUserTag` error
- [ ] ⚠️ Tag a stranger (non-friend): currently succeeds (C27) — confirm intended behavior
- [ ] ⚠️ `@!`, `@ `, `@@`, `@-` in content: currently crashes (C26)
- [ ] ⚠️ Tag in Note body creates UserTag row (I45 — currently Comment-only)

---

## 12. Content & User Reports

### Content Report
- [ ] Report a Note / Response / Comment / Message / CheckIn — all create rows
- [ ] ⚠️ Unknown `target_type` returns 400, NOT 500 (C23)
- [ ] ⚠️ Missing `target_type` / `target_id` returns 400, NOT silent 201 (C23)
- [ ] Reporter's feed excludes the reported item
- [ ] ⚠️ Rate limit (I47)

### User Report / Block
- [ ] Report user B as A → connection deleted, related requests cleaned
- [ ] Reported user's posts absent from reporter's feed
- [ ] Cannot send friend request to blocked user
- [ ] ⚠️ Cannot report self (C24)
- [ ] Re-report idempotent via unique constraint
- [ ] ⚠️ Reported user's profile inaccessible (C11)

---

## 13. Translate

- [ ] ⚠️ Unauth'd POST `/api/translate/` returns 401 (C2 — currently 200)
- [ ] Multi-MB payload rejected (no current length cap)
- [ ] Invalid `target_language` returns 400 (not 500)
- [ ] ⚠️ Same note translated multiple times uses cache (I38 — currently N Google calls)
- [ ] Button hidden when source == target language
- [ ] GOOGLE_APPLICATION_CREDENTIALS is env-injected (not committed)

---

## 14. Playlist

- [ ] ⚠️ `playlist` app is orphaned frontend-side (I48). Decide: wire up or delete `utils/apis/playlist.ts` + `models/playlist.ts`.
- [ ] If wired: `shareSong` / `unshareSong` backend routes exist (I48 currently 404/405)
- [ ] Feed dedupes same song across categories
- [ ] Feed excludes reported + friend users
- [ ] Feed resets at local midnight
- [ ] Performance: 500 friends → feed gen latency (I49 N+1)

---

## 15. Version Branching (W vs Q)

### Feature flag matrix
- [ ] Flag matrix in `featureFlag.ts` matches the product spec for Ver.W and Ver.Q
- [ ] ⚠️ Ver.Q `CHECK_IN`, `PERSONA`, `QUESTION_RESPONSE_FEATURE`, `POST_VISIBILITY_DEFAULT_CLOSE_FRIEND` are currently FALSE but spec says TRUE (C31)
- [ ] `FRIEND_LIST` vs `FRIEND_FEED` — confirm which is intended for Ver.Q's "modified profile-list feed"

### Route-level guards
- [ ] `CHAT_TAB` false for Ver.Q → tab hidden in TabBar
- [ ] ⚠️ Chat routes (`/chats/*`, `/users/:id/chat`) 403/redirect for Ver.Q (C19 — currently accessible)
- [ ] ⚠️ `/discover`, `/update`, `/questions`, `/check-in/edit`, `/settings/daily-noti-setting` 403/redirect for Ver.Q (C19)
- [ ] Direct URL attempt by Ver.Q → redirected (needs `<FeatureFlagGuard>` or `useRedirectGuard`, currently unused)
- [ ] Tapping a push-notification deep link on Ver.Q into a Ver.W-only page → gracefully redirected

### Backend enforcement
- [ ] ⚠️ Each Ver.W-only backend view enforces `current_ver == 'version_w'` — **currently only `check_in/views.py:40-47` does** (C33)
- [ ] Check-in subscribe endpoint returns 403 for Ver.Q users ✅
- [ ] Friend request across different versions rejected (`account/serializers.py:687-690`) ✅
- [ ] Ver.W-only endpoints confirmed to 403 for Ver.Q on direct curl: `/api/discover/`, `/api/playlist/feed/`, `/api/check_in/poke/`, etc.

### API endpoint selection
- [ ] ⚠️ Frontend axios picks `/api/q/…` for Ver.Q users (C32 — currently always uses `/api/`)
- [ ] For Ver.Q, `note.reactions` field is absent in responses (from `/api/q/notes/` shape)
- [ ] For Ver.Q, `note.share_type` field is absent (from `/api/q/notes/` shape)
- [ ] TS types have Ver.Q variants OR the shared type properly marks W-only fields optional

### Ver.W positive checks (must work on Ver.W)
- [ ] Shared Playlist feed (`GET /api/playlist/feed/`) renders friends' shared tracks
- [ ] 4 tabs visible: Friends / Update / Share / Discover
- [ ] Ping sender UI in friend cards
- [ ] Poke/Ping 5-per-day limit
- [ ] Check-in edit via `/update` (per-component visibility, 12h archive)
- [ ] Discover feed 4 categories: `mutual_friends`, `mutual_traits`, `anonymous`, `random`
- [ ] Discover music cards visible
- [ ] Mission Prompt Card + Profile Suggestion Card surfaces in Discover
- [ ] Emoji reactions on notes/responses (not just likes)
- [ ] `like_reaction_user_sample` (integrated likes+reactions sample) visible
- [ ] Profile chips: 7 categories (music_entertainment, hobbies_activities, on_my_mind, as_a_friend, online_persona, favorite_platform, least_favorite_platform)
- [ ] Custom chip limits: max 5 per category, 25-char max length
- [ ] Chip search (`GET /api/user/interests/search/`)
- [ ] Chip recommendations (`GET /api/user/recommendations/interests/`)
- [ ] Other-user profile shows `mutual_interests` and `mutual_personas`
- [ ] Post default visibility = `close_friends` when creating a new post
- [ ] Widget: check-in data synced to native widget
- [ ] Widget: Spotify credentials synced
- [ ] Widget: shared playlist tracks synced
- [ ] Widget: manual refresh works (Slack report — "only one widget, black" needs reproduction)
- [ ] Share Tab (`/share`): TMI of the Day image-required validation
- [ ] Share Tab: `share_type` selector offers `regular`, `tmi_of_the_day`, `photo_of_the_day`

### Ver.Q positive checks (should work per spec, but currently disabled — see C31)
- [ ] Feed tab (single-tab nav: only Feed) visible
- [ ] Notes create/read works (minus reactions / share_type)
- [ ] Q&A response create/read works
- [ ] Check-in works (per spec — currently blocked by `CHECK_IN=false`)
- [ ] Persona field editable and visible on profile
- [ ] Profile & check-in visibility options identical to Ver.W
- [ ] `/api/q/notes/` is what frontend actually calls for Ver.Q users

### Ver.Q negative checks (should NOT be visible / accessible)
- [ ] Shared Playlist tab hidden; direct URL blocked
- [ ] Poke/Ping UI hidden; `POST /api/check_in/poke/` returns 403
- [ ] Share Tab hidden; `/share` route blocked
- [ ] Widget integration endpoints return 403
- [ ] Discover tab hidden; `/discover` blocked
- [ ] Emoji reaction UI hidden (likes only)
- [ ] Reaction count still surfaced (`REACTION_COUNT` true per spec)

---

## 16. Version Swap (`swap_versions` management command)

⚠️ **C34: This command has not been audited. Verify before next run.**

### Command execution
- [ ] `python manage.py swap_versions` runs to completion without error
- [ ] Dry-run / preview mode exists (or is added)
- [ ] Superuser accounts are skipped (not swapped)
- [ ] Inactive / soft-deleted users skipped

### Per-user post-conditions
- [ ] `current_ver` flipped to the target version
- [ ] `ver_changed_at` set to `timezone.now()` (non-null after swap)
- [ ] `user_group` updated if group semantics depend on version

### Data integrity post-swap
- [ ] Friend connections preserved
- [ ] Close-friend status preserved (no reset to `friend`)
- [ ] Existing notes/responses/check-ins remain accessible to owner
- [ ] Existing chat rooms and messages preserved
- [ ] FCM device tokens preserved

### Client-side effects post-swap
- [ ] Client receives updated `myProfile` on next `/me/` fetch (no stale flag cache)
- [ ] Tab bar updates within one profile-refresh cycle (60s polling by default)
- [ ] Feature-flag dependent UI (chat tab, discover, etc.) flips without a hard reload
- [ ] Notifications pre-`ver_changed_at` no longer appear in the notifications list
- [ ] Previously-open WebSocket connections are either closed or continue working as appropriate for the new version

### Regression after swap
- [ ] Swapping Ver.W → Ver.Q: no data loss, no crash
- [ ] Swapping Ver.Q → Ver.W: no data loss, no crash
- [ ] Double-swap (W → Q → W): user ends up with correct flags, `ver_changed_at` updated each time

---

## 17. Cross-Version & Edge Cases

- [ ] Cross-version friend request blocked with a clear toast (`account/serializers.py:687-690` enforces; verify UI shows the error)
- [ ] After friend-request accept: close-friend upgrade respects `update_past_posts` flag — past notes/responses become visible iff user opted in
- [ ] Check-in component auto-archives after 12h → when user re-updates that component, visibility returns to the pre-archive value (not stuck at `only_me`)
- [ ] Concurrent WS chat stability: open two tabs, send from both, receive on both — no duplicates, no dropped messages
- [ ] Duplicate friend-request accept (tap twice rapidly) → idempotent (one Connection, one notification)
- [ ] Un-friend then re-friend quickly → clean state (no orphan notifications, no resurrected chat room with stale members)
- [ ] Network offline during a send → operation queued or clear error toast (no silent drop)

---

## 18. Infrastructure & Production

### Django Settings
- [ ] ⚠️ Enable `CORS_ALLOW_CREDENTIALS`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SAMESITE=None` in production (C28)
- [ ] Override `SIMPLE_JWT.AUTH_COOKIE_SECURE=True` in production (base.py hardcodes False)
- [ ] Enable `SIMPLE_JWT.AUTH_COOKIE_HTTP_ONLY=True` AND restore `httponly=True` in login/signup (⚠️ C3)
- [ ] Remove bogus regex entry in `ALLOWED_HOSTS` (I50)
- [ ] Replace `os.environ['SECRET_KEY']` with `ImproperlyConfigured`-raising check
- [ ] Fix `base.py` `CHANNEL_LAYERS` so it doesn't inject `None` address (I34)
- [ ] Switch to Redis/DB sessions (I30)
- [ ] Confirm `DJANGO_SETTINGS_MODULE=adoorback.settings.production` in `.env`
- [ ] Verify TIME_ZONE (LA vs KST) is intentional (M13)

### Docker / Compose
- [ ] ⚠️ Remove public `ports:` for db/redis/web — use `expose:` (C30)
- [ ] ⚠️ Remove `COPY .env* ./` in backend Dockerfile (I36)
- [ ] ⚠️ Remove hardcoded `DJANGO_SUPERUSER_*` env defaults (C8)
- [ ] Pin base images to digest or patch version
- [ ] Migrate off Python 3.9 (EOL Oct 2025) (M21)
- [ ] Add `USER` directive to all Dockerfiles
- [ ] Set Redis password; configure `channels_redis` to use it
- [ ] Rotate Redis/DB creds if repo was ever public
- [ ] Mount cron logs as rotating volumes with retention
- [ ] Plumb `REACT_APP_*` via Dockerfile ARG (M15)

### Nginx
- [ ] ⚠️ Replace `runserver` with `daphne -b 0.0.0.0 -p 8000 adoorback.asgi:application` (C6)
- [ ] ⚠️ Add server block + cert for `whoami.gina-park.site` (I31)
- [ ] ⚠️ Remove `autoindex on` from `/media/` (I32)
- [ ] Redirect `/media/` on port 80 to HTTPS
- [ ] Add `/static/` alias for Django admin + run `collectstatic` (I33)
- [ ] Add `proxy_send_timeout` / `proxy_connect_timeout` to `/ws/` block
- [ ] Rotate the `/unlock` bypass key (M23)

### Migrations
- [ ] ⚠️ Audit `chat/0002_cleanup_old_apps.py` — add reverse / guard (C29)
- [ ] Audit `0007_ensure_chatrequest_table.py`, `0008_drop_legacy_message_columns.py`, `0009_ensure_all_tables_and_columns.py` (hot-fix migrations)
- [ ] `start.sh` runs `collectstatic` (⚠️ I33)
- [ ] Add reverse functions to `RunPython` migrations that currently use `noop`

### WebSocket / ASGI
- [ ] ⚠️ Fix middleware NameError (`e` in else branch) (C5)
- [ ] Confirm daphne is the actual production server
- [ ] Integration test: `/ws/chat/list/`, `/ws/chat/<id>/`, `/ws/chat/group/<id>/`
- [ ] Verify `AllowedHostsOriginValidator` accepts all production domains
- [ ] ⚠️ `ChatConsumer` checks caller is user1 or user2 of room (C4)

### Cron / Scheduled Tasks
- [ ] Add lock file to `AutoCloseSessionsCronJob` (every-minute)
- [ ] ⚠️ Fix `select_daily_questions` cadence (I22)
- [ ] Confirm `DailyQuestionCronJob` 15:00 LA is intended
- [ ] Add retention to cron logs

### Security
- [ ] ⚠️ Rotate Firebase `serviceAccountKey.json` and remove from git history (C7)
- [ ] ⚠️ Rotate Spotify client secret; move to backend proxy (C9)
- [ ] Pin `requirements.txt` exactly; run `pip-audit` (I35)
- [ ] Add DRF throttle classes for report endpoints (I47)
- [ ] Add `pip-audit` / `safety` to CI
- [ ] Audit PII retention (tracking module) (I37)

### Logging / Monitoring
- [ ] Add `backupCount` to `TimedRotatingFileHandler` (M14)
- [ ] Wire up Sentry (commented out in `production.py`)
- [ ] Add `HEALTHCHECK` to cron + frontend Dockerfiles
- [ ] Ship logs off-box
- [ ] Disable `i18n.debug=true` and `console.debug('featureFlags')` in production (M1)

---

## 19. Frontend Cross-Cutting

### Routing
- [ ] Dead routes audited and removed or restored: `/research-intro`, `/my/chats`, `/my/friends/list`, `/users/:username/friends/list`, `/friends/edit`, `/friends/:username/new-posts`, `/check-in/edit`, `/users/:username/:responseId/likes`, `/notes/:noteId/likes`, `/responses/:noteId/likes`, `/comments/:commentId/likes`
- [ ] `/responses/:responseId/likes` uses `:responseId` param, not `:noteId` (M17)
- [ ] Orphan Header switch case `/my/pings` removed (I44)
- [ ] ⚠️ Fix first-login redirect in `checkIfSignIn` loader (C21)

### State Management
- [ ] `useBoundStore((s) => ({...}))` wrapped in `useShallow` (⚠️ I41) — all 78+ sites
- [ ] No `useBoundStore.getState()` in render bodies (⚠️ C13 `NewResponse`, `SendPromptModal:91`)
- [ ] `App()` in `index.tsx` uses shallow selectors

### Design System
- [ ] Add `search.svg` to `public/icons/` (⚠️ I42)
- [ ] Remove orphan icon exports (`edit_outline`, `moment_*`, etc.) (M2)
- [ ] Replace hardcoded hex in `Share.tsx` with tokens (I43)
- [ ] Audit 29 files with raw `#xxxxxx` for design tokens
- [ ] Remove unused Tab type `'my'` OR add the missing `TabItem` (M29)

### i18n
- [ ] Add Korean keys for "Photo of the Day", "Mission of the Day", etc. (I43)
- [ ] Disable `i18n.debug=true` in production builds (M1)
- [ ] Axios `Accept-Language` reads live `i18n.language` per request (I39)

### API / Auth Setup
- [ ] ⚠️ Global 401 interceptor on both axios instances (I39)
- [ ] ⚠️ `REACT_APP_API_URL` env var replaces hardcoded `PROD_BASE_URL` (I40)
- [ ] Firebase config values env-injected (M15)

---

## Anti-Patterns to Prevent (accumulated learning)

| Anti-Pattern | What Goes Wrong | Prevention |
|---|---|---|
| `useBoundStore.getState().X` in render | Captures null, never updates | Use reactive selector |
| `useBoundStore((s) => ({...}))` without `useShallow` | Re-renders on every store mutation | Wrap selectors in `useShallow` |
| `message.sender.id === currentUser.id` | Fails if one is string | `Number(a) === Number(b)` |
| `position: fixed` inside scroll container | Breaks positioning | `createPortal` to document.body |
| `generics.Response(...)` in DRF view | `AttributeError` at runtime | `from rest_framework.response import Response` |
| `emoji: ''` in API body | Fails DRF choices validation | Send `null` not empty string |
| WebSocket `useEffect` depends on full profile object | Reconnects on every refresh | Depend on `.id` or use refs |
| Serializer field not in `read_only_fields` | DRF requires in POST body → 400 | Set `read_only_fields` for server-set fields |
| Backend change without restart | Old consumer/view code still running | Always restart after backend changes |
| `redirect(...)` without `return` in loader | React Router ignores redirect | `return redirect(...)` |
| M2M `.add()` followed by `instance.save()` | Recursive `post_save` + duplicate notifications | `.add()` already persists |
| `_is_component_visible` returns True for unknown visibility | Data leak | Explicit visibility check per component |
| Audience check skipped in Like/Comment/Reaction create | Non-friends can infer private posts | Call `is_audience` in `perform_create` |
| Participant-loop exits with `return` | One bad row kills every subsequent notification | `continue`, not `return` |
| `Schedule(run_every_mins=0)` in django-cron | Runs every tick (~every minute) | Explicit integer minutes |
| Hardcoded API URL / secret in frontend bundle | Shipped to every user | Env vars + backend proxy |
| Public port mapping on Redis / Postgres | Internet-exposed DB | `expose:` only, strict SG |
| `print` left in production code | Log spam, PII leak | Remove / switch to logger at DEBUG |
| Route registered without feature-flag guard | Hidden-tab features reachable by URL | Guard at route level, not just UI |
