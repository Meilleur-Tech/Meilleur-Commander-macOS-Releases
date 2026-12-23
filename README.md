**Version 2.2.14 is being published**, see [docs/RELEASE-NOTES-2.2.14.md](docs/RELEASE-NOTES-2.2.14.md). Until then, 2.2.4 is the current version.

# Fabric Commander · macOS Downloads

[![Fabric Commander MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander/badges/score.svg)](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander)

Official public, **binary-only** Meilleur Commander Client releases for macOS. Choose the package matching your CPU. **Current release: 2.2.4** (Apple Silicon and Intel).

| Your Mac | Current version | Download |
| --- | --- | --- |
| **Apple Silicon (M1, M2, M3, M4 and newer)** · `arm64` | **2.2.4** · GitHub **Latest** | [Download macOS 2.2.4 for Apple Silicon](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases/download/macos-client-v2.2.4/Meilleur-Commander-Client-macOS-arm64-2.2.4.zip) |
| **Intel Mac** · `x86_64` | **2.2.4** · independent Intel channel | [Download macOS 2.2.4 for Intel](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases/download/macos-client-x86_64-v2.2.4/Meilleur-Commander-Client-macOS-x86_64-2.2.4.zip) |

Both downloads are **ZIP archives containing the macOS DMG** and product identity. Download the correct ZIP, extract the DMG, open it, and install **Meilleur Commander Client.app** into Applications. The macOS GUI requires macOS 13 or later.

**Signing:** App binaries are *ad-hoc code-signed*, not Apple Developer ID signed or notarized. The **update manifest is independently RSA signed**. If macOS blocks the app, allow that specific app through System Settings as appropriate. Never disable Gatekeeper globally.

## What's new in 2.2.4

- Fresh signed ARM64 and Intel x86_64 binaries from the integrated Fabric Commander client source `de7c05883c150bb53caaea69971b6fc0e374df3d`.
- Both public immutable GitHub releases contain the ZIP, signed manifest, artifact source, release metadata, and SHA256SUMS. Independently downloaded public ZIP hashes have been verified.
- **Development/QA release:** publication and public discovery are complete. Existing-installation GUI update, Intel physical device checks, crash/rollback and PROD rollout are separate acceptance tests; this publication does not claim those tests passed.
- There are no deployed customer installations requiring an automatic migration from 2.2.3.

## What's new in 2.2.3

- After a reboot, a finished rollback or recovery no longer reports `progress_ui_identity_invalid` and relaunches the app ([#1725](https://github.com/Meilleur-Tech/Meilleur-Commander/issues/1725)). Foreign processes are never signalled.

### 2.2.2

- **Signed recovery of interrupted updates and rollbacks** ([#1561](https://github.com/Meilleur-Tech/Meilleur-Commander/issues/1561)). If an update or rollback is interrupted (crash, power loss, forced quit), the Client finishes it or restores the verified previous version via **Wiederherstellen** / Rollback, without re-pairing and without deleting files. Completion needs RSA-verified proofs for both installed generations; otherwise the verified pre-update state is restored. Unverifiable states stay blocked.
- Everything from 2.2.1: native AppKit client and bundled Core from one exact source commit, bundled Companion (opt-in) and browser adapter, Settings and offline information improvements.

**Known limitations:** Intel x86_64 is **NOT_TESTED** on real hardware. Recovery needs 2.2.2 as the installed Core; an interrupted rollback to a version older than 2.2.2 still needs manual recovery. These are not presented as passed.

## Public discovery vs. Gateway activation

GitHub has **only one Latest label** per repository, so **ARM64 is Latest**. Intel is published under the separately versioned `macos-client-x86_64-v2.2.4` tag. The two architecture channels must never overwrite one another.

The discovery catalogs are:

- [Apple Silicon signed release catalog](channels/stable.json) → `macos`.
- [Intel signed release catalog](channels/x86_64/stable.json) → `macos-x86_64`.

Catalogs contain a signed release manifest and package URL. **Public catalogs are discovery hints, not authorization to install.** Each Gateway independently checks manifest RSA signature, exact binary SHA256, source identity, architecture, bridge protocol and supported Gateway version. A Gateway administrator must explicitly activate a candidate, separately on QA and Prod. Publishing a GitHub Release never changes an active Gateway release, customer enrollment or recovery history.

## Required publisher checklist

Public release integrity and full native field acceptance are separate milestones. For **field deployment acceptance**, all of the following must pass:

1. Freeze an approved, fully tested source SHA; build the native Client, Core, Companion and browser adapter for each target architecture, validate and sign.
2. Before finalizing the immutable GitHub Release, prepare the complete metadata set (signed `manifest.json`, `artifact-source.json`, release metadata, hashes). **Immutable GitHub Releases cannot accept post-publication asset uploads.**
3. Publish the architecture-specific ZIP and immutable tag; keep ARM64 GitHub Latest, Intel a separate release lane.
4. Independently download the public ZIP and verify its SHA256 against the RSA-signed manifest.
5. Publish the verified architecture-specific catalog at `channels/stable.json` or `channels/x86_64/stable.json`; update this README's current version and download URLs.
6. Verify both catalogs and signed candidate **discovery in QA**, then explicitly activate the compatible candidate. **Before authorizing the Update button on an existing macOS QA client, prove ordinary system-trusted HTTPS succeeds** (no `curl -k`, no SSL bypass), and the old Client's normal `update --check` discovers the exact signed candidate. A private QA root merely present in a keychain is not necessarily trusted; obtain legitimate interactive macOS TLS trust authorization from the QA VM admin, or use a properly publicly trusted QA endpoint.
7. Perform the actual old-to-new GUI update and recovery smoke test, including preserved Companion disabled state and no unknown-tab closure. Activate on Prod only after QA acceptance.
8. Store release evidence and stop/fail closed whenever *any* preceding phase fails.

Future automation and test enforcement are tracked in **[Meilleur Commander #1556](https://github.com/Meilleur-Tech/Meilleur-Commander/issues/1556)**. This checklist must not be mistaken for automatic enforcement until the release pipeline implements it.

[Browse all releases](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases) · [Development repository](https://github.com/Meilleur-Tech/Meilleur-Commander) · [macOS multi-architecture update contract](https://github.com/Meilleur-Tech/Meilleur-Commander/issues/1177)
