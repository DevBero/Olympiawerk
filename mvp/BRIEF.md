# BRIEF – Olympiawerk Parkplattform (MVP)

> Stand: 02.12.2026 · Erstellt von Simplifyd GbR für die Olympiawerk-Parkplattform
> Status: **Entwurf** – Punkte mit ❓ hängen von offenen Fragen ab (siehe `QUESTIONS.md`).
> Technik: siehe `TECH.md`.

---

## 1. Ziel

Olympiawerk vermietet Parkplätze auf **einem Gelände** in München. Heute kommen Buchungen über mehrere Plattformen, die Provision kosten, und über Telefon/Mail. Die Kontrolle läuft über mehrere Systeme und eine Excel-Liste.

Das MVP soll:

1. **Alle Buchungen an einem Ort sammeln** – eigene Plattform, Easypark, Parkster, Parkimeter, manuelle Buchungen.
2. **Direktbuchung ohne Provision** ermöglichen – Kunde bucht und zahlt über Stripe.
3. **Kontrolle vereinfachen** – Kontrolleur fotografiert das Kennzeichen, die App sagt, ob eine gültige Buchung existiert.
4. **Verstöße beweissicher protokollieren** – zwei Fotos im Abstand von mindestens 30 Minuten.
5. **Messbar machen**, über welchen Kanal gebucht wird (Ziel: Anteil der Direktbuchungen steigern).

### Nicht im MVP

- Abos / monatliche Abbuchung für Dauerparker
- Feste Stellplatz-Zuordnung (es wird „ein Platz auf dem Gelände“ gebucht)
- Mehrere Standorte
- Automatische Serienbriefe / Halterabfrage
- Native Apps im App Store (alles läuft als Web-App im Browser)
- Auswertungs-Dashboard über die Buchungsliste hinaus (Kanal-Statistik kommt in einer späteren Phase)
- Mehrsprachigkeit (nur Deutsch) ❓

---

## 2. Rollen

| Rolle | Wer | Login | Zweck |
|---|---|---|---|
| **Kunde** | Parker, die direkt buchen | Apple oder Google (❓ zusätzlich E-Mail) | Buchen, bezahlen, eigene Buchungen und Rechnungen sehen |
| **Admin** | Mitarbeiter von Olympiawerk | E-Mail + Passwort | Alle Buchungen, manuelle Buchungen, Rechnungen, Kontrolleure, Verstöße |
| **Kontrolleur** | Personal auf dem Gelände | E-Mail + Passwort (Einmal-Passwort beim Start) | Kennzeichen prüfen, Verstöße dokumentieren |

Jeder Nutzer hat genau eine Rolle. Rechte werden serverseitig geprüft, nicht nur in der Oberfläche.

---

## 3. Kernobjekte (fachlich)

| Objekt | Bedeutung | Wichtige Felder |
|---|---|---|
| **Nutzer** | Jede Person mit Login | Name, E-Mail, Rolle, `mussPasswortÄndern` |
| **Fahrzeug** | Kennzeichen eines Kunden | Kennzeichen (Anzeige), Kennzeichen (normalisiert), Kunde |
| **Tarif** | Was gebucht werden kann | Name, Dauer/Einheit, Preis brutto, USt-Satz, aktiv ❓ |
| **Buchung** | Ein berechtigter Parkzeitraum | Quelle, externe ID, Kennzeichen (normalisiert), Beginn, Ende, Preis, Status, Zahlungsstatus, Kunde (optional) |
| **Rechnung** | Beleg zu einer Direkt- oder manuellen Buchung | Stripe-Rechnungs-ID, Nummer, Betrag, Status, PDF-Link, Zahlungslink |
| **Sichtung** | Ein Fahrzeug ohne gültige Buchung | Kennzeichen, Foto 1 + Zeit, Foto 2 + Zeit, Kontrolleur, Status |
| **Verstoß** | Bestätigte Sichtung | Sichtung, Status (offen / bearbeitet / erledigt / eingestellt), Notizen |
| **Import-Protokoll** | Was aus APIs und Mails kam | Quelle, Zeitpunkt, Rohdaten, Ergebnis, Fehler |
| **Einstellungen** | Globale Werte | Kapazität des Geländes ❓, Freiparkzeit (30 Min.), Aufbewahrungsfristen ❓ |

