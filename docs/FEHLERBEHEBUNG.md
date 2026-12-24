# Fehlerbehebung · Meilleur Fabric Commander für macOS 2.2.15

**2.2.14 meldet „aktuell“, obwohl es 2.2.15 gibt.** Die alte Version entfernen und neu installieren, siehe
[Installation](INSTALLATION.md).

**Nach dem Darüberziehen läuft nichts, die App verlangt ein Update über das Gateway.** Die App vollständig entfernen
und neu installieren, die Schritte stehen unter [Installation](INSTALLATION.md).

**„Noch nicht bestätigt. Bis dahin ist nichts freigegeben.“** Internetverbindung prüfen, dann „Erneut senden“, wenn der
Knopf erscheint.

**„Dieses Gerät oder das Konto ist gesperrt.“** An den Support wenden. Nach dem Entsperren verbindet sich die App wieder.

**„Dieses Gerät wurde gesperrt.“** „Logout / Gerät trennen“ wählen und neu verbinden. Bleibt es dabei, an den Support
wenden.

**„Update“ in 2.2.4 schlägt fehl.** Erwartet: 2.2.4 lehnt das neue Paket ab, ohne etwas zu ändern. Einmal neu
installieren, siehe [Installation](INSTALLATION.md).

**Bei jeder Anmeldung kommt eine Warnung der alten App.** Die alte App wurde noch einmal geöffnet. Sie löschen und die
Datei `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist` entfernen.

**„Der alte Client läuft noch und ließ sich nicht beenden.“** Den Mac neu starten und die neue App erneut öffnen.

**Kopplung gescheitert.** „Neuer Code“ wählen und im Browser erneut bestätigen.

**Anmeldung hängt nach einem Abbruch.** „Logout / Gerät trennen“ wählen und neu verbinden.

**Zurück auf 2.2.14.** Die installierte Version vollständig entfernen und 2.2.14 neu installieren, siehe
[Installation](INSTALLATION.md). 2.2.14 kennt die Anmeldung mit Konto nicht.

**Support:** Einstellungen → Support & Rechtliches → „Diagnose kopieren“. Keine Passwörter oder Schlüssel mitschicken.

## English
2.2.14 says it is up to date although 2.2.15 exists, or the app runs nothing after dragging it over the old one: remove
it completely and install again, see [Installation](INSTALLATION.md). “Not confirmed yet”: check the
connection, then “Send again” if the button is shown. “This device or the account is blocked”: contact support.
“This device has been blocked”: choose “Sign out / disconnect device” and connect again; if it stays, contact support.
The update from 2.2.4 is refused by design: install once from scratch. If the old app keeps warning at login, delete it and
remove `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist`. If the old client cannot be ended, restart the Mac.
If pairing fails, request a new code. If sign-in is stuck after a cancelled attempt, disconnect and connect again.
Going back to 2.2.14: remove the installed version completely and install 2.2.14; it cannot sign in with an account.
Support: Settings → Support & legal → “Copy diagnostics”. Do not send passwords or keys.
