# Task 01 — Frozen Baseline

## Project

Smart Campus Room Availability Checker.

## Code-based version

- Platform: Bolt.new
- Live demo: https://smart-campus-room-av-1naw.bolt.host
- Repository: https://github.com/Togzhannn/SmartCampus

## Baseline version

The current code-based version is frozen before Practice #12 comparison.
No booking rules will be changed to favor either the code-based or low-code solution.

## Fictional room data

The application uses fictional campus rooms and predefined bookings.

Rooms:

- Athena 101
- Athena 102
- Newton 201
- Newton 202
- Curie Lab
- Da Vinci Studio

## Expected behavior

- The user selects a future start time and duration.
- The system checks whether the selected interval overlaps an existing booking.
- The system returns Available or Unavailable with a clear reason.
- A blocked room is unavailable.
- Existing bookings are not modified after an availability check.
- Invalid input receives understandable feedback.

## Baseline screenshot

- `screenshots/01_baseline_code_based.png`
