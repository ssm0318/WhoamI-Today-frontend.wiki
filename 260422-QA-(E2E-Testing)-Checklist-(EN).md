Scenario-based E2E test plan for manual QA testers. Each scenario reads top-to-bottom; follow the steps, verify the pass criteria, log the result.

**How to use this doc:**
- Pick a journey (J1–J9) or run them in order.
- Before each scenario, check **Preconditions**.
- Follow **Steps** exactly; each step describes one user action.
- Check **Pass when** — every bullet must be true for PASS.
- If you see a ⚠️ flag, check **CURRENT-ERRORS.md** for the known bug ID. That bug is still open; reproducing it is expected, not a regression.
- **Priority:** 🔴 P0 (must work / smoke) · 🟠 P1 (core feature) · 🟡 P2 (polish)

## Ver.W vs Ver.Q — dual-run test plan

WhoAmI Today ships two product versions in parallel. **Every scenario must be tested once on a Ver.W account and once on a Ver.Q account** unless marked otherwise.

Each scenario has **two Run-status lines** — one for Ver.W, one for Ver.Q. Mark each independently:
- ☐ **Pending** — haven't attempted yet on this version
- ☐ **PASS** — behaved as expected
- ☐ **FAIL** — regression or new bug (file it)
- ☐ **N/A** — scenario doesn't apply to this version per spec (e.g. chat on Ver.Q, playlist on Ver.Q, check-in on Ver.Q per current code)

**Version applicability guide:**
- **Shared (both versions):** Smoke (S1–S4), J1 Signup, J3 Friends, J6 Notifications, J7 Settings, J9 Edge cases.
- **Ver.W-only per spec:** J2.2–J2.11 check-in + ping, J4.2–J4.6 note share-types, J4.10 share-to-chat, J5 chat, J7.3 chips, J9.3 two-tab chat. Mark Ver.Q as **N/A**.
- **Ver.Q-only:** J8 entirely. Mark Ver.W as **N/A**.
- **Both per spec, but currently broken on Ver.Q (see C31):** J2 check-in/ping, J4.7 response, others flagged inline. Expected PASS on Ver.W, expected FAIL on Ver.Q until C31 fixed. Log Ver.Q run as FAIL with reference to C31.

**Test account setup (per version):**
- Ver.W accounts: `A_W` (main), `B_W` (friend), `C_W` (stranger).
- Ver.Q accounts: `A_Q`, `B_Q`, `C_Q`.
- For chat/group tests have 4+ accounts per version.
- Admin: access to `swap_versions` management command for J8.8.

---

## 📋 Pre-flight Smoke (run every build — 5 min)

If ANY of these fail, stop testing and file a blocker.

### S1. App loads
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

- [ ] Open the web URL / launch the app.
- [ ] Sign in screen renders within 3 s.
- [ ] No red error overlay, no blank white screen.
- **Priority:** 🔴 P0

### S2. Sign in works
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

- [ ] Enter A's email + password.
- [ ] Tap Sign in.
- **Pass when:** Lands on the main tab (Friends feed for W, Feed for Q) within 3 s. Tab bar visible. Your avatar shows in the top-right/header.
- **Priority:** 🔴 P0

### S3. Main feed renders
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

- [ ] From the main tab, scroll down and up.
- **Pass when:** At least one content card visible (check-in / note / question). No spinner stuck. No error toast.
- **Priority:** 🔴 P0

### S4. Sign out works
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

- [ ] Go to Settings → Sign out.
- **Pass when:** Lands back on sign-in screen. Revisiting `/feed` redirects to sign-in.
- **Priority:** 🔴 P0

---

## J1. First-time user (new account, onboarding)

### J1.1 Sign up with new email
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** Fresh email address, not previously registered.
1. Tap "Sign up" on the sign-in screen.
2. Enter the new email, tap Next.
3. Enter a username (unique, < 20 chars, no `@` or `.`), tap Next.
4. Enter a password (see ⚠️ below), tap Next.
5. Enter birthday + inviter's birthday if prompted.
6. Complete remaining onboarding fields.

**Pass when:** Account is created, a verification email arrives within 1 min, and user lands on the next screen.

**⚠️ I26:** Password currently requires number + upper + lower + symbol — very strict. Product may relax to 4-char min.
**Priority:** 🔴 P0

### J1.2 Email verification
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open the verification email, tap the link.
2. Return to the app.
**Pass when:** Profile shows as verified; access to posting is unlocked.
**Priority:** 🟠 P1

