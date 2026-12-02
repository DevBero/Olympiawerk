# TECH – Olympiawerk Parkplattform (MVP)

> Stand: 02.12.2026 · Fachliche Logik: `BRIEF.md` · Offene Fragen: `QUESTIONS.md`

## 1. Leitlinien

1. **Günstig zu bauen** – fertige Bausteine statt Eigenbau, wo es sicher geht.
2. **Anbieterunabhängig** – läuft auf dem Server des Kunden, bei einem Hoster oder in der Cloud, ohne Umbau.
3. **Leicht übergebbar** – gängige Technik, klare Struktur, Dokumentation im Repo.
4. **Alles auf den Kunden** – GitHub-Organisation, Stripe, Server, Domain und Dienste laufen auf Olympiawerk. Simplifyd ist als Teammitglied eingeladen.

---

## 2. Technik im Überblick

| Bereich | Wahl | Warum |
|---|---|---|
| App (Frontend + Backend) | **Next.js (App Router) + TypeScript** | Eine Codebasis für Kunde, Admin und Kontrolleur; sehr verbreitet |
| UI | **Tailwind CSS + shadcn/ui** | Schnell, sauber, keine Lizenzkosten |
| Datenbank | **PostgreSQL** | Standard, läuft überall |
| Datenbankzugriff | **Drizzle ORM** + Migrationen | Typsicher, leichtgewichtig, SQL bleibt lesbar |
| Login | **Better Auth** | Apple- und Google-Login für Kunden, E-Mail + Passwort für Admin/Kontrolleure, Rollen, Sessions in der eigenen DB |
| Zahlung & Rechnung | **Stripe** (Checkout, Invoicing, Webhooks) | Karte, Apple Pay, Google Pay, Rechnungen mit Zahlungslink |
| Kennzeichen-Erkennung | **Plate Recognizer** (Snapshot Cloud API) | Spezialisiert auf Kennzeichen inkl. deutscher Schilder |
| Fotos | **Speicher-Adapter**: lokales Dateisystem oder S3-kompatibel | Je nach Server des Kunden (siehe 5.) |
| Mails senden | **SMTP** (Postfach des Kunden) oder Mail-Dienst (z. B. Resend/Postmark) | Über einen Adapter austauschbar |
| Mails empfangen | **IMAP-Abruf** (`imapflow` + `mailparser`) | Funktioniert mit jedem Postfach |
| Hintergrund-Jobs | **Worker-Prozess** mit Zeitplan (z. B. `pg-boss` auf Postgres) | API-Abgleich, Mail-Import, Fristen, Löschung – ohne extra Infrastruktur |
| Validierung | **Zod** | Gleiche Regeln in Formularen, API und Importen |
| QR-Codes | **qrcode** (npm) | QR für Zahlungslinks |
| Fehler-Monitoring | **Sentry** (kostenloser Tarif) | Fehler früh sehen |
| Tests | **Vitest** + **Playwright** (E2E) ❓ Cypress | siehe 7. |
| Auslieferung | **Docker** (App + Worker), **GitHub Actions** | Gleiches Paket für Test und Live |

---

## 3. Architektur

```
┌────────────────────────── Next.js-App ──────────────────────────┐
│  /(kunde)        Buchen, Meine Buchungen, Profil                │
│  /admin          Buchungen, Verstöße, Kontrolleure, Einstellungen│
│  /kontrolle      Prüfen, Sichtungen (PWA, mobil)                │
│  /api/webhooks   Stripe, ggf. Easypark/Parkster                 │
│  /api/auth       Better Auth                                    │
│                                                                 │
│  src/domain      Fachlogik (Buchung, Kennzeichen, Sichtung …)   │
│  src/adapters    Stripe, Plate Recognizer, Storage, Mail,       │
│                  Easypark, Parkster, Mail-Parser                │
└──────────────┬────────────────────────────────┬─────────────────┘
               │                                │
        ┌──────▼──────┐                  ┌──────▼──────┐
        │ PostgreSQL  │◄─────────────────│   Worker    │  Zeitpläne:
        └─────────────┘                  └─────────────┘  - API-Abgleich (2–5 Min.)
                                                          - Mail-Import (1–2 Min.)
               Fotos: Dateisystem / S3-kompatibel          - Reservierungen verfallen
                                                          - Sichtungen verfallen
                                                          - Löschfristen (täglich)
```

**Wichtige Regel:** Die Fachlogik (`src/domain`) kennt keine externen Dienste. Alles Externe läuft über Adapter mit klarer Schnittstelle. So lassen sich Dienste austauschen und in Tests durch Attrappen ersetzen.

