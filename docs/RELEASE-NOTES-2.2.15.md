# Meilleur Fabric Commander für macOS 2.2.15 (Apple Silicon)

Source-Stand: `9028f22234685c7c0f7cb91294eadd1d25641792`

## Neu: mit dem Konto anmelden
- In der App „Mit Konto anmelden“ wählen und den angezeigten Code im Browser bestätigen, auch am Handy.
- Danach fragt die App, was die KI auf diesem Computer darf:
  - **Nur Status ansehen:** unter anderem Rechnername, Benutzername und Betriebssystem. Geändert wird nichts.
  - **Auch Dateien und Befehle:** Die KI kann mit deinen Rechten Dateien lesen, ändern und löschen und Befehle ausführen.
  - **Später:** Ohne Auswahl bleibt alles gesperrt.
- Die Freigabe lässt sich ändern oder entziehen. Schon laufende Befehle werden durch das Entziehen nicht beendet.
- Mit eigenem Gateway: „Eigenes Gateway verwenden“.

## Behoben
- Eine Geräte- oder Kontosperre wird angezeigt.
- Nach abgebrochener Anmeldung oder „Logout / Gerät trennen“ kann man neu verbinden.
- Beendete Aufträge blockieren keine neuen; ihr Status und ihre Ausgabe werden nach 24 Stunden entfernt.
- Große Teile von Dateien kommen an.
- Updates werden im öffentlichen Kanal gesucht. Eine gescheiterte Suche zeigt nicht „aktuell“.

## Von 2.2.14: neu installieren
2.2.14 meldet „aktuell“, obwohl es 2.2.15 gibt. Die alte Version vollständig entfernen, 2.2.15 installieren und neu
anmelden. **Nicht darüberziehen.** Die Schritte stehen unter [Installation](INSTALLATION.md). Ab 2.2.15 findet die App
neue Versionen wieder selbst.

## Umstieg von 2.2.4 und zurück
Siehe [Installation](INSTALLATION.md).

## Kompatibilität und Sicherheit
Apple Silicon ab macOS 13; Intel-Macs bleiben bei 2.2.4. Signiertes Update-Manifest (RSA), Prüfsumme liegt bei.
Die App ist nicht von Apple notarisiert.

---

# Meilleur Fabric Commander for macOS 2.2.15 (Apple silicon)

## New: sign in with your account
- Choose “Sign in with account” in the app and confirm the code in the browser, also on your phone.
- The app then asks what the AI may do on this computer:
  - **Only view status:** among other things computer name, user name and operating system. Nothing is changed.
  - **Files and commands too:** the AI can read, change and delete files and run commands with your rights.
  - **Later:** without a choice everything stays blocked.
- You can change or withdraw the permission. Withdrawing does not end commands that are already running.
- With your own gateway: “Use my own gateway”.

## Fixed
- A blocked device or account is shown.
- After a cancelled sign-in or “Sign out / disconnect device” you can connect again.
- Finished jobs no longer block new ones; their status and output are removed after 24 hours.
- Large parts of files arrive.
- Updates are looked up in the public channel. A failed check does not say “up to date”.

## From 2.2.14: install again
2.2.14 says it is up to date although 2.2.15 exists. Remove the old version completely, install 2.2.15 and sign in
again. **Do not drag it over the old app.** The steps are in [Installation](INSTALLATION.md). From 2.2.15 on the app
finds new versions itself again.

## Switching from 2.2.4 and going back
See [Installation](INSTALLATION.md).

## Compatibility and security
Apple silicon, macOS 13 or later; Intel Macs stay on 2.2.4. Signed update manifest (RSA), a checksum is provided.
The app is not notarised by Apple.
