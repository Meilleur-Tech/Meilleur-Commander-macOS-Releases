**Version 2.3.0 is being published**, see [docs/RELEASE-NOTES-2.3.0.md](docs/RELEASE-NOTES-2.3.0.md). Until then, 2.2.15 is the current version.

# Fabric Commander · macOS Downloads

[![Fabric Commander MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander/badges/score.svg)](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander)

Official public, **binary-only** releases of the Meilleur Fabric Commander client for macOS.

| Your Mac | Current version | Download |
| --- | --- | --- |
| **Apple silicon (M1 and newer)** · `arm64` | **2.2.15** | [Download 2.2.15 for Apple silicon](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases/download/macos-client-v2.2.15/Meilleur-Commander-Client-macOS-arm64-2.2.15.zip) |
| **Intel Mac** · `x86_64` | **2.2.4** (stays) | [Download 2.2.4 for Intel](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases/download/macos-client-x86_64-v2.2.4/Meilleur-Commander-Client-macOS-x86_64-2.2.4.zip) |

**Coming from 2.2.14:** remove the old version completely, then install 2.2.15 and sign in again. Do not drag it over
the old app. [Steps](docs/INSTALLATION.md)

**New:** sign in with your account in the app and choose what the AI may do on your Mac.

**Coming from 2.2.4 on Apple silicon:** install once from scratch; the update button does not do it. Your pairing is kept.

- [Release notes 2.2.15](docs/RELEASE-NOTES-2.2.15.md)
- [Installation](docs/INSTALLATION.md)
- [Fehlerbehebung / Troubleshooting](docs/FEHLERBEHEBUNG.md)
- [Sicherheit und Kompatibilität / Security and compatibility](docs/SICHERHEIT-UND-KOMPATIBILITAET.md)

The app is ad-hoc code-signed, not signed with an Apple Developer ID and not notarised. The update manifest is RSA-signed.
Signed update catalogs: [Apple silicon](channels/stable.json), [Intel](channels/x86_64/stable.json).

[All releases](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/releases)
