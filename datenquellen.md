# Datenquellen

Tickwerk bringt keine Kursquelle mit. Kurse, Kerzen und die Suche kommen von
Anbietern, die du selbst einträgst, in der Regel mit einem eigenen,
kostenlosen Schlüssel.

Die Wechselkurse sind Euro-Referenzkurse der Europäischen Zentralbank,
abgerufen über <https://frankfurter.dev/>; sie sind immer dabei. Alle Abrufe
senden nur eine Browser-Kennung, keine persönlichen Angaben.

## Kursquellen einrichten

Welche Quellen Tickwerk befragt, steht in der Datei `quellen.json` neben der
Datenbank `tickwerk.db` (Windows: `%LOCALAPPDATA%\Tickwerk`, Linux:
`~/.local/share/Tickwerk`; beim Sammeldienst der Ordner seiner Datenbank).
Fehlt die Datei, gibt es keine Kursquelle.
Gibt es sie, gelten genau die Einträge darin, in dieser Reihenfolge. In der App
lässt sich die Datei über „Quellen“ in der Kopfzeile bearbeiten; das wirkt
sofort, entfernt aber Kommentare aus einer von Hand gepflegten Datei. Nach
einer Änderung von Hand App oder Sammeldienst neu starten. Ist die App mit einem
Sammeldienst verbunden, zählen dessen Quellen. „Info“ in der App und
`/api/info` beim Sammeldienst zeigen die aktiven Quellen.

Eine Vorlage zum Kopieren ist [quellen-beispiel.json](quellen-beispiel.json);
sie liegt auch den Paketen bei.

### Was eine Quelle liefern kann und was dann geht

Eine Quelle kann drei Dinge liefern: die Suche, den aktuellen Kurs und
Kerzen. Jedes davon schaltet Teile des Programms frei. Mehrere Quellen
ergänzen sich; für jede Frage gilt die erste Quelle in der Liste, die sie
beantwortet.

| Die Quelle liefert | Dann geht |
| --- | --- |
| Suche | Papiere über das Suchfeld finden und in die Watchlist nehmen |
| aktuellen Kurs | Kurs in der Watchlist, Depotwert mit Gewinn und Verlust, Echtzeit-Kerzen in der Tagesansicht aus den mitgeschnittenen Kursen |
| dazu Geld und Brief | Geld- und Briefkurs in Watchlist und Chart |
| Tageskerzen (`D1`) | Ansichten „1 Jahr“, „5 Jahre“ und „Maximum“, der Reiter „Statistik“, der Vortagesschluss und damit die Veränderung zum Vortag |
| Stundenkerzen (`H1`) | Ansicht „1 Monat“ |
| 5-Minuten-Kerzen (`M5`) | Ansicht „1 Woche“ |
| Minutenkerzen (`M1`) | Ansicht „1 Tag“ auch für Zeiten, in denen Tickwerk nicht lief |

Ohne Kerzen zeigt die Tagesansicht nur, was App oder Sammeldienst selbst
mitgeschnitten haben; die übrigen Ansichten und die Statistik bleiben leer.
Ohne Suche lässt sich kein Papier hinzufügen. Wechselkurse braucht keine
Quelle zu liefern. Was eine Quelle einmal geliefert hat, bleibt im Archiv,
auch wenn sie später wegfällt.

Viele kostenlose Zugänge begrenzen die Zahl der Abrufe. Tickwerk fragt den
Kurs jedes Papiers der Watchlist höchstens einmal je `mindestabstandSekunden`
ab. Mit zehn Papieren und 120 Sekunden sind das fünf Abrufe je Minute, dazu
die Kerzen beim Öffnen eines Charts.

### Schritt für Schritt: Anbieter mit Schlüssel einrichten

1. Beim Anbieter anmelden und den Schlüssel (API Key) kopieren. Die
   Nutzungsbedingungen lesen; siehe unten.
