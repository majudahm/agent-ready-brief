# Brief: 2.1 Rebook a free slot

## Why

- **Problem:** Patients who can't make an appointment cancel late or don't show up, because rebooking means a phone call. The freed slot stays empty.
- **For:** A patient of a physiotherapy practice who has just realised they can't make their appointment, usually on their phone, often on the way somewhere.
- **Goal:** Half of all cancellations happen in the app, at least 24 hours ahead.

## What people said

- "I'd cancel earlier if I didn't have to call. I just don't show up." (interview 2)
- "Calling to rebook is a hassle, so I put it off." (interview 5)
- "On Mondays the phone never stops." (front desk, interview 7)

## Principles that apply

1. Never lose a patient's slot without offering another.
2. One main action per screen.
3. There's always a way back.

## Scope

- **In:** Moving an existing appointment to another free slot with the same therapist.
- **Out:** Changing therapist, booking a new appointment, payments, reminders.

## The flow

1. From the appointment detail screen, the patient taps "Rebook".
2. They see the next free slots with the same therapist, soonest first.
3. They pick one and confirm.
4. They're back on the appointment detail screen, showing the new time, with a short "Rebooked" confirmation.

## Side paths

| When | What happens |
|---|---|
| The slot was taken while they were choosing | Show "That slot was just taken" and the next free slots. The old appointment stays until they confirm a new one. |
| No free slot in the next 14 days | Offer to join the waitlist for this therapist. The old appointment stays unless they cancel it. |
| No network | Keep the screen, show "No connection, try again", keep their choice. |
| They go back without confirming | Nothing changes. |

## States

| Screen | Default | Loading | Empty | Error | Done |
|---|---|---|---|---|---|
| Pick a new slot | Next free slots, soonest first | Placeholder rows | "No free slots in the next 14 days" + waitlist button | "Couldn't load slots" + retry | — |
| Appointment detail | Current appointment | — | — | — | New time + "Rebooked" |

## Acceptance criteria

1. **Given** a future appointment, **when** the patient taps "Rebook", **then** they see the free slots for the same therapist, soonest first.
2. **Given** the slot list, **when** they pick a slot and confirm, **then** the appointment moves to that slot and the old one is freed.
3. **Given** the chosen slot was taken meanwhile, **when** they confirm, **then** they see "That slot was just taken" and the updated list, and their old appointment is unchanged.
4. **Given** no free slots in 14 days, **when** the list loads, **then** they're offered the waitlist and the old appointment is unchanged.
5. **Given** they leave the screen without confirming, **then** nothing changes.

## Open questions

- Can patients rebook less than 24 hours ahead, or only cancel? (Ask the practice.)

## Notes for the agent

- Build one acceptance criterion at a time. After each one, say how you checked it.
- If something here is unclear or missing, stop and ask. Don't fill gaps with assumptions.
- Check the finished work against the principles above, and list any you couldn't meet.
