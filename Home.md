# Rusher-Website

Gaming, Coding & Streaming Community in PHP, MySQL, CSS & JS

Live-Seite: https://forum.rusher2510.de/
Releases: https://github.com/xxspobbixx/rusher-website/releases

## Aktuelle Version: v8.9.0

v8.9.0 bringt die **Profil-Galerie** mit eigenen Alben, Multi-Upload, Likes, Kommentaren und Melde-Funktion, einen **Profilbild-Editor** mit Vorschau, Zuschneiden, Zoom und Drehen (auch fürs Banner) und kompakte Shop-Karten auf dem Handy.

v8.8.0 macht den **Punkte-Shop wie Discords Profil-Shop**: Tabs Start, Avatar-Dekorationen, Profil-Effekte, Namensschilder, Bundles und Exklusives, Kollektions- und Featured-Reihen, Karten mit Kollektions-Farbe und Live-Vorschau am eigenen Profil (Deko, Rahmen, Namensschild, Effekt), Shop als Overlay direkt aus dem Profil und neue Effekte (Neon-Glühen, Regenbogen-Rahmen, Konfetti, Feuer, Matrix).

v8.7.0 bringt **101 Badges** (74 neue verdienbare) in 13 Kategorien mit Stufen Bronze/Silber/Gold/Diamant, Fortschritt und Showcase im Profil, dazu einen **Live-Chat-Feed** auf der Startseite und **Benachrichtigungen** für Shop-Käufe und Geschenke.

v8.6.0 baut den **Punkte-Shop** neu: Guthaben und Level/XP-Fortschritt oben, Filter (Alle, Rahmen, Titel, Effekte, Bundles), Karten mit Vorschau, Seltenheit und Preis, Live-Vorschau und Kauf-Dialog mit Fortschritt zum nächsten Item, Geschenke an andere Mitglieder und die neuen Kollektionen Matrix, Eis, Kosmos und Pirat.

v8.5.0 hat die **Startseite** neu gestaltet: Minecraft-Server- und Discord-Status-Karten ganz oben, neuer Hero mit Statistiken, kompaktes Live-Dashboard mit Tabs (Forum, Clips, Chat), Schnellzugriff-Kacheln, Event-Countdown, Punkte-Rangliste und Community-Statistiken.

v8.4.0 hat das **Weihnachts-Theme** modernisiert (Tannengrün/Rot/Gold, Girlande, Merry-Christmas-Schriftzug, klickbare Glaskugeln, sanfter Schnee) und die Profil-Dekorationen ergänzt (Rahmen, Namensschild, Effekte, Bundle-Angebote, Shop-Kategorien, Geschenke).

Davor kamen u. a.: Clips-Feed im TikTok-Stil mit Video-Stories (v8.3), standardisierte Melde-Gründe mit Vorschau-Karten und Verwarnungen (v8.2), PWA-Installierbarkeit (v8.1), Profil-Dekorationen im Discord-Stil (v8.0), Minecraft-Playerheads und Shop (v7.x).

## Installation

1. ZIP des gewünschten Releases herunterladen und auf den Webspace entpacken.
2. Im Browser `install/` aufrufen (5 Schritte: Willkommen, System-Check, Datenbank, Seite & Admin, Fertig).
3. Nach der Installation wird die Datei `storage/installed.lock` angelegt – der Installer sperrt sich selbst. Reparatur/Update über `install/?repair=1`.
4. Eigene `includes/config.php` bei Updates NIEMALS überschreiben.
5. Demo-Inhalte bei Updates im Installer NICHT anhaken, sonst werden Demo-Daten zurückgesetzt.

Voraussetzungen: PHP 8, MySQL, php-zip und php-curl.

## Update

Ein-Klick über den Update-Manager: Admin-Panel → System → Update. Ein verfügbares GitHub-Release wird automatisch erkannt, inklusive Datenbank-Backup und Migrationen. Danach hart neu laden (Strg+F5).

Manuell: ZIP entpacken, Dateien drüber kopieren (eigene `includes/config.php` nicht überschreiben), dann `install/?repair=1` aufrufen und ohne Demo-Inhalte durchlaufen lassen.

## Funktionen im Überblick

Mitglieder: Registrierung mit E-Mail-Bestätigung und Captcha-Auswahl, Discord-Profile mit Banner und Rahmen, Forum, Clips-Feed, Live-Chat, Punkte, Badges, Shop, Events, Umfragen, Suche, Benachrichtigungen, 2FA, Dark-/Light-Theme.

Admin: modernes Admin-Panel mit Statistik, Mitgliederverwaltung mit Gruppen und Berechtigungen, Moderation mit Melde-System und Verwarnungen, Einstellungen, Design- und Theme-Verwaltung, Diagnose, Backup und Ein-Klick-Update.

## Sicherheit

- 2FA (TOTP) für Admin (empfohlen, bitte einrichten) und optional für Mitglieder, Login-Sperre nach Fehlversuchen, CSRF-Schutz, Rate-Limits.
- Demo-Logins aus der README nach der ersten Anmeldung ändern und Demo-Mitglieder auf einer Live-Seite löschen.
- SQL-Backups enthalten Passwort-Hashes – sicher aufbewahren.