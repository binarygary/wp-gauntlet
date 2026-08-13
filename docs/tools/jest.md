# Jest

## Roles filled

- JavaScript unit behavior.
- Component behavior in a simulated DOM when appropriate.
- JavaScript coverage evidence.

## Recommended use

- Test reducers, selectors, transformations, validation, and component behavior that does not require a real browser.
- Use the same transforms and module resolution as the production build.
- Keep snapshots small and semantic; avoid large snapshots that reviewers approve without understanding.
- Do not use a simulated DOM to claim browser or accessibility compatibility.

## Does not replace

Playwright for browser acceptance, rendering, navigation, focus, and WordPress end-to-end behavior.

## Reference

- [Jest documentation](https://jestjs.io/docs/getting-started)
