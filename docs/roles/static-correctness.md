# Static correctness

## Risk

Code contains invalid calls, impossible types, undefined symbols, unsafe null handling, or inconsistent contracts that tests do not happen to execute.

## Why this inspection exists

Tests sample behavior. Static analysis reasons across every analyzed path and can reject whole classes of mistakes without arranging runtime fixtures. WordPress’s dynamic APIs require framework-aware stubs and extensions; generic PHP analysis alone will produce both gaps and noise.

## Passing evidence

- zero unbaselined findings at the configured rule level;
- WordPress core, plugin, theme, and WP-CLI symbols are modeled where applicable;
- ignored findings are precise and carry a reason;
- the baseline does not grow on ordinary changes.

## Starting policy

Adopt at the strictest level the current code can meet without broad suppressions. Freeze the baseline and require changed code to introduce no new findings. Raise strictness deliberately.

## False confidence

Static analysis cannot prove that a hook fires at the correct moment, a query returns the intended records, or a user can complete a workflow.
