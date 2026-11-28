# Web Frontend (apps/web)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Classpad/blob/main/.gitignore)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx)
- [apps/web/src/components/LockGate.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/LockGate.tsx)
- [apps/web/src/components/Notifier.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/Notifier.tsx)
- [apps/web/src/components/SyncFolderCard.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/SyncFolderCard.tsx)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts)
- [apps/web/src/lib/prefs.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/prefs.ts)
- [apps/web/src/lib/store.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts)
- [apps/web/src/lib/usePomodoro.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/usePomodoro.ts)
- [apps/web/src/main.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/main.tsx)
- [cmd/classpad/bridge.js](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/bridge.js)
- [cmd/classpad/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go)
- [cmd/classpad/shell.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go)
- [cmd/classpad/web/README.txt](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/web/README.txt)
- [cmd/classpad/windowstate.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go)

</details>



This page provides an architectural overview of the [apps/web](https://github.com/reeper316099/Classpad/blob/main/apps/web) package, which houses the React 18 + Vite single-page application (SPA) rendering Classpad's offline-first student workspace. The frontend communicates with the local Go backend ([internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server)) via a robust API client ([apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts)), manages client state using Zustand stores ([apps/web/src/lib/store.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts)), utilizes client-side routing via React Router ([apps/web/src/App.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx)), and applies responsive design tokens and CSS variables.

For deep implementation details, refer to the following child pages:
- [App Shell, Routing & State](6.1-App-Shell-Routing-and-State)
- [API Client & Data Fetching](6.2-API-Client-and-Data-Fetching)
- [Academic Pages & Dialogs](6.3-Academic-Pages-and-Dialogs)
- [Grades, GPA & Grading Setup UI](6.4-Grades-GPA-and-Grading-Setup-UI)
- [Study, Flashcards & Settings](6.5-Study-Flashcards-and-Settings)

---

## Architecture & Application Bootstrap

The frontend entrypoint coordinates provider wrapping, global error management, offline synchronization listening, and route definitions. The root application structure is defined in [apps/web/src/App.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx), which wraps the view hierarchy in a `QueryClientProvider`, `LockGate`, and `HashRouter`.

```mermaid
---
title: Frontend Root Architecture and Routing
---
graph TD
  Root["App() in apps/web/src/App.tsx:75"] --> QCP["QueryClientProvider in apps/web/src/App.tsx:77"]
  QCP --> LG["LockGate in apps/web/src/components/LockGate.tsx:21"]
  LG --> LU["LiveUpdates EventSource in apps/web/src/App.tsx:49"]
  LG --> Router["HashRouter in apps/web/src/App.tsx:80"]
  Router --> Shell["Shell layout in apps/web/src/components/Shell.js:10"]
  Shell --> Dashboard["DashboardPage in apps/web/src/App.tsx:83"]
  Shell --> Classes["ClassesPage in apps/web/src/App.tsx:84"]
  Shell --> Grades["GradesPage in apps/web/src/App.tsx:87"]
  Shell --> Settings["SettingsPage in apps/web/src/App.tsx:97"]
```
*Sources: [apps/web/src/App.tsx:1-118](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L118), [apps/web/src/components/LockGate.tsx:21-56](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/LockGate.tsx#L21-L56)*

---

## 6.1 App Shell, Routing & State

The app shell coordinates top-level navigation, command palette actions, design tokens, and modular feature flags. Application settings—such as themes, density, color accents, and module toggles—are maintained globally through Zustand stores ([apps/web/src/lib/store.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts)). Appearance tokens are injected into the document root via CSS variables managed by `applyAppearance`.

For implementation specifics, see [App Shell, Routing & State](6.1-App-Shell-Routing-and-State).

*Sources: [apps/web/src/App.tsx:1-118](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L118), [apps/web/src/lib/store.ts:1-126](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts#L1-L126), [apps/web/src/main.tsx:1-27](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/main.tsx#L1-L27)*

---

## 6.2 API Client & Data Fetching

Data interaction relies on TanStack React Query paired with a robust fetch wrapper in [apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts). The `QueryClient` catches unhandled API failures (such as HTTP 423 locked states) and dispatches user notifications via the toast engine. Live updates from disk changes or concurrent window edits are streamed through Server-Sent Events (`eventsUrl()`) or native Wails app events, triggering `refreshAll()` query invalidations.

For implementation specifics, see [API Client & Data Fetching](6.2-API-Client-and-Data-Fetching).

*Sources: [apps/web/src/App.tsx:1-74](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L1-L74), [apps/web/src/lib/api.ts:1-131](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L1-L131)*

---

## 6.3 Academic Pages & Dialogs

Classpad’s core academic views include the `DashboardPage`, `ClassesPage`, `AssignmentsPage`, `PlannerPage`, and `JournalPage`. Interactive planners offer multi-view scheduling, while modal dialogs handle resource creation and editing for assignments, tasks, and semesters.

For implementation specifics, see [Academic Pages & Dialogs](6.3-Academic-Pages-and-Dialogs).

*Sources: [apps/web/src/App.tsx:14-24](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L14-L24), [apps/web/src/App.tsx:83-111](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L83-L111)*

---

## 6.4 Grades, GPA & Grading Setup UI

Grading features are consolidated into the `GradesPage` and `GpaPage` (which is lazy-loaded). The UI provides multiple workspace tabs for evaluating current scores, what-if scenarios, needed-score solvers, and grade projections. Grading schemes and category weights are configured via dedicated interactive dialogs.

For implementation specifics, see [Grades, GPA & Grading Setup UI](6.4-Grades-GPA-and-Grading-Setup-UI).

*Sources: [apps/web/src/App.tsx:20-28](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L20-L28), [apps/web/src/App.tsx:87-95](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L87-L95)*

---

## 6.5 Study, Flashcards & Settings

Support utilities encompass the `StudyPage` (featuring a Pomodoro timer and session tracking), spaced-repetition flashcard views, attachment managers, and the `SettingsPage`. The settings interface handles theme selection (`system`, `light`, `dark`), UI density, custom accent colors, grade hiding for secure screen-sharing, notification permissions, and privacy lock configurations handled by `LockGate`.

```mermaid
---
title: Settings State Management and UI Integration
---
graph TD
  SP["SettingsPage in apps/web/src/App.tsx:97"] --> UseUi["useUi Store in apps/web/src/lib/store.ts:62"]
  UseUi --> Theme["Theme Setting in apps/web/src/lib/store.ts:65"]
  UseUi --> Density["Density Setting in apps/web/src/lib/store.ts:67"]
  UseUi --> Accent["Accent Color in apps/web/src/lib/store.ts:66"]
  UseUi --> HideGrades["Hide Grades Toggle in apps/web/src/lib/store.ts:68"]
  UseUi --> AppAppearance["applyAppearance in apps/web/src/lib/store.ts:117"]
```
*Sources: [apps/web/src/App.tsx:75-118](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L75-L118), [apps/web/src/lib/store.ts:62-126](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/store.ts#L62-L126)*.

For implementation specifics, see [Study, Flashcards & Settings](6.5-Study-Flashcards-and-Settings).

---