### Buchungsquellen

| Quelle | Wie kommt die Buchung rein | Zahlung läuft über |
|---|---|---|
| `direkt` | Kunde bucht auf der eigenen Plattform | Stripe (unsere Plattform) |
| `manuell` | Admin legt sie an (Telefon/Mail) | Stripe-Zahlungslink oder „bar/Überweisung“ von Hand markiert |
| `easypark` | API ❓ | Easypark |
| `parkster` | API ❓ | Parkster |
| `parkimeter` | Bestätigungs-Mail wird ausgelesen | Parkimeter |
| `mobypark` | ❓ wird Mobypark noch genutzt? | Mobypark |

**Rechnungen erzeugt die Plattform nur für `direkt` und `manuell`.** Bei Plattform-Buchungen rechnet die jeweilige Plattform selbst ab.

---

## 4. Kennzeichen-Logik

Das Kennzeichen ist der Schlüssel für die gesamte Kontrolle.

**Normalisierung** (gilt für jede Eingabe, jeden Import und jede Erkennung):
1. Großbuchstaben
2. Leerzeichen, Bindestriche und Punkte entfernen
3. Umlaute bleiben erhalten (`MÜ`, `TÖL`, …)
4. Suffixe `E` (Elektro) und `H` (Oldtimer) bleiben Teil des Kennzeichens

Beispiel: `MÜ-XY 1234`, `mü xy1234`, `MÜ-XY-1234` → `MÜXY1234`

**Bekannte Stolperstellen bei der Bilderkennung:** `O`/`0`, `I`/`1`, `B`/`8`. Deshalb bestätigt der Kontrolleur das erkannte Kennzeichen immer, bevor geprüft wird. Die Erkennung ist ein Vorschlag, nie automatisch endgültig.

**Ausländische Kennzeichen:** werden wie eingegeben gespeichert (nur Normalisierung), keine Formatprüfung.

---

## 5. Abläufe

### 5.1 Direktbuchung (Kunde)

```
Buchungsseite → Tarif + Zeitraum wählen → Verfügbarkeit prüfen
  → Login mit Apple / Google (falls nicht angemeldet)
  → Kennzeichen wählen oder neu eingeben
  → Zusammenfassung + AGB/Datenschutz bestätigen
  → Stripe Checkout (Karte, Apple Pay, Google Pay)
  → Stripe-Webhook „Zahlung erfolgreich“
  → Buchung = bezahlt, Rechnung wird erzeugt
  → Mail an Kunden: „Vielen Dank für Ihre Buchung“ + Rechnung (PDF/Link)
```

Regeln:
- Die Buchung wird **vor** der Zahlung als `reserviert` angelegt und hält den Platz für 15 Minuten. Kommt keine Zahlung, verfällt sie automatisch (`abgebrochen`).
- Erst der **Stripe-Webhook** setzt `bezahlt`, nicht die Rückleitung im Browser.
- **Verfügbarkeit:** Anzahl gleichzeitig gültiger Buchungen < Kapazität des Geländes. ❓ Ob Plattform-Buchungen mitzählen und wie hoch die Kapazität ist, ist offen.
- Ein Kunde kann mehrere Fahrzeuge hinterlegen. Eine Buchung gilt für genau ein Kennzeichen.
- Kunden sehen in „Meine Buchungen“ ihre Buchungen und Rechnungen.
- Stornierung durch den Kunden: ❓ Regeln offen (bis wann, Erstattung ja/nein). Im MVP: Stornierung nur durch den Admin, Erstattung über Stripe.

### 5.2 Manuelle Buchung (Admin)

