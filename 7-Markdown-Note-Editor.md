# Markdown Note Editor

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/MarkdownEditor.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/MarkdownEditor.tsx)
- [apps/web/src/pages/Notes.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx)
- [docs/EDITOR.md](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md)

</details>



The Markdown Note Editor subsystem in Classpad provides a seamless, live-preview writing experience built on top of CodeMirror 6 (`@codemirror/state`, `@codemirror/view`). Notes are stored as standard, local-first plain Markdown files on disk, ensuring compatibility and data ownership while delivering a modern, rich-text block editing workflow without separate edit/preview panes [docs/EDITOR.md:3-5](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md#L3-L5).

This parent page outlines the core architecture of the editor subsystem. For deep technical implementation details, refer to the following child pages:
- **Editor Core: Model, Live Decorations & Keymaps** [Editor Core: Model, Live Decorations & Keymaps](7.1-Editor-Core-Model-Live-Decorations-and-Keymaps) — Covers `apps/web/src/editor/model.ts` block operations, `live.ts` view decorations, `keys.ts` shortcuts, `widgets.ts`, `handle.ts` drag handles, and `editor.css`.
- **Slash Menu, Block Menus & Formatting** [Slash Menu, Block Menus & Formatting](7.2-Slash-Menu-Block-Menus-and-Formatting) — Covers `slash.ts` command palettes, `blocks.ts` string transformations, `EditorMenus.tsx` floating format bars, and source-mode toggling.
- **Markdown Rendering, Toggles & Notes Page** [Markdown Rendering, Toggles & Notes Page](7.3-Markdown-Rendering-Toggles-and-Notes-Page) — Covers `Markdown.tsx` renderer, the `remarkToggles` plugin, `Notes.tsx` layout tree, wiki links, backlinks, and note management dialogs.

---

## Editor Subsystem Architecture Overview

The editor is instantiated via the `MarkdownEditor` component (`[apps/web/src/components/MarkdownEditor.tsx:80-92](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/MarkdownEditor.tsx#L80-L92)`), exposing an imperative handle interface (`EditorHandle`) for wrapping text, inserting snippets, handling flashcard cloze deletions (`{{c1::...}}`), and navigating via outline slugs or line numbers (`[apps/web/src/components/MarkdownEditor.tsx:19-31]`).

```mermaid
graph TD
    A["NotesPage" -->|Note Data| B["MarkdownEditor"]]
    B -->|State & View| C["CodeMirror EditorState"]
    C --> D["live.ts Decorations"]
    C --> E["model.ts Block Operations"]
    C --> F["keys.ts Keybindings"]
    B --> G["EditorMenus.tsx BubbleBar"]
    B --> H["slash.ts Command Palette"]

    sub5["Natural Language Space"]
    sub6["Code Entity Space"]

    style sub5 fill:none,stroke:none
    style sub6 fill:none,stroke:none
```
*Figure 1: High-level architecture of the Markdown Note Editor subsystem.*

**Sources:**
- `[apps/web/src/components/MarkdownEditor.tsx:1-180](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/MarkdownEditor.tsx#L1-L180)`
- `[docs/EDITOR.md:1-64](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md#L1-L64)`

---

## 7.1 Editor Core: Model, Live Decorations & Keymaps

The core editing engine relies on CodeMirror extensions to hide raw markdown syntax tokens (`#`, `**`, `[]`) unless the caret is actively positioned on that line. 

- **Block Model (`apps/web/src/editor/model.ts`)**: Implements document structural navigation, block identification, and atomic block actions (moving blocks up/down, duplicating, deleting, and turning blocks into alternative types) directly on the CodeMirror state without requiring a browser DOM.
- **Live Decorations (`apps/web/src/editor/live.ts`)**: Handles active-line syntax hiding and rich widget replacements for tables, KaTeX math blocks, and images.
- **Keymaps & Widgets (`apps/web/src/editor/keys.ts`, `widgets.ts`)**: Maps keyboard shortcuts (e.g., `Ctrl/Cmd+B` for bold, `Ctrl/Cmd+Enter` for toggling checkboxes) and renders interactive widgets inline.
- **Drag Handles (`apps/web/src/editor/handle.ts`)**: Provides gutter/hover grab handles (`⋮⋮`) for drag-and-drop block reordering.

For full implementation details, see [Editor Core: Model, Live Decorations & Keymaps](7.1-Editor-Core-Model-Live-Decorations-and-Keymaps).

**Sources:**
- `[docs/EDITOR.md:58-63](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md#L58-L63)`

---

## 7.2 Slash Menu, Block Menus & Formatting

Users can structure documents quickly using keyboard triggers and floating toolbars:
- **Slash Commands (`apps/web/src/editor/slash.ts`)**: Pressing `/` opens a filterable command palette to insert headings, lists, callouts, toggles, code blocks, or attachments.
- **Block Transformations (`apps/web/src/editor/blocks.ts`)**: Contains pure-string conversion utilities for parsing and transforming markdown line structures.
- **Menus & Bubble Bar (`apps/web/src/components/EditorMenus.tsx`)**: Renders a floating selection toolbar (`BubbleBar`) for inline formatting (bold, italic, strikethrough, link, math) and block-level configuration options.
- **Source Mode**: Allows users to bypass live decorations entirely and edit the raw markdown source text [docs/EDITOR.md:11-13](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md#L11-L13).

For full implementation details, see [Slash Menu, Block Menus & Formatting](7.2-Slash-Menu-Block-Menus-and-Formatting).

**Sources:**
- `[apps/web/src/components/MarkdownEditor.tsx:10-14](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/MarkdownEditor.tsx#L10-L14)`
- `[docs/EDITOR.md:15-32](https://github.com/reeper316099/Classpad/blob/main/docs/EDITOR.md#L15-L32)`

---

## 7.3 Markdown Rendering, Toggles & Notes Page

The Notes page (`apps/web/src/pages/Notes.tsx`) orchestrates note trees, class associations, tag filters, search hits, and side-by-side or full-screen note editing:
- **Markdown Renderer (`apps/web/src/components/Markdown.tsx`)**: Renders static markdown views using remark/rehype pipelines, slugifies headings for outline navigation, and resolves wiki links (`[[Note Name]]`).
- **Toggle Plugin (`remarkToggles`)**: A custom remark plugin that parses `<details>` and `<summary>` tags into collapsible block toggles.
- **Notes Navigation Tree**: Groups notes by associated classes, semesters, and custom tags with debounced full-text search indexing (`[apps/web/src/pages/Notes.tsx:82-141](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx#L82-L141)`).

For full implementation details, see [Markdown Rendering, Toggles & Notes Page](7.3-Markdown-Rendering-Toggles-and-Notes-Page).

```mermaid
graph TD
    NLP["NotesPage Notes.tsx"] -->|Selects Note| NMD["MarkdownEditor MarkdownEditor.tsx"]
    NLP -->|Renders Static| RMD["Markdown Renderer Markdown.tsx"]
    RMD -->|Applies Plugin| TOG["remarkToggles Details Plugin"]
    NMD -->|Dispatches Action| MOD["model.ts Block Model"]

    sub7["Natural Language Space: Notes Workspace"]
    sub8["Code Entity Space: NotesPage & MarkdownEditor"]

    style sub7 fill:none,stroke:none
    style sub8 fill:none,stroke:none
```
*Figure 2: Data flow and component relationship between the Notes page workspace and the editor subsystem.*

**Sources:**
- `[apps/web/src/pages/Notes.tsx:1-187](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Notes.tsx#L1-L187)`
- `[apps/web/src/components/MarkdownEditor.tsx:1-180](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/MarkdownEditor.tsx#L1-L180)`