2. In Tickwerk „Quellen“ in der Kopfzeile öffnen.
3. Unter „Quelle hinzufügen …“ eine Vorlage wählen (Twelve Data, Finnhub)
   oder „Eigene Quelle“ für einen anderen Anbieter.
4. Den Schlüssel eintragen. Bei einer eigenen Quelle dazu die Adressen und
   Feldnamen; siehe „Eigene Quelle beschreiben“.
5. Unten ein Symbol eingeben, zum Beispiel `AAPL`, und „Kurs testen“
   drücken. Erscheint ein Kurs, stimmt die Beschreibung.
6. „Speichern“. Die Quelle gilt sofort; die Suche findet jetzt Papiere.

![Fenster Quellen](bilder/beispiel-quellen.png)

Das Bild zeigt eine erfundene Quelle. Für den Sammeldienst trägst du
dieselben Angaben von Hand in dessen `quellen.json` ein und startest ihn neu.

### Beispiel: eine eigene Quelle

Angenommen, ein Anbieter antwortet auf
`https://api.beispiel-anbieter.example/v1/kurs?symbol=MUWE&key=…` mit

```
{ "kurs": 72.29, "geld": 72.25, "brief": 72.33, "zeit": 1797611400, "waehrung": "EUR" }
```

und auf `…/v1/kerzen?symbol=MUWE&aufloesung=D1&von=…&bis=…` mit

```
{ "werte": [ { "t": 1797552000, "o": 71.5, "h": 72.6, "l": 71.2, "c": 72.29, "v": 412000 } ] }
```

Dann beschreibt ihn dieser Eintrag:

```
{
  "art": "json",
  "name": "Beispielquelle",
  "schluessel": "DEIN-SCHLUESSEL",
  "kurs": {
    "url": "https://api.beispiel-anbieter.example/v1/kurs?symbol={symbol}&key={schluessel}",
    "letzter": "kurs", "geld": "geld", "brief": "brief", "zeit": "zeit", "waehrung": "waehrung"
  },
  "kerzen": {
    "url": "https://api.beispiel-anbieter.example/v1/kerzen?symbol={symbol}&aufloesung={aufloesung}&von={von}&bis={bis}&key={schluessel}",
    "liste": "werte",
    "zeit": "t", "eroeffnung": "o", "hoch": "h", "tief": "l", "schluss": "c", "umsatz": "v",
    "datumsformat": "unix",
    "aufloesungen": { "M1": "M1", "M5": "M5", "H1": "H1", "D1": "D1" }
  },
  "suche": {
    "url": "https://api.beispiel-anbieter.example/v1/suche?q={suchbegriff}&key={schluessel}",
    "liste": "treffer", "symbol": "symbol", "name": "name", "waehrung": "waehrung"
  }
}
```

Liefert der Anbieter keine Kerzen oder keine Suche, entfällt der jeweilige
Teil. Bietet er nur Tageskerzen, steht unter `aufloesungen` nur `D1`.

### Wenn etwas nicht geht

| Beobachtung | Ursache und Abhilfe |
| --- | --- |
| Die Suche findet nichts | Keine Quelle mit Suche eingerichtet, oder der Schlüssel ist falsch. Mit „Kurs testen“ prüfen. |
| „Kurs testen“ meldet einen Fehler | Adresse im Browser öffnen und die Antwort mit den Pfaden vergleichen. Oft fehlt eine Ebene, zum Beispiel `data/0/price` statt `price`. |
| Kurs kommt, aber kein Chart | Die Quelle liefert für diese Ansicht keine Kerzen; siehe Tabelle oben. |
| Kurse kommen mit Pausen oder gar nicht mehr | Kontingent des Anbieters erschöpft. `mindestabstandSekunden` erhöhen oder weniger Papiere beobachten. |
| Zeiten im Chart sind verschoben | `datumsformat` stimmt nicht, oder der Anbieter liefert Ortszeit statt UTC. |
| Kurs in der falschen Währung | `waehrung` beim Kurs als Pfad oder fest mit `=` davor angeben, zum Beispiel `"=USD"`. |