### Projektstruktur (Vorschlag)

```
olympiawerk-parken/
├─ src/
│  ├─ app/              # Next.js-Routen (kunde, admin, kontrolle, api)
│  ├─ domain/           # Fachlogik, rein und testbar
│  ├─ adapters/         # stripe/, plate/, storage/, mail/, imports/
│  ├─ db/               # Drizzle-Schema, Migrationen, Seed-Daten
│  ├─ jobs/             # Worker-Jobs
│  └─ lib/              # Auth, Rechte, Hilfsfunktionen
├─ tests/
│  ├─ unit/             # Vitest
│  ├─ integration/      # Vitest + echte Test-Datenbank
│  ├─ e2e/              # Playwright
│  └─ fixtures/         # Beispiel-Mails, Testfotos, API-Antworten
├─ docker/              # Dockerfile, docker-compose.yml
├─ docs/                # BRIEF, TECH, Betrieb, Übergabe
└─ .github/workflows/   # CI
```

---

## 4. Datenbank (Entwurf)

| Tabelle | Wichtige Spalten |
|---|---|
| `user` | id, name, email, role (`kunde`/`admin`/`kontrolleur`), must_change_password, active, created_at |
| `account`, `session`, `verification` | von Better Auth verwaltet (Apple, Google, Passwort) |
| `vehicle` | id, user_id, plate_display, plate_normalized, created_at |
| `tariff` | id, name, unit (`stunde`/`tag`/…), duration, price_gross_cents, vat_rate, active |
| `booking` | id, source, external_id, plate_display, plate_normalized, starts_at, ends_at, status, payment_status, price_cents, user_id?, customer_name?, customer_email?, customer_phone?, tariff_id?, stripe_checkout_id?, created_by, created_at, updated_at |
| `invoice` | id, booking_id, stripe_invoice_id, number, amount_cents, status, hosted_url, pdf_url, created_at |
| `sighting` | id, plate_normalized, plate_display, photo1_key, photo1_at, photo2_key?, photo2_at?, inspector_id, status, ocr_confidence, created_at |
| `violation` | id, sighting_id, status, notes, updated_by, updated_at |
| `import_log` | id, source, received_at, raw_ref, result (`ok`/`zu_prüfen`/`fehler`), booking_id?, error? |
| `audit_log` | id, entity, entity_id, action, user_id, data, created_at |
| `setting` | key, value (Kapazität, Freiparkzeit, Löschfristen) |

**Indizes und Regeln:**
- `booking (plate_normalized, starts_at, ends_at)` – schnelle Prüfung bei der Kontrolle
- Eindeutig: `booking (source, external_id)` – keine doppelten Importe
- Eindeutig: `invoice (stripe_invoice_id)`; Webhooks werden idempotent verarbeitet (Stripe-Event-ID merken)
- Geldbeträge immer in Cent (Integer), Zeiten in UTC, Anzeige in `Europe/Berlin`

---

## 5. Externe Dienste im Detail

### Login – Better Auth
- **Kunden:** Apple- und Google-Login (OAuth). ❓ Zusätzlich E-Mail-Link als Ausweichweg?
  - Apple-Login braucht ein **Apple-Developer-Konto** (99 $/Jahr) auf Olympiawerk.
  - Apple kann eine versteckte Weiterleitungs-E-Mail liefern – Rechnungsmails funktionieren trotzdem.
- **Admin/Kontrolleure:** E-Mail + Passwort, Rollen-Plugin. Einmal-Passwort über eigenes Flag `must_change_password`; die App leitet bis zur Änderung zwingend auf „Passwort ändern“.
- Optional später: Zwei-Faktor-Login für Admins (Better-Auth-Plugin).

### Stripe
- **Direktbuchung:** Stripe Checkout (Zahlungsarten: Karte, Apple Pay, Google Pay) mit automatischer Rechnungserstellung. Webhook `checkout.session.completed` → Buchung `bezahlt`.
- **Manuelle Buchung:** Stripe Invoice mit gehosteter Zahlungsseite. Die App erzeugt daraus einen QR-Code und verschickt Mail + Link. Webhook `invoice.paid` → Buchung `bezahlt`.
- **Erstattung:** im MVP über das Stripe-Dashboard; Webhook `charge.refunded` → Buchung `erstattet`.
- Webhooks werden signiert geprüft und idempotent verarbeitet.
- Entwicklung und Tests im **Stripe-Testmodus**, Stripe CLI für lokale Webhooks.
- ❓ Rechnungsangaben (Firma, USt-ID, Steuersatz, Nummernkreis) und Abgrenzung zu „Mein Büro“ klären.

