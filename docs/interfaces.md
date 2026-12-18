# Messages Interfaces

This document defines the architectural boundaries for `@dashkite/messages`, a hierarchical message catalog and template expansion library.
For complete method signatures, parameter descriptions, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface exposes the `Messages` catalog class from `@dashkite/messages` (`src/index.coffee`, also accessible via the `./*` package export map as `@dashkite/messages/index`), along with the optional `unresolved` fallback callback protocol supplied to `Messages.make`.
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations.
When an external caller supplies a custom `options.unresolved` callback to `Messages.make`, values returned by that callback cross back from external code as untrusted outputs and MUST be validated at the caller boundary if downstream invariants depend on string return types.

- **[`Messages`](reference.md#messages)** (exported as both default export and named export `Messages`): Hierarchical message catalog supporting precedence-preserving merges, variable interpolation, title formatting, and structured error creation:
  - [`Messages.make`](reference.md#make): Static factory instantiating a `Messages` catalog configured with `options` (including an optional `unresolved` fallback handler that defaults to `@dashkite/joy/function` `identity`).
  - [`constructor`](reference.md#constructor): Initializes an empty `@codes` catalog map on new `Messages` instances.
  - [`prefix`](reference.md#prefix): Instance getter/setter managing an optional prefix string prepended (as `"<prefix>: "`) to every resolved and interpolated message.
  - [`add`](reference.md#add): Merges hierarchical `codes` maps into the catalog without overwriting previously registered entries, returning the `Messages` instance for fluent chaining.
  - [`has`](reference.md#has): Looks up a dotted `String` or path `Array` `code` in `@codes` via `@dashkite/joy/object` `getx`.
  - [`get`](reference.md#get): Expands a message `code` with an empty interpolation context.
  - [`expand`](reference.md#expand): Resolves `code` against `@codes`, interpolates `${ ... }` placeholders from `context` via `@dashkite/joy/text` `interpolate` with `@prefix` prepended, or delegates missing codes (formatted as strings or `" :: "`-joined paths) to `@unresolved`.
  - [`failure`](reference.md#failure): Constructs an `Error` instance annotated with `{ code, context }` properties for structured failure reporting.
  - [`title`](reference.md#title): Expands `code` with `context` via `expand` and formats the resulting message into title case using `@dashkite/format-text`.

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY adjust public methods or introduce internal helper modules provided they update the Contract Triad in lockstep:

1. **Update Code**: Add strict boundary precondition validation on public entry points, and remove redundant defensive guards from any trusted internal modules.
2. **Update Tests**: Add or revise boundary precondition rejection tests and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise top-level coordinator.
3. **Update Documentation**: Update both `docs/interfaces.md` and `docs/reference.md` so architectural boundaries and detailed specifications remain synchronized.