### Eigene Quelle beschreiben

Jeder Anbieter, der auf eine Adresse mit JSON antwortet, lässt sich als
Quelle der Art `json` beschreiben: die Adresse mit Platzhaltern und die Namen
der Felder in der Antwort.

| Platzhalter | Bedeutung |
| --- | --- |
| `{symbol}` | Symbol des Papiers, wie es die Suche dieser Quelle geliefert hat |
| `{isin}`, `{wkn}` | ISIN und WKN des Papiers |
| `{schluessel}` | der eigene Schlüssel aus dem Feld `schluessel` |
| `{suchbegriff}` | Eingabe im Suchfeld |
| `{von}`, `{bis}`, `{aufloesung}` | Zeitraum und Auflösung beim Abruf von Kerzen |

| Feld | Bedeutung |
| --- | --- |
| `name` | Name der Quelle, wie er in der App erscheint |
| `schluessel` | eigener Schlüssel des Anbieters |
| `mindestabstandSekunden` | so lange gilt ein Kurs, bevor neu gefragt wird (Vorgabe 60); schont das Kontingent |
| `kerzenVorrang` | höhere Zahl: diese Quelle wird für Kerzen bevorzugt |
| `minutenlinie` | `true`: Minutenkerzen dieser Quelle füllen in der Tagesansicht Zeiten ohne eigene Kurse |
| `kurs` | `url`, dann Pfade `letzter`, `geld`, `brief`, `zeit`, `waehrung` |
| `kerzen` | `url`, `liste`, Pfade `zeit`, `eroeffnung`, `hoch`, `tief`, `schluss`, `umsatz`, dazu `aufloesungen` und `datumsformat` |
| `suche` | `url`, `liste`, Pfade `symbol`, `name`, `isin`, `waehrung`, `boerse`, `art` |

Ein Pfad nennt die Felder von außen nach innen, getrennt durch `/`, zum
Beispiel `data/0/price` oder `Global Quote/05. price`. Zahlen dürfen als Zahl
oder als Text mit Punkt als Dezimaltrenner kommen. Zeiten werden als
Unix-Zeit (Sekunden oder Millisekunden) oder als Datumstext gelesen; ein
Datumstext ohne Zeitzone gilt als UTC. `waehrung` beim Kurs ist ein Pfad oder
ein fester Wert mit `=` davor (`"=USD"`). `aufloesungen` ordnet `M1`, `M5`,
`H1` und `D1` die Namen des Anbieters zu; was fehlt, liefert die Quelle
nicht. `datumsformat` ist `unix` oder ein Muster wie `yyyy-MM-dd HH:mm:ss`.

Geprüft ist das am 16.12.2026 mit Twelve Data und dessen Demo-Schlüssel
(Suche, Kurs, Tages- und 5-Minuten-Kerzen für AAPL). Der Eintrag für Finnhub
in der Vorlage ist nach dessen Dokumentation geschrieben und ungeprüft.

Grenzen: Die Quelle muss mit einem einfachen Abruf (GET) und einem Schlüssel
in der Adresse auskommen.

Listen von Anbietern zum Ausprobieren: <https://github.com/public-apis/public-apis>
(Abschnitt „Finance“). Vor dem Eintragen die Nutzungsbedingungen des
Anbieters lesen.

## Rechtliches

Lies vor dem Eintragen einer Quelle die Nutzungsbedingungen des Anbieters.
Viele erlauben nur den persönlichen Gebrauch und untersagen es, Kurse zu
speichern oder an andere weiterzugeben. Das betrifft besonders den
Sammeldienst, der Kurse speichert und an mehrere Benutzer verteilt. Das ist
ein Hinweis, keine Rechtsberatung.
