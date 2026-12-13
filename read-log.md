# Read log

Files opened while looking for time bugs in `time.ts` and `packages/core/src/slots/`. Line ranges are the lines read. "Full" means the whole file.

## Project

- `PROGRESS.md` — full
- `package.json` — full
- `packages/core/package.json` — full
- `packages/core/src/index.ts` — lines 1–80
- `docs/how-the-code-works.md` — lines 90–209 (Time, Rules, Slots, Bookings, Policies, the store)
- `docs/decisions/0007-temporal-for-dates-and-times.md` — full
- `docs/decisions/0013-how-free-start-times-are-found.md` — full

`CLAUDE.md` was already in the session rules. It was not opened from disk again.

## Time and slots

- `packages/core/src/time/time.ts` — full
- `packages/core/src/time/time.test.ts` — full, then the new test
- `packages/core/src/slots/find-blockers.ts` — full
- `packages/core/src/slots/list-slots.ts` — full
- `packages/core/src/slots/list-slots.test.ts` — full, then the new tests
- `packages/core/src/slots/check-slot.ts` — full
- `packages/core/src/slots/check-slot.test.ts` — full, then the new test
- `packages/core/src/slots/busy-times.ts` — full
- `packages/core/src/slots/busy-times.test.ts` — full
- `packages/core/src/slots/booking-shape.ts` — full
- `packages/core/src/slots/prepare-slot-context.ts` — full
- `packages/core/src/slots/slot-input-schema.ts` — full

## Settings, quotes, and rules that slots call

- `packages/core/src/settings/settings-schema.ts` — full
- `packages/core/src/settings/check-settings.ts` — full
- `packages/core/src/settings/parse-settings.ts` — full
- `packages/core/src/quotes/quote-request-schema.ts` — full
- `packages/core/src/quotes/find-requested-items.ts` — full
- `packages/core/src/rules/apply-rules.ts` — full
- `packages/core/src/testing/demo-businesses.ts` — lines 250–650 (salon hours, hire studio, photographer schedule)

## Scenarios

- `scenarios/studio-hire/clocks-go-forward-in-toronto.json` — full
- `scenarios/photographer/clocks-go-forward-in-london.json` — full

## Playbook

- `~/Documents/personal/demolastudio-oss/playbook/playbooks/core/timezones.md` — full
- `~/Documents/personal/demolastudio-oss/playbook/playbooks/booking/availability.md` — full
- `~/Documents/personal/demolastudio-oss/playbook/rules/definition-of-done.md` — full
- `~/Documents/personal/demolastudio-oss/playbook/workflows/audit.md` — lines 1–80

## Searches, not full reads

Searched the repo for `minutesOfDay`, `isClockTime`, `daysBetween`, `24:00`, `maxAdvance`, `hours`, `Date.`, and `findings.md`.

Listed the repo root, `packages/core/src/slots/`, and the playbook root.

## Node checks, not files

Ran `node` against the built-in `Temporal` API to see:

- `PlainDate.until` day counts across months
- which zone names Temporal accepts, and their January and July offsets
- which of those names are in `Intl.supportedValuesOf("timeZone")`
- how `Instant.from` treats second 60 and sub-millisecond fractions
- spring-forward and fall-back instants for `America/Toronto` and `Europe/London`
