# Meilleur Fabric Commander für macOS 2.3.0 (Apple Silicon)

## Neu und geändert
- Ist der Mac an einem Konto angemeldet, heißt die Verbindung „Meilleur-Konto“. Ohne eigenes Gateway führt jeder Weg zum Verbinden in die Anmeldung; eine Gateway-Adresse wird nicht mehr verlangt. Zustände stehen als Wörter da.
- Die Anmeldung schaltet „Dieser Mac ist erreichbar“ ein. Schaltest du ihn aus, schalten Neustart und Update ihn nicht wieder ein; die Übersicht hat dafür „Einschalten“. Ausnahme beim Update von 2.2.15: Hatte dort das Ausschalten nicht gegriffen, kann der Mac erreichbar sein, bis die neue App läuft.
- Trennen, Neustart und Rollback melden sich in Sätzen. Rollback fragt vorher und geht nur, wenn es eine Vorversion gibt.
- Neu: „Meilleur Fabric Commander entfernen…“. Vorausgewählt ist „Nur entfernen“ (bei eigenem Gateway „Entfernen“): Eine neue Installation nutzt die bisherige Anmeldung bzw. Kopplung wieder, mit denselben Freigaben. „Entfernen und abmelden“ (nur mit Konto): Danach muss das Gerät neu angemeldet werden. Gelingt das Abmelden nicht, wird trotzdem entfernt, und die App sagt, dass das Gerät noch im Konto stehen kann. Läuft gerade ein Update oder lässt sich die Verbindung nicht beenden, wird nichts entfernt. Die App selbst legst du danach in den Papierkorb.
- Versucht ein von der KI gestarteter Befehl, die Freigabe zu erweitern, wird das abgelehnt; Entziehen geht weiter. Das schützt gegen den direkten Weg, nicht gegen Absicht: Wer Befehle oder Dateien auf dem ganzen Rechner freigibt, gibt die Rechte des Benutzerkontos.
- Die Rechtstexte in der App entsprechen denen der Website.

## Update und Installation
- **Von 2.2.15:** die alte App zuerst beenden, dann die neue über die alte ziehen; Kopplung und Anmeldung bleiben. Kommt die neue Version nicht in Gang, wird der alte Stand zurückgeholt.
- **Von 2.2.14 oder älter:** die alte Version vollständig entfernen, dann neu installieren. Nicht darüberziehen. Von 2.2.4 gelten eigene Schritte, siehe Installation.
- Neu: ZIP laden, DMG öffnen, App nach „Programme“ ziehen. Die App ist nicht von Apple notarisiert. Blockiert macOS den Start: Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“.

Schritte, auch zurück auf eine frühere Version: [Installation](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/blob/main/docs/INSTALLATION.md)

## Kompatibilität und Sicherheit
Apple Silicon ab macOS 13; Intel-Macs bleiben bei 2.2.4. Das Update-Manifest ist RSA-signiert. Prüfsumme (SHA-256): [SHA256SUMS-2.3.0.txt](https://github.com/Meilleur-Tech/Meilleur-Commander-macOS-Releases/blob/main/docs/SHA256SUMS-2.3.0.txt)

## English
A Mac signed in to an account shows “Meilleur account”; a gateway address is no longer asked for.
Signing in makes this Mac reachable. If you switch it off, a restart or an update does not switch it on again. Exception when updating from 2.2.15: if switching off did not take effect there, this Mac may be reachable until the new app is running.
You can remove the client from the menu. Preselected is “Remove only” (with your own gateway “Remove”): a new installation uses the existing sign-in or pairing again, with the same approvals. Nothing is removed while an update is running or if the connection cannot be stopped.
A command started by the AI is refused when it tries to widen the permission. This guards the direct way, not intent.
From 2.2.15 quit the old app, then drag the new one over it. From 2.2.14 or older remove it completely first; 2.2.4 has its own steps in the installation guide. Apple silicon, macOS 13 or later, not notarised by Apple; updates are RSA-signed.

Source-Stand: `859c5ded677b9ff6d00e7c7bfd15754e02051522`
