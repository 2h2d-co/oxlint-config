# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.11] - 2026-12-26

### Changed

- Require `oxlint-tsgolint` 7.1.2000, which is built on TypeScript 7.1, as a peer dependency. Oxlint
  and `@oxlint/plugins` stay at 1.98.0, and the loaded correctness-rule inventory is unchanged. In
  `oxlint-tsgolint` 7.1.2000, `no-floating-promises` also reports `void` expressions in concise arrow
  bodies, such as `() => void save()`, and promises behind parentheses or nested optional chains.
  `no-misused-promises` also checks assignments used as conditions and allows async callbacks for
  `Promise.prototype.finally`. Consumers must update their exact `oxlint-tsgolint` pin together with
  this package.

## [0.1.10] - 2026-12-21

### Changed

- Require Oxlint 1.98.0 as a peer dependency and depend on `@oxlint/plugins` 1.98.0.
  `oxlint-tsgolint` stays at 7.0.2009, and the loaded correctness-rule inventory is unchanged.
  In Oxlint 1.98.0, `no-unused-private-class-members` also checks TypeScript `private` class
  members, bare `--no-ignore` disables all ignore sources, `--type-check` preserves TypeScript
  warnings, `no-unused-vars` keeps referenced catch parameters and shorthand property keys in fixes
  and skips delete fixes for rest siblings, and `no-useless-return` stops reporting returns whose
  removal would cause switch fall-through. Consumers must update their exact Oxlint pin together
  with this package.

## [0.1.9] - 2026-12-17

### Changed

- Require Oxlint 1.97.0 as a peer dependency and depend on `@oxlint/plugins` 1.97.0.
  `oxlint-tsgolint` stays at 7.0.2009, and the loaded correctness-rule inventory is unchanged.
  In Oxlint 1.97.0, `no-unused-vars` also reports discarded self-updates in loop bodies and in
  returned callbacks and compound assignments made in another function. `use-isnan` replaces its
  `isNaN(value)` fix with `Number.isNaN` suggestions and also checks the last operand of sequence
  expressions. Consumers must update their exact Oxlint pin together with this package.

## [0.1.8] - 2026-12-08

### Changed

- Require Oxlint 1.96.0 as a peer dependency and depend on `@oxlint/plugins` 1.96.0.
  `oxlint-tsgolint` stays at 7.0.2009, and the loaded correctness-rule inventory is unchanged.
  In Oxlint 1.96.0, `preserve-caught-error` reports a missing catch parameter only when a new
  error is thrown and attaches the diagnostic to the `throw` statement, covers all built-in error
  constructors, and treats non-literal error options as an unknown cause. Consumers must update
  their exact Oxlint pin together with this package.

## [0.1.7] - 2026-12-04

### Changed

- `no-unused-vars` ignores a catch parameter whose name starts with `_`, such as
  `catch (_error)`, so a deliberately ignored failure no longer needs a `void error;` statement,
  which `oxlint-tsgolint` 7.0.2009 reports under `no-meaningless-void-operator`. Arguments named
  `_` plus at least one character and variables starting with `_` stay ignored as before.

## [0.1.6] - 2026-12-04

### Changed

- Require `oxlint-tsgolint` 7.0.2009 as a peer dependency. Oxlint and `@oxlint/plugins` stay at
  1.95.0, and the loaded correctness-rule inventory is unchanged. In `oxlint-tsgolint` 7.0.2009,
  `no-meaningless-void-operator` also reports `void` on non-call expressions,
  `restrict-template-expressions` no longer overflows the stack on recursive arrays, and
  `non-nullable-type-assertion-style` leaves JSDoc casts in JavaScript files alone. Consumers must
  update their exact `oxlint-tsgolint` pin together with this package.

## [0.1.5] - 2026-12-01

### Changed

- Require Oxlint 1.95.0 as a peer dependency and depend on `@oxlint/plugins` 1.95.0.
  `oxlint-tsgolint` stays at 7.0.2008, and the loaded correctness-rule inventory is unchanged.
  Consumers must update their exact Oxlint pin together with this package.

## [0.1.4] - 2026-11-29

### Changed

- Require `oxlint-tsgolint` 7.0.2008 as a peer dependency. Oxlint and `@oxlint/plugins` stay at
  1.94.0, and the loaded correctness-rule inventory is unchanged. `oxlint-tsgolint` 7.0.2008 now
  also reports global and declaration diagnostics. Consumers must update their exact
  `oxlint-tsgolint` pin together with this package.

## [0.1.3] - 2026-11-24

### Changed

- Require Oxlint 1.94.0 and `oxlint-tsgolint` 7.0.2007 as peer dependencies, and depend on
  `@oxlint/plugins` 1.94.0. The loaded correctness-rule inventory is unchanged. Consumers must
  update their exact Oxlint and `oxlint-tsgolint` pins together with this package.

