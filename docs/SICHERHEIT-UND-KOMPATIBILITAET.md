# Sicherheit und Kompatibilität · macOS 2.2.15

## Kompatibilität
- Apple Silicon (arm64), macOS 13 oder neuer.
- Intel-Macs bleiben bei 2.2.4.
- Von 2.2.4 ist eine einmalige Neuinstallation nötig, die Kopplung bleibt erhalten.
- Von 2.2.14 die alte Version vollständig entfernen und neu installieren, danach neu anmelden.

## Sicherheit
- Anmeldung mit Konto über einen Code, den du im Browser bestätigst.
- Ohne gewählte Freigabe ist auf dem Gerät nichts freigegeben. „Nur Status“ ändert nichts. „Dateien und Befehle“ erlaubt
  der KI, mit deinen Rechten Dateien zu lesen, zu ändern und zu löschen und Befehle auszuführen. Laufende Befehle
  werden durch das Entziehen nicht beendet.
- Das Update-Manifest ist RSA-signiert; zu jedem Release liegt eine SHA-256-Prüfsumme.
- Die App ist ad-hoc signiert, nicht mit einer Apple Developer ID, und nicht notarisiert.
- Passwörter und Schlüssel werden im lokalen Verlauf geschwärzt. Das erkennt nicht jede Schreibweise.

## English
Sign-in with an account uses a code you confirm in the browser. Without a chosen permission nothing is allowed.
“Status only” changes nothing; “files and commands” lets the AI read, change and delete files and run commands with
your rights; withdrawing does not end running commands. Apple silicon, macOS 13 or later; Intel stays on 2.2.4.
Coming from 2.2.4 needs a one-time reinstall; your pairing is kept. From 2.2.14 remove the old version completely and sign in again. The update manifest is RSA-signed and a SHA-256
checksum is published. The app is ad-hoc signed and not notarised. Redaction of secrets in the local history is not
exhaustive.
