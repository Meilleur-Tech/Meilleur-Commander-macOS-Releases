# Installation · Meilleur Fabric Commander für macOS 2.3.1

Voraussetzung: Mac mit Apple-Chip, macOS 13 oder neuer. Intel-Macs bleiben bei 2.2.4.

## Neu installieren
1. ZIP von der Release-Seite laden, entpacken, DMG öffnen.
2. „Meilleur Fabric Commander“ nach „Programme“ ziehen und öffnen.
3. Die App ist nicht von Apple notarisiert. Blockiert macOS den Start: Systemeinstellungen → Datenschutz & Sicherheit →
   „Dennoch öffnen“. Gatekeeper nicht global abschalten.
4. „Mit Konto anmelden“ wählen. Die App zeigt eine Adresse und einen Code; im Browser bestätigen, auch am Handy.
5. Festlegen, was die KI auf diesem Computer darf. Ohne Auswahl bleibt alles gesperrt.

Mit eigenem Gateway: „Eigenes Gateway verwenden“ wählen und die Kopplung bestätigen.

## Von 2.3.0: in der App aktualisieren
In der App „Update installieren“ wählen. Kopplung und Anmeldung bleiben. Dieses Update bitte nicht als Befehl
über die Verbindung starten.

## Von einer Version vor 2.3.0: alte Version entfernen, neu installieren
Nicht über die alte App ziehen, sondern sie zuerst entfernen.
Kommst du von 2.2.4, gilt nicht diese Liste, sondern „Umstieg von 2.2.4“ weiter unten.

1. In der alten App „Logout / Gerät trennen“ und bestätigen.
2. In der Menüleiste „App beenden“.
3. „Meilleur Fabric Commander“ aus „Programme“ in den Papierkorb legen.
4. Im Finder „Gehe zu“ → „Gehe zum Ordner…“, `~/Library/Application Support` eingeben und den Ordner „Meilleur Client“
   in den Papierkorb legen.
5. Ebenso in `~/Library/LaunchAgents` und in `~/Library/Preferences` alle Dateien, die mit
   `live.meilleur.fabric-commander` beginnen.
6. Den Mac neu starten.
7. 2.3.1 installieren wie oben und neu anmelden oder neu koppeln. Freigaben neu wählen; macOS kann erneut nach Berechtigungen fragen.

Das alte Gerät bleibt in deinem Gateway eingetragen; du kannst es dort entfernen. Das lokale Protokoll der alten
Version wird mit dem Ordner gelöscht.

## Entfernen
Im Menü „Meilleur Fabric Commander entfernen…“. Vorausgewählt ist „Nur entfernen“ (bei eigenem Gateway „Entfernen“): Eine neue Installation nutzt die bisherige Anmeldung bzw.
Kopplung wieder, mit denselben Freigaben. „Entfernen und abmelden“ (nur mit Konto): Danach muss das Gerät neu angemeldet werden.
Gelingt das Abmelden nicht, wird trotzdem entfernt, und die App sagt, dass das Gerät noch im Konto stehen kann.

Zum Schluss „Meilleur Fabric Commander“ noch selbst aus „Programme“ in den Papierkorb legen.

Legst du die App nur in den Papierkorb, schaltet sich der Hintergrunddienst nach einigen Minuten selbst ab. Das Gerät
bleibt im Konto. Dieselbe oder eine neuere Version nach „Programme“ legen und öffnen verbindet wieder.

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
7. 2.3.1 installieren wie oben, mit Konto anmelden oder neu koppeln und die Freigabe neu wählen. macOS kann erneut nach
   Berechtigungen fragen.

Das alte Gerät bleibt in deinem Gateway eingetragen; du kannst es dort entfernen. Der lokale Verlauf der alten Version
wird mit dem Ordner gelöscht.

## English
Apple silicon, macOS 13 or later. Download the ZIP, open the DMG, drag "Meilleur Fabric Commander" into Applications
and open it. The app is not notarised by Apple. If macOS blocks the start: System Settings → Privacy & Security →
"Open Anyway". Do not turn Gatekeeper off globally. Then choose "Sign in with account", confirm the code in the browser
and choose what the AI may do; without a choice everything stays blocked. With your own gateway choose
"Use my own gateway" and confirm the pairing.

**From 2.3.0:** choose “Install update” in the app; pairing and sign-in stay. Do not start this update as a
command over the connection.

**From a version before 2.3.0: remove the old version, then install.** Do not drag the new app over the old one.
1. In the old app choose "Sign out / disconnect device". 2. Choose "Quit app" in the menu bar. 3. Move
"Meilleur Fabric Commander" from Applications to the Trash. 4. In Finder choose Go → Go to Folder…, enter
`~/Library/Application Support` and trash the folder "Meilleur Client". 5. In `~/Library/LaunchAgents` and
`~/Library/Preferences` trash all files starting with `live.meilleur.fabric-commander`. 6. Restart the Mac. 7. Install
2.3.1, sign in or pair again and choose the permission again. The old device stays listed in your gateway; you can
remove it there. The old version's local history is deleted with the folder.

**Coming from 2.2.4** (the old app was called "Meilleur Commander Client"; the list above is not for it): 1. Choose
"Quit app" in its menu bar menu. 2. In `~/Library/LaunchAgents` trash, where present,
`com.meger.meilleur-client.plist`, `com.meger.meilleur-client-ui.plist` and `com.meger.meilleur-client-status.plist`.
3. Restart the Mac. 4. Move "Meilleur Commander Client" from Applications to
the Trash. 5. In `~/Library/Application Support` trash the folder "Meilleur Client".
6. In `~/Library/Preferences` trash
`com.meger.meilleur-commander-client.plist`. 7. Install 2.3.1, sign in or pair again and choose the permission again.
The old device stays listed in your gateway; the old local history is deleted with the folder.

To remove the client choose "Remove Meilleur Fabric Commander…". Preselected is "Remove only" (with your own gateway "Remove"): a new installation uses the existing
sign-in or pairing again, with the same approvals. "Remove and sign out" (account only): the device has to be signed in again afterwards. If signing out does not work,
the client is removed anyway and the app says that your account may still list the device.
Finally move "Meilleur Fabric Commander" from Applications to the Trash yourself.

If you only move the app to the Trash, the background service switches itself off after a few minutes. The device
stays in the account. Put the same or a newer version into Applications and open it to reconnect.
