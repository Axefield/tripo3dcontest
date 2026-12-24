---
name: tripothon-package
description: "Prepare, verify and audit a Web ZIP or native Windows/macOS ZIP and supporting entry documents for the official Tripothon Studio submission."
---

# Release packet

1. Re-read current official portal/rules and confirm browser ZIP or native ZIP path. Web ZIP preferred; for native, add accessible download link, supported OS, architecture, dependencies, hardware requirements and launch instructions. Don't assume portal file-size limits absent official evidence.
2. Use actual project build command. Archive only needed release files, include correct entrypoint; keep project source, secrets, dev environment, unrelated assets and debug dumps out of submission. Inspect file list, permissions and archive size. Use relative paths where appropriate; verify no hidden reliance on local URLs/dev server.
3. Extract into an entirely clean directory and launch exactly as judges would. For web validate actual path/static or packaged environment when feasible, not only localhost dev server. For native verify launch from ZIP contents, dependencies and documented setup. Complete full QA flow; record candidate version/hash/time and evidence.
4. Prepare final info/cover, gameplay video <=100 MB, separate 30–90s future trailer, verified original devlog links, Tripo proof, AI/reuse/rights disclosures and optional roadmap. Use tripothon-compliance for ledger and tripothon-evidence for provenance.
5. Hash final artifacts (SHA-256), freeze candidate; re-test after any rebuild. Verify current Studio fields and actual deadline (Jan 31 15:59:59 UTC per Dec 24 rules baseline). Itch.io is supplemental; do not confuse a link or upload screen with submission.
6. Present ready-to-submit packet and explicit blockers/unknowns. Submit or publish only when authorized and verify official receipt/account state. Record exact received version and UTC date/time. If not verified, call it ready, pending, or blocked rather than submitted.

**Exit:** runnable clean-extracted candidate and complete packet, acceptance gates satisfied, actual receipt only after authorized successful entry.
