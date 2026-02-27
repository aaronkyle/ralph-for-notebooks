# PRD: Post-conversion cleanup for Observable Framework

## Inputs
- Notebook URL: <manual>
- Converted page path: /home/aaron/framework/ralph-framework-convert/raph notebook/src/pages/converted/monthly-rainfall.md

## Completion criteria
- Page builds and runs without runtime errors
- No remaining Observable-notebook-only constructs that break Framework semantics
- Imports are Framework-friendly (ESM / npm / local modules)
- Rendering uses Framework patterns (`display`, `view`, inline expressions) appropriately

## Checklist (run iteratively; check off as you fix)
### A) Syntax & declarations
- [ ] Convert named expression cells into `const <name> = ...;` where appropriate. (The convert docs explicitly show this pattern.)
- [ ] Ensure top-level declarations are explicit; no implicit "cell values" assumed to render.

### B) Display semantics (Framework doesn't auto-display variables)
- [ ] Where the notebook relied on "showing a variable by naming it", replace with `display(value)` or inline `${value}`.
- [ ] Convert named block cells (with `{ ... return ... }`) into standard JS: hoist declarations + `display(...)` as needed.

### C) Inputs: `viewof` -> `view(...)`
- [ ] Replace `viewof x = Inputs.*(...)` with `const x = view(Inputs.*(...))` when you want a reactive value.
- [ ] If you need both the DOM node and value, keep the input element separately and use `.value` explicitly.

### D) Mutables / Mutable
- [ ] Replace `mutable` patterns with Framework-friendly UI reducer patterns (e.g., Inputs.button reduce) or explicit state driven by events.
- [ ] Eliminate `Mutable`/`mutable` usage unless you're intentionally recreating it with a supported pattern. (Convert docs discuss mutables as a key difference.)

### E) Imports and `require(...)`
- [ ] Replace notebook `require("pkg@ver")` with ESM imports (npm or local modules). Convert docs explicitly discourage `require`.
- [ ] Remove remote URL imports; vendor locally or use npm.

### F) FileAttachment
- [ ] Ensure `FileAttachment(...)` paths resolve in Framework (local file exists under appropriate directory). Framework supports FileAttachment, but pathing differs from notebook attachments.

### G) Markdown rendering from strings (markdown-it "unsafe" case)
- [x] If the notebook builds markdown strings and expects them to render, choose one:
  - Prefer safe composition using Framework/Observable HTML/MD template utilities where possible.
  - If you must render arbitrary HTML, do it explicitly with `innerHTML` (unsafe) and isolate it. (Community guidance notes innerHTML is the "unsafe way".)
- [ ] If adding markdown-it, restrict it to a dedicated helper module and render into a container element (avoid sprinkling unsafe rendering everywhere).

### H) Build validation
- [ ] `npm run build` passes (or your project's equivalent)
- [ ] No console errors on page load

## Notes
Keep each Ralph iteration small:
- One checklist item (or one cohesive refactor)
- Update progress.txt
- Commit