```
Admin → „Buchung anlegen“ → Name, E-Mail, Telefon, Kennzeichen, Zeitraum, Tarif/Preis
  → Zahlungsart wählen:
     a) Zahlungslink: Stripe-Rechnung mit Zahlungslink + QR-Code → Mail an Kunden
     b) Bereits bezahlt (bar/Überweisung) → Admin markiert von Hand, Rechnung als bezahlt
  → Buchung ist sofort für die Kontrolle gültig (auch wenn noch offen) ❓
  → Stripe-Webhook „Rechnung bezahlt“ → Buchung = bezahlt
```

Regeln:
- Der QR-Code führt auf denselben Zahlungslink wie in der Mail.
- Offene manuelle Buchungen sind in der Buchungsliste filterbar („Zahlung offen“).
- ❓ Gilt eine unbezahlte manuelle Buchung bei der Kontrolle als gültig? Vorschlag: ja, mit Hinweis „Zahlung offen“.

### 5.3 Import von Plattform-Buchungen

**Per API (Easypark, Parkster)** ❓ abhängig vom tatsächlichen Zugang:
- Ein Hintergrund-Job fragt die API regelmäßig ab (z. B. alle 2–5 Minuten), oder die Plattform meldet sich per Webhook, falls verfügbar.
- Jede Buchung wird über `Quelle + externe ID` eindeutig gespeichert. Erneute Abfragen aktualisieren statt zu duplizieren.
- Bei der Kontrolle wird zusätzlich **live** abgefragt, falls die API das erlaubt – so sind auch Parkvorgänge erfasst, die vor wenigen Sekunden gestartet wurden.

**Per Mail (Parkimeter, evtl. Mobypark):**
- Bestätigungs-Mails werden an ein eigenes Postfach weitergeleitet (z. B. `buchungen@olympiawerk.de`) ❓.
- Ein Job liest neue Mails ein, erkennt die Plattform am Absender und liest Kennzeichen ❓, Zeitraum und Buchungsnummer aus.
- Änderungs- und Storno-Mails aktualisieren die bestehende Buchung (über die Buchungsnummer).
- **Kann eine Mail nicht sicher gelesen werden**, landet sie in der Liste „Zu prüfen“ im Admin. Der Admin ergänzt die Daten von Hand. Keine Mail geht verloren.
- Jede Mail wird im Import-Protokoll mit Ergebnis gespeichert.

### 5.4 Kontrolle (Kontrolleur)

```
Kontroll-App → „Kennzeichen prüfen“ → Foto aufnehmen
  → Bild an Kennzeichen-Erkennung → Vorschlag anzeigen
  → Kontrolleur bestätigt oder korrigiert
  → Prüfung: gibt es JETZT eine gültige Buchung (alle Quellen)?
```

| Ergebnis | Bedeutung | Anzeige | Nächster Schritt |
|---|---|---|---|
| ✅ **Gültig** | Beginn ≤ jetzt ≤ Ende | grün, mit Quelle und Ende | nichts |
| ⏰ **Abgelaufen** | Letzte Buchung heute beendet | gelb, „seit X Min. abgelaufen“ | wie „Nicht gefunden“ ❓ |
| ❌ **Nicht gefunden** | Keine Buchung für das Kennzeichen | rot | Sichtung startet |

**Sichtung und Verstoß (30-Minuten-Regel):**

1. **Erstes Foto:** Bei „Nicht gefunden“ (und ❓ „Abgelaufen“) wird eine **Sichtung** angelegt: Foto 1, Kennzeichen, Kontrolleur, Zeitstempel. Die Zeit kommt **vom Server**, nicht vom Handy (Beweiswert).
2. Die App zeigt alle offenen Sichtungen mit Countdown („noch 12 Min.“).
3. **Zweites Foto:** frühestens 30 Minuten nach dem ersten. Vorher ist der Button gesperrt.
4. Beim zweiten Foto wird **erneut** geprüft:
   - Inzwischen gültige Buchung → Sichtung `erledigt – nachträglich gebucht`, **kein Verstoß**
   - Fahrzeug nicht mehr da → Kontrolleur wählt „Nicht mehr vor Ort“ → Sichtung `erledigt – weggefahren`, **kein Verstoß**
   - Immer noch keine Buchung → **Verstoß** wird angelegt (Foto 1, Foto 2, beide Zeitstempel, Kennzeichen, Kontrolleur)
