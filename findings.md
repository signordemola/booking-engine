# Time bugs

Four bugs in `packages/core/src/time/time.ts` and `packages/core/src/slots/`. Six new tests fail on the current engine. The 294 engine tests that already existed still pass. The store tests and the scenario tests did not run, because the engine package failed first.

The engine code is unchanged. The tests record the correct answer. The run records the answer the engine gives today.

## 1. Fixed names pass as time zones

`isTimeZone` (`time.ts`) treats a name as valid when Temporal can build a zoned date from it. Temporal accepts `EST`, `MST`, `GMT`, `+05:00`, and `Etc/GMT+5`.

Those names keep one offset all year.

- On 2027-07-15, 10:00 in `America/Toronto` is `2027-07-15T14:00:00Z` (UTC−4). The same clock time in `EST` is `2027-07-15T15:00:00Z` (UTC−5).
- On 2027-07-15, 10:00 in `Europe/London` is `2027-07-15T09:00:00Z` (UTC+1). The same clock time in `GMT` is `2027-07-15T10:00:00Z`.
- `Etc/GMT+5` means UTC−5. The sign follows the POSIX rule.

Settings use `isTimeZone`. A studio that saves `EST` gets summer slots one hour away from Toronto civil time. In November, `EST` and `America/Toronto` match, so the current clock-change tests stay green.

`America/Toronto` and `Europe/London` remain valid. So does `UTC`.

Test: `a fixed abbreviation or a raw offset is not a time zone` in `packages/core/src/time/time.test.ts`.

Expected: all five names are rejected. Actual: all five are accepted.

## 2. A skipped hour on the edge of the day removes the whole window

`localTimeToEpochMs` returns null for a clock time that the change skips. That is the right answer for one clock time. `openRangesOn` in `find-blockers.ts` uses it for both ends of an opening window. A null end, or a null start, drops the whole window.

On Sunday 2027-03-14 the Toronto clocks jump from 02:00 to 03:00. `02:30` does not exist. The next real time is 03:00, which is `2027-03-14T07:00:00Z`.

A room open 00:00–02:30 still has real time from 00:00 (`2027-03-14T05:00:00Z`) until that 03:00. A 2-hour hire at 00:00 ends at 03:00, so it fits. The list is empty. The reason is `slot.day-off`: "No one who offers this works on this date."

A room open 02:30–06:00 should start at 03:00. A 2-hour hire then fits at 03:00 (`2027-03-14T07:00:00Z`) and at 04:00 (`2027-03-14T08:00:00Z`). The list is empty.

The older test uses Sunday 00:00–06:00. Both ends exist on that night, so the window stays and the list skips only 02:00. That test still passes.

Tests in `packages/core/src/slots/list-slots.test.ts`:

- `a closing time inside the skipped hour still leaves the hours that exist`
- `an opening time inside the skipped hour moves to the next real time`

## 3. One day of notice moves on a clock-change night

The hire studio sets `minNoticeMinutes` to 1440. The engine adds 1,440 minutes of real time. The message calls 1,440 minutes "1 day". The existing test, on an ordinary date, says the next day starts at the same clock time.

The same clock time and 24 elapsed hours land on different hours when the clocks change.

Clocks go back on Sunday 2027-11-07. Now is Saturday 10:00 EDT, `2027-11-06T14:00:00Z`.

- 24 elapsed hours later is Sunday 09:00 EST, `2027-11-07T14:00:00Z`.
- The same clock time is Sunday 10:00 EST, `2027-11-07T15:00:00Z`.

The list starts at 09:00. The test expects 10:00.

Clocks go forward on Sunday 2027-03-14. Now is Saturday 10:00 EST, `2027-03-13T15:00:00Z`.

- Sunday 10:00 EDT is `2027-03-14T14:00:00Z`, 23 elapsed hours later.
- Sunday 11:00 EDT is `2027-03-14T15:00:00Z`, 24 elapsed hours later.

The list starts at 11:00. The test expects 10:00.

Tests in `packages/core/src/slots/list-slots.test.ts`:

- `one day of notice is the same clock time after the clocks go back` (received `09:00`)
- `one day of notice is the same clock time after the clocks go forward` (received `11:00`)

## 4. A backwards busy time hides a real booking

A busy time is two instants. The schema accepts an end that is earlier than the start. `groupBusyTimes` sorts by the start. `isBusy` then binary-searches for the first range whose end is after the wanted start. That search is sound when every end is later than the end before it. A backwards record breaks that order.

Saturday 2026-11-21, daylight room:

- A real booking blocks `2026-11-21T15:00:00Z` to `2026-11-21T17:00:00Z` (10:00–12:00 in Toronto).
- A second record runs from `2026-11-21T18:00:00Z` to `2026-11-21T14:00:00Z`.

A 2-hour hire at `2026-11-21T15:00:00Z` overlaps the real booking. The studio gap of 30 minutes makes the blocked end `2026-11-21T17:30:00Z`. `checkSlot` returns `available: true`. The answer should be `slot.busy`, "This time is already taken."

The search sees the backwards end of 14:00Z, treats every earlier range as finished, and stops.

Test: `a busy time that ends before it starts does not hide a real booking` in `packages/core/src/slots/check-slot.test.ts`.

Received: `available: true`.

## Left as they are

These paths match the rules already written down.

- `daysBetween("2026-11-17", "2027-05-16")` is 180. The booking window uses that count. The existing boundary test is right.
- One ambiguous clock time means the earlier instant. `time.test.ts` already requires that. A window from 00:00 to 06:00 on the fall-back night still offers 01:00 twice, at `2027-11-07T05:00:00Z` and `2027-11-07T06:00:00Z`.
- A booking that ends at the same instant a busy time starts is free.
- `24:00` is midnight at the start of the next date.
- Settings reject a window whose clock end is earlier than its clock start. A single window stops at midnight.
