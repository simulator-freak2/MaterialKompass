# Aenderungsprotokoll

## [1.8.1] - 2026-12-15

--

## [1.8.0] - 2026-11-21

-Update

## Unveroeffentlicht

- Mängel-E-Mails: PDFs werden für die Texterkennung mit den in pdf.js
  mitgelieferten Standardschriften gerendert. Bisher blieb Formulartext auf
  Systemen ohne passende Schriften (z. B. im Alpine-Container) unsichtbar.
  Feldausschnitte erhalten vor der OCR einen weißen Rand, damit das erste
  Zeichen zuverlässig erkannt wird.
- CI: Flutter auf 3.47.7 festgelegt (Flutter 3.50 bricht `flutter analyze` und
  den Web-Build ab), Zeitlimit für den Backend-Job, und die Mängel-E-Mail-Tests
  räumen den Mail-Dienst auch bei Fehlschlägen auf, statt die CI zu blockieren.
- Sicherheitsupdates: `body-parser` 2.4.0 und `qs` 6.17.2 (Overrides), dazu
  `nodemailer`/`mailparser`, `ip-address` und `sanitize-html` per `npm audit fix`
  (DoS- bzw. Adressparser-Lücken laut `npm audit`).
- Kistenverwaltung: Einzelstücke als Kisten führen und mit Einzelstücken,
  Teilmengen, Kleidung und Unterkisten packen. Der Inhalt wird gesperrt und wandert
  bei Umbuchung, Ausgabe und Fahrzeugbeladung mit. Dazu kommen versionierte
  Packlisten mit PDF, Vollständigkeitsprüfung mit optionalem Mangel, Ablaufdaten,
  Scan-Suche, Inventurbestätigung als Einheit und offline erfassbare Prüfungen.
- Reservierungsänderungen werden wie Neuanlagen gegen Wartungen, Sperren und
  vergangene Zeiträume geprüft; Übersteuerungen nur durch die besitzende Gliederung.
- Ausgabe mit protokollierter Übersteuerung bei nicht kritischen Sperren, Schutz vor
  Doppelausgabe und Plausibilitätsprüfung des Kilometerstands.
- TLE-Entscheidungen können abgeschlossene Reservierungen nicht mehr überschreiben.
- Außerdienststellung storniert offene Reservierungen und ist bei ausgegebenem
  Fahrzeug gesperrt.
- Wartungsänderungen werden vor dem Speichern vollständig validiert; Abschluss mit
  Ergebnis legt den Folgetermin automatisch an; Planung ohne Werkstattzeitraum möglich.
- Beladungslisten: Entwürfe aktivierbar, Druck je Version, zusammengeführte
  Doppelpositionen, robuste PDF-Ausgabe bei Sonderzeichen.
- Inventar des Fahrzeugbesitzers ist für freigegebene Gliederungen nicht mehr über die
  Beladungsauswahl einsehbar; Kalender folgt der ausdrücklichen Fahrzeugfreigabe.
- Oberfläche: keine "null"-Anzeigen mehr, Stornieren nur wenn erlaubt, TLE-Ablehnung,
  Rückgabe mit Schaden führt direkt zur Mängelmeldung.

## [1.7.9] - 2026-11-20

-Update

## Unveroeffentlicht

- Kistenverwaltung: Einzelstücke als Kisten führen und mit Einzelstücken,
  Teilmengen, Kleidung und Unterkisten packen. Der Inhalt wird gesperrt und wandert
  bei Umbuchung, Ausgabe und Fahrzeugbeladung mit. Dazu kommen versionierte
  Packlisten mit PDF, Vollständigkeitsprüfung mit optionalem Mangel, Ablaufdaten,
  Scan-Suche, Inventurbestätigung als Einheit und offline erfassbare Prüfungen.
- Reservierungsänderungen werden wie Neuanlagen gegen Wartungen, Sperren und
  vergangene Zeiträume geprüft; Übersteuerungen nur durch die besitzende Gliederung.
- Ausgabe mit protokollierter Übersteuerung bei nicht kritischen Sperren, Schutz vor
  Doppelausgabe und Plausibilitätsprüfung des Kilometerstands.
- TLE-Entscheidungen können abgeschlossene Reservierungen nicht mehr überschreiben.
- Außerdienststellung storniert offene Reservierungen und ist bei ausgegebenem
  Fahrzeug gesperrt.
- Wartungsänderungen werden vor dem Speichern vollständig validiert; Abschluss mit
  Ergebnis legt den Folgetermin automatisch an; Planung ohne Werkstattzeitraum möglich.
- Beladungslisten: Entwürfe aktivierbar, Druck je Version, zusammengeführte
  Doppelpositionen, robuste PDF-Ausgabe bei Sonderzeichen.
- Inventar des Fahrzeugbesitzers ist für freigegebene Gliederungen nicht mehr über die
  Beladungsauswahl einsehbar; Kalender folgt der ausdrücklichen Fahrzeugfreigabe.
