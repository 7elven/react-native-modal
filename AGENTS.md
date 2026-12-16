# Repository guidance

## Keep intact

This is a fork of React Native Modal with a local change to swipe directions in `src/index.js`. Preserve other upstream modal props and callback behavior unless the task explicitly changes them.

## Verify changes

For gesture changes, verify in a local React Native example that each enabled direction dismisses the modal and a disabled direction does not. Check the dismissal callback is emitted once. Report platform coverage separately; a web preview is not native gesture evidence.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
