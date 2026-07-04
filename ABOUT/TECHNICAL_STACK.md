# Technical Design Document — VoiceLedger

Companion to `SRD.md`. This document covers architecture, data model, and the voice-command pipeline in implementation detail.

## 1. Stack Summary

| Layer | Choice |
|---|---|
| App framework | React Native + Expo (SDK 56) |
| Language | JavaScript (no TypeScript) |
| Backend | Firebase (Auth, Firestore, Cloud Functions optional, FCM for push) |
| Speech-to-Text | On-device STT (`expo-speech-recognition` or equivalent native module) |
| LLM inference (online) | Groq / OpenRouter / OpenAI — provider-agnostic via a single adapter |
| LLM inference (offline, future) | On-device model via a Software Mansion package (e.g., `react-native-executorch`) — architected for, implemented later |
| Notifications | `expo-notifications` (local scheduled notifications for alarms/reminders) |
| Navigation | `@react-navigation/native` (stack + bottom tabs) |
| State/data layer | Firebase SDK + custom hooks; React Context for cross-cutting UI state (theme, toast, auth session) |
| Toasts | Lightweight custom `<Toast>` component or `react-native-toast-message` |
| Forms | Controlled components + a small shared `useForm`-style hook (no heavy form library needed for this scope) |

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        UI Layer                          │
│   screens/  (per feature)      components/ (shared)      │
└───────────────┬───────────────────────────┬──────────────┘
                │ uses                       │ uses
┌───────────────▼───────────┐   ┌────────────▼──────────────┐
│         Hooks Layer        │   │      Context Layer         │
│  useExpenses, useTodos,    │   │  AuthContext, ToastContext │
│  useSavings, useGSignUp,   │   └─────────────────────────────┘
│  useVoiceCommand, etc.     │
└───────────────┬─────────────┘
                │ calls
