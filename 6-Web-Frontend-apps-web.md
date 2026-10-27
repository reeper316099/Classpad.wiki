# Web Frontend (apps/web)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/App.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx)
- [apps/web/src/components/CommandPalette.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/CommandPalette.tsx)
- [apps/web/src/components/Icon.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/Icon.tsx)
- [apps/web/src/components/PlannerViews.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/PlannerViews.tsx)
- [apps/web/src/lib/store.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts)
- [apps/web/src/pages/Settings.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Settings.tsx)
- [apps/web/src/styles/tokens.css](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/styles/tokens.css)

</details>



This page provides an architectural overview of the `apps/web` package, which houses the React single-page application (SPA) rendering Classpad's offline-first student workspace. The frontend communicates with the embedded local Fastify backend via an API client, manages client state using Zustand and TanStack React Query, utilizes client-side routing via React Router, and applies responsive design tokens and CSS variables.

For deep implementation details, refer to the following child pages:
- [App Shell, Routing & State](6.1-App-Shell-Routing-and-State)
- [API Client & Data Fetching](6.2-API-Client-and-Data-Fetching)
- [Academic Pages & Dialogs](6.3-Academic-Pages-and-Dialogs)
- [Grades, GPA & Grading Setup UI](6.4-Grades-GPA-and-Grading-Setup-UI)
- [Study, Flashcards & Settings](6.5-Study-Flashcards-and-Settings)

---

## Architecture & Application Bootstrap

The frontend entrypoint coordinates provider wrapping, global error management, offline synchronization listening, and route definitions. The root application structure is defined in `apps/web/src/App.tsx`, which wraps the view hierarchy in a `QueryClientProvider`, `LockGate`, and `HashRouter`.

```mermaid
title "Frontend Root Architecture and Routing"
graph TD
  Root["App() in apps/web/src/App.tsx:67"] --> QCP["QueryClientProvider in apps/web/src/App.tsx:69"]
  QCP --> LG["LockGate in apps/web/src/components/LockGate.js:9"]
  LG --> LU["LiveUpdates EventSource in apps/web/src/App.tsx:49"]
  LG --> Router["HashRouter in apps/web/src/App.tsx:72"]
  Router --> Shell["Shell layout in apps/web/src/components/Shell.js:10"]
  Shell --> Dashboard["DashboardPage in apps/web/src/App.tsx:75"]
  Shell --> Classes["ClassesPage in apps/web/src/App.tsx:76"]
  Shell --> Grades["GradesPage in apps/web/src/App.tsx:79"]
  Shell --> Settings["SettingsPage in apps/web/src/pages/Settings.tsx:11"]
```
*Sources: [apps/web/src/App.tsx:1-110](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L110), [apps/web/src/pages/Settings.tsx:11-21](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Settings.tsx#L11-L21)*.

---

## 6.1 App Shell, Routing & State

The app shell coordinates top-level navigation, command palette actions, design tokens, and modular feature flags. Application settings—such as themes, density, color accents, and module toggles—are maintained globally through Zustand stores (`apps/web/src/lib/store.ts` and `apps/web/src/lib/dialogs.ts`). Appearance tokens are injected into the document root via CSS variables defined in `apps/web/src/styles/tokens.css`.

For implementation specifics, see [App Shell, Routing & State](6.1-App-Shell-Routing-and-State).

*Sources: [apps/web/src/App.tsx:1-110](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L110), [apps/web/src/lib/store.ts:1-125](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts#L1-L125), [apps/web/src/components/CommandPalette.tsx:1-279](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/CommandPalette.tsx#L1-L279), [apps/web/src/styles/tokens.css:1-117](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/styles/tokens.css#L1-L117)*.

---

## 6.2 API Client & Data Fetching

Data interaction relies on TanStack React Query paired with a robust fetch wrapper in `apps/web/src/lib/api.ts`. The `QueryClient` catches unhandled API failures (such as HTTP 423 locked states) and dispatches user notifications via the toast engine. Live updates from disk changes or concurrent window edits are streamed through Server-Sent Events (`eventsUrl()`), triggering `refreshAll()` query invalidations.

For implementation specifics, see [API Client & Data Fetching](6.2-API-Client-and-Data-Fetching).

*Sources: [apps/web/src/App.tsx:1-65](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L65), [apps/web/src/lib/store.ts:81-91](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts#L81-L91)*.

---

## 6.3 Academic Pages & Dialogs

Classpad’s core academic views include the `DashboardPage`, `ClassesPage`, `AssignmentsPage`, `PlannerPage`, and `JournalPage`. Interactive planners offer multi-view scheduling (such as week and month timelines in `PlannerViews.tsx`), while modal dialogs handle resource creation and editing for assignments, tasks, and semesters.

For implementation specifics, see [Academic Pages & Dialogs](6.3-Academic-Pages-and-Dialogs).

*Sources: [apps/web/src/App.tsx:14-24](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L14-L24), [apps/web/src/components/PlannerViews.tsx:1-44](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/PlannerViews.tsx#L1-L44)*.

---

## 6.4 Grades, GPA & Grading Setup UI

Grading features are consolidated into the `GradesPage` and `GpaPage` (which is lazy-loaded). The UI provides multiple workspace tabs for evaluating current scores, what-if scenarios, needed-score solvers, and grade projections. Grading schemes and category weights are configured via dedicated interactive dialogs.

For implementation specifics, see [Grades, GPA & Grading Setup UI](6.4-Grades-GPA-and-Grading-Setup-UI).

*Sources: [apps/web/src/App.tsx:20-28](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L20-L28), [apps/web/src/pages/Settings.tsx:18-21](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Settings.tsx#L18-L21)*.

---

## 6.5 Study, Flashcards & Settings

Support utilities encompass the `StudyPage` (featuring a Pomodoro timer and session tracking), spaced-repetition flashcard views, attachment managers, and the `SettingsPage`. The settings interface handles theme selection (`system`, `light`, `dark`), UI density, custom accent colors (`ACCENTS`), grade hiding for secure screen-sharing, notification permissions, and privacy lock configurations.

```mermaid
title "Settings State Management and UI Integration"
graph TD
  SP["SettingsPage in apps/web/src/pages/Settings.tsx:11"] --> UseUi["useUi Store in apps/web/src/lib/store.ts:61"]
  UseUi --> Theme["Theme Setting in apps/web/src/pages/Settings.tsx:33"]
  UseUi --> Density["Density Setting in apps/web/src/pages/Settings.tsx:48"]
  UseUi --> Accent["Accent Color in apps/web/src/pages/Settings.tsx:67"]
  UseUi --> HideGrades["Hide Grades Toggle in apps/web/src/pages/Settings.tsx:83"]
  UseUi --> AppAppearance["applyAppearance in apps/web/src/lib/store.ts:113"]
```
*Sources: [apps/web/src/pages/Settings.tsx:1-190](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Settings.tsx#L1-L190), [apps/web/src/lib/store.ts:61-122](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts#L61-L122)*.

For implementation specifics, see [Study, Flashcards & Settings](6.5-Study-Flashcards-and-Settings).
