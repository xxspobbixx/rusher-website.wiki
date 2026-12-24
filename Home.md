# Rusher-Website

Gaming, Coding & Streaming Community in PHP, MySQL, CSS & JS

Live-Seite: https://forum.rusher2510.de/
Releases:https://github.com/xxspobbixx/rusher-website/releases

## Aktuelle Version: v9.2.1
v9.2.0 Forum komplett: Anpinnen, Archiv nur Team.


v9.1.0 repariert den **Galerie-Viewer** (Pfeile, Zähler, Thumbnails, Swipe, AJAX-Kommentare, Likes, Melden) und baut das **Forum** groß aus (Schließen/Wiederöffnen, Archivieren, Anpinnen, Verschieben, Gelöst, Lesezeichen, Reaktionen, Tags, Suche). Diagnose 647/647, 140 Tabellen. Update im Admin, Demo nicht anhaken, Hard Reload.




v9.0.0 bringt **SMTP im Admin mit Testversand und Verwaltung unbestätigter Accounts**, **Admin-2FA-Status mit optionaler Erzwingung (standardmäßig aus)**, **automatische Backups mit Zeitplan und Wiederherstellung**, eine **Stream-Karte**, im **Chat** angepinnte Nachrichten, Bearbeiten, Zitate und Reaktionen, **Profil-Tabs**, **6 neue Themes** (Neon Arcade, Pixel Quest, Community Hub, Creator Blog, Cyberpunk Overdrive, Streamer Nature – Christmas bleibt aktiv), eine **Länder-/VPN-Sperre (standardmäßig aus) mit Länder-Banner** sowie **Wall-Likes per AJAX mit Live-Zähler**. Diagnose: 137 Tabellen, 631/631. Update über Admin → System → Update, keine Demo-Daten, danach Hard Reload; anschließend richtet Florian SMTP, Admin-2FA und den Backup-Cron ein.

v8.9.0 bringt die **Profil-Galerie** mit eigenen Alben, Multi-Upload, Likes, Kommentaren und Melde-Funktion, einen **Profilbild-Editor** mit Vorschau, Zoom und Ausschnitt, **eigene Status-Texte** und eine **Galerie-Vorschau im Profil**, dazu **Chat-Formatierung mit Code-Blöcken, 6 Textfarben, Spoilern und @Mentions** samt **Chat-Dunkelmodus**, **Live-Online-Liste und Live-Besucherzahl** (AJAX), die **Discord-Widget-Integration** mit Live-Mitgliedern, eine **Twitch-Live-Anzeige** mit Zuschauerzahl und Uptime, **Minecraft-Online-Spieler**, **eigene Startseiten-Widgets**, **Live-Online-Status auf der Mitgliederliste** und **Profil-Badges**, außerdem **Grußkarten mit 10 Motiven** und **Geschenk-Anhang per Punkte-Shop**, **automatische Glückwünsche zum Geburtstag**, eine **Anwesenheits-Streak mit Belohnungen**, **Trending-Inhalte der Woche**, **Live-Suche** (AJAX) und einen **Saison-Kalender** (Ostern, Sommerfest, Halloween, Weihnachten, Neujahr).

v8.8.0 macht den **Punkte-Shop wie Discords Profil-Shop**: Tabs Start, Avatar-Dekorationen, Profil-Effekte, Rahmen, Banner, Titel, Chat-Farben und Grußkarten, **40 Items** in 6 Kategorien, große Live-Vorschau, Kategorie-Filter, Suche, Sortierung, Sale-Angebote und Limited-Time-Items, dazu **Profil-Effekte** (20 CSS-Animationen), **Avatar-Dekorationen** (16 SVG-Overlays) und einen **Shop-Tab im Profil** mit allem Ausgerüsteten. Außerdem **Punkte-Transfer** zwischen Mitgliedern, ein **Punkte-Leaderboard**, **Earn-Hinweise** im Shop und **Punkte-Fallback beim Einloggen**, dazu **Discord- und Twitch-Widget-Status** (Live-Twitch-Anzeige, Twitch-Videos und -Clips, Discord-Widget-Iframe), **Minecraft-Online-Spieler** und **eigene Startseiten-Widgets**.

