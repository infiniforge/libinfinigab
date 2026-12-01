# libinfinigab

Reusable speech-to-text and text-to-speech integration for InfiniForge applications.

**Status: planned, documentation only.** There is no implementation, public API,
build, published artifact, or installable application yet. No speech engine, model, voice, or language pack has been selected yet.

## Scope

Speech recognition/transcription and speech synthesis contracts, engine adapters, capability reporting, cancellation, and audio handoff.

General AI provider integration belongs in libinfinibrain; app permissions, controls, and user-facing speech workflows stay in the host app.

## Repository boundaries

This is a reusable library, not an application. Consumers will use declared,
pinned public APIs. Keep it independently buildable without sibling app source,
private files, or build output. The host owns UI, lifecycle, permissions, settings,
and credentials; the library owns its documented integration contract.

Third-party integrations should use app/library-owned adapters and supported
public APIs. Keep upstream dependencies unmodified at pinned revisions; a fork
is not the default extension mechanism.

## Development and build status

No build command is available yet. Git is sufficient to work with the current
documentation. Document the selected language, toolchain, SDK prerequisites,
exact dependency pins, and standalone build command when source modules are added.
No build or device behavior is claimed by this scaffold.

## First milestones

1. Define recognition/transcription and synthesis contracts independently.
2. Choose the first supported engine and document its actual format and language coverage.
3. Add explicit dependency pins and an independently runnable build before implementation.

## Documentation

- [Framework integration and planned toolchain](docs/framework.md)
- [Architecture and ownership](docs/architecture.md)
- [Documentation index](docs/README.md)
- [Ecosystem map](docs/ECOSYSTEM.md)
- [Development guidance](AGENTS.md)

Original project content is MIT licensed; see [LICENSE.md](LICENSE.md).
Third-party dependencies and assets retain their own licenses.
