# Theme profile

## What the repository owns

A theme owns presentation across WordPress content states, templates, responsive layouts, assets, accessibility, and frequently editor behavior. Visual and browser evidence are therefore core rather than optional.

## Core policy

- reproducible environment with deterministic fixtures;
- PHP, JavaScript, CSS, and template conventions;
- static analysis for theme PHP;
- conditional unit tests when the theme owns reusable transformations or JavaScript logic;
- WordPress integration for registration, theme support, queries, blocks, and template behavior;
- complexity and size budgets;
- acceptance flows for navigation, search, forms, and owned interactions;
- visual regression across representative templates and viewports;
- automated accessibility scans plus keyboard release checks;
- asset-size and browser performance budgets;
- PHP, WordPress, and browser compatibility edges.

## Required fixture states

Include representative content rather than screenshots of one ideal page:

- empty and populated archives;
- long titles and long-form content;
- missing and oversized media;
- menus at boundary depths;
- comments and forms where supported;
- logged-out and relevant logged-in states;
- common block combinations;
- error, search, and not-found templates;
- small, medium, and wide viewports.

## Visual policy

Treat baseline changes as design changes. A bulk “update all screenshots” action must not bypass inspection of what changed and why.
