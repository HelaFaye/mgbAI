# Agent and contributor instructions

These instructions apply to the `HelaFaye/mgbAI` fork only. This repository is a maintained fork of `mgba-emu/mgba`. These rules govern work performed in this fork and do not modify, replace, or claim authority over the upstream project's policies.

## 1. Repository identity and scope

- Keep this fork's history and relationship to `mgba-emu/mgba` explicit. Preserve upstream commit provenance when adopting or adapting upstream changes.
- Changes to emulator/library source belong here: GBA/GB emulation, SIO, timing, schedulers, core APIs, platform integration, and related tests.
- Keep repository-specific harnesses and integrations owned by other projects in those projects. For example, GBAGate's test harnesses, ctypes shims, adapters, and CI orchestration belong in `HelaFaye/gbagate`; this repository owns changes to mGBA source and library behavior.
- Do not make changes to `mgba-emu/mgba` as part of work scoped to this fork. Do not represent a fork-local policy or change as an upstream decision.

## 2. AI-assisted development is permitted in this fork

AI tools may be used as development aids for work in this repository, including research, design exploration, implementation, refactoring, test creation, debugging, documentation, and review preparation. This permission applies to work on this fork and its branches, issues, and pull requests.

The human maintainer remains responsible for the work:

- Work from the maintainer's direction, repository requirements, and verified technical evidence.
- A human must review the complete resulting diff, understand the material behavior and risks, decide whether to accept it, and take responsibility for the commit.
- Treat AI output as an untrusted draft. Check APIs, structure layouts, timing assumptions, licensing, edge cases, and compatibility against the actual source and tests. Never merge code merely because a tool produced it or reported that it passed.
- Do not identify an AI model or service as an author, co-author, maintainer, reviewer of record, or rights holder. Do not add AI co-author trailers, generated-by credits, or boilerplate AI attribution to commits, source files, or project documentation.
- Commit authorship and approval must identify the responsible human contributor. AI assistance does not replace human review, provenance, or accountability.
- Do not use AI assistance as a reason to omit meaningful tests, source references, third-party notices, or explanations of behavioral changes.

This permission does not relax the project's technical, security, licensing, or quality requirements. Do not provide tools with credentials, private keys, tokens, private user data, or copyrighted ROMs/BIOS files unless the maintainer has explicitly authorized that use and the tool/environment is appropriate. Prefer synthetic fixtures and authorized test inputs.

## 3. Upstream contribution boundary

The permission in section 2 is local to `HelaFaye/mgbAI`. It does not change the policy of `mgba-emu/mgba`, and it must never be presented as doing so.

The upstream project's current `CONTRIBUTING.md` explicitly rejects AI-generated code and AI-written bug reports or feature requests. Before preparing anything for upstream:

1. Read the current upstream `CONTRIBUTING.md` and any other applicable upstream rules again; policies may change.
2. Follow those rules as written. Do not submit AI-generated code, AI-written reports, or other disallowed material while that restriction remains in force.
3. Do not try to bypass an upstream restriction by removing tool references, disguising provenance, or copying fork-local policy language into an upstream contribution.
4. Keep fork-only changes and upstream-ready changes clearly separated. A generally useful fix may be adapted for upstream only through a process that independently satisfies the upstream policy in effect at that time.

Upstream policy takes precedence for contributions made to the upstream project. This file governs only development within this fork.

## 4. Licensing and provenance

- Preserve the repository's Mozilla Public License 2.0 terms and existing copyright, license, and attribution notices.
- Follow the licensing section of `CONTRIBUTING.md` for new code and integrations. Do not introduce incompatible third-party code or relicense upstream material.
- Distinguish original fork changes, upstream-derived code, third-party code, generated files, and locally adapted patches. Record source repository, revision, path, license, and adaptation when importing or backporting material.
- AI assistance does not change the license or provenance obligations for any source material used in a change.
- Do not remove or rewrite existing copyright notices, upstream attribution, or third-party license records merely because a file is modified.

## 5. Engineering workflow

Before changing code:

- Read the relevant sections of `CONTRIBUTING.md`, `PORTING.md`, architecture documentation, and nearby implementation and tests.
- Inspect the active branch, exact base revision, working-tree state, relevant history, and applicable upstream revision. Preserve existing work; do not reset, clean, force-push, or overwrite another contributor's changes.
- Trace callers, data flow, ownership, ABI/layout dependencies, timing, and platform-specific behavior before changing shared interfaces.
- Prefer the smallest evidence-led change. Keep unrelated refactors separate.

For implementation and review:

- Follow the project's C/C++ style and component-specific naming described in `CONTRIBUTING.md`.
- Add regression coverage for demonstrated defects. Test the affected core and relevant platform/build configurations, not only compilation.
- Run relevant formatting, static analysis, unit, integration, and build checks when available. Record the exact commands, source revision, configuration, and results.
- Treat host tests, mocks, sanitizers, and emulators as evidence only for the behavior they actually cover. Do not claim hardware, timing, compatibility, or performance qualification unless measured on the appropriate target.
- Preserve useful failure diagnostics and bounded progress reporting. Reduce repetitive output by aggregating or throttling it, not by removing execution visibility needed to diagnose a stalled test.
- Do not fabricate test results, measurements, citations, or CI status. Clearly distinguish passed, failed, skipped, and unverified checks.

## 6. Changes and commits

- Keep commits focused and use coherent component-scoped messages as requested by `CONTRIBUTING.md`.
- Review the final diff for correctness, licensing, accidental generated files, secrets, and unrelated edits.
- Update relevant documentation when behavior, build instructions, supported configurations, API/ABI assumptions, or test coverage changes.
- When upstream changes are adopted, record the upstream repository and exact commit(s), the local adaptation, and the checks run.
- Do not force-push shared branches or rewrite published history.

## 7. Documentation and handoffs

For substantial work, update the existing project documentation rather than creating competing status records. A useful handoff records the branch and commit, files changed, design decisions, commands and CI links, observed results, limitations, and ordered remaining work. Keep claims tied to reproducible evidence and the exact tested revision.
