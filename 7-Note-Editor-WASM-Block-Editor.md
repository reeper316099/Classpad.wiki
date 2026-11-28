# Note Editor (WASM Block Editor)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/blockeditor/BlockEditor.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx)
- [apps/web/src/blockeditor/core.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/core.ts)
- [apps/web/src/components/Menu.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/Menu.tsx)
- [apps/web/src/pages/Notes.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx)
- [e2e/editor.spec.ts](https://github.com/reeper316099/Classpad/blob/main/e2e/editor.spec.ts)
- [e2e/harness.ts](https://github.com/reeper316099/Classpad/blob/main/e2e/harness.ts)
- [scripts/build-editor-wasm.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/build-editor-wasm.mjs)

</details>



The Note Editor subsystem in Classpad provides a block-based writing experience modeled on AppFlowy Editor [apps/web/src/blockeditor/BlockEditor.tsx:1-6](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L1-L6). The core document model, selection management, undo history, editing rules, and markdown serialization execute inside a Go core compiled to WebAssembly via [cmd/editorwasm](https://github.com/reeper316099/Classpad/blob/main/cmd/editorwasm) [apps/web/src/blockeditor/core.ts:1-4](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/core.ts#L1-L4), while the React front-end (`BlockEditor.tsx`) handles DOM rendering, user input translation, slash menus, and block handles.

This parent page outlines the high-level architecture of the WASM block editor. For deep technical implementation details, refer to the following child pages:
- [Editor Core (Go/WASM)](7.1-Editor-Core-Go-WASM) — Covers the [internal/editor](https://github.com/reeper316099/Classpad/blob/main/internal/editor) core/doc/markdown packages, block document models, commands, transactions, markdown serialization, the [cmd/editorwasm](https://github.com/reeper316099/Classpad/blob/main/cmd/editorwasm) bridge, and [scripts/build-editor-wasm.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/build-editor-wasm.mjs).
- [BlockEditor UI, Slash Menu & Block Handles](7.2-BlockEditor-UI-Slash-Menu-and-Block-Handles) — Covers `blockeditor/BlockEditor.tsx` rendering and DOM reconciliation, the `core.ts` WASM bridge, imperative handles, slash menus, block drag handles, cloze insertion, and floating menus (`Menu.tsx`).
- [Notes Page, Markdown Rendering & Wiki Links](7.3-Notes-Page-Markdown-Rendering-and-Wiki-Links) — Covers `Notes.tsx` tree sidebar, autosave, conflict banners, focus mode, backlinks, `Markdown.tsx` rendering, the `remarkToggles` plugin, and note templates.

---

## Editor Architecture Overview

The block editor bridges browser interactions with a deterministic Go-based document model compiled to WebAssembly. When a note is opened, `EditorCore.open` initializes the WebAssembly bridge [apps/web/src/blockeditor/core.ts:137-147](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/core.ts#L137-L147). Edits trigger commands sent to the WASM module, which returns view states and serialized Markdown updates [apps/web/src/blockeditor/BlockEditor.tsx:106-160](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L106-L160).

```mermaid
graph TD
    A["NotesPage Notes.tsx"] -->|Note Value & ID| B["BlockEditor BlockEditor.tsx"]
    B -->|Command Payload| C["EditorCore core.ts"]
    C -->|WASM Bridge Calls| D["editor.wasm cmd/editorwasm"]
    B -->|Floating Actions| E["FloatingMenu Menu.tsx"]

    sub1["Natural Language Space: Block Document Editing"]
    sub2["Code Entity Space: BlockEditor and EditorCore"]

    style sub1 fill:none,stroke:none
    style sub2 fill:none,stroke:none
```
*Figure 1: High-level data flow and component relationships in the WASM Block Editor subsystem.*

**Sources:**
- [apps/web/src/blockeditor/BlockEditor.tsx:1-45](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L1-L45)
- [apps/web/src/blockeditor/core.ts:1-162](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/core.ts#L1-L162)

---

## 7.1 Editor Core (Go/WASM)

The foundational editing logic resides entirely in Go within [internal/editor](https://github.com/reeper316099/Classpad/blob/main/internal/editor), keeping document state independent of the browser DOM. 
- **Document Model & Commands**: Manages nested blocks, cursor positioning, and structural manipulations ([internal/editor/core](https://github.com/reeper316099/Classpad/blob/main/internal/editor/core)).
- **Markdown Serialization**: Converts back and forth between the block tree structure and plain Markdown files stored on disk.
- **WASM Build Pipeline**: Compiled via [scripts/build-editor-wasm.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/build-editor-wasm.mjs) using [cmd/editorwasm](https://github.com/reeper316099/Classpad/blob/main/cmd/editorwasm) to produce `editor.wasm` alongside Go's `wasm_exec.js` loader [scripts/build-editor-wasm.mjs:1-49](https://github.com/reeper316099/Classpad/blob/main/scripts/build-editor-wasm.mjs#L1-L49).

For full implementation details, see [Editor Core (Go/WASM)](7.1-Editor-Core-Go-WASM).

**Sources:**
- [scripts/build-editor-wasm.mjs:1-49](https://github.com/reeper316099/Classpad/blob/main/scripts/build-editor-wasm.mjs#L1-L49)

---

## 7.2 BlockEditor UI, Slash Menu & Block Handles

The React presentation layer (`BlockEditor.tsx`) maps the Go core's view state to the DOM:
- **DOM Reconciliation**: Listens to user typing, dispatches structured JSON commands to `EditorCore`, and mirrors caret locations [apps/web/src/blockeditor/BlockEditor.tsx:106-174](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L106-L174).
- **Slash Menu & Block Handles**: Provides Notion-style `/` command palettes for inserting blocks, formatting headers, lists, callouts, and dragging blocks via handles [apps/web/src/blockeditor/BlockEditor.tsx:59-67](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L59-L67).
- **Floating Menus**: Uses `FloatingMenu` (`Menu.tsx`) to manage keyboard navigation, submenus, and context actions [apps/web/src/components/Menu.tsx:33-123](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/Menu.tsx#L33-L123).

For full implementation details, see [BlockEditor UI, Slash Menu & Block Handles](7.2-BlockEditor-UI-Slash-Menu-and-Block-Handles).

```mermaid
graph TD
    UI["BlockEditor.tsx"] -->|Dispatches Command| CR["core.ts EditorCore"]
    UI -->|Renders UI Controls| SM["Slash Menu & Handles"]
    UI -->|Pops Context Menus| FM["Menu.tsx FloatingMenu"]

    sub3["Natural Language Space: User Input & Formatting"]
    sub4["Code Entity Space: BlockEditor, core.ts, Menu.tsx"]

    style sub3 fill:none,stroke:none
    style sub4 fill:none,stroke:none
```
*Figure 2: UI orchestration within the BlockEditor component.*

**Sources:**
- [apps/web/src/blockeditor/BlockEditor.tsx:1-105](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L1-L105)
- [apps/web/src/components/Menu.tsx:1-123](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/Menu.tsx#L1-L123)

---

## 7.3 Notes Page, Markdown Rendering & Wiki Links

The Notes page (`Notes.tsx`) embeds the block editor within a broader file-management and study environment:
- **Tree Sidebar & Search**: Organizes notes by class associations, tags, and debounced full-text search hits [apps/web/src/pages/Notes.tsx:93-145](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx#L93-L145).
- **Markdown & Wiki Links**: `Markdown.tsx` renders static previews, handles heading slugification, resolves `[[Wiki Links]]`, and processes collapsible sections via `remarkToggles`.
- **Focus Mode & Autosave**: Manages distraction-free writing toggles and background synchronization.

For full implementation details, see [Notes Page, Markdown Rendering & Wiki Links](7.3-Notes-Page-Markdown-Rendering-and-Wiki-Links).

**Sources:**
- [apps/web/src/pages/Notes.tsx:1-90](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx#L1-L90)

---
