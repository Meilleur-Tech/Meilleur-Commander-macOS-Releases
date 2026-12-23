# Fehlerbehebung · Meilleur Fabric Commander für macOS 2.2.14

**„Update“ in 2.2.4 schlägt fehl.** Erwartet: 2.2.4 lehnt 2.2.14 ab, ohne etwas zu ändern. Einmal neu installieren,
siehe [Installation](INSTALLATION.md).

**Bei jeder Anmeldung kommt eine Warnung der alten App.** Die alte App wurde noch einmal geöffnet. Sie löschen und die
Datei `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist` entfernen.

**„Der alte Client läuft noch und ließ sich nicht beenden.“** Den Mac neu starten und die neue App erneut öffnen.

**Kopplung gescheitert.** „Neuer Code“ wählen und im Browser erneut bestätigen.

**Support:** Einstellungen → Support & Rechtliches → „Diagnose kopieren“. Keine Passwörter oder Schlüssel mitschicken.

## English
The update from 2.2.4 is refused by design: install once from scratch. If the old app keeps warning at login, delete it and
remove `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist`. If the old client cannot be ended, restart the Mac.
If pairing fails, request a new code.
