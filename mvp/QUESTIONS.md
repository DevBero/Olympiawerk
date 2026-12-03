# Offene Fragen an Olympiawerk

> Stand: 02.12.2026 · Bezug: `BRIEF.md`, `TECH.md`
> Die Fragen unter **A** beeinflussen Umfang und Preis am stärksten – bitte zuerst klären.

---

## A. Umfang und Preis (dringend)

### Plattformen
1. **Easypark:** Haben Sie Zugang zu einer API (Zugangsdaten, Dokumentation, Ansprechpartner)? Oder nur zum Dashboard?
2. **Parkster:** Gleiche Frage – API-Zugang vorhanden oder nur Dashboard?
3. **Parkimeter:** Steht in den Bestätigungs-Mails das **Kennzeichen**? Bitte 3–5 echte Beispiel-Mails schicken (auch Änderung und Storno, falls vorhanden).
4. **Mobypark:** Nutzen Sie Mobypark noch? Wenn ja: kommen die Buchungen auch per Mail?
5. ~~Gibt es weitere Kanäle, über die heute gebucht wird?~~ **Geklärt (03.12.2026):** Nein, keine weiteren Kanäle.

### Volumen (für die Wirtschaftlichkeitsrechnung)
6. Wie viele Buchungen pro Monat kommen über jede Plattform?
7. Welcher Umsatz pro Monat läuft über jede Plattform?
8. ~~Welche Provision zahlen Sie je Plattform?~~ **Geklärt (03.12.2026):** Olympiawerk zahlt 15 %, der Parkkunde zusätzlich 5 % – je Plattform.
9. Wie viele Buchungen kommen per Telefon/Mail pro Monat?
10. Wie viele Stunden pro Woche kosten heute Kontrollen, Excel-Pflege und Rechnungen?
11. Wie viele Verstöße stellen Sie heute pro Monat fest – und wie hoch ist die Vertragsstrafe pro Verstoß?

### Gelände und Tarife
12. Bestätigung: Es gibt **einen** Standort, und Kunden buchen einen Platz auf dem Gelände (keinen festen Stellplatz)?
13. Wie viele Plätze stehen für Buchungen zur Verfügung (Kapazität)?
14. Sollen Plattform-Buchungen (Easypark etc.) die Kapazität für Direktbuchungen mindern, oder sind die Kontingente getrennt?
15. Welche Tarife gibt es heute (Stunde, Tag, Woche, Monat, Dauerparker) und zu welchen Preisen?
16. Gibt es unterschiedliche Preise je Tageszeit, Wochentag oder Veranstaltung?
17. Soll die Direktbuchung günstiger sein als über die Plattformen?

---

## B. Abläufe

### Buchung und Zahlung
18. Wie weit im Voraus darf gebucht werden? Gibt es eine Mindest- oder Höchstdauer?
19. Stornierung: Bis wann darf ein Kunde stornieren, und gibt es eine Erstattung?
20. Darf ein Kunde eine Buchung verlängern oder ändern?
21. Gilt eine **manuelle Buchung mit offener Zahlung** bei der Kontrolle bereits als gültig?
22. Sollen Kunden sich nur mit Apple/Google anmelden können, oder zusätzlich per E-Mail-Link (für Kunden ohne Apple/Google-Konto)?

### Rechnungen
23. Rechnungsangaben: Firmenname, Anschrift, USt-ID, Steuersatz (19 %?), sind Sie Kleinunternehmer?
24. Rechnungen schreiben Sie heute mit „Mein Büro“. Ist es in Ordnung, dass Parkrechnungen künftig über Stripe erzeugt werden (eigener Nummernkreis)? Oder muss es eine Übergabe an „Mein Büro“ / Ihren Steuerberater geben (z. B. monatlicher Export)?
25. Wer bekommt bei Ihnen eine Kopie jeder Rechnung?

