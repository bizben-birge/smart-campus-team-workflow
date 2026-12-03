# Smart Campus Room Availability Checker - team workflow (Practice 14)

Small React + TypeScript + Vite app. It checks if one fictional room (Room A101) is free for a start time and a duration.
Fictional data only: one booking 10:00-11:00 "Data Structures Lecture", simulated current time 09:00.
No login, database, payment, real personal data or secrets.

This repository is used for the Lesson 13 practice "Set up Git, issue tracking and code review"
(AI-Driven Software Engineering, KBTU, Thursday 14:00 – 17:00).

| Member | Student ID | GitHub | Role |
|---|---|---|---|
| Sulubekov Dias | 24B032038 | bizben-birge | author of the change, issues and PR |
| Tanirbergen Ramazan | 24B032050 | rake1713 | independent human reviewer |

## Setup and tests
Requirements: Node.js 20 or newer and npm.

```
npm ci
npm test            # Vitest, all unit and UI tests
npm run typecheck   # TypeScript
npm run lint        # ESLint
npm run build       # production build in dist/
npm run dev         # local dev server on localhost
```

## Rules (acceptance criteria)
- AC1: start time is in the future.
- AC2: duration is > 0 and <= 120 minutes.
- AC3: overlapping bookings are unavailable (touching ends are allowed).
- AC4: blocked room is unavailable.
- AC5: the result is clear; bookings stay unchanged.
- AC6: invalid inputs show understandable feedback.

Order of checks (first match wins): INVALID_START_TIME, PAST_START_TIME, INVALID_DURATION, DURATION_TOO_LONG,
ENDS_AFTER_MIDNIGHT, ROOM_BLOCKED, OVERLAP, AVAILABLE.

## Team workflow
Issue first, then a feature branch, small commits that mention the issue, a pull request into main,
review by the other team member, required checks green, then merge. Nobody pushes directly to main
after the baseline commit and nobody approves their own pull request.

## Structure
- src/contract/ - validation, availability rules, messages and the composed check
- src/App.tsx, src/components/ - user interface
- src/utils/ - older baseline rules kept unchanged
- tests: src/contract/contract.test.ts, src/components/App.test.tsx, src/utils/*.test.ts