### Plate Recognizer
- Bild wird **serverseitig** an die API geschickt (API-Schlüssel nie im Browser).
- Region-Hinweis `de` für bessere Treffer; Ergebnis mit Konfidenz wird gespeichert.
- Fällt der Dienst aus, kann der Kontrolleur das Kennzeichen immer von Hand eingeben.
- Bilder werden vor dem Upload im Browser verkleinert (schneller über Mobilfunk, günstiger Speicher).

### Fotos – Speicher-Adapter
- Schnittstelle `put / getSignedUrl / delete`.
- **Variante A – Server des Kunden:** Dateien im Dateisystem (Docker-Volume) oder MinIO (S3-kompatibel) auf dem Server.
- **Variante B – S3-kompatibler Dienst:** z. B. Hetzner Object Storage oder Cloudflare R2.
- Fotos werden nie öffentlich ausgeliefert, nur über kurzlebige, signierte Links für Admins.
- Automatische Löschung nach den vereinbarten Fristen (täglicher Job).

### Plattform-Importe
- **Easypark / Parkster:** Adapter pro Plattform. Details erst nach Klärung des API-Zugangs ❓.
- **Parkimeter-Mails:** IMAP-Abruf des Import-Postfachs, Parser pro Mail-Vorlage, Tests mit echten Beispiel-Mails als Fixtures. Nicht erkannte Mails → Status `zu_prüfen`.

---

## 6. Hosting und Betrieb

Die App wird als **Docker-Paket** gebaut (Image für App und Worker). Dadurch ist der Ort austauschbar:

| Variante | Geeignet wenn | Laufende Kosten (ca.) |
|---|---|---|
| **A – Server des Kunden** (gemieteter Server) | Kunde hat einen erreichbaren Server mit Docker ❓ | 0 € extra (Server vorhanden) |
| **B – Hetzner Cloud** (Deutschland) | Kein passender Server vorhanden | ca. 5–15 €/Monat |
| **C – Vercel + verwaltetes Postgres** | Schnellster Start, wenig Betrieb | ca. 0–45 $/Monat |

Bei A und B: `docker compose` mit App, Worker, PostgreSQL und Caddy (automatisches HTTPS). **Ein Server im Büro ist nicht geeignet** (Erreichbarkeit für Stripe-Webhooks und Kontrolleure unterwegs).

**Betrieb (Teil des Wartungsvertrags):**
- Tägliches Datenbank-Backup (`pg_dump`) + Fotos, extern gespeichert, Wiederherstellung getestet
- Updates von Abhängigkeiten und Sicherheits-Patches
- Monitoring: Sentry für Fehler, Uptime-Check für Erreichbarkeit
- Umgebungen: **Entwicklung**, **Staging** (Stripe-Testmodus), **Live**

---

## 7. Tests

### Testpyramide

| Ebene | Werkzeug | Was |
|---|---|---|
| **Unit** | Vitest | Kennzeichen-Normalisierung, Gültigkeitsprüfung, 30-Minuten-Regel, Verfügbarkeit, Preisberechnung, Mail-Parser |
| **Integration** | Vitest + echte Postgres (Docker/Testcontainers) | Datenbankabfragen, Importe (keine Duplikate), Webhook-Verarbeitung (idempotent), Rechte pro Rolle |
| **End-to-End** | **Playwright** (Empfehlung) | Komplette Abläufe im Browser aus Sicht von Kunde, Admin und Kontrolleur |

**Playwright statt Cypress (Empfehlung):** Playwright kann in einem Test mehrere Nutzer gleichzeitig steuern (z. B. Admin legt Kontrolleur an, Kontrolleur loggt sich ein), Handys emulieren, Datei-/Kamera-Uploads simulieren und die Uhr vorstellen (für die 30-Minuten-Regel). Parallele Läufe sind kostenlos. Cypress ist ebenfalls möglich, wenn ihr es bevorzugt ❓ – die Testfälle bleiben gleich.

### Externe Dienste in Tests
- **Stripe:** Testmodus + Stripe CLI für echte Webhooks in Staging; in CI werden Webhook-Events simuliert.
- **Plate Recognizer:** Attrappe, die für Testfotos feste Kennzeichen zurückgibt.
- **Easypark/Parkster:** Attrappen mit aufgezeichneten API-Antworten.
- **Mails:** lokaler Test-Mailserver (z. B. Mailpit) – Tests lesen Einmal-Passwörter und Rechnungsmails direkt aus.
- **Zeit:** Die Uhr wird in Tests gesteuert, statt 30 Minuten zu warten.

