XENO PWA – Starter (Beta)

Dies ist ein installierbarer Web-App-Starter, noch keine veröffentlichte App.

1. Öffne config.js und trage Project URL und den sb_publishable_... Schlüssel ein.
   Niemals einen service_role- oder Secret-Key in die App eintragen.
2. In Supabase muss Authentication > Providers > Email so eingestellt sein,
   dass für diesen Test keine E-Mail-Bestätigung verlangt wird.
3. Die App verwendet Supabase Auth mit einem internen Alias
   username@xeno-user.example.com, damit Benutzer sich per Benutzername anmelden.
4. Lade alle Dateien auf einen statischen HTTPS-Host (z.B. GitHub Pages).
5. iPhone: Website in Safari öffnen > Teilen > Zum Home-Bildschirm.
   Android: Website in Chrome öffnen > Menü > App installieren.

Beta-Einschränkungen: Anrufe brauchen HTTPS, Mikrofon-/Kamerarechte und für
zuverlässige Verbindungen oft einen TURN-Server. Vor öffentlichem Einsatz sind
Anrufannahme/Abbruch, Missbrauchsschutz, Datenschutz und Sicherheit weiter zu härten.
Es gibt noch keine Push-Mitteilungen, Profilbilder oder Ende-zu-Ende-Verschlüsselung.
