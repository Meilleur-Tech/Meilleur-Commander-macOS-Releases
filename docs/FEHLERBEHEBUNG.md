# Fehlerbehebung · Meilleur Fabric Commander für macOS 2.3.0

**2.2.14 meldet „aktuell“, obwohl es 2.3.0 gibt.** Die alte Version entfernen und neu installieren, siehe
[Installation](INSTALLATION.md).

**Nach dem Darüberziehen läuft nichts, die App verlangt ein Update über das Gateway.** Die App vollständig entfernen
und neu installieren, die Schritte stehen unter [Installation](INSTALLATION.md).

**Der Mac ist nicht erreichbar.** In der Übersicht „Einschalten“ wählen. Neustart und Update heben ein selbst gesetztes „Aus“
nicht auf.

**Update oder Rückweg nicht von der KI starten lassen, sondern in der App.** Dabei wird der Hintergrunddienst neu
gestartet, und ein von der KI gestarteter Befehl läuft in genau diesem Dienst. Ist der Mac danach nicht erreichbar:
„App beenden“ wählen und die App wieder öffnen. Erscheint „Meilleur Fabric Commander Installation benötigt
Aufmerksamkeit“, „Wiederherstellen“ wählen. Anmeldung und Freigaben bleiben.

**Nach „Rollback“ auf 2.2.15 bleibt die App auf „Connecting“.** „App beenden“ wählen und die App wieder öffnen.

**Nach dem Wechsel der Sprache ist die App zu.** Die App wieder öffnen, die neue Sprache ist gespeichert. Die Verbindung läuft weiter.

**Bricht „Update installieren“ in 2.2.15 ab,** kommt der alte Stand zurück. Die neue App über die alte ziehen; sie wartet
länger auf den Start.

**`local_access_ai_widening_refused`.** Ein von der KI gestarteter Befehl wollte die Freigabe erweitern. Die Freigabe selbst in der App ändern.

**„Noch nicht bestätigt. Bis dahin ist nichts freigegeben.“** Internetverbindung prüfen, dann „Erneut senden“, wenn der
Knopf erscheint.

**„Dieses Gerät oder das Konto ist gesperrt.“** An den Support wenden. Nach dem Entsperren verbindet sich die App wieder.

**„Dieses Gerät wurde gesperrt.“** „Logout / Gerät trennen“ wählen und neu verbinden. Bleibt es dabei, an den Support
wenden.

**„Update“ in 2.2.4 schlägt fehl.** Erwartet: 2.2.4 lehnt das neue Paket ab, ohne etwas zu ändern. Den Schritten
„Umstieg von 2.2.4“ in der [Installation](INSTALLATION.md) folgen.

**Bei jeder Anmeldung kommt eine Warnung der alten App.** Die alte App wurde noch einmal geöffnet. Sie löschen und die
Datei `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist` entfernen.

**„Der alte Client läuft noch und ließ sich nicht beenden.“** Den Mac neu starten und die neue App erneut öffnen.

**Kopplung gescheitert.** „Neuer Code“ wählen und im Browser erneut bestätigen.

**Anmeldung hängt nach einem Abbruch.** „Logout / Gerät trennen“ wählen und neu verbinden.

**Zurück auf 2.2.14.** Die installierte Version vollständig entfernen und 2.2.14 neu installieren, siehe
[Installation](INSTALLATION.md). 2.2.14 kennt die Anmeldung mit Konto nicht.

**Support:** Einstellungen → Support & Rechtliches → „Diagnose kopieren“. Keine Passwörter oder Schlüssel mitschicken.

## English
2.2.14 says it is up to date although 2.3.0 exists, or the app runs nothing after dragging it over the old one: remove
it completely and install again, see [Installation](INSTALLATION.md). “Not confirmed yet”: check the
connection, then “Send again” if the button is shown. “This device or the account is blocked”: contact support.
“This device has been blocked”: choose “Sign out / disconnect device” and connect again; if it stays, contact support.
The update from 2.2.4 is refused by design: follow “Coming from 2.2.4” in the installation guide. If the old app keeps warning at login, delete it and
remove `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist`. If the old client cannot be ended, restart the Mac.
If pairing fails, request a new code. If sign-in is stuck after a cancelled attempt, disconnect and connect again.
Going back to 2.2.14: remove the installed version completely and install 2.2.14; it cannot sign in with an account.
Support: Settings → Support & legal → “Copy diagnostics”. Do not send passwords or keys.

**`local_access_ai_widening_refused`.** A command started by the AI tried to widen the permission. Change the permission
yourself in the app.

**Do not let the AI start an update or a rollback; use the app.** Both restart the background service, and a command
started by the AI runs inside that very service. If the Mac cannot be reached afterwards: choose “Quit app” and open
the app again. If “Meilleur Fabric Commander installation needs attention” appears, choose “Recover”. Sign-in and
permissions are kept.

**After “Rollback” to 2.2.15 the app stays on “Connecting”.** Choose “Quit app” and open the app again.

**The app closes after changing the language.** Open it again; the new language is saved. The connection keeps running.
