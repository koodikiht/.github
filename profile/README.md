# KoodiKiht OÜ

Small engineering studio in Tallinn building standalone verification tools for EU regulatory and supply-chain work (CRA, EAA / EN 301 549, NIS2). All code below is MIT-licensed; model weights follow their base model licenses.

We build narrow, offline CLIs rather than hosted dashboards: running CycloneDX Gradle/Maven plugins or injecting DOM scripts into strict-CSP apps breaks in real CI pipelines. Findings from these tools have been merged upstream in Gitea, Lemmy UI, and Delta Chat Desktop (see below).

## Tools and models

- [`bundle-provenance`](https://github.com/koodikiht/bundle-provenance) (`v0.2.1`, TypeScript; `npx bundle-provenance` / `brew install koodikiht/tap/bundle-provenance`) - inspects built Electron and JS artifacts (ASAR headers, Electron Fuses v1, macOS Mach-O entitlements, SourceMap v3 leaks, PURLs) and emits CycloneDX 1.6 and SARIF 2.1.0.
- [`axtree-audit`](https://github.com/koodikiht/axtree-audit) (`v0.2.1`, TypeScript; `npx axtree-audit` / `brew install koodikiht/tap/axtree-audit`) - checks computed browser accessibility trees and pre-consent trackers out-of-band over Chromium CDP, emitting W3C EARL 1.0 JSON-LD and SARIF 2.1.0.
- [`homebrew-tap`](https://github.com/koodikiht/homebrew-tap) - Homebrew formulae for standalone macOS and Linux binaries published with SLSA Build Level 3 attestations.
- [`lovdata-cascade`](https://github.com/koodikiht/lovdata-cascade) (Python) - offline two-stage Norwegian and EU statutory compliance cascade (ONNX INT8 CPU gate + QLoRA 4B auditor, 0.986 recall-weighted F2 on 367 held-out chapters), with open weights on [Hugging Face](https://huggingface.co/koodikiht/lovdata-cascade).
- [`vex-reach`](https://github.com/koodikiht/vex-reach) (Rust, scaffold) - planned static reachability filter to turn Trivy and OSV lockfile reports into OpenVEX v0.2.0, CSAF 2.0, and reachable-only SARIF.
- [`cbom-audit`](https://github.com/koodikiht/cbom-audit) (Rust, scaffold) - planned single-binary CBOM and post-quantum readiness scanner (NIST FIPS 203-205, CNSA 2.0) for source repos and TLS/X.509 configs, targeting CycloneDX 1.6 CBOM and SARIF output.

## Upstream fixes

Running our own scanners against public releases caught bugs we patched upstream:

- [go-gitea/gitea#40163](https://github.com/go-gitea/gitea/pull/40163) (merged): missing accessible names on Fomantic combobox dropdowns (`axtree-audit`).
- [LemmyNet/lemmy-ui#4373](https://github.com/LemmyNet/lemmy-ui/pull/4373) (merged): decorative SVGs exposed as unlabeled images and icon-only buttons with empty accessible names (`axtree-audit`).
- [deltachat/deltachat-desktop#6917](https://github.com/deltachat/deltachat-desktop/pull/6917) (merged): enabled `OnlyLoadAppFromAsar` and macOS ASAR integrity fuses (`bundle-provenance`).
- [ferdium/ferdium-app#2608](https://github.com/ferdium/ferdium-app/pull/2608) (open): turns off `RunAsNode`, `NODE_OPTIONS`, and CLI inspect fuses in the Electron build config (`bundle-provenance`).

KoodiKiht OÜ, Estonian registry code `17665502`. Open weights at [huggingface.co/koodikiht](https://huggingface.co/koodikiht).
