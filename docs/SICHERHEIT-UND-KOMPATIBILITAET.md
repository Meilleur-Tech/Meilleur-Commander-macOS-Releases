# Sicherheit und Kompatibilität · macOS 2.2.14

## Kompatibilität
- Apple Silicon (arm64), macOS 13 oder neuer.
- Intel-Macs bleiben bei 2.2.4.
- Von 2.2.4 ist eine einmalige Neuinstallation nötig, die Kopplung bleibt erhalten.

## Sicherheit
- Das Update-Manifest ist RSA-signiert; zu jedem Release liegt eine SHA-256-Prüfsumme.
- Die App ist ad-hoc signiert, nicht mit einer Apple Developer ID, und nicht notarisiert.
- Passwörter und Schlüssel werden im lokalen Verlauf geschwärzt. Das erkennt nicht jede Schreibweise.

## English
Apple silicon, macOS 13 or later; Intel stays on 2.2.4. The update manifest is RSA-signed and a SHA-256 checksum is
published. The app is ad-hoc signed and not notarised. Redaction of secrets in the local history is not exhaustive.