v8.7.0 bringt **101 Badges** (74 neue verdienbare) in 13 Kategorien mit Stufen Bronze/Silber/Gold/Diamant, **Badge-Showcase** im Profil, **Badge-Fortschritt** (z. B. 45/100), einen **Badge-Admin** (vergeben, entziehen, zurücksetzen) und eine **Badge-Galerie** mit Filtern, dazu **Freunde-Online-Status**, **Chat mit @Mention**, **Chat-GIFs**, einen **Wall-News-Feed** mit Like und Kommentar, eine **Live-Online-Liste** und eine **Twitch-Integration** mit Live-Anzeige.

v8.6.0 baut den **Punkte-Shop** neu: Guthaben und Level/XP-Fortschritt oben, Filter (Alle, Rahmen, Titel, Chat-Farben, Banner), Suche und Sortierung (Empfohlen, Preis, Neueste), 4 Tabs (Shop, Inventar, Verlauf, Punkte verdienen), Seltenheits-Badges (Gewöhnlich, Selten, Episch, Legendär), Rabatte, Limited-Time-Items und ein Item-Detail-Modal mit großer Vorschau, dazu **Profil-Rahmen** (Bronze, Silber, Gold, Diamant, Feuer, Neon, Regenbogen) und **Chat-Farben**, außerdem **Level-Up-Benachrichtigungen**, **XP-Balken im Profil**, **Level-Badges** und **automatische Punkte für Aktivitäten**.

v8.5.0 hat die **Startseite** neu gestaltet: Minecraft-Server- und Discord-Status-Karten ganz oben, darunter News-Slider, Statistiken, Twitch-Sektion, neueste Mitglieder und ein **Live-Aktivitäts-Feed**, dazu **Gaming-Profile** (Steam, Xbox, PlayStation, Epic, Battle.net, Riot), **Wunschliste** (Spiele/Filme), **Veranstaltungen** mit RSVP und Kalender, **Musik-Profile** mit Lieblingssongs und -künstlern und **Foto-Alben**, außerdem ein **Level-System mit XP**, **Titel** und **Tagesquests** (täglich 3 Quests, Punkte als Belohnung).

v8.4.0 hat das **Weihnachts-Theme** modernisiert (Tannengrün/Rot/Gold, Girlande, Merry-Christmas-Schriftzug, Geschenk- und Tannenbaum-Animationen, Weihnachts-Countdown, Schneeflocken) und die **Admin-Diagnose** eingeführt: prüft 114 Tabellen, Dateien, Rechte und Settings und kann fehlende Tabellen und Settings per Klick reparieren.

Davor kamen u. a.: Clips-Feed im TikTok-Stil mit Video-Stories (v8.3), standardisierte Melde-Gründe und eine 14-stufige Mitgliederliste (v8.2), ein Gruppen-System, Punkte-Shop und Profil-Dekorationen (v8.1), ein Forum-System, Badges, Kalender, Gästebuch und ein Punkte-System (v8.0), die Shoutbox (v7.1), eine Profil-Wall, Squads, Freunde und ein Umfrage-System (v7.0), 2FA (v6.4) und der Update-Manager (v6.2).

## Installation

1. ZIP des gewünschten Releases herunterladen und auf den Webspace entpacken.
2. Im Browser `install/` aufrufen (5 Schritte: Willkommen, System-Check, Datenbank, Seite & Admin, Fertig).
3. Nach der Installation wird die Datei `storage/installed.lock` angelegt – der Installer sperrt sich selbst.
4. Eigene `includes/config.php` bei Updates NIEMALS überschreiben.
5. Demo-Inhalte bei Updates im Installer NICHT anhaken, sonst werden Demo-Daten zurückgesetzt.