- Oberfläche: keine "null"-Anzeigen mehr, Stornieren nur wenn erlaubt, TLE-Ablehnung,
  Rückgabe mit Schaden führt direkt zur Mängelmeldung.

## [1.7.8] - 2026-11-13

-Update

## Unveroeffentlicht

- Lieferanten-Artikelstamm: Je Lieferant lassen sich häufig bestellte Artikel mit
  Herstellerartikelnummer, Bezeichnung, Web-URL, Kategorie/Unterkategorie und
  Einheit hinterlegen, bei Kleidung zusätzlich die verfügbaren Größen. In
  Beschaffungsanträgen kann eine Position direkt aus dem Artikelstamm übernommen
  werden; Artikelnummer und Link werden an der Position mitgeführt.
- Kistenverwaltung: Einzelstücke als Kisten führen und mit Einzelstücken,
  Teilmengen, Kleidung und Unterkisten packen. Der Inhalt wird gesperrt und wandert
  bei Umbuchung, Ausgabe und Fahrzeugbeladung mit. Dazu kommen versionierte
  Packlisten mit PDF, Vollständigkeitsprüfung mit optionalem Mangel, Ablaufdaten,
  Scan-Suche, Inventurbestätigung als Einheit und offline erfassbare Prüfungen.
- Reservierungsänderungen werden wie Neuanlagen gegen Wartungen, Sperren und
  vergangene Zeiträume geprüft; Übersteuerungen nur durch die besitzende Gliederung.
- Ausgabe mit protokollierter Übersteuerung bei nicht kritischen Sperren, Schutz vor
  Doppelausgabe und Plausibilitätsprüfung des Kilometerstands.
- TLE-Entscheidungen können abgeschlossene Reservierungen nicht mehr überschreiben.
- Außerdienststellung storniert offene Reservierungen und ist bei ausgegebenem
  Fahrzeug gesperrt.
- Wartungsänderungen werden vor dem Speichern vollständig validiert; Abschluss mit
  Ergebnis legt den Folgetermin automatisch an; Planung ohne Werkstattzeitraum möglich.
- Beladungslisten: Entwürfe aktivierbar, Druck je Version, zusammengeführte
  Doppelpositionen, robuste PDF-Ausgabe bei Sonderzeichen.
- Inventar des Fahrzeugbesitzers ist für freigegebene Gliederungen nicht mehr über die
  Beladungsauswahl einsehbar; Kalender folgt der ausdrücklichen Fahrzeugfreigabe.
- Oberfläche: keine "null"-Anzeigen mehr, Stornieren nur wenn erlaubt, TLE-Ablehnung,
  Rückgabe mit Schaden führt direkt zur Mängelmeldung.

## [1.7.7] - 2026-11-12

-Update

## [1.7.6] - 2026-11-12

-Update

## [1.7.5] - 2026-11-12

-Update

## [1.7.4] - 2026-11-12

-Überarbeitung der Nutzerverwaltung## [1.6.3] - 2026-11-06

- Überarbeitung 2 FA
- Updater in die Installierten Apps eingebaut
- performance verbessert

## Unveroeffentlicht

- PSAgE-Prüfdokumentation für Westen in der Kleiderkammer: fest hinterlegte
  Checklisten nach der Westenkunde des DLRG LV Hessen (Stand 2023-1) für
  Schwimm-/Auftriebshilfen bzw. Prallschutzwesten und Rettungswesten mit
  N/A-, OK- und KO-Bewertung, Patronen-Soll/Ist-Abgleich, Prüfplakette und
  Altersgrenzen; automatische Ausgabesperre und Mängelanlage; je Organisation
  einstellbare Sichtprüfung durch Nutzer sowie PDF-Prüfnachweis mit optionaler
  Ablagepflicht.
- Native Apps koennen vollstaendig authentifizierte Sitzungen mit Geraete-PIN,
  Biometrie oder Windows Hello entsperren; Web-Sitzungen ueberstehen Reloads und
  bleiben bis zum Schliessen des letzten Tabs aktiv.
- Rotierende Refresh-Sitzungen, Mehrtab-Synchronisierung und kontoweiter Widerruf
  bei Logout sowie sicherheitsrelevanten Kontoaenderungen ergaenzt.
- Push-Abfragen von Vorder- und Hintergrunddienst loesen keine gegenseitigen
  Neustarts oder irrtuemlichen Meldungen ueber zu viele Versuche mehr aus.## [1.6.2] - 2026-10-27

- Überarbeitung 2 FA## [1.6.0] - 2026-10-23

- Überarbeitung 2 FA## [1.5.10] - 2026-10-23

- Einschränkung der Anmeldemöglichkeiten## [1.5.7] - 2026-10-20

-Überarbeitung Loginseite
-Überabeitung der 2FA
-Gedächtnis der Letzten Einheit Eingeführt## [1.5.6] - 2026-10-18

