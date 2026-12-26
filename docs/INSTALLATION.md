# Installation · Meilleur Fabric Commander für macOS 2.3.0

Voraussetzung: Mac mit Apple-Chip, macOS 13 oder neuer. Intel-Macs bleiben bei 2.2.4.

## Neu installieren
1. ZIP von der Release-Seite laden, entpacken, DMG öffnen.
2. „Meilleur Fabric Commander“ nach „Programme“ ziehen und öffnen.
3. Die App ist nicht von Apple notarisiert. Blockiert macOS den Start: Systemeinstellungen → Datenschutz & Sicherheit →
   „Dennoch öffnen“. Gatekeeper nicht global abschalten.
4. „Mit Konto anmelden“ wählen. Die App zeigt eine Adresse und einen Code; im Browser bestätigen, auch am Handy.
5. Festlegen, was die KI auf diesem Computer darf. Ohne Auswahl bleibt alles gesperrt.

Mit eigenem Gateway: „Eigenes Gateway verwenden“ wählen und die Kopplung bestätigen.

## Von 2.2.15
**In der App (erster Weg).** In der App „Einstellungen“ öffnen, unter „Update & Wartung“ erst „Auf Update prüfen“, dann
„Update installieren“. Nach dem Ende kann es rund eine Minute dauern, bis der Mac wieder verbunden ist; so lange nichts tun.
Anmeldung und Freigaben bleiben. Diesen Weg haben wir mit einem angemeldeten Konto geprüft, mit eigener Gateway-Kopplung nicht.

**Darüberziehen (zweiter Weg).** Zuerst in der Menüleiste „App beenden“, sonst lehnt der Finder das Ersetzen ab („in
Verwendung“). Dann die neue App über die alte in „Programme“ ziehen und öffnen. Kopplung und Anmeldung bleiben. Kommt die neue
Version nicht in Gang, holt die App den alten Stand zurück.

## Von 2.2.14 oder älter: alte Version entfernen, neu installieren
Nicht über die alte App ziehen, die neue führt dann nichts aus. 2.2.14 findet neue Versionen auch nicht selbst.
Kommst du von 2.2.4, gilt nicht diese Liste, sondern „Umstieg von 2.2.4“ weiter unten.

1. In der alten App „Logout / Gerät trennen“ und bestätigen.
2. In der Menüleiste „App beenden“.
3. „Meilleur Fabric Commander“ aus „Programme“ in den Papierkorb legen.
4. Im Finder „Gehe zu“ → „Gehe zum Ordner…“, `~/Library/Application Support` eingeben und den Ordner „Meilleur Client“
   in den Papierkorb legen.
5. Ebenso in `~/Library/LaunchAgents` und in `~/Library/Preferences` alle Dateien, die mit
   `live.meilleur.fabric-commander` beginnen.
6. Den Mac neu starten.
7. 2.3.0 installieren wie oben und neu anmelden oder neu koppeln. Freigaben neu wählen; macOS kann erneut nach Berechtigungen fragen.

Das alte Gerät bleibt in deinem Gateway eingetragen; du kannst es dort entfernen. Das lokale Protokoll der alten
Version wird mit dem Ordner gelöscht.

## Entfernen
Im Menü „Meilleur Fabric Commander entfernen…“. Vorausgewählt ist „Nur entfernen“ (bei eigenem Gateway „Entfernen“): Eine neue Installation nutzt die bisherige Anmeldung bzw.
Kopplung wieder, mit denselben Freigaben. „Entfernen und abmelden“ (nur mit Konto): Danach muss das Gerät neu angemeldet werden.
Gelingt das Abmelden nicht, wird trotzdem entfernt, und die App sagt, dass das Gerät noch im Konto stehen kann.

Zum Schluss „Meilleur Fabric Commander“ noch selbst aus „Programme“ in den Papierkorb legen.

## Zurück auf eine frühere Version
**Auf 2.2.15, nach einem Update in der App:** „Einstellungen“ → „Rollback“. Bleibt die App danach auf „Connecting“, „App beenden“
wählen und sie wieder öffnen. Anmeldung und Freigaben bleiben.

**Sonst** dieselben Schritte: in der App trennen, sie wie oben vollständig entfernen und die frühere Version neu installieren.
2.2.14 kennt die Anmeldung mit Konto nicht, sie verbindet sich nur mit einem eigenen Gateway.

## Umstieg von 2.2.4
Die alte App hieß „Meilleur Commander Client“. Nach diesen Schritten meldest du dich neu an oder koppelst neu.