5. Das Kennzeichen auf Foto 2 muss dem von Foto 1 entsprechen. Bei Abweichung warnt die App.
6. Offene Sichtungen ohne zweites Foto werden nach ❓ (z. B. 12 Stunden) automatisch geschlossen (`verfallen`).

Die **30 Minuten Freiparkzeit** sind in den Einstellungen hinterlegt und änderbar.

### 5.5 Verstöße (Admin)

- Buchungsliste und Verstoßliste mit Filtern: Zeitraum, Status, Kennzeichen, Kontrolleur.
- **Detailseite pro Verstoß:** Kennzeichen, Foto 1 + Zeit, Foto 2 + Zeit, Dauer dazwischen, Kontrolleur, Statusverlauf, Notizen.
- Status: `offen` → `in Bearbeitung` → `erledigt` (bezahlt) oder `eingestellt`.
- Export der gefilterten Liste als CSV/Excel.
- Fotos sind nur für Admins sichtbar und werden über zeitlich begrenzte Links ausgeliefert (nicht öffentlich).

### 5.6 Kontrolleure anlegen (Admin)

```
Admin → „Kontrolleur anlegen“ → Name + E-Mail
  → System erzeugt Einmal-Passwort und schickt es per Mail
  → Erster Login → Passwort muss geändert werden (sonst kein Zugriff)
  → Kontrolleur landet in der Kontroll-App
```

- Admin kann Kontrolleure deaktivieren (Login gesperrt, Daten bleiben erhalten).
- Admin kann ein neues Einmal-Passwort senden.
- Das Einmal-Passwort ist ❓ 72 Stunden gültig.

---

## 6. Datenfluss (Überblick)

```
                ┌──────────────────────┐
 Easypark API ─►│                      │◄─ Kunde (Buchungsseite, Apple/Google-Login)
 Parkster API ─►│  Olympiawerk-        │──► Stripe (Checkout, Rechnungen, Zahlungslinks)
 Mail-Postfach ►│  Plattform           │◄── Stripe-Webhooks (bezahlt, Rechnung bezahlt)
 (Parkimeter)   │  (eine Datenbank)    │──► Mails (Bestätigung, Rechnung, Einmal-Passwort)
                │                      │──► Kennzeichen-Erkennung (Plate Recognizer)
 Admin ────────►│                      │◄── Kontrolleur (Fotos, Prüfung)
                └──────────┬───────────┘
                           ▼
                   Fotos (Dateispeicher auf dem Server des Kunden ❓)
```

**Grundsätze:**
- Die Plattform ist die **eine Quelle der Wahrheit** für „darf dieses Auto hier stehen?“.
- Externe Daten werden **nie gelöscht**, nur aktualisiert oder als storniert markiert.
- Jede Statusänderung (Buchung, Sichtung, Verstoß) wird mit Zeit und Nutzer protokolliert.

---

## 7. Statusmodelle

**Buchung:** `reserviert` → `bezahlt` | `offen` (manuell, Zahlung ausstehend) | `abgebrochen` | `storniert` | `erstattet`
Gültig für die Kontrolle: `bezahlt`, `offen` ❓, sowie alle aktiven Plattform-Buchungen.

**Sichtung:** `offen` (Foto 1) → `verstoß` | `erledigt – nachträglich gebucht` | `erledigt – weggefahren` | `verfallen`

**Verstoß:** `offen` → `in Bearbeitung` → `erledigt` | `eingestellt`

---

## 8. Datenschutz (Grundlage für die Abstimmung mit dem Kunden)

