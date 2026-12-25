# Proposal

## Why

The repository has no OpenSpec specs, so the externally observable contract of IARM Bus (client API, daemon coordination, and transport rules) exists only in headers, README prose, and code. A baseline spec lets future changes be expressed as deltas against a stated behavior.

## What Changes

- Add one baseline capability spec, `iarmbus`, describing existing behavior of the client library, the bus daemon, and the wire/transport contract.
- No code, build, or API changes. Documentation of current behavior only.

## Capabilities

### New Capabilities
- `iarmbus`: Member lifecycle, event publish/subscribe, RPC, daemon member registry, resource ownership arbitration, coordinated pre/post-change notifications, argument-size contract, daemon service lifecycle, and optional traceparent propagation.

### Modified Capabilities

## Impact

- Adds `openspec/specs/iarmbus/spec.md` after sync/archive.
- No impact on source, build, packaging, or runtime behavior.