### J1.3 First-login password reset
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** A staff-created account where `has_changed_pw = false`.
1. Sign in with the temporary password.
**Pass when:** App routes you to `/settings/reset-password?first_login=true` automatically.
**⚠️ C21:** Currently a no-op — you land on the normal feed instead. Known bug.
**Priority:** 🟠 P1

### J1.4 Profile setup
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Fill in bio, pronouns, signature, interests.
2. Save.
**Pass when:** Profile page shows your new data; re-opening the edit screen shows saved values.
**Priority:** 🟠 P1

### J1.5 Widget guide
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Expected:** After profile save, user is taken to a widget-installation guide.
**⚠️ I27:** No widget-guide page exists — user currently drops into the feed directly. Known gap.
**Priority:** 🟡 P2

### J1.6 First landing
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Pass when:** Main tab shows feed; notification badge shows 0; no error toast.
**Priority:** 🔴 P0

---

## J2. Daily loop — returning Ver.W user

### J2.1 Open app + session resume
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Close the app / tab.
2. Re-open after 1 min.
**Pass when:** Still signed in; feed loads within 3 s; no re-login required.
**Priority:** 🔴 P0

### J2.2 Update social battery
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap your own check-in card (home).
2. Tap the battery quadrant.
3. Select 2 bars.
4. Tap "Share".
**Pass when:** Battery updates to 2 bars with "just now" timestamp; friends viewing their feed see the update within 5 s.
**Priority:** 🔴 P0

### J2.3 Update mood (multi-emoji)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From check-in, tap mood quadrant.
2. Select 3 emoji.
3. Share.
**Pass when:** All 3 emoji render; re-entering edit shows all 3 selected.
**⚠️ I16:** From `/check-in/edit` (older route), only 1 emoji is allowed. Use `/update` path. If you hit the 1-emoji limit, you're on the wrong route.
**Priority:** 🟠 P1

### J2.4 Update thought
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap thought quadrant.
2. Type up to 100 characters.
3. Share.
**Pass when:** Thought saves; snippet appears on home + on friends' friend list.
**⚠️ I13:** If you hit a 50-char cap instead of 100, you're on the old `/check-in/edit` (bug).
**Priority:** 🟠 P1

### J2.5 Change component visibility (per component)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. On each quadrant (battery, mood, thought, song), tap the visibility icon.
2. Cycle through: public, friends, close_friends, only_me.
**Pass when:** Each component stores its own visibility independently.
**⚠️ C22:** On `/check-in/edit`, thought + mood share a single toggle. If changing mood visibility changes thought, you're on the bugged route.
**⚠️ C10:** Even when set to `close_friends`, regular friends can currently see the data (known leak).
**Priority:** 🔴 P0

### J2.6 Auto-archive after 12 h
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Set all check-in components now.
2. Wait 12 h (or ask eng to force-archive).
3. View from another friend's account.
**Pass when:** Components now show "Only Me" / archived placeholder to the viewer; the owner still sees raw values on their own home.
**Priority:** 🟠 P1

### J2.7 Send a ping (from friend's card)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Browse to friend B's friend-feed card.
2. Tap ping on the mood quadrant (or any quadrant).
3. Confirm.
**Pass when:** Button flips to "Pinged: mood ✓"; B receives a push "{A} pinged you to share your mood!"; tapping the push opens B's check-in screen.
**⚠️ I15:** Push currently lands on `/check-in/` generic, not component-specific `/update?editor=mood`.
**Priority:** 🔴 P0

### J2.8 Un-ping
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From the same friend card, tap the already-pinged button.
2. Confirm "Un-ping?" dialog.
**Pass when:** Button returns to "Ping" state; B's notification for this ping disappears.
**⚠️ I14:** Notification currently is NOT deleted on un-ping.
**Priority:** 🟠 P1

### J2.9 Daily ping limit
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Send 5 pings in one day to various friends.
2. Attempt a 6th.
**Pass when:** 6th attempt shows error "Daily ping limit reached". Counter resets at local midnight.
**Priority:** 🟡 P2

### J2.10 Browse friends feed (Ver.W)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open Friends tab.
**Pass when:** See 4 sub-tabs (Friends / Update / Share / Discover for Ver.W). Each renders content; scroll is smooth; no duplicates.
**Priority:** 🔴 P0

