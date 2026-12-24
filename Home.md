# Rusher-Website

Gaming, Coding & Streaming Community in PHP, MySQL, CSS & JS

Live-Seite: https://forum.rusher2510.de/
Releases: https://github.com/xxspobbixx/rusher-website/releases

## Aktuelle Version: v8.8.0

v8.8.0 macht den **Punkte-Shop wie Discords Profil-Shop**: Tabs Start, Avatar-Dekorationen, Profil-Effekte, Namensschilder, Bundles und Saison/Limitiert, Featured-Banner mit Countdown und Kollektionen Weihnachten, Galaxie, Neon, Natur und Gaming. 32 neue Items, Live-Vorschau zum Anprobieren am eigenen Profil, Wunschliste und limitierte Items. Angelegte Dekorationen, Effekte und Namensschilder sind in Profil, Wall, Chat und Mitgliederliste sichtbar.

v8.7.0 bringt **101 Badges** (74 neue verdienbare) in 13 Kategorien mit Stufen Bronze/Silber/Gold/Diamant, Fortschritt und Punkte-Belohnung, automatischer Vergabe und Benachrichtigung. Im Profil wie bei Discord: Badge-Zeile neben dem Namen, bis zu 5 Showcase-Badges, neue **Inventar-Seite** zum An-/Ablegen von Shop-Items, Geschenken und Verlauf. Dazu 23 neue **Profil-Shop-Items**: Hintergründe, Banner-Effekte, animierte Rahmen, Namens-Effekte, Profil-Themes, Chat-Bubbles, Wall-Rahmen, Badge-Slots und Partikel.

v8.6.0 baut den **Punkte-Shop** neu: Guthaben und Level/XP-Fortschritt oben, Filter (Alle, Rahmen, Titel, Booster, Effekte, Bundles) mit Suche und Sortierung, Item-Karten mit Vorschau und Seltenheits-Farben (Grau, Blau, Lila, Gold), Kaufen und Verschenken per Mitglieder-Suche, Bundles, tägliches Gratis-Item, beliebte und neue Items, aktive Booster und „So verdienst du Punkte". Bei aktivem Weihnachts-Theme gibt es zusätzlich eine dezente Weihnachts-Sektion im Shop.

v8.5.0 hat die **Startseite** neu gestaltet: Minecraft-Server- und Discord-Status-Karten ganz oben, Hero „Hey, ich bin rusher2510.", Community-Wall-Vorschau nur für Mitglieder (Gäste sehen einen Teaser), neueste Projekte und Artikel, Event-Countdown, Community-Zahlen, Top 5 der Woche und eigene Level/XP/Quest-Übersicht. Jeder Bereich ist im Admin abschaltbar.

v8.4.0 hat das **Weihnachts-Theme** modernisiert (Tannengrün/Rot/Gold, Girlande, Merry-Christmas-Schriftzug, Schneefall abschaltbar) und aktiviert. Zurück zum normalen Design: Admin → System → Themes → Primetime aktivieren.

Davor kamen u. a.: Clips-Feed im TikTok-Stil mit Video-Stories (v8.3), standardisierte Melde-Gründe mit Admin-Aktionskarten (v8.3.1), Wall-Autoload und Quests-&-Rangliste-Seite (v8.2), Chat-Bridges zu Discord/Telegram (v8.2.0), neues Chat-System mit Chat-Leiste und Chat-Seite (v8.1), Dark Mode und Discord-Profile (v8.0), Store für Downloads und Menu Manager (v7.9), Captcha-Auswahl bei der Registrierung (v7.7) und E-Mail-Bestätigung (v7.6).

## Installation

1. ZIP des gewünschten Releases herunterladen und auf den Webspace entpacken.
2. Im Browser `install/` aufrufen (5 Schritte: Willkommen, System-Check, Datenbank, Seite & Admin, Fertig).
3. Nach der Installation wird die Datei `storage/installed.lock` angelegt – der Installer sperrt sich danach selbst.
4. Eigene `includes/config.php` bei Updates NIEMALS überschreiben.
5. Demo-Inhalte bei Updates im Installer NICHT anhaken, sonst werden Demo-Daten zurückgesetzt.

Voraussetzungen: PHP 8, MySQL, php-zip und php-curl.

## Update

Ein-Klick über den Update-Manager: Admin-Panel → System → Update. Ein verfügbares GitHub-Release wird angezeigt, vor der Installation wird automatisch ein Backup angelegt. Es wird kein GitHub-Token benötigt, das Repo ist öffentlich.

Manuell: ZIP entpacken, Dateien drüber kopieren (eigene `includes/config.php` nicht überschreiben), `install/?repair=1` aufrufen. Danach hart neu laden (Strg+F5).

## Funktionen im Überblick

Mitglieder: Registrierung mit E-Mail-Bestätigung und Captcha-Auswahl, Discord-Profile mit Banner und Rahmen, Community Wall mit Stories (Bild/Video), Reaktionen und Autoload, Clips-Feed, Forum, Events, Chat mit Räumen, Sprachnachrichten, GIFs und Bridges zu Discord/Telegram, Punkte mit Leveln, Quests, Rangliste und Punkte-Shop mit Bundles und Tages-Gratis, Haustiere, Glücksrad, Mini-Spiele, Badges, Store für Downloads. Mitglieder-Inhalte sind nur eingeloggt sichtbar.

Admin: modernes Admin-Panel mit Statistik, Mitgliederverwaltung mit Gruppen und Berechtigungen, Moderations-Queue mit Melde-Gründen und Direkt-Aktionen, Diagnose-Selbsttest, Plugin Manager mit Ein-Klick-Updates, Theme-Manager (ein Theme aktiv, eigene Themes als ZIP hochladbar), Menu Manager, Update-Manager, Export und Backup, Wartungsmodus, Ankündigungen.

## Sicherheit

- 2FA (TOTP) für Admin (empfohlen, bitte einrichten) und optional für Mitglieder, Login-Sperre nach Fehlversuchen, Sessions und Login-Verlauf, Audit-Log.
- Demo-Logins aus der README nach der ersten Anmeldung ändern und Demo-Mitglieder auf einer Live-Seite löschen, wenn sie nicht gebraucht werden.
- SQL-Backups enthalten Passwort-Hashes – sicher aufbewahren.