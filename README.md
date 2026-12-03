# AlpinMarkt — Schweizer Online-Shop (ASP.NET Core + Web-App)

Komplette Full-Stack-Website mit Online-Shop, Kontaktformular, Schweizer Zahlungsarten (**TWINT**, **Visa Card**, **Mastercard**, **Firmen-Mastercard**) und geschütztem **Admin-Konto** zum Einfügen, Bearbeiten und Löschen von Waren.

## Enthaltene Funktionen

- **Online-Shop (CHF inkl. 8.1 % MwSt.)**: Kategoriefilter, Live-Suche, Sortierung, Produktdetail-Ansicht, Warenkorb mit automatischer Versandkosten-Berechnung (Gratis-Versand ab CHF 100.00).
- **Zahlungsarten an der Kasse**:
  - **TWINT** (QR-Code + Pairing-Code + optionale Telefonnummer; vorbereitete Payrexx-Integration)
  - **Visa Card** (Luhn-Prüfziffer, Ablaufdatum- & CVC-Validierung; vorbereitete Stripe-Integration)
  - **Mastercard** (Luhn-Prüfziffer, Ablaufdatum- & CVC-Validierung; vorbereitete Stripe-Integration)
  - **Firmen-Mastercard (B2B)** (inkl. Firmenname, CHE-UID / MwSt.-Nr. und Kostenstelle auf der Quittung)
- **Kontaktbereich**: Standortinfos und Kontaktformular (`POST /api/contact`), das Nachrichten direkt im Admin-Postfach speichert.
- **Admin-Konto (`/api/auth/login` & Dashboard)**:
  - Waren **einfügen**, **bearbeiten** und **löschen**
  - Produktbilder per Datei-Upload (`POST /api/admin/upload`) oder URL hinterlegen
  - Bestellungen prüfen und Bestellstatus ändern (`Neu`, `Bezahlt`, `Versendet`, `Abgeschlossen`, `Storniert`)
  - Kontaktanfragen verwalten und Admin-Passwort ändern
- **Persistente Speicherung**: Alle Produkte, Bestellungen, Kontaktanfragen und Admin-Zugangsdaten werden atomar in `Data/shop-db.json` gespeichert.

## Standard-Admin-Zugang

- **E-Mail:** `admin@alpinmarkt.ch`
- **Passwort:** `Admin2026!`

*(Kann jederzeit direkt im Admin-Dashboard unter **Konto & Zahlungs-API** oder in `appsettings.json` geändert werden.)*

## Projekt lokal starten

```powershell
cd C:\Users\V.Vijayakumar\.gemini\antigravity\scratch\alpinmarkt-shop
dotnet run --urls "http://localhost:5080"
```

Danach im Browser öffnen: `http://localhost:5080`

## Echte Zahlungs-APIs aktivieren (Stripe / Payrexx)

Standardmässig läuft der Shop im **Sandbox-Modus**, sodass alle 4 Zahlungsarten sofort getestet werden können.
Für produktive Abbuchungen tragen Sie Ihre Schlüssel in `appsettings.json` ein:

- **Stripe (Visa, Mastercard, Firmen-Mastercard):** `Payments:Stripe:Enabled = true`, `SecretKey`, `PublishableKey`
- **Payrexx (TWINT Schweiz):** `Payments:Payrexx:Enabled = true`, `InstanceName`, `ApiKey`
