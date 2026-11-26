# Task 02 — Common Contract

This document defines the shared requirements, acceptance criteria, inputs,
outputs, and test cases for both the code-based and low-code versions of the
Smart Campus Room Availability Checker.

## User Story

As a student, I want to check whether a campus room is available for a selected
future time and duration, so that I can understand whether the room can be used
at that time.

## Scope

The system checks availability for one fictional campus room using a fixed set
of existing bookings.

The system does not include:

- Real personal data
- Login or authentication
- Payment functionality
- A production database
- Booking creation or booking cancellation

The availability check must not change existing bookings.

## Inputs

| Input | Type | Description |
|---|---|---|
| `start_time` | Date and time | The requested start time of the room usage. |
| `duration_minutes` | Integer | The requested duration in minutes. |
| `blocked` | Boolean | Indicates whether the selected room is blocked. |
| `bookings` | List | A fixed list of fictional existing bookings. |

## Outputs

| Output | Type | Description |
|---|---|---|
| `available` | Boolean | `true` if the room is available; `false` otherwise. |
| `reason_code` | String | A short code explaining the decision. |
| `message` | String | A clear visible message for the user. |

## Acceptance Criteria

| ID | Acceptance criterion |
|---|---|
| AC1 | The start time must be in the future. |
| AC2 | The duration must be greater than 0 and at most 120 minutes. |
| AC3 | If the requested interval overlaps an existing booking, the room is unavailable. |
| AC4 | If the room is blocked, the room is unavailable. |
| AC5 | The system displays a clear decision without changing existing bookings. |
| AC6 | Invalid input receives understandable feedback. |

## Reason Codes

| Reason code | Meaning |
|---|---|
| `AVAILABLE` | The requested interval is available. |
| `OVERLAP` | The requested interval overlaps an existing booking. |
| `BLOCKED` | The selected room is blocked. |
| `INVALID_PAST_START` | The requested start time is not in the future. |
| `INVALID_DURATION` | The duration is 0, negative, or greater than 120 minutes. |

## Fictional Booking Data

The following fictional bookings are used in both implementations.

| Booking ID | Start time | End time | Status |
|---|---:|---:|---|
| B1 | 10:00 | 11:00 | Booked |
| B2 | 13:00 | 14:30 | Booked |
| B3 | 16:00 | 17:00 | Booked |

The room can also have the status `blocked = true`.

## Common Test Cases

| ID | Test case | Input | Expected output |
|---|---|---|---|
| T1 | Valid free interval | Future start time, duration between 1 and 120 minutes, no overlap, room not blocked | `AVAILABLE`, `Available` |
| T2 | Overlap with existing booking | Future start time and duration that overlap B1, B2, or B3 | `OVERLAP`, `Unavailable` |
| T3 | Blocked room | Future valid interval, `blocked = true` | `BLOCKED`, `Unavailable` |
| T4 | Duration = 0 | Valid future start time, duration = 0 | `INVALID_DURATION`, validation error |
| T5 | Duration = 121 minutes | Valid future start time, duration = 121 | `INVALID_DURATION`, validation error |
| T6 | Past start time | Start time in the past, valid duration | `INVALID_PAST_START`, validation error |
| T7 | Adjacent non-overlapping interval | Requested interval ends exactly when an existing booking starts, or starts exactly when an existing booking ends | `AVAILABLE`, `Available` |
| T8 | Booking data unchanged | Any successful availability check | Existing bookings remain unchanged |

## Example

If the user requests:

- Start time: `11:00`
- Duration: `60` minutes
- Blocked: `false`

The requested interval is `11:00–12:00`.

Because it does not overlap B1, B2, or B3, the expected result is:

```json
{
  "available": true,
  "reason_code": "AVAILABLE",
  "message": "Room is available for the selected time."
}
```

If the user requests:

- Start time: `10:30`
- Duration: `60` minutes
- Blocked: `false`

The requested interval is `10:30–11:30`.

Because it overlaps B1, the expected result is:

```json
{
  "available": false,
  "reason_code": "OVERLAP",
  "message": "Room is unavailable because the requested time overlaps an existing booking."
}
```
