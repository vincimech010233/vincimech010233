# Open Source Contributions

[Back to portfolio](../README.md) · [Volver al portfolio en español](README.es.md)

This page lists accepted work in projects maintained by others. It separates merged pull requests from issues accepted by maintainers; an accepted report does not imply a published fix.

## Merged contributions

### IRONSIGHT — stable strike marker positions

[Repository](https://github.com/NoblerWorks-HQ/IRONSIGHT) · [Pull request #41](https://github.com/NoblerWorks-HQ/IRONSIGHT/pull/41) · [Commit `1aac056`](https://github.com/NoblerWorks-HQ/IRONSIGHT/commit/1aac056) · [Related issue #8](https://github.com/NoblerWorks-HQ/IRONSIGHT/issues/8)

- Removed random coordinate offsets so strike markers stay at their configured place coordinates, and labeled them as approximate place references.
- The maintainer manually rebased and integrated the contribution into upstream `main`, preserving original authorship and retaining the existing popup escaping calls.
- **Status:** Merged into `main`; the pull request is closed.

### Microsoft OpenTelemetry Python — default logging collection fix

[Pull request #288](https://github.com/microsoft/opentelemetry-distro-python/pull/288) · [Upstream repository](https://github.com/microsoft/opentelemetry-distro-python)

- Fixed default Python log collection in the plain OpenTelemetry setup by attaching the logging handler to the root logger when the logger name is omitted, empty, or `None`, while retaining duplicate-handler protection and named-logger behavior.
- Added and reorganized 23 regression cases into existing test suites, covering default and named loggers, levels, propagation, repeat setup, and disabled logging.
- Added integration coverage for concurrent Azure Monitor and OTLP logging: a single `LoggingHandler` and `LoggerProvider` with both exporters/processors.
- Incorporated maintainer feedback on test placement and concise documentation. The PR received maintainer approval and was merged into upstream `main` on 2026-10-16.

**Evidence:** [merged PR, changes and reviews](https://github.com/microsoft/opentelemetry-distro-python/pull/288)

### PlasmaPy — units and particle guidance in `AGENTS.md`

[Pull request #3388](https://github.com/PlasmaPy/PlasmaPy/pull/3388) · [Upstream repository](https://github.com/PlasmaPy/PlasmaPy)

- Addressed [issue #3285](https://github.com/PlasmaPy/PlasmaPy/issues/3285), which requested concise `astropy.units` and `plasmapy.particles` guidance for `AGENTS.md`, including temperature inputs expressed in eV and the `@particle_input` and `@validate_quantities` decorators.
- Expanded `AGENTS.md` with unit-aware quantity and conversion guidance; temperature-energy equivalency for temperature arguments that accept energy units such as eV; and guidance on `Particle`, `CustomParticle`, `ParticleList`, `ParticleLike` / `ParticleListLike`, `@particle_input`, and `@validate_quantities`.
- Added a changelog entry and the contributor alias to `CITATION.cff`. The PR changed only `AGENTS.md`, `CITATION.cff`, and `changelog/3388.internal.rst`; its scope is repository guidance and contributor metadata, with no PlasmaPy runtime code changes.
- The maintainer approved the PR and suggested a minor wording edit before merge. It was merged into upstream `main` on 2026-10-05.

**Evidence (VERIFIED):** [PR diff](https://github.com/PlasmaPy/PlasmaPy/pull/3388/files) · [merged commit](https://github.com/PlasmaPy/PlasmaPy/commit/5990ca662b6aab57ff1dfd62bdc4256ec13ec63c) · [requesting issue](https://github.com/PlasmaPy/PlasmaPy/issues/3285)

### Axiomize Quantum Skills 2.0 — numeric-oracle regression coverage

[Pull request #11](https://github.com/Furox-Art/axiomize-quantum-skills-2.0/pull/11) · [Upstream repository](https://github.com/Furox-Art/axiomize-quantum-skills-2.0)

- Added regression coverage for numeric-oracle keyword alternatives separated by `|`.
- Covered matching alternatives such as `temperature rise: 50 K` and `dT 50 K`.
- Added negative tests for values outside tolerance and reports without any matching keyword alternative.
- Left production logic unchanged and validated the contribution with 4 focused passing tests and the full suite: 406 passed, 8 skipped.
- Merged into the upstream `main` branch. The maintainer explicitly confirmed that the added cases were the regression coverage the grader needed and thanked the contribution.

**Evidence:** implementation, tests, validation results, merge status, and maintainer feedback are available in the merged pull request.

### StockVeda — API error disclosure fix

[Pull request #74](https://github.com/CRS5226/StockVeda/pull/74) · [Upstream repository](https://github.com/CRS5226/StockVeda)

- Replaced unexpected internal exception details in API responses with generic messages, while logging tracebacks server-side.
- Preserved descriptive input-validation errors and existing HTTP status codes.
- Added regression tests for API responses and server logs across affected backend handlers.
- Verified with 26 passing backend tests, Python compile checks, and `git diff --check`.
- Merged into the upstream `master` branch. The maintainer confirmed the change closed two CodeQL stack-trace-exposure alerts.

**Evidence:** implementation, tests, CI checks, and maintainer feedback are available in the merged pull request. This contribution documents a focused security fix; it does not claim a full security audit of StockVeda.

## Accepted issues — fixes merged or committed

### Qibo — sampled Pauli basis ordering

[Issue #2146](https://github.com/qiboteam/qibo/issues/2146) · [Maintainer fix PR #2151](https://github.com/qiboteam/qibo/pull/2151)

- Reported that sampled symbolic expectations could pair Pauli measurement bases with the wrong qubits when operator factors appeared out of order.
- The maintainer closed the issue as completed through the merged fix PR on 2026-11-25.

### Penpot plugin samples — builds against the starter template

[Issue #10](https://github.com/penpot/penpot-plugins-samples/issues/10) · [Fix PR #11](https://github.com/penpot/penpot-plugins-samples/pull/11)

- Reproduced type errors that prevented the `components-library` and `create-interactive-prototype` samples from building against the starter template.
- The maintainer linked the fix PR and closed the issue through [commit `15200230`](https://github.com/penpot/penpot-plugins-samples/commit/15200230ec0072079d3a1bdf44c37c33190f958b) on 2026-11-23.

### PeerTube — CLI upload documentation

[Issue #7877](https://github.com/Chocobozzz/PeerTube/issues/7877) · [Fix commit](https://github.com/Chocobozzz/PeerTube/commit/5a30488ddd469d5d72491c5569385f53bd6bb3bc)

- Reported that the documented positional file argument was rejected by `peertube-cli upload` and gave the supported `--file` form.
- The project owner marked the report as a confirmed bug and closed it as fixed on 2026-11-20.

## Accepted issues — follow-up pending

### Decidim — PostgreSQL version in Ubuntu installation guide

[Issue #18158](https://github.com/decidim/decidim/issues/18158) · [Maintainer follow-up #18176](https://github.com/decidim/decidim/issues/18176)

- Reported that the Ubuntu 24.04 guide selects PostgreSQL 16 while the documented requirement is 17.4 or newer.
- The maintainer closed the report in favor of follow-up #18176. The follow-up remains open; a fix is not claimed.

### pyRiemann — determinant normalization at EEG scale

[Issue #516](https://github.com/pyRiemann/pyRiemann/issues/516) · [Project member response](https://github.com/pyRiemann/pyRiemann/issues/516#issuecomment-7138443797)

- Reproduced determinant underflow on invertible, small-scale covariance matrices and proposed using `slogdet`.
- A project member agreed with the proposed approach and requested an equivalence test. The issue remains open; implementation is pending.
