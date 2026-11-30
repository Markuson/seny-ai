# Streaks

Status: approved (2026-11-03)
Size: M
Branch: `feature/streaks`
Implement: story by story — S3 adds notification permissions and a migration; worth a stop after each story

## Goal
Every habit shows how many scheduled days in a row it's been done, and a gentle local reminder arrives before a streak would break. For kids and parents alike, without comparing anyone.

## Scope
- In: streak per habit and member, shown on the habit card — the core of the epic.
- In: one daily local reminder per habit, with the time set by the owner or a parent — keeps streaks alive.
- Out: longest streak and history charts — later, if families ask.
- Out: push notifications from the server — the spike showed local reminders are enough.

## Codebase
- Check-ins exist: `apps/api/src/routes/checkins.ts:12` (create, list by habit) and `apps/mobile/features/today/useCheckIn.ts:8` (optimistic mutation). Tested: `checkins.route.test.ts`, 6 tests.
- No streak logic anywhere. `packages/shared/src/familyDay.ts:5` (tested) has the date helpers to reuse.
- `HabitCard` (`apps/mobile/components/ui/HabitCard.tsx`) has no slot for extra info; tested for its three states.

## Changes on top of the project docs
- Architecture: `packages/shared/src/streaks.ts`; `apps/mobile/features/reminders/`; `habit.reminderTime` (nullable `HH:mm`); streaks computed on the API, returned with the habit.
- Design: `../../project/design.md#screen-today` (streak badge) and `#screen-habit-settings` (reminder row), added to design.md on 2026-11-03.
- Dependencies: `expo-notifications` — local daily reminders that survive restarts and work offline (see spike) — rejected: our own scheduler (impossible without a native module), push from the API (needs a server scheduler and more personal data).

## Decisions
- Compute streaks on the API, not on the device — one source of truth across the family's phones (rejected: computing on each device from cached check-ins).
- Days that aren't scheduled don't break a streak — a `weekdays` habit keeps its streak over the weekend (rejected: calendar-day streaks).

## Stories

#### S1 · Count the current streak on scheduled days — `done`
- Story: As a family member, I want to see how many days in a row I've done a habit, without weekends breaking my weekdays habits, so that streaks feel fair and keep me going.
- Acceptance criteria:
  - [x] A `daily` habit done today and on the 4 previous days has a streak of 5
  - [x] A `weekdays` habit counts Monday to Friday only: a weekend without check-ins keeps the streak
  - [x] Missing the last scheduled day resets the streak to 1 when today is done, 0 when it isn't
  - [x] Days are counted in the family's time zone, including a daylight-saving change
  - [x] `GET /habits/:id` returns `currentStreak`
- Approach:
  - `isScheduledDay(schedule, day)` in `packages/shared/src/schedule.ts`, reusing `familyDay.ts:5`
  - `currentStreak(checkIns, today, timeZone)` in `packages/shared/src/streaks.ts`, a pure function
  - Expose it in `apps/api/src/routes/habits.ts:41`, next to `lastCheckIn`
- Files: packages/shared/src/schedule.ts, packages/shared/src/streaks.ts, apps/api/src/routes/habits.ts
- Tests: `tdd` — every criterion, plus a Sunday, a Monday and a daylight-saving day
- Verify: auto — `schedule.test.ts`, `streaks.test.ts`, `habits.route.test.ts` · manual — check in a habit on two days on the simulator and read the API response
- Depends on: —
- Review 2026-11-04 (S1): CHANGES REQUESTED
  - [x] [blocker] apps/api/src/routes/habits.ts:58 — streak computed in UTC → pass the family time zone
  - [ ] [should] packages/shared/src/streaks.ts:12 — sort check-ins once, not per call → sort in the caller
- Review 2026-11-04 (S1): APPROVED

#### S2 · Show the streak on the habit card — `in-progress`
- Story: As a kid, I want to see my streak on each habit, so that I'm proud of it.
- Acceptance criteria:
  - [x] A habit with a streak of 2 or more shows a badge "🔥 5 days"
  - [ ] A streak of 0 or 1 shows no badge (no pressure)
  - [ ] Screen readers announce "5 day streak"
  - [ ] At 200% dynamic type the badge moves to a second line instead of wrapping under the title
- Approach:
  - Add an optional `badge` slot to `components/ui/HabitCard.tsx`
  - `StreakBadge` in `features/streaks/`, rendered in `features/today/TodayScreen.tsx:33`
- Files: apps/mobile/components/ui/HabitCard.tsx, apps/mobile/features/streaks/StreakBadge.tsx, apps/mobile/features/today/TodayScreen.tsx
- Tests: `after` — badge shown and hidden, accessible label
- Verify: auto — `StreakBadge.test.tsx`, `HabitCard.test.tsx` · manual — light and dark mode, dynamic type at 200% on a small Android phone
- Design: `../../project/design.md#screen-today`
- Depends on: S1
- Notes: badge slot and StreakBadge done and tested; next: hide the badge under 2 and add the accessibility label, then wire it in TodayScreen. Decided to keep the 🔥 inside the label text, not as an image.

#### S3 · Remind before the streak breaks — `todo`
- Story: As a kid, I want a reminder in the evening when I haven't done a habit yet, so that I don't lose my streak.
- Acceptance criteria:
  - [ ] A habit with a reminder time gets one local notification that day, only if it isn't done yet
  - [ ] Checking in cancels that day's reminder
  - [ ] Changing or removing the reminder time reschedules or cancels it
  - [ ] With notifications denied, the habit settings show a hint to enable them
- Approach:
  - `features/reminders/scheduleReminder.ts` with `DailyTriggerInput` (see Spike findings); cancel today's reminder from `useCheckIn.ts:8` on success
  - `reminderTime` column via a Drizzle migration in `apps/api/src/db/schema.ts`
  - `ReminderRow` in `features/reminders/`, on the habit settings screen
- Files: apps/mobile/features/reminders/*, apps/mobile/features/today/useCheckIn.ts, apps/api/src/db/schema.ts, migration
- Tests: `tdd` — scheduling rules with a mocked notifications module; `after` — the denied-permission hint
- Verify: auto — `scheduleReminder.test.ts` · manual — on a real Android and iPhone: set a reminder 2 minutes ahead and see it fire; check in first and see it not fire; deny permission and see the hint
- Design: `../../project/design.md#screen-habit-settings`
- Depends on: S1

## Spike findings

### Can `expo-notifications` schedule daily local reminders that survive restarts and work offline? — 2026-11-02
- Answer: yes — daily triggers persist across restarts on iOS 18 and Android 15 with no network.
- Evidence: a scheduled daily trigger at 19:30 fired on both test phones after force-quitting the app and in airplane mode (3 days); `getAllScheduledNotificationsAsync()` still listed it after a reboot on Android.
- Tried: `TimeIntervalTrigger` (drifts and is cleared on Android reboot, dropped); `DailyTriggerInput` (works).
- Consequences for the spec: reminders are local, no push or scheduler needed (key decision in `architecture.md`). The spec must handle denied permission with a visible hint, and reschedule when a habit's reminder time changes.
- Code: branch `spike/local-reminders` (not merged)