### J2.11 React to a friend's note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From feed, tap a note.
2. Long-press or tap the reaction icon.
3. Pick an emoji.
**Pass when:** Emoji appears under the note; note author gets a reaction notification.
**⚠️ C12:** Currently any user can react on any note regardless of audience — data-leak risk. Test this path with a non-friend account too.
**Priority:** 🟠 P1

### J2.12 Like a note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap the heart on a note.
**Pass when:** Heart fills, count increments; tapping again unlikes.
**Priority:** 🔴 P0

### J2.13 Comment on a note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap "comment" on a note.
2. Type text (optionally `@friend` to tag).
3. Submit.
**Pass when:** Comment renders instantly; tagged friend gets a notification (friend only — see ⚠️).
**⚠️ C27:** Currently `@stranger` (non-friend) also sends a notification — broader than spec.
**⚠️ C26:** Typing `@!` or `@@` currently crashes the comment POST (server 500).
**Priority:** 🟠 P1

---

## J3. Social graph

### J3.1 Find a user
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From Friends tab, tap search.
2. Type a username.
**Pass when:** Results show within 500 ms of typing.
**⚠️ C11:** Users who blocked you currently still appear. Verify.
**Priority:** 🟠 P1

### J3.2 Send friend request (as friend)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From target user's profile, tap "Add friend".
2. Confirm "friend" (not close_friend).
**Pass when:** Button flips to "Requested"; target receives a notification.
**Priority:** 🔴 P0

### J3.3 Send friend request (as close_friend)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Same as J3.2 but pick "close_friend" in the selector.
**Pass when:** Target can see that you're requesting close_friend status.
**⚠️ C31:** Selector is currently Ver.W only (`FRIEND_REQUEST_TYPE=true`). Ver.Q should also see it per spec.
**Priority:** 🟠 P1

### J3.4 Accept a friend request
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Log in as target user (B).
2. Open notifications.
3. Tap the friend request notification.
4. Tap Accept.
**Pass when:** Both A and B now show as friends; a chat room is created between them; B's name appears in A's friend list immediately.
**Priority:** 🔴 P0

### J3.5 Accept as close_friend
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. On accept, choose "close_friend".
**Pass when:** Connection shows close_friend level; if opted in, past posts become visible to the new close_friend.
**⚠️ I28:** `upgrade_time` may bind to the wrong side when requester.id > requestee.id — check past-post visibility reflects your choice.
**Priority:** 🟠 P1

### J3.6 Upgrade existing friend to close friend
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From friend's profile, tap "Upgrade to close friend".
2. Toggle "Show my past posts" per preference.
**Pass when:** Relationship level changes; past posts visibility respects the toggle.
**Priority:** 🟠 P1

### J3.7 Unfriend
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From friend's profile, tap menu → "Unfriend" → confirm.
**Pass when:** Both sides lose the friend relationship; chat room hides; their notifications about you are cleaned up.
**Priority:** 🟠 P1

### J3.8 Block (report) a user
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From their profile, tap menu → Report → Block.
**Pass when:** That user's posts, comments, and reactions disappear from your feed. You disappear from theirs.
**⚠️ C11:** Profile page is currently still accessible to the blocked user. Data leak.
**Priority:** 🔴 P0

### J3.9 Cross-version friend request (blocked)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. As a Ver.W user, try to friend a Ver.Q user.
**Pass when:** Request is rejected with a clear toast "can't request across versions" (or similar).
**Priority:** 🟠 P1

### J3.10 Rapid duplicate request (idempotency)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap "Add friend" twice in quick succession.
**Pass when:** Single request is created; no 500 error.
**⚠️ I2:** Currently returns 500 on the 2nd tap.
**Priority:** 🟡 P2

---

## J4. Posting & sharing

### J4.1 Create a text-only note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From the share tab / + button, start a new note.
2. Type text.
3. Pick visibility (public / friends / close_friends / only_me).
4. Post.
**Pass when:** Note appears in your profile; friends with matching audience see it; redirect lands on `/notes/<id>`.
**Priority:** 🔴 P0

### J4.2 Create an image-only note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Start new note.
2. Attach image; leave text empty.
3. Attempt to post.
**Pass when:** Post succeeds.
**⚠️ I11:** Post button is currently disabled when text is empty — image-only post is blocked. Known bug.
**Priority:** 🟠 P1

