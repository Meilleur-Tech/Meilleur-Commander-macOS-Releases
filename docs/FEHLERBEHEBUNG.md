# Fehlerbehebung · Meilleur Fabric Commander für macOS 2.3.1

**Eine alte Version meldet „aktuell“, obwohl es 2.3.1 gibt.** Die alte Version entfernen und neu installieren, siehe
[Installation](INSTALLATION.md).

**Nach dem Darüberziehen läuft nichts, die App verlangt ein Update über das Gateway.** Die App vollständig entfernen
und neu installieren, die Schritte stehen unter [Installation](INSTALLATION.md).

**Der Mac ist nicht erreichbar.** In der Übersicht „Einschalten“ wählen. Neustart und Update heben ein selbst gesetztes „Aus“
nicht auf.

**`local_access_ai_widening_refused`.** Ein von der KI gestarteter Befehl wollte die Freigabe erweitern. Die Freigabe selbst in der App ändern.

**„Noch nicht bestätigt. Bis dahin ist nichts freigegeben.“** Internetverbindung prüfen. Wartet ein Entzug: „Erneut senden“.
Wartet eine Freigabe: „Freigabe wählen“ und neu entscheiden.

**„Dieses Gerät oder das Konto ist gesperrt.“** Im Kundenportal unter https://commander.meilleur.live nachsehen, sonst an
den Support wenden. Wurde das Gerät im Portal deaktiviert, „Logout / Gerät trennen“ wählen und neu anmelden.

**„Update“ in 2.2.4 schlägt fehl.** Erwartet: 2.2.4 lehnt das neue Paket ab, ohne etwas zu ändern. Den Schritten
„Umstieg von 2.2.4“ in der [Installation](INSTALLATION.md) folgen.

**Bei jeder Anmeldung kommt eine Warnung der alten App.** Die alte App wurde noch einmal geöffnet. Sie löschen und die
Datei `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist` entfernen.

**„Der alte Client läuft noch und ließ sich nicht beenden.“** Den Mac neu starten und die neue App erneut öffnen.

**Kopplung gescheitert.** „Neuer Code“ wählen und im Browser erneut bestätigen.

**Anmeldung hängt nach einem Abbruch.** „Logout / Gerät trennen“ wählen und neu verbinden.

**Nach der Anmeldung im Browser passiert nichts?** Schieb das Hauptfenster der App zur Seite. Dahinter kann das
Anmeldefenster mit einer Meldung liegen, zum Beispiel „Der Code ist abgelaufen.“ Dann neu anmelden.

**Die App liegt im Papierkorb, das Gerät ist noch verbunden.** Der Dienst schaltet sich erst nach einigen Minuten ab.
Eine App, die auf ein anderes Laufwerk verschoben wurde und nicht läuft, zählt als gelöscht.

**„Diese Version kann die Installation auf diesem Mac nicht ersetzen.“** Die aktuelle Version herunterladen und
installieren.

Bleibt die App nach einem Stromausfall auf „Nicht verbunden“ und scheitern Anmelden oder Update: erst „Logout / Gerät trennen“ wählen, dann aktualisieren, dann neu verbinden (neu anmelden bzw. neu koppeln).

**Support:** Einstellungen → Support & Rechtliches → „Diagnose kopieren“. Keine Passwörter oder Schlüssel mitschicken.

## English
An old version says it is up to date although 2.3.1 exists, or the app runs nothing after dragging it over the old one: remove
it completely and install again, see [Installation](INSTALLATION.md). “Not confirmed yet”: check the
connection, then “Send again” (a waiting removal) or “Choose access” (a waiting approval). “This device or the account is blocked”: check the customer portal at https://commander.meilleur.live, otherwise contact support. If the device was disabled in the portal, choose “Sign out / disconnect device” and sign in again.
The update from 2.2.4 is refused by design: follow “Coming from 2.2.4” in the installation guide. If the old app keeps warning at login, delete it and
remove `~/Library/LaunchAgents/com.meger.meilleur-client-ui.plist`. If the old client cannot be ended, restart the Mac.
If the app stays on “Not connected” after a power cut and signing in or updating fails: first choose “Sign out / disconnect device”, then update, then connect again (sign in or pair again).
If pairing fails, request a new code. If sign-in is stuck after a cancelled attempt, disconnect and connect again.
Nothing happens after signing in in the browser? Move the app's main window aside. The sign-in window may be behind it
with a message, for example “The code has expired.” Then sign in again.
**`local_access_ai_widening_refused`.** A command started by the AI tried to widen the permission. Change the permission
yourself in the app.

**The app is in the Trash and the device still shows connected.** The service switches off only after a few minutes. An app moved to another drive and not running counts as deleted.

**“This version cannot replace the installation on this Mac.”** Download the current version and install it.

Support: Settings → Support & legal → “Copy diagnostics”. Do not send passwords or keys.
