# Framework integration

## Place in the InfiniForge framework

InfiniForge is a collection of independent Android applications, reusable
libraries, and canonical assets. A library is a linked dependency with a public
API, not an application. Applications own their entry points, UI, lifecycle,
permissions, settings, and user data. No component may depend on a sibling app's
source or build output. The [ecosystem map](ECOSYSTEM.md) records the component
inventory; concrete pins belong in each consumer's build and lock files.

Third-party SDKs and engines should remain unchanged at their upstream pins.
Implement integration in our own adapters and build configuration. Optional
backends need explicit capability and failure results rather than pretending
unsupported behavior works.

## Gab's boundary

Gab is the planned speech integration library. Speech-to-text includes live
recognition or transcription of supplied audio when an engine supports it;
text-to-speech returns playable or exportable speech according to the engine's
capabilities. The host app owns microphone permission prompts, visible controls,
playback decisions, and the lifetime of a recording or speaking session.

General AI requests belong in libinfinibrain. Audio decoding, editing, synthesis
and effects already have their own suite libraries; inspect their public
contracts before duplicating processing in Gab. Dependencies on them are not
declared merely by mentioning this relationship.

## Planned contract and modules

| Area | Intended responsibility | Status |
| --- | --- | --- |
| Recognition contracts | Session state, partial/final results, cancellation, errors | Planned |
| Transcription contracts | Supplied-audio handoff and completed results | Planned |
| Synthesis contracts | Text, supported voices/locales, audio output, cancellation | Planned |
| Engine adapters | Platform, local or remote engine integration | Planned; none selected |
| Host application | Permissions, recording controls, playback and document workflow | Outside library ownership |

Report languages, voices, input/output formats, offline availability, and
streaming support per adapter. A voice list is not proof of recognition support.
Stop and release sessions on cancellation and host teardown; avoid hidden
microphone capture. Capability and lifecycle details must be documented alongside
the first engine implementation. No speech engine, model, voice or language pack
is bundled in this scaffold.

## Toolchain and standalone work

Kotlin/JVM contracts with optional Android adapters and a Gradle build are the
intended fit with the suite, not an existing module layout. Document the selected
JDK, Gradle wrapper, Android SDK requirements, exact engine pins and standalone
commands when those modules are introduced. Keep portable pieces independent of
an application checkout. There is currently no build command.

Host applications selecting input audio or saving generated speech must use
libinfiniselect for selection, source resolution, grants and save destinations.
The library should consume a defined source/output contract rather than launch
its own file picker. Engine packaging and model distribution require their own
license and attribution records before inclusion.

## License and validation

Original project content is covered by [the scoped MIT license](../LICENSE.md).
That grant does not relicense future third-party providers, engines, models,
voices, fonts or artwork. Record their notices and distribution conditions with
the dependency pins before bundling them.

Only documentation and inventory validation apply to the current repository.
There are no implementation test results, device checks or supported backends
to infer from the existence of these files.