### End-to-End-Testfälle (MVP)

**Kunde**
- [ ] Login mit Google (in Tests über Test-Login simuliert), Kennzeichen anlegen, buchen, Testzahlung → Bestätigungsmail mit Rechnung
- [ ] Zahlung abgebrochen → Reservierung verfällt nach 15 Minuten
- [ ] Gelände voll → Buchung nicht möglich, verständliche Meldung
- [ ] „Meine Buchungen“ zeigt nur eigene Buchungen

**Admin**
- [ ] Manuelle Buchung mit Zahlungslink → Mail mit Link/QR → Zahlung (Webhook) → Status „bezahlt“
- [ ] Manuelle Buchung „bereits bezahlt“ markieren
- [ ] Nicht lesbare Mail erscheint unter „Zu prüfen“ und kann von Hand ergänzt werden
- [ ] Buchungsliste nach Quelle, Status und Kennzeichen filtern
- [ ] Kontrolleur anlegen, deaktivieren, Passwort neu senden
- [ ] Verstoß filtern, Detailseite mit beiden Fotos öffnen, Status ändern, CSV exportieren

**Kontrolleur**
- [ ] Erster Login mit Einmal-Passwort → Passwortänderung erzwungen
- [ ] Foto mit gültiger Buchung → grün, mit Quelle
- [ ] Kennzeichen-Vorschlag korrigieren → Prüfung mit korrigiertem Wert
- [ ] Ohne Buchung → Sichtung; zweites Foto vor 30 Min. gesperrt
- [ ] Nach 30 Min. ohne Buchung → Verstoß angelegt
- [ ] Zwischen den Fotos gebucht → kein Verstoß
- [ ] „Nicht mehr vor Ort“ → kein Verstoß

**Rechte & Sicherheit**
- [ ] Kunde kann keine Admin- oder Kontrollseiten öffnen (auch nicht über die API)
- [ ] Kontrolleur sieht keine Kundendaten außer dem Prüfergebnis
- [ ] Fotos sind ohne gültigen, signierten Link nicht abrufbar

### CI (GitHub Actions)
Bei jedem Pull Request: Lint → Typprüfung → Unit → Integration → E2E (gegen Docker-Postgres und Mailpit). Nur grüne Pull Requests werden gemergt. Deployment auf Staging automatisch, auf Live per Freigabe.

---

## 8. Laufende Kosten für den Kunden (Schätzung, ohne Wartung)

| Posten | Kosten | Hinweis |
|---|---|---|
| Hosting | 0–15 €/Monat | je nach Variante (6.) |
| Stripe | 1,5 % + 0,25 € pro Zahlung | Standard EWR-Karten, nur bei Umsatz |
| Plate Recognizer | Monatstarif je nach Anzahl Abfragen | aktuellen Tarif vor Angebot prüfen |
| Apple-Developer-Konto | 99 $/Jahr | nur für Apple-Login |
| Mailversand | 0–20 €/Monat | eigenes SMTP oder Mail-Dienst |
| Sentry, GitHub | 0 € | kostenlose Tarife reichen |
| Domain | vorhanden | olympiawerk.de ❓ |

Wartung durch Simplifyd wird separat monatlich berechnet.

---

## 9. Sicherheit

- HTTPS überall, sichere Cookies, CSRF-Schutz (Better Auth)
- Rechte serverseitig pro Rolle und pro Datensatz
- Rate-Limits für Login und Kennzeichen-Erkennung
- Geheimnisse (API-Schlüssel) nur als Umgebungsvariablen, nie im Repo
- Server-Zeitstempel für alle Beweisdaten; Fotos unveränderlich gespeichert (neues Foto = neue Datei)
- Audit-Log für Statusänderungen

---

## 10. Repository und Übergabe

- Repo in der **GitHub-Organisation von Olympiawerk**, Simplifyd als Mitglied
- `README.md` mit Start in 5 Minuten (Docker), `docs/BETRIEB.md` (Backup, Deployment, Wiederherstellung), `docs/UEBERGABE.md`
- Alle Konten (Stripe, Server, Plate Recognizer, Apple, Mail) auf Olympiawerk
- Datenexport aller Buchungen und Verstöße als CSV jederzeit im Admin
