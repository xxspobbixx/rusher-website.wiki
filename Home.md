# Rusher-Website

**Rusher-Website** – Gaming, Coding & Streaming Community in PHP, MySQL, CSS & JS.

🌐 Live-Seite: https://forum.rusher2510.de/

## Installation

1. Dateien aus dem neuesten Release hochladen.
2. `install/` im Browser öffnen.
3. Den 5 Schritten folgen: Systemcheck, Datenbank, Seite & Admin, Installation, Fertig.
4. Der Installer erstellt die Datenbanktabellen und `storage/installed.lock`.

> Beim Update `includes/config.php` nicht überschreiben.

## Update

- **Manuell:** Neue Release-Dateien über die alten kopieren (`includes/config.php` nicht überschreiben) und `install/?repair=1` aufrufen.
- **Ab v6.6:** Update-Manager im Admin-Panel unter **System → Update**: Er prüft GitHub-Releases, erstellt vorher ein Backup und installiert dann das Update. Ein GitHub-Token ist nicht nötig, da das Repository öffentlich ist. Der Server braucht `php-zip` und `php-curl`.

## Funktionen

- Mitglieder mit Profilen, Freunde, Blockieren/Melden
- Wall mit Kommentaren, Likes, Reposts und Bild-/Video-Upload
- Private Nachrichten
- Squads mit eigenen Seiten
- Shoutbox, Gästebuch, Feedback-Board
- Artikel, Quiz, Events, Streams, Clips
- Punkte mit Leveln und Abzeichen
- Benachrichtigungsglocke
- Gruppen/Berechtigungen mit Abzeichen
- Account- und IP-Sperren, Link-Sicherheit, E-Mail-Blockliste
- 2FA (TOTP) für Admins, Login-Sperre, Sessions, Audit-Log
- Themes: Discord Night (dunkel, Standard), Modern Cards, Classic Board
- Ankündigungsbanner, Wartungsmodus, Export/Backup

## Sicherheit

Ändere nach dem ersten Login die Demo-Logins aus der README und lösche auf einer Live-Seite die Demo-Mitglieder, falls sie nicht benötigt werden.

## Links

- Releases: https://github.com/xxspobbixx/rusher-website/releases
- Live-Seite: https://forum.rusher2510.de/