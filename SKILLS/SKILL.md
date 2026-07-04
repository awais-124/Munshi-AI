---
name: voiceledger-rn-conventions
description: Coding conventions and file-structure rules for the VoiceLedger React Native/Expo app (expenses, savings, todos, voice-command AI feature). Use this skill whenever writing, editing, reviewing, or scaffolding any code in this project — screens, hooks, Firebase wrapper functions, LLM integration code, or reusable UI components. Also use it when deciding where a new file should live, what to name a hook, or how to split up a file that is growing too large. Applies to every code-writing turn in this repo, not just when the user explicitly asks about conventions.
---

# VoiceLedger RN Conventions

This skill encodes the non-negotiable architectural and style rules for this project. Follow these even if a shortcut would be faster — consistency here is the point of the project (it's a learning + portfolio codebase, not a throwaway prototype).

## 1. Language
- **JavaScript only. No TypeScript, no `.ts`/`.tsx` files, no type annotations, no `// @ts-check`.**
- Use JSDoc comments sparingly for non-obvious function signatures if helpful, but never introduce a build step for types.

## 2. Layering — never skip a layer
Strict call direction, always:

```
Screens/Components  →  Hooks  →  API wrapper (api/)  →  Firebase / LLM provider
```

- **Screens and components must never import Firebase or call `fetch`/an LLM SDK directly.** If a component needs data, it uses a hook. If no hook exists yet, create one.
- **Hooks must never contain raw Firestore query syntax or raw LLM prompt strings inline.** They call functions from `api/firebase/*.js` or `api/llm/*.js`.
- **API wrapper files (`api/firebase/*.js`, `api/llm/*.js`) are the only place `firebase/firestore`, `firebase/auth`, or LLM SDK/fetch calls are allowed to appear.**

If you're about to write `firestore().collection(...)` inside a screen file or a component, stop — that logic belongs in `api/firebase/`.

## 3. Naming conventions

| Thing | Convention | Example |
|---|---|---|
| Hook file/function | `useXxx`, verb-first when it's an action, noun-first when it's a data source | `useGSignUp`, `useEmailSignIn`, `useExpenses`, `useExpenseMutations` |
| API wrapper function | verb + entity, plain async function, no "hook" naming | `createExpense`, `queryExpenses`, `googleSignIn` |
| Component (dumb/reusable) | PascalCase, no business logic in the name | `Button`, `TextField`, `Card` |
| Component (feature-flavored) | PascalCase, entity + role | `ExpenseListItem`, `BucketProgressCard` |
| Context | `XxxContext` + a paired `useXxx` accessor hook | `AuthContext` / `useAuth()` |
| Constants file | lowercase, plural where it's a collection | `categories.js`, `config.js` |

One hook = one responsibility. If a hook both fetches a list AND handles mutations AND handles filters, split it (`useExpenses` for reads, `useExpenseMutations` for writes) — this project already does this on purpose; don't collapse them back together "for convenience."

## 4. File size and splitting
- If a screen file exceeds roughly **150–200 lines**, look for what can be extracted: sub-components into `components/feature/<domain>/`, derived logic into a hook or a `utils/` function.
- A component file should do one visual job. If it needs more than ~2 levels of conditional rendering, extract a child component instead of nesting further.
- Prefer several small, obviously-named files over one large file with clear section comments. Discoverability by filename is a project goal.

## 5. Reusable UI components
- Anything visual used (or plausibly reusable) in more than one screen goes in `components/ui/` and must be **presentation-only**: props in, JSX out, no Firebase/hook calls inside `components/ui/*`.
- `components/ui/` components should accept style overrides via a `style` prop rather than hardcoding one-off variants.
- Before creating a new one-off styled `<View>`/`<Text>` combo, check `components/ui/` first — extend an existing component with a prop rather than duplicating markup.

## 6. Firebase API wrapper pattern
Every `api/firebase/<entity>.js` file follows this shape:

```js
// api/firebase/expenses.js
import { db } from './client';
import { collection, addDoc, updateDoc, deleteDoc, query, where, onSnapshot } from 'firebase/firestore';

export async function createExpense(uid, expenseData) { /* ... */ }
export async function updateExpense(uid, expenseId, updates) { /* ... */ }
export async function deleteExpense(uid, expenseId) { /* ... */ }
export function subscribeToExpenses(uid, filters, onChange) { /* returns unsubscribe fn */ }
```

Corresponding hook:

```js
// hooks/expenses/useExpenses.js
import { useEffect, useState } from 'react';
import { subscribeToExpenses } from '../../api/firebase/expenses';
import { useAuth } from '../../contexts/AuthContext';

export function useExpenses(filters) {
  const { user } = useAuth();
  const [expenses, setExpenses] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!user) return;
    const unsubscribe = subscribeToExpenses(user.uid, filters, (data) => {
      setExpenses(data);
      setLoading(false);
    });
    return unsubscribe;
  }, [user, JSON.stringify(filters)]);

  return { expenses, loading };
}
```

Follow this same shape for `savings.js`/`useSavingsBuckets`, `todos.js`/`useTodos`, etc. Auth follows the same pattern but function names read as actions: `useGSignUp`, `useEmailSignIn`, `useSignOut`.

## 7. LLM / voice-command code
- Never hardcode a provider choice inside `useVoiceCommand` or any hook. The provider is resolved once, in `api/llm/parseVoiceCommand.js`, based on `constants/config.js`.
- All providers in `api/llm/providers/*.js` must implement the exact same function signature so they're interchangeable.
- Prompt text (system prompts, few-shot examples) lives only in `api/llm/prompts.js` — never inline inside a hook or component.
- Any parsed LLM output must go through `api/llm/schema.js` validation before it is ever passed to a Firebase write function. Do not write unvalidated LLM output to Firestore under any circumstance.
- If a category/bucket/todo referenced by a parsed action doesn't confidently match an existing one, the action must be surfaced to the user for confirmation — never silently created, never silently dropped.

## 8. Error handling & feedback
- Every user-triggered async action (manual or voice) must resolve to a toast: success or failure, never a silent no-op.
- API wrapper functions throw on failure; hooks catch and translate errors into a shape the UI can display (don't let raw Firebase error objects reach a component).

## 9. When scaffolding new features
When asked to add a new feature or entity (e.g., "add a budgets feature"), always create, in this order:
1. `api/firebase/<entity>.js` — wrapper functions
2. `hooks/<entity>/use<Entity>.js` and `use<Entity>Mutations.js`
3. `components/feature/<entity>/` — any list items/cards needed, built from existing `components/ui/` primitives where possible
4. `screens/<entity>/` — thin screens wiring hooks to components
5. Firestore security rule addition (call this out explicitly, don't skip it silently)

Do not shortcut this order even for a "quick" feature — the whole point of this codebase is that every feature looks like every other feature when you open the folder.
