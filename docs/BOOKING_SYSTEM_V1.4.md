# JOANNA SPACE — Booking System V1.4
**Status:** Approved business rules; implementation pending  
**Timezone:** Asia/Taipei  
**Owner:** JT / Joanna

## 1. Service model

The booking system has two separate booking tracks.

### A. New-client experience
- Consultation days: **Monday and Thursday**.
- Price: **NT$100 per person**.
- Session duration: **10 minutes**.
- Daily capacity: **maximum 4 clients**.
- The experience is intended for new-client acquisition and service introduction, not a substitute for a full consultation.
- Experience availability must be configurable by the owner.
- Monday availability must be easy to close for the owner's recurring out-of-town work and other personal commitments.

### B. Full consultation
- Consultation days: **Tuesday, Wednesday and Friday**.
- Daily capacity: **maximum 2 bookings per day**.
- Weekly capacity: **maximum 6 full-consultation bookings**.
- Service duration is determined by the selected service and must be configurable (e.g. tarot, natal chart, synastry, annual forecast).
- Previously proposed time windows are 09:30–12:00 and 13:30–16:00; retain as configurable defaults until the owner confirms final availability windows.

## 2. Weekly capacity

| Day | Booking type | Price / duration | Daily maximum |
|---|---|---|---:|
| Monday | New-client experience | NT$100 / 10 minutes | 4 |
| Tuesday | Full consultation | Service-dependent | 2 |
| Wednesday | Full consultation | Service-dependent | 2 |
| Thursday | New-client experience | NT$100 / 10 minutes | 4 |
| Friday | Full consultation | Service-dependent | 2 |

Weekly theoretical maximum: **8 experience clients + 6 full-consultation bookings**, subject to owner availability and calendar conflicts. These are capacity limits, not guaranteed open slots.

## 3. Mandatory human approval

**No booking is confirmed automatically.**

1. Customer selects the booking type, date and requested time.
2. The system checks the applicable weekday, daily capacity and current availability.
3. The customer submits a booking request.
4. The request status becomes `Pending`; the customer is told that the request is not yet confirmed.
5. Joanna reviews her actual availability and the request.
6. Immediately before approval, the system rechecks calendar conflicts and capacity.
7. Only after Joanna explicitly approves does the booking become `Confirmed`.
8. The system then creates the corresponding event in the designated JOANNA SPACE booking calendar and sends a confirmation to that customer.

The system must never promise a slot, take a booking as confirmed, or create a confirmed appointment before explicit owner approval.

## 4. Google Calendar integration

Google Calendar is an **availability aid**, not the authority on whether Joanna is personally available.

- Use a separately authorized Google OAuth integration for the public website/backend. ChatGPT's connected-calendar access must not be reused as website credentials.
- Prefer the Google Calendar FreeBusy API or equivalent least-privilege access.
- Read busy/free windows only; do not retrieve or store private event titles, descriptions, attendees or other unnecessary event details.
- The owner must select which calendars participate in conflict checks. The exact calendar list remains configurable and must be confirmed before launch.
- Account for calendar timezone `Asia/Taipei`.
- Recheck availability immediately before approval to reduce race conditions.
- A clear calendar does not imply the owner is available; Joanna's manual approval remains mandatory.
- After approval, write the appointment to a dedicated JOANNA SPACE booking calendar, not to an unrelated personal calendar.
- Handle API errors or inaccessible calendars as **unknown availability** and require manual review; never assume the slot is free.

## 5. Capacity and scheduling rules

- Enforce separate daily limits for experience and full-consultation bookings.
- Prevent overlapping appointments across both booking tracks.
- Session duration and transition buffer must be configurable.
- The experience session itself is 10 minutes. A transition buffer may be configured separately and must not be presented as consultation time.
- The owner can open/close dates, block individual periods, change available slots and override availability.
- The owner can close a recurring consultation day for holidays, travel, family commitments or other reasons.
- Monday must support one-off closure for the owner's recurring monthly out-of-town work.
- Pending requests must expire after a configurable period; proposed default is 12 hours, subject to owner confirmation.
- Recheck capacity and availability at approval time, including simultaneous requests.

## 6. Booking statuses

- `Pending`
- `Confirmed`
- `Awaiting Payment`
- `Paid`
- `Completed`
- `Cancelled`
- `Rescheduling Requested`
- `Declined`
- `Expired`

Payment collection and ECPay integration are future phases. Do not collect or store card data. Until payment integration is enabled, payment instructions and status are handled according to the owner's approved process.

## 7. Customer communications

- All booking requests receive a neutral acknowledgement that the request is pending and not yet confirmed.
- Confirmation, rescheduling, cancellation and reminder messages are sent only to the relevant customer.
- No general promotional push messages are part of the booking workflow.
- If a customer asks for Joanna personally or a case requires human handling, pause AI replies for that customer and hand the conversation to Joanna. Resume only after Joanna manually releases the pause.

## 8. Admin dashboard

Joanna must be able to:
- View experience and full-consultation requests separately.
- See daily and weekly capacity.
- Approve, decline, reschedule or cancel requests.
- Open/close days and individual time slots.
- Block personal time without exposing private event details to customers.
- Configure service duration and transition buffers.
- Review booking and status-change audit logs.
- See calendar-check status and any API errors.

## 9. Security and reliability

- Keep Google OAuth tokens, LINE channel secrets and future ECPay credentials server-side in a secrets manager/environment variables.
- Never put secrets in frontend code or a public GitHub repository.
- Use least-privilege OAuth scopes and secure token storage.
- Validate all booking requests, service prices, durations and capacity on the server.
- Use idempotency and concurrency controls to prevent duplicate confirmations or overbooking.
- Use CSRF protection where applicable, secure cookies, rate limits and input validation.
- Minimize personal data collection and define retention/deletion procedures.
- Keep audit logs without unnecessarily logging sensitive customer details.
- If Google Calendar is unavailable, do not auto-confirm; require Joanna to check manually.

## 10. Pending launch decisions

The following are not yet confirmed and must remain configurable:
1. Exact experience-day opening hours and the four 10-minute appointment start times.
2. Transition buffer between experience sessions.
3. Final full-consultation time windows and service-specific durations.
4. Which Google calendars are included in conflict checks.
5. Pending-request expiration period (12 hours is only a proposed default).
6. Payment/deposit, cancellation, refund and rescheduling policies.
7. Final LINE OA account URL and production OAuth setup.

## 11. Acceptance criteria

The release is not ready for public booking until tests verify:
- Only Monday/Thursday experience requests are accepted, with no more than four per day.
- Only Tuesday/Wednesday/Friday full-consultation requests are accepted, with no more than two per day and six per week.
- No overlapping appointments can be confirmed across either booking track.
- Every request remains pending until Joanna explicitly approves.
- Calendar conflicts are checked again immediately before approval.
- Calendar/API errors never result in an automatic confirmation.
- Private calendar event details are never shown to customers.
- A confirmed booking is written to the designated booking calendar and only that customer receives the confirmation.
- Human handoff pauses AI responses until Joanna manually resumes them.
