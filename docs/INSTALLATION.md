# Installation · Meilleur Fabric Commander für macOS 2.2.15

Voraussetzung: Mac mit Apple-Chip, macOS 13 oder neuer. Intel-Macs bleiben bei 2.2.4.

## Neu installieren
1. ZIP von der Release-Seite laden, entpacken, DMG öffnen.
2. „Meilleur Fabric Commander“ nach „Programme“ ziehen und öffnen.
3. Die App ist nicht von Apple notarisiert. Blockiert macOS den Start: Systemeinstellungen → Datenschutz & Sicherheit →
   „Dennoch öffnen“. Gatekeeper nicht global abschalten.
4. „Mit Konto anmelden“ wählen. Die App zeigt eine Adresse und einen Code; im Browser bestätigen, auch am Handy.
5. Festlegen, was die KI auf diesem Computer darf. Ohne Auswahl bleibt alles gesperrt.

Mit eigenem Gateway: „Eigenes Gateway verwenden“ wählen und die Kopplung bestätigen.

## Von 2.2.14: alte Version entfernen, neu installieren
Nicht über die alte App ziehen, die neue führt dann nichts aus. Die alte Version findet 2.2.15 auch nicht selbst.

1. In der alten App „Logout / Gerät trennen“ und bestätigen.
2. In der Menüleiste „App beenden“.
3. „Meilleur Fabric Commander“ aus „Programme“ in den Papierkorb legen.
4. Im Finder „Gehe zu“ → „Gehe zum Ordner…“, `~/Library/Application Support` eingeben und den Ordner „Meilleur Client“
   in den Papierkorb legen.
5. Ebenso in `~/Library/LaunchAgents` und in `~/Library/Preferences` alle Dateien, die mit
   `live.meilleur.fabric-commander` beginnen.
6. Den Mac neu starten.
7. 2.2.15 installieren wie oben und neu anmelden oder neu koppeln. Freigaben neu wählen; macOS kann erneut nach Berechtigungen fragen.

Das alte Gerät bleibt in deinem Gateway eingetragen; du kannst es dort entfernen. Das lokale Protokoll der alten
Version wird mit dem Ordner gelöscht.

## Zurück auf eine frühere Version
Dieselben Schritte: in der App trennen, sie wie oben vollständig entfernen und die frühere Version neu installieren.
2.2.14 kennt die Anmeldung mit Konto nicht, sie verbindet sich nur mit einem eigenen Gateway.

## Umstieg von 2.2.4
1. Die alte App „Meilleur Commander Client“ über die Menüleiste beenden.
2. Sie aus „Programme“ löschen und nicht mehr öffnen.
3. „Meilleur Fabric Commander“ installieren wie oben. Die Kopplung bleibt, macOS fragt Berechtigungen einmal neu.

## English
Apple silicon, macOS 13 or later. Download the ZIP, open the DMG, drag "Meilleur Fabric Commander" into Applications
and open it. The app is not notarised by Apple. If macOS blocks the start: System Settings → Privacy & Security →
"Open Anyway". Do not turn Gatekeeper off globally. Then choose "Sign in with account", confirm the code in the browser
and choose what the AI may do; without a choice everything stays blocked. With your own gateway choose
"Use my own gateway" and confirm the pairing.

**From 2.2.14: remove the old version, then install.** Do not drag the new app over the old one, it then runs nothing.
1. In the old app choose "Sign out / disconnect device". 2. Choose "Quit app" in the menu bar. 3. Move
"Meilleur Fabric Commander" from Applications to the Trash. 4. In Finder choose Go → Go to Folder…, enter
`~/Library/Application Support` and trash the folder "Meilleur Client". 5. In `~/Library/LaunchAgents` and
`~/Library/Preferences` trash all files starting with `live.meilleur.fabric-commander`. 6. Restart the Mac. 7. Install
2.2.15, sign in or pair again and choose the permission again. The old device stays listed in your gateway; you can
remove it there. The old version's local history is deleted with the folder.

**Going back:** the same way: disconnect, remove the app completely, install the earlier version. 2.2.14 cannot sign in
with an account, it only connects to your own gateway.

Coming from 2.2.4: quit the old app "Meilleur Commander Client", delete it, do not open it again, then install the new
one. Your pairing is kept and macOS asks for permissions once again.
