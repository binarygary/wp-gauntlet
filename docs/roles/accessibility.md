# Accessibility

## Risk

A change introduces barriers such as unlabeled controls, invalid semantics, insufficient contrast, duplicate identifiers, or keyboard-inaccessible interaction.

## Why this inspection exists

Accessibility requirements cross markup, styling, and interaction. Automated analysis can cheaply detect a meaningful subset of violations on every change and prevent known failures from recurring.

## Passing evidence

- automated scans run on representative page states, including opened dialogs and validation errors;
- serious and critical violations fail the gate;
- keyboard-focused acceptance flows cover critical interaction;
- exceptions identify the rule, affected surface, owner, and remediation plan.

## Starting policy

Fail new serious or critical automated violations. Add manual keyboard and screen-reader checks to release criteria for critical workflows.

## False confidence

Automated scanners detect only part of accessibility conformance. A zero-violation report is not a WCAG compliance claim.
