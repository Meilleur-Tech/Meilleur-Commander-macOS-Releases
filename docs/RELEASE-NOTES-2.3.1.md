# Meilleur Fabric Commander für macOS 2.3.1 (Apple Silicon)

## Neu und geändert
- Bei ausgeschaltetem Aktivitätsverlauf wird nicht mehr festgehalten, welches Werkzeug wann lief. Die Aufzeichnung lässt sich in der App schalten.
- Eine abgelehnte Anmeldung im Fenster nennt, soweit bekannt, Grund und nächsten Schritt.
- Weist der Dienst ein Gerät ab, nennt die App den nächsten Schritt; ein im Kundenkonto deaktiviertes Gerät zeigt sie als gesperrt.
- Scheitert die Update-Suche am Abfragelimit von GitHub oder an einem nicht prüfbaren Zertifikat, sagt die App das.
- App gelöscht oder im Papierkorb: Der Hintergrunddienst schaltet sich nach einigen Minuten selbst ab, das Gerät bleibt im Konto. App zurücklegen und öffnen verbindet wieder.
- Ab 2.3.1 trennt `restart` über die Verbindung den Mac nicht mehr dauerhaft.
- „Alles entziehen“ geht auch hinaus, während eine Freigabe läuft oder die App beendet wird.
- Abbrechen wirkt auch direkt nach dem Start einer langen Aufgabe.
- Ein Sprachwechsel schließt die App nicht mehr.
- Über Datenschutz und AGB steht, von wann der gezeigte Text ist und wo die aktuelle Fassung steht.

## Update und Installation
- **Von 2.3.0:** in der App aktualisieren; Kopplung und Anmeldung bleiben. Dieses Update nicht als Befehl über die Verbindung starten. Schalte den Mac bei diesem Update nicht aus.
- **Von älteren Versionen:** die alte Version vollständig entfernen, dann neu installieren.
- Neu: ZIP laden, DMG öffnen, App nach „Programme“ ziehen. Die App ist nicht von Apple notarisiert.

Schritte: [Installation](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/blob/main/docs/INSTALLATION.md)

## Kompatibilität und Sicherheit
Apple Silicon ab macOS 13; Intel-Macs bleiben bei 2.2.4. Das Update-Manifest ist RSA-signiert. Prüfsumme (SHA-256): [SHA256SUMS-2.3.1.txt](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/blob/main/docs/SHA256SUMS-2.3.1.txt)

## English
- With the activity history off, it is no longer recorded which tool ran when. Recording can be switched in the app.
- A refused sign-in in the window names the reason, where known, and the next step.
- When the service refuses a device, the app names the next step; a device disabled in the customer account is shown as blocked.
- If GitHub's request limit or an unverifiable certificate stops the update check, the app says so.
- App deleted or in the Trash: the background service switches off after a few minutes, the device stays in the account. Put the app back and open it to reconnect.
- From 2.3.1, `restart` over the connection no longer leaves the Mac disconnected.
- “Revoke all” is also sent while an approval is running or the app is quitting.
- Cancel also works right after starting a long task.
- Changing the language no longer closes the app.
- Above the privacy policy and terms you see the date of the shown text and where the current version is.

From 2.3.0 update in the app; do not start this update as a command over the connection. Do not switch the Mac off during this update. From older versions remove the old version first. Apple silicon, macOS 13 or later, not notarised by Apple; updates are RSA-signed.

## Quellstand / Source

`50587c4d718a5c38903d0e6737b1ab762fa09855`
