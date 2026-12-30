# Sicherheit und Kompatibilität · macOS 2.3.1

## Kompatibilität
- Apple Silicon (arm64), macOS 13 oder neuer.
- Intel-Macs bleiben bei 2.2.4.
- Von 2.2.4 ist eine einmalige Neuinstallation nötig, danach neu anmelden oder neu koppeln; die Schritte stehen in der
  Installation unter „Umstieg von 2.2.4“.
- Von 2.3.0 in der App aktualisieren.
- Von älteren Versionen die alte Version vollständig entfernen und neu installieren, danach neu anmelden oder neu koppeln.

## Sicherheit
- Anmeldung mit Konto über einen Code, den du im Browser bestätigst.
- Ohne gewählte Freigabe ist auf dem Gerät nichts freigegeben. „Nur Status“ ändert nichts. „Dateien und Befehle“ erlaubt
  der KI, mit deinen Rechten Dateien zu lesen, zu ändern und zu löschen und Befehle auszuführen. Laufende Befehle
  werden durch das Entziehen nicht beendet.
- Versucht ein von der KI gestarteter Befehl, die Freigabe zu erweitern, wird das abgelehnt; Entziehen geht weiter. Das
  schützt gegen den direkten Weg, nicht gegen Absicht: Wer Befehle oder Dateien auf dem ganzen Rechner freigibt, gibt
  die Rechte des Benutzerkontos.
- Das Update-Manifest ist RSA-signiert; zu jedem Release liegt eine SHA-256-Prüfsumme.
- Die App ist ad-hoc signiert, nicht mit einer Apple Developer ID, und nicht notarisiert.
- Wird die App gelöscht oder in den Papierkorb gelegt, schaltet sich der Hintergrunddienst nach einigen Minuten ab.
  Kopplung und Freigaben bleiben auf dem Mac, das Gerät bleibt im Konto.
- Passwörter und Schlüssel werden im lokalen Verlauf geschwärzt. Das erkennt nicht jede Schreibweise.

## English
Sign-in with an account uses a code you confirm in the browser. Without a chosen permission nothing is allowed.
“Status only” changes nothing; “files and commands” lets the AI read, change and delete files and run commands with
your rights; withdrawing does not end running commands. Apple silicon, macOS 13 or later; Intel stays on 2.2.4.
Coming from 2.2.4 needs a one-time reinstall with its own steps in the installation guide; then sign in or pair again.
From older versions remove the old version completely, then sign in or pair again. The update manifest is RSA-signed and a SHA-256
checksum is published. The app is ad-hoc signed and not notarised. Redaction of secrets in the local history is not
exhaustive.
A command started by the AI is refused when it tries to widen the permission. This guards the direct way, not intent:
allowing commands or files on the whole computer grants the rights of the user account.
If the app is deleted or moved to the Trash, the background service switches off after a few minutes. Pairing and
approvals stay on the Mac, the device stays in the account.
