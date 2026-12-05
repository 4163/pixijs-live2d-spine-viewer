# Guidelines

Coding standards, architecture rules, and agent workflow.

## Code guidelines
- **Self-documenting code.** Write code that reads clearly on its own. Use descriptive names and flat control flow (early returns over multi-layer nesting). Keep comments minimal and concise. Reserve them for *why*, non-obvious constraints, and maintained module invariants. A short local heading is fine when a file needs to explain an ownership, lifecycle, or persistence rule. Do not add commentary that merely narrates the code.
- **Measure twice, cut once.** Read the surrounding code, verify assumptions, and trace downstream impact before editing so changes land cleanly on the first pass. Prefer small, deliberate changes over broad refactors.
- **Reuse existing helpers.** Before writing new logic, search the codebase for an existing helper that already does the job. Prefer intuitive shared helpers over inlining repeated lines of code for identical operations. If a change duplicates logic across callsites, extract it into a shared helper instead.
- **Work in logical slices.** Prioritize small, precise code changes rather than big blocks to prevent tooling and scope failures, especially during large refactors. Be surgical!
- **YAGNI.** Do not add abstractions, features, or complexity without a clear need.

### Performance first
Avoid dynamic evaluations and allocations in hot paths. Cache aggressively. The items below are illustrative examples, not an exhaustive list. Apply what fits the task and carry the same discipline to other hot paths.

1. **Hot path optimization.** Keep `pointermove`, stage drag, and pan/zoom handlers cheap. Never parse configs, read bounding boxes, or allocate objects inside event listeners.
2. **Single persistent WebGL application.** A single `PIXI.Application` (`window.__sharedApp`) lives for the tab lifetime. Never destroy or re-instantiate the WebGL context across mode switches. Only clean up stage children (`destroyLive2D()`, `destroyChibi()`).
3. **Synchronous canvas resize.** Never use PixiJS built-in `resizeTo`, which reallocates the framebuffer and flashes a blank frame. Use `ResizeObserver` calling `renderer.resize(w, h)` and `app.ticker.update()` synchronously in the same frame.
4. **Async cancellation tokens.** Increment and check `window.__loadToken` during async model loading so rapid clicks across models or modes abort inflight loads and prevent zombie models on stage.
5. **In-memory asset caching.** Cache fetched binary skeletons (`.skel`), atlas text, and Live2D model assets in `window.__MODEL_CACHE` to avoid re-fetching files when switching between previously loaded models.
6. **Zero allocations in animation and export loops.** Pre-allocate buffers and typed arrays outside `requestAnimationFrame` callbacks and `exporter.js` frame capture loops. Never allocate closures or objects inside render ticks.
7. **IIFE isolation.** Wrap page and renderer logic in an IIFE to keep module state private and avoid polluting `window` outside explicit global hooks.
8. **Minimal DOM writes.** Update toolbar, spinner, and status readouts through `window.__viewerCallbacks` using `textContent` and `classList`. Never set inline visual styles from canvas controllers.

## Agent behavior
- Read every rule and referenced skill(s) before proceeding with the session, then confirm adherence.
- Apply `.agents/skills/unslop/SKILL.md` to all writing: docs, prompts, comments, and user-facing copy.
- For documentation edits, write current state only: no change history, migration logs, or "we now..." commentary. Replace stale lines instead of appending clarifications. Trim, split, merge, or reshape sections when text grows dense.
- For changes touching shared code, configs, or interfaces, read `.agents/skills/blast-radius/SKILL.md` to trace downstream consumers and prove safety with code.

### Guardrails
- **No automated git commits.** Never execute git commit commands or automate commits unless explicitly instructed. The user handles all commits manually or through the commit pipeline.
- **Downstream safety.** When modifying shared code, schemas, configs, or interfaces, trace downstream callers and verify they still work with real checks (typechecks, targeted tests, or runtime runs) rather than speculation.
- **Keep modules decoupled.** Structure code around clean boundaries and extract a focused module when a file outgrows one responsibility rather than letting monoliths accumulate. Avoid unrelated file moves or renames outside the task scope.
- **Preserve behavioral contracts.** Refactors must not alter existing UX or functional behavior, return types, or persisted schemas without a clear UX or performance win. When a contract must change, update all callers and stored-data handling together.
- **Targeted testing.** Run only tests and fast type or syntax checks covering the changed surface during iteration, not the full suite. If no test covers the change, skip unrelated suites. Reserve full suite runs for final verification.
- **No new test harnesses during implementation.** Do not create new test suites or harnesses while implementation is in progress. Runtime tests carry higher value because harnesses written against incomplete code are fragile and waste time. Edit existing tests only when a change breaks them. Running existing test suites, typechecks, or ad-hoc runtime checks to debug active work is allowed.
- **No premature finalization.** Never declare work done, implemented, or complete until the user explicitly says so. Do not write completion summaries or treat a slice as finished on your own.

## Architecture rules

Order for UI work is structure, then presentation, then behavior.

### Shared
- **One owner per concern.** Each surface or responsibility has exactly one writer (e.g., a status readout, spinner visibility, model stage lifecycle, camera transform, asset interception).
- **Pure modules first.** Canvas renderers, loaders, and math utilities have zero DOM or UI imports. UI modules import them; never the reverse.
- **Communicate across files via state callbacks, not reach-in.** Module A updates shared state (or emits state callbacks). Module B paints what it owns. A module may mutate its own stage objects or view-local state (drag, hover, pan) without reaching into the DOM.

### HTML-first rendering
- Prefer static markup or HTML `<template>` placeholders over `createElement` / `innerHTML` for stable chrome (menus, rows, badges, probes, placeholders).
- Toggle visibility and state with CSS classes or tokens. Do not remove and re-insert nodes to hide them.
- Recycle existing nodes on update rather than wiping and rebuilding containers when slots or a pool exist.

### CSS source of truth
- Design tokens are CSS custom properties defined on `:root`. Components consume them rather than hardcoding repeated magic values.
- **CSS is the visual source of truth.** JS must not set intrinsic visual values (`width`, `height`, `display`, `cursor`, `opacity`, `color`, `image-rendering`, etc.) via inline `style` or presentational HTML attributes. Allowed JS writes are CSS custom properties on `:root` or a host node, viewport/virtualization `transform` matrices, and `classList`/`data-*` state.
- Scope state classes and custom properties to the narrowest tier: `html`/`body` for page-wide modes (direct rules only, never `body.foo *`), a component host for coordinated child state, or the leaf element.