### J4.3 Create Photo of the Day
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Start new note of type "Photo of the Day".
2. Attach image.
3. Post.
**Pass when:** Renders with the special Photo-of-the-Day layout; `share_type = photo_of_the_day` on backend.
**Priority:** 🟠 P1

### J4.4 Complete a Mission note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From the Mission prompt card, start the mission.
2. Post.
**Pass when:** Mission marked completed only after successful post; appears in your feed with mission attribution.
**⚠️ I11:** Mission with image only but no text is blocked by the same button guard.
**Priority:** 🟠 P1

### J4.5 TMI of the Day
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Start a TMI note; image is required.
2. Post.
**Pass when:** TMI renders with its special styling.
**Priority:** 🟡 P2

### J4.6 Default visibility = close_friends (Ver.W)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Start a new note.
**Pass when:** Visibility selector is pre-set to "close_friends".
**⚠️ C31:** Should also be pre-set for Ver.Q per spec; currently Ver.Q doesn't default.
**Priority:** 🟠 P1

### J4.7 Answer today's question
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From the Q&A section, tap the daily question.
2. Type an answer.
3. Pick visibility (public / friends / close_friends).
4. Post.
**Pass when:** Response appears under the question; redirects to `/responses/<id>`.
**⚠️ C13:** If you select `only_me`, server returns 500 (NameError). Avoid — this option shouldn't be offered but currently is.
**Priority:** 🟠 P1

### J4.8 Edit a note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From your note, tap menu → Edit.
2. Change content.
3. Save.
**Pass when:** Note shows "edited" indicator; subscribers do NOT receive a duplicate notification.
**⚠️ I17:** Currently subscriber notifications may duplicate due to recursive save signal.
**Priority:** 🟡 P2

### J4.9 Delete a note
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From your note, tap menu → Delete.
**Pass when:** Note disappears; comments/likes on it no longer show.
**Priority:** 🟡 P2

### J4.10 Share a note to a chat
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From a note detail, tap "share to chat".
2. Pick a friend / group.
3. Send.
**Pass when:** Embedded preview appears in the chat. Tapping opens the note.
**Priority:** 🟠 P1

---

## J5. Chat

### J5.1 1-on-1 chat with friend
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From friend's profile, tap chat icon.
2. Send "hello".
**Pass when:** Message appears right-aligned (cyan); friend sees it left-aligned (gray) in real-time.
**Priority:** 🔴 P0

### J5.2 Emoji picker
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. In chat, tap the emoji icon in the input.
2. Browse categories; pick one.
**Pass when:** Emoji is inserted into the text input (does NOT auto-send); search and skin tones work; recently-used shows on next open.
**Priority:** 🟠 P1

### J5.3 Send image in chat
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap image icon.
2. Pick an image < 5 MB.
3. Preview appears; tap send.
**Pass when:** Image renders in the message; tapping opens full-screen popup that stays within 500 px app bounds.
**⚠️ I9:** No size / MIME validation client-side. Uploading a 20 MB file or `.heic` / `.svg` may fail silently server-side.
**Priority:** 🟠 P1

### J5.4 Reply to a message
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Swipe right on an incoming message.
**Pass when:** Reply bar appears in input with quoted preview; sending attaches the preview.
**Priority:** 🟠 P1

