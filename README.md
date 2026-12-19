# Tickwerk

[English version below](#tickwerk-english)

Desktop-App für Aktienkurse ohne Anmeldung, ohne Werbung und ohne Zwang zu
einem bestimmten Anbieter. Für Windows, Linux und Mac.

![Hauptfenster](bilder/beispiel-chart.png)

Die Bilder zeigen erfundene Papiere und Kurse.

## Was Tickwerk kann

- **Watchlist** mit Kurs, Geld und Brief und der Veränderung zum Vortag, in
  frei wählbarer Anzeigewährung.
- **Charts** als Kerzen oder Linie von einem Tag bis zum Maximum, mit
  Echtzeit-Kerzen aus den mitgeschnittenen Kursen, gleitenden
  Durchschnitten, Cursor und Handelszeiten der Heimatbörse.
- **Depot** mit Einstand, Wert, Gewinn und Verlust, realisierten Gewinnen
  und Kontostand; Buchungen von Hand, aus PDF-Abrechnungen der ING oder als
  CSV-Export.
- **Statistik** je Papier: Veränderung, Hoch, Tief, Schwankung und größter
  Rückgang über mehrere Zeiträume, dazu RSI und Durchschnitte; Kerzen als
  CSV für eigene Auswertungen.
- **Mehrere Benutzer**, wahlweise mit Kennwort, jeder mit eigener Watchlist
  und eigenem Depot.
- **Archiv:** Alles, was abgerufen wird, bleibt in einer SQLite-Datei auf
  deinem Rechner und wächst mit jeder Abfrage.
- **Sammeldienst** (eigenes Paket) für einen Rechner, der durchläuft, etwa
  einen Raspberry Pi: schneidet Kurse rund um die Uhr mit, versorgt mehrere
  Geräte und bringt eine Webseite für Handy und Browser mit. Du betreibst
  ihn in eigener Verantwortung: Viele Anbieter erlauben es nicht oder nur
  mit ihrer Zustimmung, Kurse zu speichern oder an andere Personen
  weiterzugeben. Kläre das mit deinem Anbieter, bevor du anderen Zugang
  gibst.

![Depot](bilder/beispiel-depot.png)

## Kursquellen

Tickwerk bringt keine Kursquelle mit. Trage zuerst über „Quellen“ in der
Kopfzeile einen Anbieter mit eigenem Schlüssel ein; vorher findet die Suche
nichts.
Vorlagen für Twelve Data und Finnhub sind dabei. Jeder andere Anbieter, der
auf eine Adresse mit JSON antwortet, lässt sich beschreiben: Adresse mit
Platzhaltern und die Namen der Felder in der Antwort.

![Fenster Quellen](bilder/beispiel-quellen.png)

Was eine Quelle liefert, bestimmt, was geht:

| Die Quelle liefert | Dann geht |
| --- | --- |
| Suche | Papiere finden und beobachten |
| aktuellen Kurs | Watchlist, Depotwert, Echtzeit-Kerzen der Tagesansicht |
| Tageskerzen | lange Ansichten, Statistik, Veränderung zum Vortag |
| feinere Kerzen | Ansichten „1 Tag“, „1 Woche“ und „1 Monat“ auch für die Vergangenheit |

Die Anleitung Schritt für Schritt, ein vollständiges Beispiel und Hilfe bei
Fehlern stehen unter [Datenquellen](datenquellen.md). Eine Vorlage ist
[quellen-beispiel.json](quellen-beispiel.json). Lies vor dem Eintragen die Nutzungsbedingungen
des Anbieters.

## Installieren und starten

Die Pakete stehen unter [Releases](../../releases/latest). Wie man sie einspielt, steht im [Handbuch](handbuch.md#installieren). Für jedes System gibt es ein
Installationspaket und ein Archiv zum Entpacken.

Deine Daten liegen getrennt vom Programm (Windows: `%LOCALAPPDATA%\Tickwerk`,
Linux: `~/.local/share/Tickwerk`, Mac:
`~/Library/Application Support/Tickwerk`) und bleiben bei einer neuen
Programmausgabe erhalten.

## Dokumentation

Im Programm über „Hilfe“ oder F1, und hier:

| Seite | Inhalt |
| --- | --- |
| Handbuch | Bedienung von Watchlist, Chart, Depot, Statistik und Kursquellen ([handbuch.md](handbuch.md)) |
| [Börsenwissen](boersenwissen.md) | Kurse und Kerzen lesen, Orderarten, Kosten, Steuern in Deutschland |
| [Sammeldienst](sammeldienst.md) | Einrichtung auf Linux, Windows und Mac, Webseite, Schnittstelle |
| [Datenquellen](datenquellen.md) | Quellen einrichten und beschreiben |
| [Aufbau des Programms](architektur.md) | Bestandteile, Datenfluss, Tabellen der Datenbank, Zugriffsregeln |
| Lizenzen | Nutzungsbedingungen und Bestandteile anderer Autoren ([LICENSE.md](LICENSE.md)) |

## Hinweis

Tickwerk ist keine Anlage- und keine Steuerberatung. Kurse können falsch,
verspätet oder lückenhaft sein. Das Programm wird ohne Gewähr
bereitgestellt.

---

# Tickwerk (English)

Stock prices, charts and portfolio on your own computer.

Tickwerk is a desktop app for Windows, Linux and Mac. It shows prices and
charts, keeps a portfolio and computes its own statistics, with no account,
no ads and no tie to a particular data provider. All data stays on your
computer.

## What Tickwerk does

- **Watchlist** with last price, bid and ask and the change since the
  previous close, in the currency you choose.
- **Charts** as candlesticks or a line, from one day to the full history,
  with moving averages, a crosshair and the trading hours of the home
  exchange.
- **Portfolio** with cost basis, value, profit and loss, realised gains and
  cash balance. Enter transactions by hand or import PDF statements from
  ING (Germany).
- **Statistics** per security: change, high, low, volatility and maximum
  drawdown over several periods, plus RSI and averages. Candles can be
  saved as CSV.
- **Multiple users**, each with their own watchlist and portfolio,
  optionally password-protected.
- **Archive:** everything fetched once stays in a SQLite file and remains
  available even when the provider no longer serves it.
- **Collector service** for an always-on machine such as a Raspberry Pi: it
  records prices around the clock, serves several devices and includes a
  web page for phone and browser. You run it at your own responsibility: many providers do not allow prices to be stored or passed on to other people, or only with their consent. Check with your provider before you give others access.

## Why Tickwerk ships without a price source

Tickwerk was built for personal use. Price data, however, belongs to the
exchanges and data providers, and their terms generally do not allow the
data to be passed on together with a program. So Tickwerk is the
tool without the data: it ships with no price source. You add a provider
where you have your own access, usually with a free key, and use its data
under its terms. European Central Bank exchange rates are freely available
and built in.

## Setting up price sources

Templates for Twelve Data and Finnhub are included; you only enter your
key. Any other provider that answers a URL with JSON can be described: the
URL with placeholders and the names of the fields in the response. What the
source delivers determines what works:

| The source delivers | Then you get |
| --- | --- |
| search | find securities and add them to the watchlist |
| current price | watchlist, portfolio value, live candles in the day view |
| daily candles | long-range views, statistics, change since previous close |
| finer candles | day, week and month views for the past as well |

The built-in help walks you through the setup step by step.

## Download and install

- **Windows:** `…-win-x64-setup.msi`. The installer sets up the app and,
  if you choose, the collector service.
- **Debian, Ubuntu, Raspberry Pi OS:** `sudo apt install ./tickwerk_…_amd64.deb`
  (Raspberry Pi: `…_arm64.deb`).
- **Mac:** open `…-osx-arm64.dmg` (Intel: `…-osx-x64.dmg`) and drag Tickwerk
  to “Applications”.
- **Without installing:** unpack the archive for your system and run it.

All packages include .NET; nothing else needs to be installed. The packages
are not code-signed, so Windows and macOS show a warning on first launch.
The manual ([handbuch.md](handbuch.md), in German) explains how to proceed.

## Notes

- The user interface and the manual are in German.
- Tickwerk is free of charge. The unmodified package may be passed on; the
  source code is not published. See [LICENSE.md](LICENSE.md) for the full wording (in German).
- Tickwerk is not investment or tax advice. Prices may be wrong, delayed or
  incomplete. The program is provided without warranty.

Downloads are on the [releases page](../../releases/latest).
