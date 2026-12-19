# Aufbau des Programms

## Bestandteile

```
App (Windows, Linux, Mac)
      |
      +--- eigene Datenbank auf diesem Rechner
      |
      +--- oder: Sammeldienst im eigenen Netz ---- seine Datenbank
                       |
                 Webseite für Handy und Browser

Datenbank und Sammeldienst fragen die Kursquellen aus quellen.json.
```

- Die **App** ist die Oberfläche. Sie arbeitet entweder mit einer eigenen
  Datenbank auf dem Rechner oder mit einem Sammeldienst; die Bedienung ist
  dieselbe.
- Das **Archiv** ist eine SQLite-Datenbank in einer Datei (`tickwerk.db`).
  Alles, was abgerufen wird, landet dort und wird beim nächsten Mal von dort
  gelesen.
- Die **Kursquellen** stehen in `quellen.json` neben der Datenbank; siehe
  [Datenquellen](datenquellen.md).
- Der **Sammeldienst** ist ein eigenes Programm für einen Rechner, der
  durchläuft. Er schneidet Kurse rund um die Uhr mit, hält Benutzer,
  Watchlists und Depots für mehrere Geräte und bringt eine Webseite mit;
  siehe [Sammeldienst](sammeldienst.md).

## Datenfluss

1. **Kurs:** Tickwerk fragt die Quellen in der Reihenfolge aus
   `quellen.json`; die erste Antwort zählt. Der Kurs wird als Einzelkurs
   gespeichert, wenn er sich geändert hat, mindestens aber einmal je Minute.
   Aus den Einzelkursen entstehen die Echtzeit-Kerzen der Tagesansicht.
2. **Kerzen:** Tickwerk holt von der Quelle nur, was seit dem letzten
   gespeicherten Stand fehlt, speichert es und liest die Reihe aus dem
   Archiv. Fällt die Quelle aus, kommt der gespeicherte Stand.
3. **Währung:** Im Archiv stehen Kurse in der Währung der Quelle. Erst die
   Anzeige rechnet in deine Anzeigewährung um, mit den Referenzkursen der
   Europäischen Zentralbank.

## Datenmodell (SQLite)

Die Datenbank lässt sich mit jedem SQLite-Werkzeug lesen, zum Beispiel für
eigene Auswertungen.

| Tabelle | Inhalt | Schlüssel |
| --- | --- | --- |
| `instruments` | Papiere mit Name, ISIN, WKN, Symbol und Währung | `id` (ISIN oder `SYM:`+Symbol) |
| `candles` | Kerzen je Papier, Quelle und Auflösung | Papier, Quelle, Auflösung, Zeit |
| `ticks` | Einzelkurse mit Geld und Brief | Papier, Quelle, Zeit |
| `users` | Benutzer mit Anzeigewährung, Kennwort-Hash, Freigabe für alle | `id`, Name eindeutig |
| `sessions` | Hashes der Sitzungskennzeichen | Hash |
| `depot_shares` | Freigaben eines Depots an einzelne Benutzer | Besitzer, Betrachter |
| `watchlist` | Papiere je Benutzer mit ihrer Position in der Liste | Benutzer, Papier |
| `transactions` | Käufe und Verkäufe je Benutzer | `id` |
| `settings` | Einstellungen der App | `key` |

Zeiten stehen als Unix-Zeit in UTC (Kerzen in Sekunden, Einzelkurse in
Millisekunden). Die Auflösung einer Kerze steht in Sekunden (60, 300, 3600,
86400). Geldbeträge der Depotbuchungen stehen als Text, damit keine
Rundungsfehler entstehen.

## Benutzer und Zugriffsregeln

Jeder Benutzer hat eine eigene Watchlist, ein eigenes Depot und eine eigene
Anzeigewährung. Kurse gehören keinem Benutzer: beobachten zwei Benutzer
dasselbe Papier, wird es einmal gespeichert.

App und Sammeldienst wenden dieselben Regeln an:

- Kurse, Kerzen und Benutzernamen: für alle.
- Watchlist, Buchungen, Einstellungen: nur der Benutzer selbst.
- Depot lesen: der Besitzer und wem er es freigegeben hat (`share_all` in
  `users`, einzelne Freigaben in `depot_shares`).

Anmeldung: Das Kennwort wird mit PBKDF2 (SHA-256, 200.000 Runden, eigenes
Salt) gespeichert. Eine Anmeldung liefert ein zufälliges Sitzungskennzeichen;
in `sessions` steht nur dessen Hash. Die App merkt sich das Kennzeichen lokal
und setzt die Sitzung beim nächsten Start fort. Eine Kennwortänderung beendet
alle Sitzungen des Benutzers. Profile ohne Kennwort kann jeder wählen.

Die Regeln schützen Benutzer voreinander, nicht vor dem Betreiber der
Datenbank; siehe die Warnung in [sammeldienst.md](sammeldienst.md).

## Sammeldienst

Der Sammeldienst hat zwei Takte: alle 5 Sekunden der Kurs jedes Papiers, das
irgendein Benutzer beobachtet, alle 6 Stunden die Kerzen aller Auflösungen.
Ein neu hinzugefügtes Papier bekommt seine Kerzen im nächsten Durchlauf. Wie
oft eine Quelle tatsächlich gefragt wird, begrenzt ihr
`mindestabstandSekunden`.

Fragen Sammeldienst und mehrere Apps zugleich nach demselben Kurs, geht nur
ein Abruf an die Quelle: Ein gespeicherter Kurs, der jünger als 3 Sekunden
ist, wird ohne neuen Abruf geliefert.

Der Sammeldienst spricht unverschlüsseltes HTTP und gehört in ein eigenes,
geschütztes Netz. Den Zugang zu den Daten einzelner Benutzer regelt die
Anmeldung. Einrichtung, Schnittstelle und Hinweise stehen in
[sammeldienst.md](sammeldienst.md).
