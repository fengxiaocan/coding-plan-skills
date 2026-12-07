repo-cleanup-refactor
Clean up redundant tests and docs, deduplicate LLM-generated logic, strip excessive internal defensive code, and safely refactor repositories (including Godot projects) using a git snapshot, read-only audit checklist, user confirmation, and batched module changes. Use when asked to clean up a repository, reduce code complexity, remove redundant tests or defensive checks, deduplicate code, or refactor a codebase or Godot project safely.

Instructions
repo-cleanup-refactor
Safely slim down repositories and reduce code complexity through a git snapshot, a read-only audit checklist, explicit confirmation, and batched module-by-module refactoring.

When to Use
Use this skill when the user asks to:

Clean up a repository, remove dead/redundant tests, or trim verbose docs and boilerplate disclaimers.
Deduplicate similar functions or logic repeatedly generated across modules.
Remove unnecessary internal defensive checks while preserving external boundary validation.
Refactor codebases or Godot projects without breaking scene references, signals, or exported bindings.
Steps
1. Create a Git Snapshot First
Commit all current changes in the repository as a safety snapshot before making any cleanup or refactoring edits. A clean baseline commit makes it trivial to inspect diffs or roll back any batch.

Stage and commit existing changes with a clear snapshot message before starting analysis or edits.
Note that if file or shell execution is outside your environment, provide the exact git add -A && git commit -m "chore: snapshot before repo cleanup" command for the user to run first.
2. Run Read-Only Analysis (Step 1)
Scan the entire repository without modifying any files yet. Output a Cleanup and Refactoring Checklist containing:

Files proposed for deletion (redundant test files, low-value tests, filler documentation, boilerplate disclaimers).
Duplicate or near-duplicate logic proposed for consolidation and refactoring.
Redundant internal defensive code proposed for removal.
Stop and wait for explicit user confirmation before editing or deleting any files.

3. Execute in Batches by Module (Step 2)
Once the user confirms the checklist, refactor one module at a time in batches.

Summarize the exact changes made after completing each module.
Avoid writing backward-compatibility wrappers or shims. If a change could break existing behavior or compatibility, stop and ask the user directly instead of guessing.
4. Apply Defensive Coding Boundaries
Keep error handling aligned with trust boundaries so bugs surface early in internal code while external inputs fail safely:

Internal module code (strictly minimal): Do not add redundant null checks, type checks, method-existence checks, fallbacks, unnecessary .get() defaults, or speculative type casts inside internal calls. Silent fallbacks hide bugs; use assert() for debug invariants instead.
External boundaries (keep validation): Keep necessary validation and error handling at file I/O, user config loading, external resource parsing, and system or display API boundaries so external faults do not crash the application.
5. Follow Godot Safety Constraints
When working in a Godot project, protect scene and resource wiring before any rename or deletion:

Search across .tscn, .tres, and script files for string references, signal connections, @export fields, call(), and call_deferred() before deleting or renaming any function, variable, or script path.
Never put expressions with side effects inside assert(), because release exports strip assert() statements.
Gotchas
Never edit or delete files during the read-only analysis phase before the user approves the checklist.
Do not add silent .get() or fallback branches to "play it safe" in internal functions; let broken internal contracts fail loudly during development or hit assert().
Always check .tscn and .tres references before moving or renaming GDScript or C# symbols, even if no script references appear.