┌───────────────▼───────────────────────────────────────────┐
│                    API Wrapper Layer (api/)                │
│  api/firebase/expenses.js   api/firebase/todos.js           │
│  api/firebase/savings.js    api/firebase/auth.js             │
│  api/llm/parseVoiceCommand.js   api/llm/providers/*.js       │
└───────────────┬───────────────────────────┬─────────────────┘
                │                           │
      ┌─────────▼─────────┐       ┌─────────▼─────────┐
      │     Firebase        │       │   LLM Provider(s)  │
      │  Auth / Firestore    │       │ Groq/OpenRouter/AI │
      └──────────────────────┘       └────────────────────┘
```

Key rule: **screens and components never call Firebase or fetch() directly.** They call hooks. Hooks call the API wrapper layer. This keeps UI testable and swappable, and keeps Firestore-specific code in exactly one place per entity.

## 3. Folder Structure

```
src/
├── api/
│   ├── firebase/
│   │   ├── client.js            # Firebase app init + exported instances (auth, db)
│   │   ├── auth.js               # signUpWithEmail, signInWithEmail, googleSignIn, signOut
│   │   ├── expenses.js           # createExpense, updateExpense, deleteExpense, queryExpenses
│   │   ├── savings.js            # createBucket, addTransaction, queryBuckets
│   │   ├── todos.js              # createTodo, updateTodo, deleteTodo, queryTodos
│   │   └── voiceLogs.js          # logVoiceCommand, queryVoiceLogs
│   └── llm/
│       ├── parseVoiceCommand.js  # orchestrates: pick provider -> prompt -> parse -> validate
│       ├── prompts.js            # system prompt + few-shot examples for intent extraction
│       ├── schema.js             # expected JSON schema + a validate() function
│       └── providers/
│           ├── groqProvider.js
│           ├── openRouterProvider.js
│           ├── openAIProvider.js
│           └── offlineProvider.js   # stub for future on-device model
│
├── hooks/
│   ├── auth/
│   │   ├── useGSignUp.js
│   │   ├── useEmailSignIn.js
│   │   └── useAuthSession.js
│   ├── expenses/
│   │   ├── useExpenses.js        # list + filters
│   │   └── useExpenseMutations.js # create/update/delete
│   ├── savings/
│   │   ├── useSavingsBuckets.js
│   │   └── useSavingsMutations.js
│   ├── todos/
│   │   ├── useTodos.js
│   │   └── useTodoMutations.js
│   ├── notifications/
│   │   └── useScheduledNotifications.js
│   └── voice/
│       ├── useSpeechToText.js     # wraps on-device STT lifecycle
│       └── useVoiceCommand.js     # STT -> parseVoiceCommand -> dispatch actions -> toast
│
├── contexts/
│   ├── AuthContext.js
│   └── ToastContext.js
│
├── components/
│   ├── ui/                       # dumb, reusable, no business logic
│   │   ├── Button.js
│   │   ├── TextField.js
│   │   ├── Card.js
│   │   ├── Toast.js
│   │   ├── EmptyState.js
│   │   └── FilterChip.js
│   └── feature/                  # feature-flavored but still reusable
│       ├── expenses/ExpenseListItem.js
│       ├── savings/BucketProgressCard.js
│       ├── todos/TodoListItem.js
│       └── voice/MicButton.js
│
├── screens/
│   ├── expenses/{ExpensesListScreen,ExpenseDetailScreen,AddExpenseScreen}.js
│   ├── savings/{SavingsListScreen,BucketDetailScreen}.js
│   ├── todos/{TodosListScreen,AddTodoScreen}.js
│   ├── voice/VoiceLogScreen.js
│   ├── auth/{LoginScreen,SignUpScreen}.js
│   └── settings/SettingsScreen.js
│
├── navigation/
│   ├── RootNavigator.js
│   ├── AuthNavigator.js
│   └── TabNavigator.js
│
├── utils/
│   ├── date.js
│   ├── currency.js
│   └── validation.js
│
└── constants/
    ├── categories.js
    └── config.js                 # LLM provider selection, feature flags
```

**Rule of thumb enforced throughout:** a file that starts trying to do two jobs (e.g., a screen that also formats currency and also talks to Firestore) gets split. Screens = layout + hook wiring only.

## 4. Data Model (Firestore)

```
users/{uid}
  displayName, email, createdAt, preferences: { defaultCurrency, wakeWord }

users/{uid}/categories/{categoryId}
  name, icon, color, archived: bool

users/{uid}/expenses/{expenseId}
  amount, currency, categoryId, subcategory, note,
  paymentMethod, tags: [string], date, createdAt,
  source: "manual" | "voice", voiceLogId (nullable)

users/{uid}/savingsBuckets/{bucketId}
  name, targetAmount (nullable), targetDate (nullable),
  currentBalance, archived: bool, createdAt

users/{uid}/savingsBuckets/{bucketId}/transactions/{txId}
  amount, type: "deposit" | "withdrawal", note, date, source

users/{uid}/todos/{todoId}
  title, description, dueAt (nullable), priority: "low"|"medium"|"high",
  type: "short_term" | "long_term", completed: bool,
  reminderIds: [notificationId], createdAt

users/{uid}/reminders/{reminderId}
  title, scheduledFor, recurrence: "none"|"daily"|"weekly", linkedTodoId (nullable)

users/{uid}/voiceLogs/{logId}
  transcript, parsedActions: [ { type, payload, status, errorReason } ],
  provider: "groq"|"openrouter"|"openai"|"offline", createdAt
```

Notes:
- Everything is scoped under `users/{uid}` so Firestore security rules are a single pattern: `request.auth.uid == uid`.
- `voiceLogs` doubles as an audit trail and as your debugging/demo tool — worth keeping even after v1.

## 5. The Voice Command Pipeline (core feature — detailed)

```
[Mic button pressed]
        │
        ▼
useSpeechToText.start()  ── on-device STT, streams/returns transcript
        │
        ▼
transcript: "add 500 to groceries and 10 dollars to my Goa fund"
        │
        ▼
api/llm/parseVoiceCommand(transcript, context)
  context = { known categories, known bucket names, known todo titles-in-flight }
        │
        ▼
LLM call (system prompt forces STRICT JSON output, schema in prompts.js)
        │
        ▼
Response validated against schema.js:
  [
    { type: "expense", amount: 500, category: "Groceries", confidence: "high" },
    { type: "savings_deposit", amount: 10, bucket: "Goa fund", confidence: "medium" }
  ]
        │
        ▼
For each action:
  - fuzzy-match category/bucket name against known list (avoid case/typo mismatches)
  - if no confident match → mark as "needs_confirmation", do NOT write yet
  - if confident match → call api/firebase/{expenses|savings}.js to write
        │
        ▼
useVoiceCommand aggregates results → ToastContext.show(summary)
  e.g. "✅ ₹500 → Groceries   ⚠️ Couldn't find bucket 'Goa fund' — tap to create"
        │
        ▼
logVoiceCommand() writes the whole exchange to voiceLogs for audit/debugging
```

### Prompt design (prompts.js)
- System prompt instructs the model: "You are a strict intent-extraction engine. Only output JSON matching this schema. Never invent categories not in the provided list unless explicitly asked to create a new one."
- Few-shot examples included for: single action, multi-action, ambiguous/unparseable input (should return an empty/needs-clarification result, not hallucinate).
- The **known categories/buckets/todo context is injected into every prompt** so the model prefers matching existing entities over inventing new ones.

### Provider abstraction (providers/*.js)
Each provider file exports the same shape:
```js
export async function complete({ systemPrompt, userPrompt }) {
  // returns raw text response
}
```
`parseVoiceCommand.js` picks the provider based on `constants/config.js` (env-driven), so swapping Groq ⇄ OpenRouter ⇄ OpenAI is a one-line config change. `offlineProvider.js` is stubbed now (throws `NotImplemented` or returns a "feature coming soon" toast) so the app boots and works even before the offline model (Software Mansion package, e.g. `react-native-executorch`) is wired in later.

### Failure handling
- STT failure → toast "Didn't catch that, try again."
- LLM unreachable / offline with no fallback yet → toast "Voice entry needs internet right now."
- Partial parse (2 of 3 actions valid) → toast reports both successes and failures; failed actions are never silently dropped, and are shown in the Voice Log screen for retry/manual completion.

## 6. Notifications

- `expo-notifications` for local scheduling — no server push needed for v1 (deadlines/reminders are user-local).
- `useScheduledNotifications` hook wraps: schedule, cancel, reschedule-on-edit.
- Todo due dates and manual reminders both funnel through the same scheduling hook so there's one code path to test.
- FCM reserved for a possible v2 (e.g., server-triggered nudges); not required for v1.

## 7. Offline Behavior

- Firestore's built-in offline persistence (`enableIndexedDbPersistence` equivalent for RN, or default caching in newer SDKs) covers manual CRUD automatically — writes queue locally and sync on reconnect.
- Voice commands require network today (STT is on-device, but the LLM call is not). The UI must clearly disable/label the voice button as "offline mode" when there's no connectivity, rather than failing silently. This is the seam where the future on-device model plugs in — `offlineProvider.js` and `useVoiceCommand.js` are already structured to swap providers based on network state.

## 8. Security

- Firestore rules: all reads/writes scoped to `request.auth.uid == resource.data.uid` (or path-based `users/{uid}/...` with `uid == request.auth.uid`).
- API keys for LLM providers must NOT ship in the client bundle for a production app; for this learning project, a documented tradeoff is acceptable (e.g., a thin Cloud Function proxy is the "correct" version — call this out in the README as a known v2 improvement rather than skipping it silently).
- No raw audio persisted after transcription unless a user opts in (see NFR-3 in SRD).

## 9. Testing Strategy (lightweight, appropriate for solo/portfolio project)
- Unit tests for `api/llm/schema.js` validation logic (this is the highest-risk, easiest-to-break part of the app).
- Unit tests for fuzzy category/bucket matching.
- Manual test checklist for the voice pipeline (single action, multi-action, ambiguous input, offline state).

## 10. Suggested Build Order
1. Firebase project + auth (`useGSignUp`, `useEmailSignIn`) + navigation shell
2. Expenses CRUD + filters (manual entry only) — establishes the api/hooks/component pattern
3. Savings buckets CRUD
4. Todos CRUD + local notifications for deadlines/reminders
5. Voice pipeline: STT → single-provider LLM parsing → single-action write → toast
6. Extend voice pipeline to multi-action + ambiguous-match handling + voice log screen
7. Polish: reusable component pass, empty states, dark mode
8. (Later) Offline LLM inference via the Software Mansion package