## [0.1.2] - 2026-10-03

### Changed

- Require Oxlint 1.85.0 and `oxlint-tsgolint` 7.0.2003 as peer dependencies, and depend on
  `@oxlint/plugins` 1.85.0. The loaded correctness-rule inventory is unchanged. Consumers must
  update their exact Oxlint and `oxlint-tsgolint` pins together with this package.

## [0.1.1] - 2026-08-26

### Changed

- Advance the tested Oxlint and `@oxlint/plugins` compatibility line to 1.79.0 after confirming the
  loaded correctness-rule inventory is unchanged.

## [0.1.0] - 2026-08-24

### Added

- Pin the reviewed correctness-category inventory so Oxlint upgrades cannot change inherited rules
  without an explicit review.
- Require explicit case-local blocks for switch-case lexical declarations through native
  `no-case-declarations`.
- Prevent constructors from replacing their initialized instance through native
  `no-constructor-return`.
- Prohibit boxed primitive constructors through native `no-new-wrappers`.
- Prohibit the deprecated magic `__proto__` accessor through native `no-proto`.
- Prevent unsafe direct calls to inherited object methods through native `no-prototype-builtins`.
- Require explicit ESM or CommonJS interoperability boundaries through native
  `typescript/no-require-imports`.
- Prohibit the deprecated argument-overloaded Node.js buffer constructor through native
  `unicorn/no-new-buffer`.
- Require explicit `node:` specifiers for Node.js built-in modules through native
  `unicorn/prefer-node-protocol`.
- Prohibit function-scoped `var` declarations through native `no-var`.
- Prevent additions to built-in prototypes through native `no-extend-native`.
- Detect incomplete compound-assignment refactors through native
  `oxc/misrefactored-assign-op`.
- Prevent quadratic accumulator copying through native `oxc/no-accumulating-spread`.
- Prevent reachable duplicate Promise settlement through native `promise/no-multiple-resolved`.
- Prevent construction of non-constructible Promise static methods through native
  `promise/no-new-statics`.
- Prevent recursive getter and setter access through native `unicorn/no-accessor-recursion`.
- Prevent accidental shared references in filled arrays through native
  `unicorn/no-array-fill-with-reference-type`.

## [0.1.0-alpha.12] - 2026-08-24

### Fixed

- Report parameterless named rejection handlers at each `.catch` or `.then` argument so explained
  suppressions remain attached to the Promise operation rather than the callback declaration.

## [0.1.0-alpha.11] - 2026-08-24

### Added

- Export a complete strict configuration that consumers inherit to enable the native correctness
  category, plugins, shared rules, built-in globals, type-aware checking, and unused suppression
  reporting.
- Require Promise-style `.catch` and `.then` rejection callbacks to declare their rejection reason.

### Removed

- Disable syntax-only double-comparison simplification because its rewrites are not equivalent for
  `NaN`, coercive comparisons, or object identity.
- Disable erasing-operation simplification because zero arithmetic can preserve `NaN`, negative
  zero, infinity, and operand side effects.
- Disable obsolete number-formatting argument limits that reject precision values permitted by
  modern ECMAScript.
- Disable uninvoked-array callback detection because it mistakes function values passed to methods
  such as `fill` for callbacks.
- Disable useless-spread enforcement because spread can intentionally snapshot iterables, normalize
  sparse arrays, or change iterator consumption timing.
- Disable inherited native rules that reject meaningful empty files, sparse-array construction,
  single-value Promise aggregation, deliberate thenables, or anchored regular-expression
  semantics.

## [0.1.0-alpha.10] - 2026-08-23

### Added

- Add native enforcement for array callback returns, non-coercive equality, dynamic function
  compilation, empty object and unsafe function types, type-only import side effects, invalid
  `void` positions, unnecessary type parameters, unsafe enum comparisons, Promise rejection
  reasons, and async return semantics.
- Add adversarial package integration coverage for native-rule boundaries and native/custom
  dictionary diagnostic ownership.

### Changed

- Rename custom rules whose identifiers overclaimed their enforcement:
  `no-object-parameters` to `no-broad-object-parameters`, `no-unsafe-dictionary-type` to
  `no-broad-dictionary-values`, and `no-unreviewed-suppression-directives` to
  `require-narrow-suppression-directives`.
- Resolve generic local aliases and defaults in broad object parameter contracts.
- Recognize Vitest's `vitest` alias in module-mocking enforcement.
- Require lint suppression explanations to contain at least ten characters.
- Replace custom method-signature enforcement with native
  `typescript/method-signature-style`.
