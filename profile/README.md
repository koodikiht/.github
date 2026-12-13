# KoodiKiht OÜ

Small engineering studio in Tallinn building standalone verification tools for EU regulatory and supply-chain work (CRA, EAA / EN 301 549, NIS2). Everything below is MIT-licensed.

We prefer narrow, offline CLIs over hosted dashboards. Most of these tools exist because running a JVM plugin or injecting DOM scripts into a strict-CSP app kept breaking in real CI pipelines.

## Tools and models

- [`bundle-provenance`](https://github.com/koodikiht/bundle-provenance) (TypeScript) - inspects built Electron and JS artifacts (ASAR headers, Electron Fuses v1, SourceMap v3 leaks, PURLs) and emits CycloneDX 1.6 and SARIF 2.1.0.
- [`axtree-audit`](https://github.com/koodikiht/axtree-audit) (TypeScript) - checks computed browser accessibility trees and pre-consent trackers out-of-band over Chromium CDP, emitting W3C EARL 1.0 JSON-LD and SARIF 2.1.0.
- [`lovdata-cascade`](https://github.com/koodikiht/lovdata-cascade) (Python) - offline two-stage Norwegian and EU statutory compliance cascade (ONNX INT8 CPU gate + QLoRA 4B auditor, 0.9855 F2 on 367 unseen chapters), with open weights on [Hugging Face](https://huggingface.co/koodikiht/lovdata-cascade).
- [`vex-reach`](https://github.com/koodikiht/vex-reach) (Rust, early scaffold) - static reachability filter turning Trivy and OSV lockfile reports into OpenVEX v0.2.0, CSAF 2.0, and reachable-only SARIF.
- [`cbom-audit`](https://github.com/koodikiht/cbom-audit) (Rust, early scaffold) - single-binary CBOM and post-quantum readiness scanner (NIST FIPS 203-205, CNSA 2.0) for source repos and TLS/X.509 configs, emitting CycloneDX 1.6 CBOM and SARIF.

## Upstream fixes

Running our own scanners against public releases caught bugs we patched upstream:

- [go-gitea/gitea#40163](https://github.com/go-gitea/gitea/pull/40163) (merged): missing accessible names on Fomantic combobox dropdowns (`axtree-audit`).
- [LemmyNet/lemmy-ui#4373](https://github.com/LemmyNet/lemmy-ui/pull/4373) (merged): decorative SVG icon nodes were exposed as unlabeled images and icon-only buttons had empty computed names in the browser accessibility tree (`axtree-audit`).
- [deltachat/deltachat-desktop#6917](https://github.com/deltachat/deltachat-desktop/pull/6917) (merged): enabled `OnlyLoadAppFromAsar` and macOS ASAR integrity fuses (`bundle-provenance`).
- [ferdium/ferdium-app#2608](https://github.com/ferdium/ferdium-app/pull/2608) (open): turns off `RunAsNode`, `NODE_OPTIONS`, and CLI inspect fuses in the Electron build config (`bundle-provenance`).

## Links

Website at [koodikiht.dev](https://koodikiht.dev), open weights at [huggingface.co/koodikiht](https://huggingface.co/koodikiht), and direct email at `contact@koodikiht.dev`.
