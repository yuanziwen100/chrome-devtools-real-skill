# Real Chrome Workflow

Use this reference when `chrome-devtools-real` is the primary browser transport.

## Preconditions

- Prefer a Chrome session that the user already opened.
- Reuse the user's existing profile state instead of rebuilding login state manually.
- Confirm the task is safe to perform in the user's real browser.

## Operating Checklist

1. List pages and identify the correct tab by URL or title.
2. Select the page that should be active for the next action.
3. Snapshot the page before doing anything destructive or stateful.
4. Execute the smallest reliable browser action block possible.
5. Snapshot again and compare the result to the expected end state.
6. For multi-tab work, verify the final focused tab explicitly.

## Typical Good Fits

- Work inside GitHub, Google Workspace, or another app where the user is already logged in.
- Use a browser extension that only exists in the user's normal profile.
- Continue work from tabs the user already opened manually.
- Verify content in a real session without reproducing all login and setup state.

## Typical Bad Fits

- Disposable exploratory browsing where a clean session is preferable.
- Sensitive flows the user has not approved.
- Tasks that depend on reproducible automation rather than the user's current browser state.

## Reporting Pattern

- State which page or tab was selected.
- State what was verified before acting.
- State what changed after the action.
- If anything remains uncertain, say exactly what was not verified.