- Require every catch to bind its failure through native `preserve-caught-error`.
- Limit the floating-Promise exemption to declarations imported from `node:test`.
- Allow explained `@ts-expect-error` directives through native `typescript/ban-ts-comment` while
  continuing to prohibit `@ts-ignore` and `@ts-nocheck`.
- Resolve dictionary aliases in their lexical scopes, respect type-parameter shadowing, and classify
  unions and intersections according to their effective broad value contract.
- Let native `typescript/no-empty-object-type` own direct `{}` diagnostics while retaining custom
  dictionary enforcement for `object` and derived semantically empty contracts.
- Clarify that TypeBox builders are preferred, schema-derived native JSON Schema is the fallback,
  and explained `Unsafe` use is the last resort.

### Removed

- Remove custom conditional object-spread enforcement because the rejected construction is valid,
  concise, and often preserves useful inference.
- Remove `2h2d/no-unknown-returns` and the advisory package surface because `unknown` is safe,
  truthful boundary contracts were its only known finding, and syntax cannot prove a narrower
  domain.
- Remove custom silent-error and parameterless-catch analysis in favor of native error rules and
  human review of logging policy.
- Remove the unused analysis left by `2h2d/no-known-value-widening`.

### Fixed

- Install the current prerelease and required type-aware lint engine through the README command.
- Restore versioned release history instead of describing every published version as unreleased.

## [0.1.0-alpha.9] - 2026-08-22

### Changed

- Move `2h2d/no-unknown-returns` from strict enforcement to the advisory preset.

## [0.1.0-alpha.8] - 2026-08-19

### Added

- Add `2h2d/no-typebox-unsafe` to require static types to be derived from runtime schemas.

## [0.1.0-alpha.7] - 2026-08-19

### Added

- Add custom enforcement for contravariantly checked function-property signatures.

## [0.1.0-alpha.6] - 2026-08-19

### Changed

- Restore silent-error analysis as an advisory review signal.

## [0.1.0-alpha.5] - 2026-08-19

### Removed

- Remove silent-error analysis from the plugin.

## [0.1.0-alpha.4] - 2026-08-19

### Changed

- Replace known-value widening guesses with conditional object-spread enforcement.
- Refine silent-error path, classifier, diagnostic, and returned-failure analysis.

### Fixed

- Recognize explicit cause-derived failure-state capture.

## [0.1.0-alpha.3] - 2026-08-19

### Added

- Add targeted parameterless-catch enforcement.

### Changed

- Require actual Promise rejection handling instead of accepting `void`.
- Permit `unknown` dictionary values while rejecting broad object value contracts.
- Narrow widening and silent-error analysis.

### Removed

- Remove runtime `typeof`, shape naming, and `unknown` alias restrictions after review found no
  objective safety benefit.

## [0.1.0-alpha.2] - 2026-08-18

### Added

- Add reviewed suppression directives and silent-error custom rules.
- Add native rules for unsafe type propagation, Promise handling, assertions, exhaustive switches,
  and error handling.
- Add strict-rule policy and package-consumer integration coverage.

## [0.1.0-alpha.1] - 2026-08-18

### Changed

- Update the supported Oxlint and `@oxlint/plugins` version to 1.78.0.

### Fixed

- Reject primitive JSON values where release validation requires package metadata objects.

## [0.1.0-alpha.0] - 2026-08-18

### Added

- Add the shared `2h2d` Oxlint plugin, strict preset, release workflow, rule tests, and package
  integration tests.
- Add anti-slop attribution and license notices for adapted implementations.

[Unreleased]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.9...HEAD
[0.1.9]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.12...v0.1.0
[0.1.0-alpha.12]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.11...v0.1.0-alpha.12
[0.1.0-alpha.11]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.10...v0.1.0-alpha.11
[0.1.0-alpha.10]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.9...v0.1.0-alpha.10
[0.1.0-alpha.9]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.8...v0.1.0-alpha.9
[0.1.0-alpha.8]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.7...v0.1.0-alpha.8
[0.1.0-alpha.7]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.6...v0.1.0-alpha.7
[0.1.0-alpha.6]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.5...v0.1.0-alpha.6
[0.1.0-alpha.5]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.4...v0.1.0-alpha.5
[0.1.0-alpha.4]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.3...v0.1.0-alpha.4
[0.1.0-alpha.3]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.2...v0.1.0-alpha.3
[0.1.0-alpha.2]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.1...v0.1.0-alpha.2
[0.1.0-alpha.1]: https://github.com/2h2d-co/oxlint-config/compare/v0.1.0-alpha.0...v0.1.0-alpha.1
[0.1.0-alpha.0]: https://github.com/2h2d-co/oxlint-config/releases/tag/v0.1.0-alpha.0
