# Mixtape — Codebase Map

## AI Usage

I used Claude Code throughout this project, mainly for navigation, tracing,
and verification rather than for generating fixes from a description of the
symptom.

**Codebase orientation:** Had it read every file (`app.py`, `models.py`,
`routes/*.py`, `services/*.py`, `tests/*.py`, `seed_data.py`) and summarize
each one's responsibility, then trace the full data flow for rating a song
and contrast it against the sibling `add_to_playlist` flow — that side-by-side
comparison is what the codebase map above is built on.

**Reproducing bugs before touching code:** For each issue, had it isolate the
relevant service function in a scratch Python script (no HTTP layer,
controlled `User`/`Song`/`ListeningEvent` fixtures) and run it to confirm or
fail to confirm the reported symptom, per the assignment's reproduce-first
requirement. For `streak_service.py` and `playlist_service.py` this meant
running the existing `pytest` suite and reading the failure output; for
`feed_service.py` and `notification_service.py`, which have no test files,
it meant writing one-off scripts.

**Root-causing:** Once a function looked suspicious, had it trace the exact
values involved — e.g. confirming `datetime.weekday()` returns 6 for Sunday
in a scratch check, or diffing `rate_song` against `add_to_playlist` line by
line to see that one calls `create_notification` and the other doesn't —
instead of accepting "there's a bug in X" as the final answer.