-2FA## [1.5.5] - 2026-10-18

-2FA## [1.5.4] - 2026-10-17

-Datenschutzupdate## [1.5.3] - 2026-10-17

-Sicherheitsupdate

## [1.7.3] - 2026-11-11

-Überarbeitung der Nutzerverwaltung## [1.6.3] - 2026-11-06

- Überarbeitung 2 FA
- Updater in die Installierten Apps eingebaut
- performance verbessert

## Unveroeffentlicht

- Native Apps koennen vollstaendig authentifizierte Sitzungen mit Geraete-PIN,
  Biometrie oder Windows Hello entsperren; Web-Sitzungen ueberstehen Reloads und
  bleiben bis zum Schliessen des letzten Tabs aktiv.
- Rotierende Refresh-Sitzungen, Mehrtab-Synchronisierung und kontoweiter Widerruf
  bei Logout sowie sicherheitsrelevanten Kontoaenderungen ergaenzt.
- Push-Abfragen von Vorder- und Hintergrunddienst loesen keine gegenseitigen
  Neustarts oder irrtuemlichen Meldungen ueber zu viele Versuche mehr aus.## [1.6.2] - 2026-10-27

- Überarbeitung 2 FA## [1.6.0] - 2026-10-23

- Überarbeitung 2 FA## [1.5.10] - 2026-10-23

- Einschränkung der Anmeldemöglichkeiten## [1.5.7] - 2026-10-20

-Überarbeitung Loginseite
-Überabeitung der 2FA
-Gedächtnis der Letzten Einheit Eingeführt## [1.5.6] - 2026-10-18

-2FA## [1.5.5] - 2026-10-18

-2FA## [1.5.4] - 2026-10-17

-Datenschutzupdate## [1.5.3] - 2026-10-17

-Sicherheitsupdate

## [1.7.1] - 2026-11-11

-Überarbeitung der Nutzerverwaltung## [1.6.3] - 2026-11-06

- Überarbeitung 2 FA
- Updater in die Installierten Apps eingebaut
- performance verbessert

## Unveroeffentlicht

- Push-Anmeldeanfragen oeffnen in der aktiven Authenticator-App automatisch einen verbindlichen Freigabedialog. Android-Benachrichtigungen fuehren beim Antippen direkt zu dieser Anfrage und verbergen Kontodetails auf dem Sperrbildschirm.

- Native Apps koennen vollstaendig authentifizierte Sitzungen mit Geraete-PIN,
  Biometrie oder Windows Hello entsperren; Web-Sitzungen ueberstehen Reloads und
  bleiben bis zum Schliessen des letzten Tabs aktiv.
- Rotierende Refresh-Sitzungen, Mehrtab-Synchronisierung und kontoweiter Widerruf
  bei Logout sowie sicherheitsrelevanten Kontoaenderungen ergaenzt.
- Push-Abfragen von Vorder- und Hintergrunddienst loesen keine gegenseitigen
  Neustarts oder irrtuemlichen Meldungen ueber zu viele Versuche mehr aus.## [1.6.2] - 2026-10-27

- Überarbeitung 2 FA## [1.6.0] - 2026-10-23

- Überarbeitung 2 FA## [1.5.10] - 2026-10-23

- Einschränkung der Anmeldemöglichkeiten## [1.5.7] - 2026-10-20

-Überarbeitung Loginseite
-Überabeitung der 2FA
-Gedächtnis der Letzten Einheit Eingeführt## [1.5.6] - 2026-10-18

-2FA## [1.5.5] - 2026-10-18

-2FA## [1.5.4] - 2026-10-17

-Datenschutzupdate## [1.5.3] - 2026-10-17

-Sicherheitsupdate

## [1.5.9] - 2026-10-23

- Einschränkung der Anmeldemöglichkeiten## [1.5.7] - 2026-10-20

-Überarbeitung Loginseite
-Überabeitung der 2FA
-Gedächtnis der Letzten Einheit Eingeführt## [1.5.6] - 2026-10-18

-2FA## [1.5.5] - 2026-10-18

-2FA## [1.5.4] - 2026-10-17

-Datenschutzupdate## [1.5.3] - 2026-10-17

-Sicherheitsupdate

## [1.5.2] - 2026-10-17

- Sicheres Updatewerkzeug hinzugefügt
- Versionsverwaltung für Backend, Web und Apps vereinheitlicht
- Changelog-Anzeige einmal pro Nutzer ergänzt
- Wartungshinweise vor der Anmeldung hinzugefügt
- Server-Deployment mit Backup und Rollback abgesichert
- SSH-Hostschlüsselprüfung verbessert
- Changelog-Anzeige im Web nach der Anmeldung stabilisiert
- Aktualisierte Web-App wird nach einem Service-Worker-Wechsel zuverlässig geladen
- Allgemeine Sicherheits- und Stabilitätsverbesserungen