Voraussetzungen: PHP 8, MySQL, php-zip und php-curl.

## Update

Ein-Klick über den Update-Manager: Admin-Panel → System → Update. Ein verfügbares GitHub-Release wird automatisch erkannt und installiert (inkl. automatischem Backup und DB-Migration).

Manuell: ZIP entpacken, Dateien drüber kopieren (eigene `includes/config.php` nicht überschreiben), dann `install/migrate.php` aufrufen.

## Funktionen im Überblick

Mitglieder: Registrierung mit E-Mail-Bestätigung und Captcha-Auswahl, Discord-Profile mit Banner und Bio, Profil-Galerie, Profil-Wall mit Likes und Kommentaren, Squads, Freunde, Chat mit Formatierung, GIFs und @Mentions, Shoutbox, Forum, Gästebuch, Kalender, Umfragen, Events, Punkte-Shop, Level-System, Badges, Grußkarten, Clips-Feed, Twitch- und Discord-Widgets.

Admin: modernes Admin-Panel mit Statistik, Mitgliederverwaltung mit Gruppen und Berechtigungen, Moderation (Meldungen, Bans, Verwarnungen), Design (Themes, eigenes CSS, Logos), System (Update, Diagnose, Backup, Wartung).

## Sicherheit

- 2FA (TOTP) für Admin (empfohlen, bitte einrichten) und optional für Mitglieder, Login-Sperre nach Fehlversuchen, CSRF-Schutz, XSS-Escaping.
- Demo-Logins aus der README nach der ersten Anmeldung ändern und Demo-Mitglieder auf einer Live-Seite entfernen.
- SQL-Backups enthalten Passwort-Hashes – sicher aufbewahren.


## v9.2.0 – Forum komplett: Anpinnen, Archiv nur Team + 18 Funktionen

- Anpinnen-UI; Hilfe-Themen sind angepinnt (live geprüft: 6 angepinnte Themen in „Hilfe & Support“).
- Archiv nur für Admin/Mod (Team).
- 18 Funktionen: Schließen/Verschieben, Zusammenführen/Aufteilen, Umfragen, Verlauf, Erwähnungen, Entwürfe, Anhänge, Code, Spoiler, Frage-Labels, Moderations-Warteschlange, Warnungen, Kategorie-Rechte, Präfixe, Ähnliche Themen, Teilen, QR-Code, Lesestatistik oben.
- Diagnose: 147 Tabellen; live nach Update 687/687 OK, v9.2.0-Prüfungen 29/29.
- Update ohne Demo-Daten, danach Hard Reload. Release: https://github.com/xxspobbixx/rusher-website/releases/tag/v9.2.0 mit `rusher-website-v9.2.0.zip` als Latest.

## v9.2.1 – Gruppen-Erwähnungen nur für Team + Forum-Fixes
- Gruppen-Erwähnungen `@Mitglied`, `@Team` und `@Alle` nur für Admin/Mod, mit Benachrichtigungen, Bestätigungsdialog (Confirm) und Rate-Limit. Autovervollständigung zeigt Empfängeranzahl (live geprüft: `@Team` – 3 Mitglieder; nicht gepostet).
- Umfrage-Fix (Poll-UI), Moderationskarte im Thema mit Anpinnen/Verschieben/Archivieren/Zusammenführen/Aufteilen (live als Rusher2510 auf Hilfe-Thema sichtbar), Markdown-Code, Entwürfe, Test-Themen bereinigt.
- Diagnose live nach Update: 699/699 OK, 148/148 Tabellen, v9.2.1-Prüfungen 11/11. Update ohne Demo-Daten, danach Hard Reload.
- Release: https://github.com/xxspobbixx/rusher-website/releases/tag/v9.2.1 (Asset `rusher-website-v9.2.1.zip`)