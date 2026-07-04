# Software Requirements Document (SRD)

## Project Name
**VoiceLedger** *(working title — rename freely)*

## 1. Purpose
A personal finance and productivity tracking mobile app that lets a user manage expenses, savings buckets, and todos through both manual entry and natural voice commands (e.g., *"Add 500 to groceries and 1000 to savings"*). The app parses the voice command, determines intent, writes the correct records, and confirms the result with a success/failure toast.

This is a learning-oriented portfolio project. Priorities, in order: (1) solid React Native/Expo fundamentals, (2) a real, non-trivial on-device + cloud AI integration, (3) clean, extensible architecture.

## 2. Scope

### In Scope (v1)
- Expense tracking with categories, filters, and detailed metadata
- Savings tracking via multiple named "buckets" (goals)
- Todo management (short-term + long-term)
- Local notifications: deadline alarms + reminders
- Voice-command data entry (STT → intent parsing → action)
- Firebase-backed auth and data sync
- Manual entry as a first-class alternative to voice (voice is not mandatory)

### Out of Scope (v1, candidates for v2+)
- Multi-user / shared households
- Bank account linking / auto-import of transactions
- Recurring transaction automation
- Web dashboard
- Multi-language voice support (v1 = English only)

## 3. User Roles
- **Single authenticated user** per account (Firebase Auth: email/password + Google Sign-In)
- No admin/multi-role complexity in v1

## 4. Functional Requirements

### 4.1 Expenses
- FR-1: User can add an expense with: amount, category, subcategory (optional), note, date, payment method (optional), tags (optional).
- FR-2: User can edit or delete an expense.
- FR-3: User can filter expenses by: date range, category, tag, amount range, payment method.
- FR-4: User can view aggregate summaries (total by category, by month, by tag).
- FR-5: Categories are user-manageable (create/rename/archive custom categories).
- FR-6: Expenses can be added via voice command.

### 4.2 Savings
- FR-7: User can create multiple savings buckets (e.g., "Emergency Fund", "Vacation"), each with a name, optional target amount, optional target date, and current balance.
- FR-8: User can add/withdraw funds from a bucket manually or via voice.
- FR-9: User can view progress per bucket (current vs. target, % complete).
- FR-10: User can archive/delete a bucket (with confirmation if balance > 0).

### 4.3 Todos
- FR-11: User can create todos with: title, description (optional), due date/time (optional), priority, type (short-term / long-term).
- FR-12: User can mark todos complete/incomplete, edit, delete.
- FR-13: User can filter/sort todos by type, priority, due date, completion status.
- FR-14: Long-term todos support optional sub-tasks or milestones (stretch goal).
- FR-15: Todos can be created via voice command.

### 4.4 Alarms & Notifications
- FR-16: User receives a local notification when a todo's due date/time is reached ("deadline alarm").
- FR-17: User can set custom reminder notifications independent of todos (e.g., "remind me at 6pm to log today's expenses").
- FR-18: User can configure a daily/weekly recurring reminder (e.g., "log your expenses" nudge).
- FR-19: Notifications must work when the app is backgrounded/closed (subject to Expo/OS limitations).

### 4.5 Voice Command Entry (Core Differentiator)
- FR-20: User can trigger voice input from a persistent mic button (and optionally a wake-word/hold-to-talk gesture).
- FR-21: On-device Speech-to-Text transcribes the utterance.
- FR-22: The transcript is sent to an LLM (Groq/OpenRouter/OpenAI, configurable) which extracts structured intent(s) — one utterance may contain **multiple actions** (e.g., one expense + one savings deposit in a single sentence).
- FR-23: Each parsed action is validated against known categories/buckets before being written. If the LLM references an unknown category/bucket, the app must ask the user to confirm/create it rather than silently failing or guessing.
- FR-24: After processing, the app writes all valid actions to Firestore and shows one toast summarizing success/failure per action (e.g., "✅ Added ₹500 to Groceries · ❌ Couldn't find bucket 'Trip'").
- FR-25: A history/log of past voice commands (raw transcript + parsed result + outcome) is stored and viewable, for debugging and trust-building.
- FR-26: The app must support an **offline inference fallback path** for intent parsing when no network is available (using an on-device model). This can be stubbed in v1 and completed later — the architecture must not block it.

### 4.6 Auth & Sync
- FR-27: Google Sign-In and email/password auth via Firebase.
- FR-28: All data (expenses, buckets, todos, voice logs) synced to Firestore, scoped per user.
- FR-29: App remains usable read/write while offline, syncing when connectivity resumes (Firestore's built-in offline persistence).

## 5. Non-Functional Requirements

- NFR-1: **Performance** — voice command round-trip (record → transcript → parsed action → confirmation toast) should complete in under ~4 seconds on a typical connection.
- NFR-2: **Reliability** — no action should be written to the database unless it passes validation; partial failures in a multi-action command must not corrupt unrelated actions.
- NFR-3: **Privacy** — voice audio should not be persisted after transcription unless the user explicitly opts into storing recordings for debugging.
- NFR-4: **Offline resilience** — manual CRUD (expenses/todos/savings) must work fully offline via Firestore cache.
- NFR-5: **Maintainability** — code organized by feature, with clear separation between UI, hooks, and Firebase access (see Technical Stack doc).
- NFR-6: **Portability of AI provider** — switching between Groq / OpenRouter / OpenAI must be a config change, not a code rewrite.
- NFR-7: **Accessibility** — all manual-entry flows must be fully usable without voice (voice is an enhancement, not a requirement).

## 6. Key User Stories

1. *As a user*, I want to say "add 500 to groceries" and have it logged instantly, so I don't have to open forms while I'm busy.
2. *As a user*, I want to see how much I've spent per category this month, so I can course-correct.
3. *As a user*, I want to track progress toward my "Goa Trip" savings goal, so I stay motivated.
4. *As a user*, I want a notification when a long-term todo's deadline is approaching, so nothing slips.
5. *As a user*, I want to know when a voice command failed and why, so I trust the feature enough to keep using it.
6. *As a user*, I want the app to keep working (for manual actions) when I have no internet.

## 7. Data Entities (high level — see Technical doc for schema)
- User
- Expense
- Category
- SavingsBucket
- SavingsTransaction
- Todo
- Reminder
- VoiceCommandLog

## 8. Success Criteria
- All FRs above implemented and demoable end-to-end.
- Voice command correctly handles at least: single-action commands, multi-action commands, and one graceful failure case (unknown category), on camera, in a portfolio demo video.
- Codebase is clean enough that a stranger could open `/features/expenses` and understand the feature in isolation.
- App works fully offline for manual entry, and clearly indicates when voice/AI features are unavailable offline (until offline inference is implemented).

## 9. Constraints & Assumptions
- Single developer, learning-focused timeline — v1 should be scoped to ship, not gold-plated.
- English-only voice input for v1.
- Firebase free tier (Spark) is assumed sufficient for solo development/demo use.
- LLM API costs are the developer's responsibility; a cheap/free-tier model (e.g., via Groq) should be the default.