1. In der alten App in der Menüleiste „App beenden“.
2. Im Finder „Gehe zu“ → „Gehe zum Ordner…“, `~/Library/LaunchAgents` eingeben und diese Dateien in den Papierkorb
   legen, soweit vorhanden: `com.meger.meilleur-client.plist`, `com.meger.meilleur-client-ui.plist` und
   `com.meger.meilleur-client-status.plist`.
3. Den Mac neu starten.
4. „Meilleur Commander Client“ aus „Programme“ in den Papierkorb legen.
5. In `~/Library/Application Support` den Ordner „Meilleur Client“ in den Papierkorb legen.
6. In `~/Library/Preferences` die Datei `com.meger.meilleur-commander-client.plist` in den Papierkorb legen.
7. 2.3.0 installieren wie oben, mit Konto anmelden oder neu koppeln und die Freigabe neu wählen. macOS kann erneut nach
   Berechtigungen fragen.

Das alte Gerät bleibt in deinem Gateway eingetragen; du kannst es dort entfernen. Der lokale Verlauf der alten Version
wird mit dem Ordner gelöscht.

## English
Apple silicon, macOS 13 or later. Download the ZIP, open the DMG, drag "Meilleur Fabric Commander" into Applications
and open it. The app is not notarised by Apple. If macOS blocks the start: System Settings → Privacy & Security →
"Open Anyway". Do not turn Gatekeeper off globally. Then choose "Sign in with account", confirm the code in the browser
and choose what the AI may do; without a choice everything stays blocked. With your own gateway choose
"Use my own gateway" and confirm the pairing.

**From 2.2.15, in the app (first way):** open “Settings” and under “Update & maintenance” choose “Check for updates”, then
“Install update”. After it finishes it can take about a minute until the Mac is connected again; just wait. Sign-in and
permissions stay. We checked this way with a signed-in account, not with a pairing to your own gateway.

**Or drag the new app over the old one (second way):** first choose “Quit app” in the menu bar, otherwise Finder refuses to
replace the app because it is in use. Then drag the new app over the old one and open it; pairing and sign-in stay. If the
new version does not start properly, the app brings the old one back.

**From 2.2.14 or older: remove the old version, then install.** Do not drag the new app over the old one, it then runs nothing.
1. In the old app choose "Sign out / disconnect device". 2. Choose "Quit app" in the menu bar. 3. Move
"Meilleur Fabric Commander" from Applications to the Trash. 4. In Finder choose Go → Go to Folder…, enter
`~/Library/Application Support` and trash the folder "Meilleur Client". 5. In `~/Library/LaunchAgents` and
`~/Library/Preferences` trash all files starting with `live.meilleur.fabric-commander`. 6. Restart the Mac. 7. Install
2.3.0, sign in or pair again and choose the permission again. The old device stays listed in your gateway; you can
remove it there. The old version's local history is deleted with the folder.

**Going back to 2.2.15 after an update in the app:** “Settings” → “Rollback”. If the app then stays on “Connecting”, choose
“Quit app” and open it again. Sign-in and permissions stay.

**Going back otherwise:** the same way: disconnect, remove the app completely, install the earlier version. 2.2.14 cannot sign in
with an account, it only connects to your own gateway.

**Coming from 2.2.4** (the old app was called "Meilleur Commander Client"; the list above is not for it): 1. Choose
"Quit app" in its menu bar menu. 2. In `~/Library/LaunchAgents` trash, where present,
`com.meger.meilleur-client.plist`, `com.meger.meilleur-client-ui.plist` and `com.meger.meilleur-client-status.plist`.
3. Restart the Mac. 4. Move "Meilleur Commander Client" from Applications to
the Trash. 5. In `~/Library/Application Support` trash the folder "Meilleur Client".
6. In `~/Library/Preferences` trash
`com.meger.meilleur-commander-client.plist`. 7. Install 2.3.0, sign in or pair again and choose the permission again.
The old device stays listed in your gateway; the old local history is deleted with the folder.

To remove the client choose "Remove Meilleur Fabric Commander…". Preselected is "Remove only" (with your own gateway "Remove"): a new installation uses the existing
sign-in or pairing again, with the same approvals. "Remove and sign out" (account only): the device has to be signed in again afterwards. If signing out does not work,
the client is removed anyway and the app says that your account may still list the device.
Finally move "Meilleur Fabric Commander" from Applications to the Trash yourself.
