# Walkthrough: fix a blank project list

> **Illustrative walkthrough.** This hand-written scenario shows the behavior Kaizen Dev asks for. It is not a recorded Claude Code or other agent session, and it reports no test results.

## The request

“Fix the project list showing a blank page when the API returns no projects.”

## 1. Look before writing

Before editing, inspect the repository instructions and working-tree changes. Trace the page route through its data-loading code to the list renderer. Confirm the API's empty-result shape, the project's existing empty-state pattern, and which tests cover the list.

Do not assume that a similarly named helper or a search result is the code path in use. If the intended empty state is not clear from the project, ask before inventing a new UI pattern.

## 2. Bound the behavior

For a successful response with no projects, show the project's established empty state. Preserve the loading, error, and non-empty list behavior.

## 3. Make one focused change

Change only the active path needed to render the empty state. Reuse the project's existing UI pattern. Do not add a new dependency, redesign other list states, or refactor unrelated components.

A focused test for the blank-page regression is useful because it protects visible behavior. A separate test that only calls an obvious one-line helper is not useful when the relevant caller behavior is already covered.

## 4. Verify the behavior

Find the project's documented test command. Run the focused test first and inspect its actual output. Run a directly relevant type check or other documented check when the change warrants it. Investigate failures instead of reporting them as passes.

## 5. Report only observed evidence

A real task report should name the files changed, show the exact checks that ran and their results, and list important checks that were not run with the reason. Do not fill in passing results from this illustrative walkthrough.

## What this avoids

The weak response assumes the framework and API shape, rewrites the page, adds a dependency and unrelated changes, adds tests only to raise coverage, then says “fixed” without running a check. The focused response follows the active path, protects the user-visible regression, and reports only what the run actually established.