### Kontrolle und Verstöße
26. Wie viele Kontrolleure gibt es, und mit welchen Handys arbeiten sie (iPhone / Android)?
27. Gilt die 30-Minuten-Freiparkzeit auch, wenn eine Buchung **abgelaufen** ist – oder ist ein abgelaufenes Ticket sofort eine Sichtung?
28. Gibt es eine Kulanzzeit nach Ablauf einer Buchung (z. B. 10 Minuten)?
29. Wie lange darf eine Sichtung offen bleiben, bevor sie verfällt (z. B. bis Tagesende)?
30. Was passiert heute mit einem Verstoß (Brief, Inkasso, Anwalt)? Welche Daten braucht der nächste Schritt aus der App?
31. Wer im Büro bearbeitet die Verstöße (Anzahl Admins)?

---

## C. Datenschutz und Recht

32. Wie lange sollen Fotos gespeichert werden?
   - Sichtungen **ohne** Verstoß (Vorschlag: 7 Tage)
   - Verstöße (Vorschlag: bis Abschluss + gesetzliche Frist)
33. Gibt es bereits Hinweisschilder zur Kontrolle und zur Vertragsstrafe auf dem Gelände?
34. Wer prüft Datenschutzerklärung, AGB für die Direktbuchung und die Verarbeitung der Kennzeichen-Fotos (Ihr Anwalt / Datenschutzbeauftragter)?
35. Müssen die Daten in Deutschland gespeichert werden, oder reicht die EU?

---

## D. Technik und Konten

36. **Server:** Was für Server haben Sie? Gemietet (welcher Anbieter, z. B. Hetzner, Strato, IONOS) oder im Büro?
37. Wer betreut die Server heute (Updates, Backups)? Ist Docker installiert oder installierbar?
38. Soll die Buchungsseite unter **olympiawerk.de** laufen (z. B. `olympiawerk.de/parken` oder `parken.olympiawerk.de`)? Wer verwaltet die Domain/DNS?
39. Welches Postfach soll Mails versenden (z. B. `buchung@olympiawerk.de`), und darf ein eigenes Postfach für den Import der Plattform-Mails angelegt werden?
40. **Stripe:** Konto wird neu auf Olympiawerk angelegt – wer ist Ansprechpartner für die Verifizierung (Ausweis, Bankkonto, Handelsregister)?
41. **Apple-Login:** Für die Anmeldung mit Apple ist ein Apple-Developer-Konto (99 $/Jahr) auf Olympiawerk nötig. Einverstanden?
42. **GitHub:** Wir legen eine GitHub-Organisation für Olympiawerk an. Wer bekommt den Owner-Zugang (E-Mail-Adresse für die Einladung)?
43. Haben Sie Logo, Farben und Schriften für die Buchungsseite, oder soll sie sich an der bestehenden Website orientieren?

---

## F. Ergänzt nach dem Klick-Prototyp (03.12.2026)

46. Wird eine Zahlung abgebrochen, halten wir den Platz kurz frei. Sind 15 Minuten in Ordnung?
47. Was sieht der Kontrolleur bei einer gültigen Buchung? Vorschlag: nur „gültig“, Quelle und Zeitraum – keine Namen oder Kontaktdaten.
48. Soll das Büro bei einem neuen Verstoß benachrichtigt werden (z. B. per Mail)?
49. Von welcher Adresse sollen Bestätigungen und Rechnungen kommen, und gibt es Logo und Farben dafür?

> Kundenversion als PDF: `mvp/kunde/Olympiawerk-Offene-Fragen.pdf` – bewusst gekürzt auf **18 Fragen**, die Technik und Screens betreffen (Plattform-Anbindung, Buchung/Tarife, Kontrolle, Technik). Volumen, Recht/Datenschutz, Rechnungsangaben, Konten und Zeitplan klären wir in einer zweiten Runde.

---

## E. Zeitplan

44. Gibt es ein Wunschdatum für den Start, z. B. vor einer Saison oder Veranstaltung?
45. Wer ist auf Ihrer Seite Ansprechpartner für Fragen und Abnahme während des Projekts?
