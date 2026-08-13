# Visual regression

## Risk

Markup or styles render differently even though functional assertions still pass: content shifts, elements disappear, responsive layouts break, or themes alter component presentation unexpectedly.

## Why this inspection exists

The DOM can remain semantically correct while the interface becomes unusable. Visual comparison detects rendered differences that are costly to encode as individual assertions.

## Passing evidence

- deterministic screenshots at declared routes, states, viewports, and themes;
- diffs and expected/actual images retained on failure;
- animations, clocks, random content, fonts, and external assets stabilized;
- baseline changes are reviewed as product changes rather than accepted automatically.

## Starting policy

Gate high-value components and page states. Use a small pixel threshold only for understood rendering noise. Require an explicit baseline update for intended changes.

## False confidence

A screenshot can match while interaction, semantics, keyboard navigation, or hidden state is broken. Visual regression complements acceptance and accessibility checks.