- Fotos von Kennzeichen und Fahrzeugen sind **personenbezogene Daten**.
- Aufbewahrung: Sichtungen ohne Verstoß werden nach ❓ (Vorschlag: 7 Tage) automatisch gelöscht, Verstöße nach ❓ (Vorschlag: nach Abschluss + gesetzliche Frist).
- Zugriff auf Fotos nur für Admins; Kontrolleure sehen nur ihre offenen Sichtungen.
- Hinweisschilder auf dem Gelände, Datenschutzerklärung und AGB **verantwortet Olympiawerk** mit eigener rechtlicher Beratung. Simplifyd setzt die technischen Vorgaben um.
- Server und Daten bevorzugt in Deutschland/EU ❓.

---

## 9. Screens

### Kunde (mobil zuerst)
1. **Startseite / Buchen** – Tarif, Datum, Uhrzeit, Preis, „Jetzt buchen“
2. **Login** – „Mit Apple anmelden“, „Mit Google anmelden“
3. **Kennzeichen** – gespeicherte Fahrzeuge wählen oder neues eingeben
4. **Zusammenfassung** – Zeitraum, Kennzeichen, Preis, AGB-Häkchen → Stripe Checkout
5. **Bestätigung** – „Vielen Dank“, Buchungsdaten, Rechnung
6. **Meine Buchungen** – aktuelle und vergangene Buchungen, Rechnungen
7. **Profil** – Name, E-Mail, Fahrzeuge verwalten, Konto löschen
8. Rechtliches – Impressum, Datenschutz, AGB

### Admin (Desktop zuerst)
1. **Login**
2. **Übersicht** – heute aktive Buchungen, offene Zahlungen, neue Verstöße, Mails „zu prüfen“
3. **Buchungen** – Liste mit Filtern (Quelle, Zeitraum, Status, Kennzeichen), Suche
4. **Buchung – Detail** – alle Daten, Quelle, Rechnung, Zahlungsstatus, Verlauf
5. **Buchung anlegen** – Formular für Telefon-/Mail-Buchungen, Zahlungsart
6. **Zu prüfen** – Mails, die nicht automatisch gelesen werden konnten
7. **Verstöße** – Liste mit Filtern, Export
8. **Verstoß – Detail** – beide Fotos, Zeitstempel, Kennzeichen, Kontrolleur, Status, Notizen
9. **Kontrolleure** – Liste, anlegen, deaktivieren, Passwort neu senden
10. **Einstellungen** – Tarife, Kapazität, Freiparkzeit, Aufbewahrungsfristen

### Kontrolleur (mobil, als Web-App auf dem Homescreen)
1. **Login** + **Passwort ändern** (erster Login)
2. **Prüfen** – großer Kamera-Button, darunter Eingabefeld für manuelle Eingabe
3. **Kennzeichen bestätigen** – Foto, erkannter Vorschlag, korrigieren, „Prüfen“
4. **Ergebnis** – grün / gelb / rot mit Details; bei rot „Sichtung starten“
5. **Offene Sichtungen** – Liste mit Countdown, „Zweites Foto“ (ab 30 Min. aktiv), „Nicht mehr vor Ort“

---

## 10. Abnahmekriterien MVP

- Ein Kunde kann sich mit Apple oder Google anmelden, buchen, mit Stripe bezahlen und erhält eine Mail mit Rechnung.
- Ein Admin kann eine manuelle Buchung mit Zahlungslink und QR-Code anlegen; nach Zahlung ist sie automatisch als bezahlt markiert.
- Buchungen aus den angebundenen Plattformen erscheinen mit Quelle in der Buchungsliste.
- Nicht lesbare Mails erscheinen unter „Zu prüfen“.
- Ein Kontrolleur erhält ein Einmal-Passwort, muss es ändern und kann danach Kennzeichen per Foto prüfen.
- Ein Fahrzeug ohne Buchung erzeugt nach zwei Fotos im Abstand von mindestens 30 Minuten einen Verstoß mit Detailseite.
- Bucht der Fahrer zwischen den beiden Fotos, entsteht kein Verstoß.
- Alle Kernabläufe sind durch automatische End-to-End-Tests abgedeckt (siehe `TECH.md`).