### J5.5 React to a message
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Long-press or right-click a message.
**Pass when:** Emoji picker appears, clamped inside viewport (doesn't hide behind input bar or header); picking an emoji adds the reaction immediately for both users.
**⚠️ I54:** First message in the thread can have a clipped picker.
**Priority:** 🟠 P1

### J5.6 Unread badge
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Keep chat open as A; have B send 3 messages.
2. Have A leave chat without opening again.
**Pass when:** Chat list and bottom-tab badge both show 3.
**⚠️ Slack report:** 1:1 tab badge sometimes doesn't update — verify.
**Priority:** 🔴 P0

### J5.7 Typing indicator
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B start typing.
**Pass when:** A sees "B is typing…" within 2 s; it clears within 3 s of last keystroke or on message arrival.
**Priority:** 🟡 P2

### J5.8 Chat request to a non-friend
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From C's (stranger) profile, tap "Chat" button.
**Pass when:** Button flips to "Requested". C sees an incoming chat request.
**⚠️ I1:** C has no UI to accept/decline — only a counter-request auto-accepts.
**⚠️ I8:** If network fails, button still flips to "Requested" (false positive).
**Priority:** 🟠 P1

### J5.9 Create group chat
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From chat list, tap + → New Group Chat.
2. Select 2+ friends (UI requires total 3+ including you).
3. Enter group name.
4. Create.
**Pass when:** Group room opens; all members see it in their chat list; name is visible.
**Priority:** 🔴 P0

### J5.10 Send in group chat
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Send text / emoji / image to group.
**Pass when:** Others see your username above the message (left-aligned); you see yours right-aligned.
**⚠️ M7:** Group messages currently do NOT send push notifications. Members only see messages when the app is open.
**Priority:** 🟠 P1

### J5.11 Group admin: rename / add / leave
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Tap pencil → rename → Enter.
2. Tap member drawer → Add member → pick non-member.
3. Tap menu → Leave group → confirm.
**Pass when:** Each action reflects on other members' views (eventually on re-open; see ⚠️).
**⚠️ M6:** "Leave" doesn't broadcast — surviving members see stale state until refresh.
**Priority:** 🟠 P1

### J5.12 Chat search
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. From chat list, tap search icon.
2. Type a keyword.
**Pass when:** 1-on-1 results surface within 300 ms debounce; tapping a result opens chat and scrolls to the message (highlighted briefly).
**⚠️ I4:** Group messages are NOT currently in search results.
**Priority:** 🟠 P1

### J5.13 Direct-URL eavesdrop attempt
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** You know two user IDs of a chat you're not part of.
1. Construct `wss://.../ws/chat/<other_user_id>/?token=<your_valid_jwt>`
**Pass when:** Server rejects the connection.
**⚠️ C4:** Currently accepted — you will receive their messages live. Confirm bug.
**Priority:** 🔴 P0 (security)

---

## J6. Notifications

### J6.1 Receive a like notification
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B like one of A's notes.
2. Check A's notification list + push.
**Pass when:** Both in-app and push show "B liked your note"; tap opens the note.
**Priority:** 🔴 P0

### J6.2 Receive a reaction notification
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B react with emoji to A's note.
**Pass when:** Notification shows emoji actor; tap opens note with reaction highlighted.
**Priority:** 🟠 P1

### J6.3 Multi-actor grouping
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B, C, D all like A's note in quick succession.
**Pass when:** One notification: "B, C, and 1 other friend liked your note".
**Priority:** 🟠 P1

### J6.4 Chat message notification
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B send A a text + image in chat.
**Pass when:** A's push shows "B sent you a message"; tapping push opens the 1-on-1 chat.
**⚠️ Slack report:** Text+image push bodies need verification.
**Priority:** 🔴 P0

### J6.5 Multi-message counter ≥10
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Have B send A 10 messages rapidly without A opening the chat.
**Pass when:** Notification updates correctly to "B sent you 10 messages".
**⚠️ C16:** Counter currently collapses after 9 due to string-parsing bug.
**⚠️ C17:** Grouping itself may fail (AttributeError) — first 2 messages in 5 min might not even group.
**Priority:** 🟠 P1

### J6.6 Ping notification routing
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. B pings A on "mood".
**Pass when:** Push text reads "B pinged you to share your mood"; tap lands on mood-specific editor.
**⚠️ I15:** Currently lands on generic `/check-in/`.
**Priority:** 🟠 P1

### J6.7 Mark all as read
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open notifications with some unread.
2. Tap "Mark all as read".
**Pass when:** All of YOUR notifications mark read; no other user's notifications are affected.
**⚠️ C1:** PATCH endpoint currently doesn't filter by user — supplying another user's IDs will mark their notifications. Verify with a second account.
**Priority:** 🔴 P0

### J6.8 Notifications hidden before version swap
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. If user recently went through a version swap, open notifications.
**Pass when:** Only notifications newer than `ver_changed_at` appear.
**Priority:** 🟠 P1

### J6.9 Delete user tag crash
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. In a comment, type "hi @!" and submit.
**Pass when:** Comment either posts normally or shows a clean validation error.
**⚠️ C26:** Currently server 500s. Confirm bug.
**Priority:** 🟠 P1

---

## J7. Settings & account

### J7.1 Edit profile fields
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Go to Settings → Profile.
2. Change bio, pronouns, signature, interests, persona.
3. Save.
**Pass when:** All fields persist after reload.
**Priority:** 🔴 P0

### J7.2 Privacy toggles
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. For each privacy flag (interests, persona, pronouns, bio), toggle "friends only".
2. View your profile as a non-friend.
**Pass when:** Hidden fields are hidden to strangers; friends still see them.
**Priority:** 🟠 P1

### J7.3 Profile chips (Ver.W)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open chip editor; browse 7 categories.
2. Add 5 custom chips in one category (each ≤ 25 chars).
3. Try a 6th.
**Pass when:** First 5 save; 6th is rejected with a clear error.
**Priority:** 🟠 P1

### J7.4 Change language
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Settings → Language → Korean.
**Pass when:** UI strings flip to Korean; re-opening the app keeps the preference.
**⚠️ I39:** Axios `Accept-Language` snapshot is module-load — backend messages may stay in the old language until reload.
**Priority:** 🟠 P1

### J7.5 Reset password (authed)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Settings → Reset password.
2. Enter old + new.
**Pass when:** New password works on next sign-in. Weak password returns field error (not 500).
**Priority:** 🟠 P1

### J7.6 Delete account
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Settings → Delete account → confirm.
**Pass when:** Session ends; attempt to sign in with same email fails. Username should be available for re-registration (with the same email — see ⚠️).
**⚠️ I29:** Dummy email reuse pattern may collide if the same username signs up again.
**Priority:** 🟠 P1

### J7.7 Sign out
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Settings → Sign out.
**Pass when:** Lands on sign-in screen; re-accessing any feed URL redirects to sign-in.
**Priority:** 🔴 P0

---

## J8. Ver.W vs Ver.Q — what's different

Run these specifically on a Ver.Q account (use the test-account labeled Ver.Q).

### J8.1 Ver.Q main tab = Feed (single)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Pass when:** Only Feed tab visible in bottom bar. No Friends, Update, Share, Discover sub-tabs.
**Priority:** 🔴 P0

### J8.2 Ver.Q notes look simplified
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. View a note on Ver.Q.
**Pass when:** No reaction icons; no "share_type" labels.
**⚠️ C32:** Currently frontend hits `/api/` (not `/api/q/`), so Ver.Q notes may still carry these fields. UI may still render them.
**Priority:** 🟠 P1

### J8.3 Ver.Q check-in flow
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Try to open the check-in editor on Ver.Q.
**Pass when per spec:** Works identically to Ver.W.
**⚠️ C31:** Currently `CHECK_IN=false` for Ver.Q — check-in is unreachable. Known spec gap.
**Priority:** 🔴 P0

### J8.4 Ver.Q Q&A
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Try to answer a daily question on Ver.Q.
**Pass when per spec:** Response flow works.
**⚠️ C31:** Currently `QUESTION_RESPONSE_FEATURE=false`.
**Priority:** 🔴 P0

### J8.5 Ver.Q persona
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Pass when per spec:** Persona editable in profile.
**⚠️ C31:** Currently `PERSONA=false`.
**Priority:** 🟠 P1

### J8.6 Ver.Q should NOT see these (negative tests)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

- [ ] Shared Playlist tab
- [ ] Poke / Ping UI
- [ ] Share Tab (`/share`)
- [ ] Widget-related settings
- [ ] Discover tab
- [ ] Emoji reaction picker (likes only)

**Priority:** 🔴 P0 (security: Ver.W features should not be reachable from Ver.Q)
**⚠️ C19:** Direct-URL attempts on Ver.Q currently still render Ver.W pages. Try `/discover` on a Ver.Q account — it should 403 / redirect but currently loads.

### J8.7 Ver.Q direct-URL bypass attempts
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** Signed in as Ver.Q user.
1. Manually navigate to each of: `/chats`, `/discover`, `/update`, `/questions`, `/check-in/edit`, `/settings/daily-noti-setting`.
**Pass when each:** Page redirects to main feed (or 403).
**⚠️ C19:** Currently all load fully.
**Priority:** 🔴 P0

### J8.8 Version swap (admin)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** Admin access; run `swap_versions` management command on a test user.
1. Before: note the user's version, ver_changed_at, feature flags, friends, posts.
2. Run swap.
3. After: verify each of the above.
**Pass when:** version flipped, `ver_changed_at` updated, flags reflect new version on next `/me/` fetch, friends and posts preserved, superuser skipped.
**⚠️ C34:** Command is un-audited — run carefully on a throwaway user first.
**Priority:** 🟠 P1

---

## J9. Edge cases & regression hotspots

### J9.1 Network drop mid-send
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Start sending a chat message; toggle airplane mode before it sends.
**Pass when:** App shows an error toast or retries; message isn't silently dropped.
**Priority:** 🟠 P1

### J9.2 Background / foreground
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open chat; background the app for 60 s; foreground.
**Pass when:** WebSocket reconnects automatically; missed messages appear.
**Priority:** 🟠 P1

### J9.3 Two-tab conflict
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Open chat in two tabs (same user, same chat).
2. Send from tab A.
**Pass when:** Tab B shows the message without duplicate.
**⚠️ C20:** WebSocket reconnect loop may cause message dropouts during rapid typing — monitor devtools Network → WS for repeated closes.
**Priority:** 🟠 P1

### J9.4 Locale switch mid-session
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Post a note in English.
2. Change language to Korean.
3. Return to feed.
**Pass when:** UI updates; previously-posted note still renders.
**Priority:** 🟡 P2

### J9.5 12-hour auto-archive → re-update
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Let a component auto-archive.
2. Edit that component.
**Pass when:** Visibility returns to the value you had before the archive (not stuck at `only_me`).
**Priority:** 🟠 P1

### J9.6 Close-friend upgrade past-posts
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

1. Upgrade a friend to close-friend WITH "show past posts".
2. Log in as that friend; browse your profile posts.
**Pass when:** Past close_friend posts appear.
1b. Repeat WITHOUT "show past posts".
**Pass when:** Past close_friend posts do NOT appear.
**⚠️ I28:** Binding may flip based on requester/requestee ID order — verify with accounts whose IDs differ in both directions.
**Priority:** 🟠 P1

### J9.7 Blocked-user profile lookup
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

**Preconditions:** A has blocked B (UserReport).
1. As B, open A's profile URL directly.
**Pass when:** Profile returns 404 or a stub "user unavailable".
**⚠️ C11:** Currently B can view A's profile fully.
**Priority:** 🔴 P0

### J9.8 Slack-reported bugs (regression set)
- [ ] **Ver.W:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____
- [ ] **Ver.Q:** ☐ Pending · ☐ PASS · ☐ FAIL · ☐ N/A · Build: ____

Re-verify each of these after significant releases:
- [ ] Mission posting requires text (⚠️ I11) — try image-only
- [ ] Widget shows only one type in black (not investigated; verify on-device)
- [ ] "See more details" bottom-sheet handle position
- [ ] Sidebar layout
- [ ] First message reaction emoji popup clipped (⚠️ I54)
- [ ] Chat tab badge stale after new messages (⚠️ J5.6)
- [ ] Push notification with text + image body

**Priority:** 🟠 P1

---

## Cross-cutting UI / layout checks (run once per build)

### UX1. 500 px container
- [ ] Across all pages, no element overflows outside the 500 px-wide mobile container.
- [ ] Fixed-position overlays (popups, bottom sheets) stay centered.

### UX2. Tab bar order
- [ ] Ver.W: Friends / (mid CTA) / Share / Profile — confirm spec order.
- [ ] Ver.Q: Feed / Profile (or spec order).

### UX3. Typography & color tokens
- [ ] Headline, body1 styles consistent across pages.
- [ ] 8-px chip spacing on tag/chip rows.
- [ ] No off-palette hex colors visually jarring (most live in `Share.tsx` — ⚠️ I43).

### UX4. Korean vs English strings
- [ ] With language = Korean, all UI strings are Korean.
- [ ] No stray English labels (e.g. "Photo of the Day") leaking into Korean UI.
- **⚠️ I43:** `Share.tsx` hardcodes English.

### UX5. Dark mode (if supported)
- [ ] Verify contrast on each page.

### UX6. Accessibility
- [ ] All tappable elements ≥ 44 × 44 px.
- [ ] No text smaller than 12 px in critical flows.

---

## How to file a bug from this playbook

When a scenario fails:
1. Note the scenario ID (e.g. `J2.5`).
2. Capture: device + OS + build hash + screen recording / screenshot.
3. Check **CURRENT-ERRORS.md** — if the ⚠️ flag on the scenario matches an existing bug ID, comment on that ticket ("reproduced in build X"). If it's NEW, file a fresh bug.
4. Priority label from the scenario = triage priority.

## Priority legend

- 🔴 **P0** — blocker. Ship stopper. Hit this, stop testing the build.
- 🟠 **P1** — core feature. Must work before public release; known bugs can ship with a plan.
- 🟡 **P2** — polish / edge. Log it; doesn't gate release.
