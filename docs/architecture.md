# libinfinigab architecture

## Current state

Planned project with documentation only. There are no source modules, public
API commitments, runtime protocols, pinned dependencies, or build outputs yet.

## Ownership

Speech recognition/transcription and speech synthesis contracts, engine adapters, capability reporting, cancellation, and audio handoff.

General AI provider integration belongs in libinfinibrain; app permissions, controls, and user-facing speech workflows stay in the host app.

The planned library supplies reusable integration contracts and backend adapters.
Hosts choose their backend and own application UI, lifecycle, permissions,
configuration, credentials, user data, and error presentation. Capability reports
must distinguish supported, unavailable, and unimplemented behavior. Do not add
an implicit dependency on another suite application.

## Implementation gate

Before adding modules, define the first concrete use case, language/toolchain,
public boundaries, dependency revisions, and standalone build command. Record
actual validation separately from planned functionality. Extend third-party
libraries in our own adapters, configuration, or build scripts; keep their pinned
checkouts unchanged. Document interface limitations before proposing a fork.
