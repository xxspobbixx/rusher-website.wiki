# Rusher-Website

Gaming, Coding & Streaming Community in PHP, MySQL, CSS & JS

Live-Seite: https://forum.rusher2510.de/
Releases: https://github.com/xxspobbixx/rusher-website/releases

## Aktuelle Version: v7.0

v7.0 ist das große Super-Update: Punkte-Shop, Haustiere, Glücksrad, 12 Mini-Spiele, Badges und Login-Streak, dazu Stories (24h), Onboarding, tägliche Aufgaben, 6 Reaktionen, anonymes Posten, Forum-Voting, LFG-Board, Clips, Umfragen, Wettbewerbe, Changelog und Private Chats mit Chat-Leiste.

## Installation

1. ZIP des gewünschten Releases herunterladen und auf den Webspace entpacken.
2. Im Browser `install/` aufrufen (5 Schritte: Willkommen, System-Check, Datenbank, Seite & Admin, Fertig).
3. Nach der Installation wird die Datei `storage/installed.lock` angelegt – der Installer sperrt sich danach selbst.
4. Eigene `includes/config.php` bei Updates NIEMALS überschreiben.
5. Demo-Inhalte bei Updates im Installer NICHT anhaken, sonst werden Demo-Daten zurückgesetzt.

Voraussetzungen: PHP 8, MySQL, php-zip und php-curl.

## Update

Manuell: ZIP entpacken, Dateien drüber kopieren, `install/?repair=1` aufrufen.

Ab v6.6 über den Update-Manager: Admin-Panel → System → Update. Dort wird ein verfügbares GitHub-Release angezeigt, ein Backup kann mit einem Button angelegt werden und das Update installiert sich mit einem Button – ab v6.9 mit einem Klick und Fortschrittsanzeige. Es wird kein GitHub-Token benötigt, das Repo ist öffentlich. Der Updater lädt das Release-ZIP, bei Netzwerkproblemen mit dem GitHub-Host versucht er den Download über codeload.github.com.

## Funktionen im Überblick

Mitglieder: Registrierung/Login, Profile mit Cover, Farbe, Song und Signatur, Wall mit Stories, Reaktionen und Kommentaren, Freunde, Squad und LFG-Board, Shoutbox, Forum, Events und Giveaways, private Nachrichten und Gruppen-Chats mit Chat-Leiste, Punkte mit Leveln und Shop, Haustiere, Glücksrad, Mini-Spiele, Badges, Umfragen, Wettbewerbe, Clips.

Admin: modernes Admin-Panel mit Statistik, Mitgliederverwaltung mit Gruppen und Berechtigungen, Moderations-Queue, Diagnose-Selbsttest, Sicherheits-Checkliste, Feature-Schalter, Plugin-System, Theme-Manager (ein Theme aktiv, eigene Themes als ZIP hochladbar), Update-Manager, Export und Backup, Wartungsmodus, Ankündigungen.

## Sicherheit

- 2FA (TOTP) für Admin (empfohlen, bitte nach dem Update einrichten) und optional für Mitglieder, Login-Sperre nach 5 Fehlversuchen, Sessions und Login-Verlauf, Audit-Log.
- Demo-Logins aus der README nach der ersten Anmeldung ändern und Demo-Mitglieder auf einer Live-Seite löschen, wenn sie nicht gebraucht werden.
- SQL-Backups enthalten Passwort-Hashes – sicher aufbewahren.