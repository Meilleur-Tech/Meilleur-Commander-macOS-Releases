# Meilleur Fabric Commander für macOS 2.2.14 (Apple Silicon)

Source-Stand: `9d243920779acc134a273f086b51de84bc6be287`

**Mac: einmal neu installieren, das Update aus 2.2.4 klappt nicht.**

## Neu
- Neuer Name: Meilleur Fabric Commander, Hersteller Meilleur Tech Co., Ltd.
- In der Aktivität lässt sich Text markieren und mit ⌘C kopieren.
- Lange Befehle lassen sich quer rollen.
- Scheitert eine Kopplung, sagt die App das und bietet „Neuer Code“ an.
- Passwörter und Schlüssel werden im lokalen Verlauf besser geschwärzt.
- Die Details früherer Vorgänge werden beim Umstieg gelöscht.
- Die Browser-Erweiterung ist entfernt, damit auch das Ansehen von Chrome-Tabs.
- Verbindungsprobleme nennen ihre Ursache.
- Auch mit Umlauten im Pfad erkennt die App ihre eigenen Prozesse.
- Eine übrig gebliebene alte Prozessnummer sperrt ein Update nicht mehr.

## Installation und Update
Hineinziehen allein ersetzt die alte App nicht, weil die neue anders heißt. Deshalb:
1. Die alte App „Meilleur Commander Client“ beenden.
2. Sie aus „Programme“ löschen und nicht mehr öffnen. Sonst richtet sie ihren Autostart wieder ein und warnt bei jeder Anmeldung.
3. „Meilleur Fabric Commander“ aus dem DMG nach „Programme“ ziehen und öffnen.

Wurde die alte App doch noch einmal geöffnet: sie löschen und die Datei
`~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist` entfernen.

Die Kopplung bleibt erhalten. macOS fragt einmal neu nach Berechtigungen.

## Rollback
Einfaches Neuinstallieren von 2.2.4 genügt nicht, um zurückzukehren. Wende dich dafür an den Support.

## Kompatibilität und Sicherheit
Apple Silicon ab macOS 13. Für Intel-Macs bleibt 2.2.4. Das Update-Manifest ist RSA-signiert, Prüfsumme (SHA-256)
liegt bei. Die App ist nicht von Apple notarisiert.

---

# Meilleur Fabric Commander for macOS 2.2.14 (Apple silicon)

**Mac: install once from scratch, the update from 2.2.4 does not work.**

## Changes
- New name: Meilleur Fabric Commander, publisher Meilleur Tech Co., Ltd.
- In the activity list you can select text and copy it with ⌘C.
- Long commands can be scrolled sideways.
- If pairing fails, the app says so and offers a new code.
- Passwords and keys are redacted better in the local history.
- Details of earlier actions are removed during the switch.
- The browser extension has been removed, and with it the viewing of Chrome tabs.
- Connection problems now name their cause.
- With umlauts or accents in a path, the app recognises its own processes again.
- A stale process number no longer blocks an update.

## Installation and update
Dragging the new app in does not replace the old one, because its name is different. So:
1. Quit the old app "Meilleur Commander Client".
2. Delete it from Applications and do not open it again. Otherwise it sets up its autostart again and warns at every login.
3. Drag "Meilleur Fabric Commander" from the DMG into Applications and open it.

If the old app was opened again: delete it and remove the file
`~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist`.

Your pairing is kept. macOS asks for permissions once again.

## Rollback
Simply reinstalling 2.2.4 is not enough to go back. Please contact support.

## Compatibility and security
Apple silicon, macOS 13 or later. Intel Macs stay on 2.2.4. The update manifest is RSA-signed and a SHA-256
checksum is provided. The app is not notarised by Apple.