**Where I had to verify rather than trust the first pass:**
- Issue #3 (search duplicates), as described in the README, does not
  reproduce in this environment. The AI's first instinct could easily have
  been to accept the report and add `.distinct()` to `search_service.py`.
  Instead it ran the raw SQL join directly and compared its row count (3, as
  the README's own scenario predicts) against the ORM query's result count
  (1), and re-ran the existing `test_search.py` suite unmodified — all 5
  tests already pass. The actual cause is that SQLAlchemy 2.0's legacy
  `Query.all()` auto-deduplicates full-entity results by primary key before
  they reach the service, which the join-based query written for this
  assignment doesn't defend against but also doesn't currently need to. I
  chose not to "fix" a bug that isn't present rather than have the AI paper
  over the discrepancy.
- Issue #2's replacement threshold (30 minutes, down from 24 hours) isn't
  backed by a test or an explicit spec — `feed_service.py` has no test file.
  It was inferred indirectly from `seed_data.py`'s own comments about which
  listening events should and shouldn't appear "after fix," then confirmed
  by testing both sides of the new boundary. This is a reasonable judgment
  call, not a value proven correct by a spec, and would be worth
  double-checking against the actual Project 5 brief.
- Process discipline: the assignment requires finishing one bug fully
  (reproduce → fix → verify side effects → write its RCA entry → commit)
  before starting the next. On the first pass, the AI edited all four target
  files in one batch before any RCA entry was written — I caught this before
  anything was committed and had it redo the work one bug at a time in the
  required order.

## Main files and what each does

- **`app.py`** — Flask application factory (`create_app`). Initializes the single
  shared `db` (Flask-SQLAlchemy) instance, sets the database URI (SQLite by
  default, overridable via `DATABASE_URL`), and registers the four blueprints
  (`songs`, `playlists`, `users`, `feed`) under their URL prefixes. Calls
  `db.create_all()` on startup so the schema exists without a separate migration
  step.

- **`models.py`** — Defines every SQLAlchemy model and the association tables
  that back the many-to-many relationships:
  - `User` — has a `listening_streak` counter and `last_listened_at` timestamp
    (used by the streak feature), plus relationships to songs shared,
    ratings given, listening events, notifications, and playlists created.
    `friends` is a self-referential many-to-many through the `friendships`
    table.
  - `Song` — title/artist/album/genre plus `shared_by` (the user who posted
    it). Tags are many-to-many through `song_tags`.
  - `ListeningEvent` — one row per "user listened to song at time T". This is
    the raw data both the streak feature and the friends feed are computed
    from.
  - `Rating` — one row per (user, song) pair, enforced by a unique constraint
    so a user can only have one rating per song (re-rating updates it rather
    than inserting a new row).
  - `Playlist` — songs are attached through `playlist_entries`, which (unlike
    a plain many-to-many table) carries extra columns: `position` (explicit
    ordering, not insertion order) and `added_by`/`added_at` (who added the
    song and when, needed for the playlist-add notification).
  - `Notification` — generic `notification_type` + `body` text, tied to the
    recipient `user_id`.

- **`routes/`** — one blueprint per resource area. Every route does the same
  three things: pull params from the request, call exactly one service
  function, and translate the result (or a `ValueError`) into a JSON response
  with the right status code. No business logic lives here.
  - `songs.py` — search, get one song, rate a song, record a listen.
  - `playlists.py` — create a playlist, get its metadata, list its songs, add
    a song to it.
  - `users.py` — get a user, get their streak, list/mark-read notifications.
  - `feed.py` — friends-listening-now, general activity feed.

- **`services/`** — where the actual logic lives, one module per feature:
  - `streak_service.py` — `record_listening_event` logs a `ListeningEvent`
    and calls `update_listening_streak`, which compares today's date to
    `User.last_listened_at` and increments/resets/no-ops the streak.
  - `feed_service.py` — `get_friends_listening_now` pulls the current user's
    friend IDs, queries `ListeningEvent` rows for those friends within a
    recency window, and de-duplicates down to one (most recent) song per
    friend. `get_activity_feed` is the same friend-scoped query without the
    recency filter, just a `LIMIT`.
  - `search_service.py` — `search_songs` does a case-insensitive `LIKE` match
    against title/artist, joined to `song_tags` so tags can be included in
    the result.
  - `notification_service.py` — `create_notification` is the low-level
    insert; `add_to_playlist` and `rate_song` are the two "feature" entry
    points that are supposed to call it when something notification-worthy
    happens. Also owns read/list/mark-read for notifications.
  - `playlist_service.py` — create a playlist, fetch a playlist's songs in
    `position` order, fetch playlist metadata, list a user's playlists.

- **`tests/`** — `test_streaks.py`, `test_search.py`, `test_playlists.py` each
  spin up an in-memory SQLite app via a `pytest` fixture and seed just enough
  data to exercise one service in isolation (no HTTP layer involved). Note
  there are no test files for `feed_service.py` or `notification_service.py`.

- **`seed_data.py`** — populates a real (file-based) database with 5 users,
  friendships, tagged/untagged songs, listening events at various ages, and
  playlists, so the app is browsable through the actual routes instead of
  just the unit tests.

## Data flow: a user rates a friend's song

1. Client sends `POST /songs/<song_id>/rate` with `{user_id, score}`.
2. `routes/songs.py::rate` pulls `user_id`/`score` from the JSON body,
   validates presence, and calls `notification_service.rate_song(user_id,
   song_id, score)`.
3. `rate_song` (in `services/notification_service.py`) validates the score
   range (1–5), loads the `Song` and the rating `User`, then checks for an
   existing `Rating` row for that `(user_id, song_id)` pair — if found it
   updates the score in place, otherwise it inserts a new `Rating`. It
   commits and returns the `Rating`.
4. The route serializes `rating.to_dict()` back to the client as `201`.

Contrast with the sibling flow, adding a song to a playlist
(`add_to_playlist` in the same file): after mutating state, it explicitly
calls `create_notification(...)` to tell the song's original sharer what
happened (skipping the case where the sharer acted on their own song).
`rate_song` mutates state the same way but never reaches a
`create_notification` call — it returns after the commit. Same file, same
"mutate then notify the sharer" shape, but the notification half is only
implemented in one of the two functions.

## Patterns noticed

- **Routes are thin, services own logic.** Every route function is
  request-parsing + one service call + response formatting. If behavior
  looks wrong at an endpoint, the fix is almost always in the matching
  `services/*.py` file, not the route.
- **Errors surface as `ValueError`.** Services raise plain `ValueError` for
  not-found/invalid-input cases; routes catch it and turn it into a 4xx JSON
  response. There's no custom exception hierarchy.
- **Ordering and "who did what" live in association-table columns, not the
  child model.** `playlist_entries.position`/`added_by`/`added_at` exist
  because `Playlist`↔`Song` needed more than a plain many-to-many link;
  `Rating` and `Notification` are full models instead because they need their
  own primary key and independent lifecycle (a rating can be updated, a
  notification can be marked read).
- **Two features share a "mutate, then maybe notify" shape**
  (`add_to_playlist` and `rate_song` in `notification_service.py`), which
  makes them easy to compare directly against each other when one is
  suspected of being incomplete.
- **Timestamps are stored as UTC via `datetime.now(timezone.utc)`**
  consistently across models, which matters for any service (streaks, feed
  recency) that compares "now" against a stored timestamp.

## Bug Fixes

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** Ran the existing test suite (`pytest tests/test_streaks.py -v`)
before changing any code. `test_streak_increments_on_sunday` failed: listen on
Saturday (streak → 1), then listen on Sunday, the very next calendar day
(`days_since_last == 1`). Expected the streak to increment to 2; it stayed at
1. The other four streak tests (new user, consecutive weekday, same-day
no-op, skipped-day reset) all passed, which narrowed the bug to something
that only triggers when the *current* day is a Sunday, not to the general
increment/reset logic.

**How I found the root cause:** Opened `services/streak_service.py` and read
`update_listening_streak` top to bottom, per the day count it computes:
`days_since_last = (today - last_date).days`. The branch for the
consecutive-day case read:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```

The `and today.weekday() != 6` clause is checking a property of *today*
(the day the user is listening on now), not the day being transitioned from
or any day-of-week relationship between `last_date` and `today`. That made it
immediately suspicious: nothing in the streak rules described in the
docstring ("increments on consecutive days, resets if a day is skipped")
mentions the day of week at all. I confirmed `datetime.weekday()` returns `6`
for Sunday (Monday=0 … Sunday=6) with a quick check in a Python shell, which
confirmed this branch is specifically false whenever `today` is a Sunday —
exactly the condition the failing test exercises.

**The root cause:** In `update_listening_streak` (`services/streak_service.py`),
the consecutive-day branch has an extra, unrelated condition:
`days_since_last == 1 and today.weekday() != 6`. Whenever a user's
consecutive-day listen happens to fall on a Sunday, `today.weekday() != 6`
evaluates to `False`, so the `elif` is skipped and execution falls through to
`else: user.listening_streak = 1`, resetting the streak instead of
incrementing it. There is no legitimate rule that says "don't increment on
Sundays" — this looks like a leftover/copy-paste condition that doesn't
belong in the day-count comparison at all.

**Your fix and side-effect check:** Removed the `and today.weekday() != 6`
condition so the branch is just `elif days_since_last == 1:` — the streak
increments any time the gap since the last listen is exactly one calendar
day, regardless of which day of the week it is. Ran the full
`tests/test_streaks.py` suite afterward: all 5 tests pass, including the new
Saturday→Sunday case, and the previously-passing cases (new user starts at
1, consecutive weekdays increment, same-day is a no-op, skipping a day
resets to 1) are unaffected since none of them touch the removed condition.
Also ran the full `pytest tests/` suite to confirm no other test file
regressed.

**AI usage note:** Used Claude (Claude Code) to run the test suite, read
`update_listening_streak` line by line, and confirm `datetime.weekday()`'s
Sunday=6 return value in a scratch script before touching the code — i.e.
AI was used to verify the diagnosis by executing it, not to guess the bug
from a description.

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** There's no existing test file for `feed_service.py`,
so I isolated `get_friends_listening_now` in a scratch script: created a
user with one friend, gave the friend a single `ListeningEvent` timestamped
2 hours in the past, and called the function directly. It returned that
friend as currently listening. `seed_data.py` has a comment on its own
"older events" block — timestamped `2 + i*8` hours ago — saying they
"should NOT appear in 'listening now' after fix," which told me events just
a couple hours old are the actual reported condition, not multi-day-old
events.

**How I found the root cause:** Started at `routes/feed.py::listening_now`,
which calls straight into `feed_service.get_friends_listening_now` with no
other logic in between. In that function, the only filter applied to
`ListeningEvent` rows is `listened_at >= cutoff`, where
`cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` and
`RECENT_THRESHOLD = timedelta(hours=24)` is a module-level constant. The
dedup-by-most-recent-event logic below it is correct (verified separately:
ordering by `desc(listened_at)` and keeping the first occurrence per
`user_id` does pick the single latest event per friend). Once I confirmed
the dedup wasn't the problem, the only remaining candidate was the window
itself — a 24-hour rolling window is simply too wide for a feature named
"listening now," which is corroborated by the seed data's own comment
describing the expected post-fix behavior for 2+ hour-old events.

**The root cause:** `RECENT_THRESHOLD` in `services/feed_service.py` was set
to `timedelta(hours=24)`. Any friend who listened to anything up to a full
day ago passes the `listened_at >= cutoff` filter and is reported as
"listening now," even though — by the time the feed is viewed — that
listen may have happened the previous evening (i.e. "yesterday" from the
viewer's perspective). The window's size, not the filter logic or the
dedup logic, was the defect: a 24-hour lookback is appropriate for an
activity feed, not for a "who's listening right now" indicator.

**Your fix and side-effect check:** Changed `RECENT_THRESHOLD` from
`timedelta(hours=24)` to `timedelta(minutes=30)`. I verified both sides of
the boundary directly: a friend who listened 10 minutes ago and one who
listened 29 minutes ago both still appear (`get_friends_listening_now`
returns them), while a friend who listened 2 hours ago is now correctly
excluded. I also checked `get_activity_feed`, which lives in the same file
and is used by the general activity feed route — it does not reference
`RECENT_THRESHOLD` at all (it only applies a `LIMIT`), so it's unaffected
by this change, and its result count (3 events, unfiltered by recency) was
unchanged before and after the fix. Ran the full `pytest tests/` suite
afterward — no regressions (the only failures are the still-open playlist
bug).

**AI usage note:** Used Claude (Claude Code) to isolate
`get_friends_listening_now` in a scratch script (no HTTP layer) with
controlled `ListeningEvent` timestamps on both sides of the old 24-hour
window and the new 30-minute window, and to read `seed_data.py`'s own
inline comments as evidence for what the "after fix" behavior was meant to
be, since this service has no dedicated test file to fall back on.

### Issue #4 — Notified on playlist add, but not on rating

**How I reproduced it:** No dedicated test file exists for
`notification_service.py`, so I isolated it in a scratch script: created a
sharer and a separate rater, had the rater call `rate_song(rater.id,
song.id, 5)`, then checked `get_notifications(sharer.id)`. It returned an
empty list — the sharer got no notification that their song had been
rated, confirming the reported behavior.

**How I found the root cause:** Started from the route layer per the
README's suggested call chain (`POST /songs/<id>/rate` → `routes/songs.py`
→ `notification_service.rate_song`) and read `rate_song` top to bottom
alongside its neighbor in the same file, `add_to_playlist`, since both are
described as "mutate state, then notify the original sharer" flows.
`add_to_playlist` ends with an explicit `if song.shared_by !=
added_by_user_id: create_notification(...)` block after its `db.session
.commit()`. `rate_song` performs the equivalent mutation (create-or-update
the `Rating`, then `db.session.commit()`) but the function simply `return
rating`s immediately after — there is no call to `create_notification`
anywhere in `rate_song`. Reading the two functions side by side made it
unambiguous: this isn't a logic error in a condition, it's a missing step
that exists in the sibling function but was never added here.

**The root cause:** `rate_song` in `services/notification_service.py` never
calls `create_notification`. It persists the `Rating` correctly but has no
code path that informs `song.shared_by` that their song was rated, unlike
`add_to_playlist`, which does notify the sharer after its own mutation.
The feature was simply never implemented for the rating flow.

**Your fix and side-effect check:** Added a block after the existing
`db.session.commit()` in `rate_song`, mirroring `add_to_playlist`'s
pattern: if `song.shared_by != user_id` (so a user rating their own shared
song doesn't notify themselves), call `create_notification(user_id=song
.shared_by, notification_type="song_rated", body=...)` with a message
naming the rater, the song, and the score. Verified with a scratch script:
(1) a friend rating the song produces exactly one notification for the
sharer with the expected body text, (2) the sharer rating their own song
produces no additional notification, (3) the friend re-rating the same
song (the `existing` branch in `rate_song`) still fires a notification,
consistent with `add_to_playlist` also notifying on every call. I diffed
`notification_service.py` to confirm the change is fully contained inside
`rate_song` and doesn't touch `add_to_playlist`, `create_notification`, or
`get_notifications`/`mark_as_read`, then ran the full `pytest tests/` suite
— no regressions (same two pre-existing, still-open playlist failures as
before).

**AI usage note:** Used Claude (Claude Code) to isolate `rate_song` and
`add_to_playlist` and read them side by side to spot the missing step, then
to run scratch scripts verifying the notify/no-self-notify/re-rate-notifies
behavior, since neither function has an existing test file to check against.

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** Ran `pytest tests/test_playlists.py -v` before
touching any code. A 5-song playlist fixture (`seed_playlist`, positions
1–5) failed both `test_playlist_returns_all_songs` (expected 5 songs, got
4) and `test_playlist_returns_songs_in_order` (expected `["Track 1", ...,
"Track 5"]`, got the same list minus `"Track 5"`). `test_empty_playlist_
returns_empty_list` passed, so the bug wasn't a crash on empty input —
specifically the last element of a non-empty, correctly-ordered result was
missing.

**How I found the root cause:** Followed the call chain from
`routes/playlists.py::get_songs` into `services/playlist_service
.get_playlist_songs`. The query itself builds `songs` by joining `Song` to
`playlist_entries` and ordering by `asc(playlist_entries.c.position)` —
I confirmed by inspection that this produces the songs in the correct
1..N position order (borne out by the fact that `test_playlist_returns_
songs_in_order`'s failure was "missing the last item," not "wrong order").
The very next line was `return [song.to_dict() for song in songs[:-1]]`.
`songs[:-1]` slices off the last element of whatever list precedes it —
that stood out immediately as the cause once I looked at the line, since
the query above it already returns exactly the songs that should be
returned, in the right order, with no reason to drop anything. The
function's own docstring note — "This function returns all songs in the
playlist." — directly contradicts what `[:-1]` does, which confirmed this
was the defect rather than intentional truncation.

**The root cause:** In `get_playlist_songs` (`services/playlist_service
.py`), the return statement applies a `[:-1]` slice to the already-correct,
position-ordered `songs` list before converting to dicts. This
unconditionally drops the last song in the playlist from the response,
regardless of playlist size (as long as it's non-empty) — there is no
condition tying this slice to any real requirement; it just discards the
final row of the result set every time.

**Your fix and side-effect check:** Removed the `[:-1]` slice so the
function returns `[song.to_dict() for song in songs]` — all songs the
query already selected, in position order. Verified both sides of the
boundary: a single-song playlist (position 1 only) now returns that one
song instead of an empty list (previously `[:-1]` on a 1-element list
zeroed it out entirely), and the 5-song fixture returns all 5 in order.
Also re-checked `test_empty_playlist_returns_empty_list`, which is
unaffected since `[]` sliced or not is still `[]`. Ran the full `pytest
tests/` suite: all 13 tests pass, including every previously-passing test
in `test_streaks.py` and `test_search.py`, confirming no regressions.

**AI usage note:** Used Claude (Claude Code) to run the existing playlist
tests to confirm the exact symptom (last item missing, not wrong order or
a crash), and to write a scratch script isolating the single-song boundary
case, which the existing test fixtures didn't cover but which was the
sharpest way to confirm `[:-1]` — not an off-by-one in the position
ordering — was the actual defect.

### Issue #3 — Investigated, not fixed (search duplicates)

I attempted to reproduce this one first, following the checklist's
guidance to think through what state the app needs to be in to hit the
code path ("Issue #3: inconsistent duplicates"). Seeded a song with three
tags — the exact scenario `test_search.py`'s `song_multi_tags` fixture and
`seed_data.py`'s "Songs with 3+ tags" comment both call out as the trigger
— and called `search_songs` directly. The song appeared exactly once, not
three times, and all 5 existing `test_search.py` tests pass unmodified.

I confirmed this wasn't a fluke in my test setup by running the raw SQL
join `search_service.py` builds (`Song` outer-joined to `song_tags`)
directly against the database: it does produce 3 rows for a 3-tag song, as
the reported bug describes. But when that same join is run through
SQLAlchemy's ORM `Query.all()` (as `search_service.search_songs` does),
the result already comes back as a single `Song` entity — SQLAlchemy 2.0's
legacy `Query` API deduplicates full-entity results by primary key before
handing them to the caller. So the join in `search_service.py` is
redundant (it doesn't need to defend against duplicates it never produces
in this dependency version), but it isn't currently causing the reported
symptom, so there's nothing to root-cause or fix. Per the checklist's
instruction to try a different bug if a genuine reproduction attempt
fails, I set this one aside in favor of Issues #1, #2, #4, and #5, all of
which reproduced.
