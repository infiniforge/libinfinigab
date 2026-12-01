# libinfinigab development guidance

Read README.md and docs/architecture.md before changing source or scope. This
repository is currently a documentation scaffold; do not claim implemented
behavior, a stable API, format support, or a successful build without evidence.

Speech recognition/transcription and speech synthesis contracts, engine adapters, capability reporting, cancellation, and audio handoff.

General AI provider integration belongs in libinfinibrain; app permissions, controls, and user-facing speech workflows stay in the host app.

Keep this repository independently buildable when implementation is introduced.
Use explicit pinned library dependencies and public contracts; do not import a
sibling app's source, build outputs, or private data. Keep third-party checkouts
unmodified and implement integration in our own adapters or build configuration.

This repository is a library and must not own an application entry point or host
UI. Keep host lifecycle, permissions, settings, and credentials with the host.

Update the documentation index with new guides. Add build prerequisites and a
standalone command when modules exist. Keep dependency versions and protocol
versions distinct, and preserve dependency licenses and attribution.
