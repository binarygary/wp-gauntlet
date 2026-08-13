# Compatibility

## Risk

The component passes on the developer’s preferred stack but fails on a supported PHP version, WordPress release, multisite configuration, browser, parent theme, or neighboring plugin.

## Why this inspection exists

Distributed WordPress code runs in environments the author does not control. Private `wp-content` applications still accumulate compatibility assumptions across core, infrastructure, and extensions.

## Passing evidence

- a declared support matrix is machine-readable;
- syntax and dependency constraints match the lowest supported PHP version;
- representative tests run against minimum and current supported WordPress/PHP combinations;
- browser coverage reflects the product’s support statement;
- theme and plugin dependencies are explicit.

## Starting policy

Run the full suite on the primary stack and a risk-selected subset on matrix edges. Always test the lowest PHP version and the oldest supported WordPress line before release.

## False confidence

A huge Cartesian matrix can consume resources without adding information. Select combinations that exercise boundaries and known incompatibilities.
