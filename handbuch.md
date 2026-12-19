# Handbuch

Dieses Handbuch steht auch im Programm: Schaltfläche „Hilfe“ oben rechts
oder Taste F1. „Info“ zeigt Version, Autor und Lizenzen.

## Installieren

Alle Pakete enthalten .NET; sonst muss nichts installiert sein. Deine Daten
liegen getrennt vom Programm (Windows: `%LOCALAPPDATA%\Tickwerk`, Linux:
`~/.local/share/Tickwerk`, Mac: `~/Library/Application Support/Tickwerk`)
und bleiben beim Aktualisieren und Entfernen erhalten.

- **Windows:** `Tickwerk-…-win-x64-setup.msi` doppelt anklicken. Das Setup
  fragt nach dem Umfang: „Standard“ installiert die App, „Vollständig“ dazu
  den [Sammeldienst](sammeldienst.md), „Benutzerdefiniert“ lässt dich wählen
  und den Ordner ändern. Den Sammeldienst brauchst du nur auf dem Rechner,
  der durchläuft. Windows fragt nach Administratorrechten und legt
  „Tickwerk“ im Startmenü an. Weil das Setup nicht signiert ist, warnt
  Windows unter Umständen vor einer unbekannten App: „Weitere Informationen“
  und „Trotzdem ausführen“. Eine neuere Ausgabe ersetzt die ältere; ändern
  und entfernen lässt sich die Installation über „Einstellungen“, „Apps“.
- **Debian, Ubuntu, Raspberry Pi OS:** `sudo apt install ./tickwerk_…_amd64.deb`
  (Raspberry Pi: `…_arm64.deb`). Tickwerk steht danach im Anwendungsmenü und
  startet auch mit dem Befehl `tickwerk`. Entfernen: `sudo apt remove tickwerk`.
- **Mac:** `Tickwerk-…-osx-arm64.dmg` öffnen (Intel-Macs: `…-osx-x64.dmg`)
  und „Tickwerk“ auf „Programme“ ziehen. Das Programm trägt kein Zertifikat
  von Apple; kommt das Abbild aus dem Netz, verweigert macOS deshalb den
  ersten Start. Abhilfe: in den Systemeinstellungen unter „Datenschutz &
  Sicherheit“ auf „Dennoch öffnen“ gehen oder im Terminal
  `xattr -dr com.apple.quarantine /Applications/Tickwerk.app` eingeben.
- **Ohne Installation:** Das Archiv (`.zip` oder `.tar.gz`) irgendwohin
  entpacken und `Tickwerk` starten.

## Erster Start

Diese Ausgabe bringt keine Kursquelle mit. Richte zuerst über „Quellen“ in
der Kopfzeile einen Anbieter ein, sonst findet die Suche nichts; siehe
[Kursquellen](#kursquellen).

Beim ersten Start legt Tickwerk einen Benutzer mit deinem Anmeldenamen an,
ohne Kennwort. Weitere Benutzer entstehen über „Neuer Benutzer“, wahlweise
mit Kennwort, und „Anlegen“. Jeder Benutzer hat eine eigene Watchlist, ein
eigenes Depot und eine eigene Anzeigewährung.

Wählst du einen Benutzer mit Kennwort, fragt die App danach. Sie merkt sich
die Anmeldung und den zuletzt gewählten Benutzer.

## Papier suchen und beobachten

1. Links oben Name, ISIN, WKN oder Symbol eingeben und Enter drücken.
2. Einen Treffer anklicken. Er erscheint in der Watchlist.
3. Das ✕ in der Zeile entfernt das Papier aus der Watchlist. Bereits
   gespeicherte Kurse bleiben im Archiv.

Die Suche fragt die Quellen, die du unter „Quellen“ eingerichtet hast.

## Watchlist

Jede Zeile zeigt den letzten Kurs in deiner Anzeigewährung, darunter Quelle,
Uhrzeit und, wenn vorhanden, Geld- und Briefkurs. Die Kurse werden alle
5 Sekunden abgefragt.

- **Geld** ist der Preis, zu dem du verkaufen kannst.
- **Brief** ist der Preis, zu dem du kaufen kannst.
- Der Abstand dazwischen (Spread) ist ein Kostenanteil jedes Handels.

Die **Reihenfolge** bestimmst du selbst: ▲ und ▼ über der Liste (oder
Alt+Pfeil hoch/runter) verschieben das gewählte Papier. „Sortieren nach …“
ordnet die Liste einmalig nach Name, Tagesveränderung oder Kurs; danach
lässt sie sich weiter von Hand ordnen. Die Reihenfolge wird je Benutzer
gespeichert und gilt auch auf der Webseite. Neue Papiere kommen ans Ende.

## Chart

![Hauptfenster mit Tagesansicht](bilder/beispiel-chart.png)

Die Bilder in diesem Handbuch zeigen erfundene Papiere und Kurse.

| Zeitraum | Auflösung |
| --- | --- |
| 1 Tag | 1 Minute |
| 1 Woche | 5 Minuten |
| 1 Monat | 1 Stunde |
| 1 Jahr, 5 Jahre, Maximum | 1 Tag |

Wie weit die Daten zurückreichen, hängt von den eingerichteten Quellen ab.

- **Kerzen** an: jede Kerze zeigt Eröffnung, Hoch, Tief und Schluss eines
  Abschnitts. Grün heißt Schluss über Eröffnung, rot darunter. Aus: Linie der
  Schlusskurse.
- **Gleitende Durchschnitte** zeigt den Mittelwert der letzten 20 und 50 Kerzen.
- Die **gestrichelte Linie** mit Preisschild rechts ist der aktuelle Kurs.
- In der Tagesansicht entstehen **Echtzeit-Kerzen**: Alle 5 Sekunden kommt
  der aktuelle Kurs dazu, und die Kerze der laufenden Minute wächst mit.
  Jede Minute, in der die App oder der Sammeldienst mindestens zwei Kurse
  mitgeschnitten hat, wird als eigene Kerze gezeichnet und ersetzt die Kerze
  des Anbieters.
- Für die übrige Zeit kommen die Kerzen von der Quelle mit dem höchsten
  Kerzen-Vorrang. Liefert eine Quelle nur Minutenwerte ohne Eröffnung, Hoch
  und Tief, erscheinen sie als **Linie**. Kerzen und Linie verschiedener
  Quellen können um einige Cent voneinander abweichen.
- Mit einem Sammeldienst ist der ganze Handelstag mitgeschnitten; ohne ihn
  nur die Zeit, in der die App lief.
- In den Ansichten 1 Tag, 1 Woche und 1 Monat sind **Zeiten ohne Handel
  zusammengeschoben**: Nächte und Wochenenden erscheinen nur als schmale,
  gepunktet markierte Lücke. Bleibt ein Kurs länger als 30 Minuten
  unverändert, gilt das ebenfalls als Zeit ohne Handel.
- **Farben:** Grün heißt steigend, Rot fallend. Bei Kerzen gilt das je
  Kerze. Die Linie (Häkchen „Kerzen“ aus), die gestrichelte Linie des
  aktuellen Kurses und die Veränderung unter dem Namen richten sich nach
  dem Bezugskurs: in der Tagesansicht der Vortagesschluss, sonst der Beginn
  des gezeigten Zeitraums.
- **Grau** ist alles, was außerhalb der regulären Handelszeit der
  **Heimatbörse** liegt, zum Beispiel eine US-Aktie vormittags an einem
  deutschen Handelsplatz. Die Heimatbörse ergibt sich aus dem Land der ISIN,
  sonst aus der Handelswährung. Hinter dem Kurs steht, ob die Heimatbörse
  gerade geöffnet ist.
- **Börsenfeiertage** kennt Tickwerk für New York, Toronto, Xetra, Paris,
  Amsterdam, Brüssel, Lissabon, Mailand, Madrid, London, Zürich und Wien. An
  einem Feiertag gilt die Börse als geschlossen, und wie am Wochenende zählen
  Kurse zum letzten Handelstag davor. Die Tage sind aus Regeln berechnet und
  mit den Kalendern der Börsen für 2026 und 2027 abgeglichen. Nicht enthalten
  sind verkürzte Handelstage, einmalige Schließungen, Mittagspausen sowie die
  Feiertage in Tokio und Hongkong.
- Die grau gepunktete Linie in der Tagesansicht ist der **Vortagesschluss**
  an der Heimatbörse, in Anzeigewährung zum aktuellen Wechselkurs.
- **Hoch** und **Tief** des gezeigten Zeitraums sind im Chart markiert.
- In der **Watchlist** steht unter jedem Kurs die Veränderung seit dem
  Vortagesschluss an der Heimatbörse, grün oder rot.
- Mausrad zoomt, Ziehen verschiebt, ein Klick mit der mittleren Maustaste
  stellt die Ansicht zurück.
- Unter dem Mauszeiger läuft ein senkrechter **Cursor** mit. Er rastet auf
  den nächsten Kurs ein; ein Kästchen neben der Linie, auf Höhe der Maus,
  zeigt Zeit und Kurs an dieser Stelle, bei Kerzen auch Hoch und Tief.
- **Zurückblättern in der Tagesansicht:** Ziehst du das Chart nach rechts
  über den Anfang der Daten hinaus, lädt Tickwerk die Woche davor aus dem
  Archiv nach, und so weiter, solange das Archiv Minutenkurse hat. Zu sehen
  ist, was damals mitgeschnitten oder abgerufen wurde: lückenlos mit einem
  Sammeldienst, sonst nur die Zeiten, in denen die App lief, dazu die
  Minutenkerzen des Anbieters.
  Hoch, Tief und die Kennzahlen unter dem Chart gelten immer für den
  sichtbaren Ausschnitt; die senkrechte Achse stellt sich beim Blättern
  nach, ebenso, wenn ein neuer Kurs oben oder unten aus dem Bild läuft.
- **Zurück auf heute:** Ein Klick auf den schon gewählten Zeitraum stellt
  Ausschnitt und Skalierung zurück, in der Tagesansicht auf die letzten
  24 Stunden.

Unter dem Chart stehen Veränderung, Hoch, Tief, Schwankung je Kerze und der
größte Rückgang im gezeigten Zeitraum.

## Depot

![Reiter Depot](bilder/beispiel-depot.png)

Der Reiter „Depot“ zeigt, was deine Papiere wert sind.

1. Das Papier muss in der Watchlist stehen.
2. Unter „Buchung erfassen“ Papier, Kauf oder Verkauf, Datum, Stückzahl, Kurs
   je Stück, Währung und Gebühren eintragen und „Buchen“ drücken.
3. Die Tabelle zeigt je Papier Stückzahl, Einstand je Stück, aktuellen Kurs,
   Wert und Gewinn oder Verlust. Darüber steht die Summe.

Gut zu wissen:

- **Einstand** enthält die Kaufgebühren.
- **Realisiert** ist der Gewinn oder Verlust aus Verkäufen, nach Gebühren,
  zuzüglich erhaltener Dividenden. In der Summenzeile stehen beide getrennt.
  Gerechnet wird nach dem FIFO-Verfahren: Die zuerst gekauften Stücke gelten
  als zuerst verkauft. So rechnet auch die Depotbank für die Steuer.
- **Kontostand** ist die Summe aller Zahlungen: Käufe zählen negativ
  (Kurswert plus Gebühren), Verkäufe (Kurswert minus Gebühren) und Dividenden
  positiv. Ein negativer Kontostand zeigt, wie viel eigenes Geld noch im Depot
  steckt; Depotwert plus Kontostand ist dein Gesamtergebnis. In der
  Buchungsliste stehen hinter jeder Buchung ihr Betrag und der Kontostand
  danach. Steuern, die die Bank einbehält, sind nicht enthalten.
- Eine **Dividende** buchst du mit der Art „Dividende“: Papier, Tag und
  gutgeschriebener Betrag; Stückzahl und Gebühren bleiben leer. Sie ändert
  weder Bestand noch Einstand.
- Vollständig verkaufte Papiere bleiben mit ihrem realisierten Ergebnis in
  der Tabelle stehen.
- Buchungen in fremder Währung werden mit dem EZB-Kurs des Buchungstags
  umgerechnet.
- Zahlen in deutscher Schreibweise eingeben (`1.234,56`). Ein einzelner Punkt
  ohne Komma gilt als Dezimalpunkt (`124.5`).
- Ein Papier mit Buchungen lässt sich nicht aus der Watchlist entfernen.
- Steuern sind nicht berücksichtigt.

### Abrechnungen der ING einlesen

Die ING bietet keinen Export der Depotumsätze. Jede Order und jede
Sparplan-Ausführung liegt aber als PDF in der Post-Box („Abrechnung Kauf“,
„Abrechnung Verkauf“), ebenso jede Dividende („Ertragsabrechnung“). Diese Dateien liest Tickwerk ein:

1. Im Internetbanking die Post-Box öffnen, die Abrechnungen aufklappen und
   mit „Download“ speichern.
2. In Tickwerk im Reiter „Depot“ auf „ING-Abrechnungen einlesen“ gehen und
   die Dateien wählen, auch mehrere auf einmal.

Aus jeder Abrechnung entsteht eine Buchung mit Ausführungstag, Stückzahl,
Kurs und Gebühren. Papiere, die noch fehlen, kommen auf die Watchlist.
Aus einer Ertragsabrechnung entsteht eine Dividenden-Buchung mit Zahltag
und dem gutgeschriebenen Betrag, also nach Quellensteuer und einbehaltenen
Steuern. Andere Dokumente (Kontoauszüge, Depotauszüge) werden übergangen
und unter der Depotsumme genannt. Eine Buchung mit gleichem Papier, Tag,
Stückzahl und Kurs gilt als schon vorhanden; dieselben Dateien lassen sich
also gefahrlos noch einmal einlesen.

Zur Kontrolle die Depotübersicht der ING danebenlegen: Stückzahl und
Einstandswert je Position müssen übereinstimmen, bis auf Rundung im
Cent-Bereich.

Geprüft ist das Einlesen mit Abrechnungen von 2026: Einzelkauf, Kauf aus
Sparplan, Verkauf im Direkthandel und eine Dividendengutschrift in US-Dollar.
Beim Verkauf zählt nur die Provision als Gebühr; einbehaltene Steuern bucht
Tickwerk nicht. Ungeprüft sind ein Verkauf mit Steuerabzug und
Ausschüttungen von Fonds. Der realisierte Gewinn in Tickwerk entspricht dem
„Veräußerungsgewinn“ auf Seite 2 der Verkaufsabrechnung.

### Sichtbarkeit und Kennwort

Im Reiter „Depot“ unter „Sichtbarkeit und Kennwort“ legst du fest, wer dein
Depot sehen darf: alle Benutzer, einzelne oder niemand (Vorgabe). Depots,
die andere für dich freigegeben haben, wählst du oben unter „Depot von“; dort
kannst du nur lesen.

Ebenfalls dort setzt, änderst oder entfernst du dein Kennwort. Ohne Kennwort
kann jeder, der dieselbe Datenbank oder denselben Sammeldienst nutzt, dein
Profil wählen; die Freigabe schützt dich dann nicht. Kurse und Charts sind
immer für alle sichtbar.

Nutzt du den Sammeldienst eines anderen, kann dessen Betreiber deine
Buchungen in jedem Fall lesen. Mehr dazu in der
[Anleitung zum Sammeldienst](sammeldienst.md).

## Statistik

![Reiter Statistik](bilder/beispiel-statistik.png)

Der Reiter „Statistik“ wertet die Tageskerzen des gewählten Papiers aus, in
der Anzeigewährung:

- je Zeitraum (1 Monat bis Gesamt) Veränderung, Hoch, Tief, Schwankung und
  größter Rückgang. Zeiträume, die weiter zurückreichen als die Daten,
  fehlen.
- **Veränderung** zählt vom letzten Schlusskurs vor dem Zeitraum bis zum
  letzten Schlusskurs. Ausschüttungen sind nicht eingerechnet.
- **Schwankung p. a.** ist die Standardabweichung der Tagesrenditen, auf ein
  Jahr hochgerechnet. Bei wenigen Wochen Kursgeschichte ist sie wenig
  aussagekräftig.
- **Größter Rückgang** ist der größte Verlust von einem Hoch bis zum
  folgenden Tief, gemessen an Schlusskursen.
- **RSI** und die **Durchschnitte** über 20, 50 und 200 Tage beziehen sich
  auf den letzten Schlusskurs. Was sie bedeuten, steht im
  [Börsenwissen](boersenwissen.md).

Der laufende Tag fehlt, solange der Anbieter keinen Schlusskurs liefert.

### Daten als CSV speichern

| Knopf | Inhalt |
| --- | --- |
| Statistik → „Tageskerzen als CSV“ | alle Tageskerzen des Papiers |
| Statistik → „Kerzen aus dem Chart als CSV“ | genau die Kerzen, die der Reiter Chart zeigt, auch Minutenkerzen |
| Depot → „Buchungen als CSV“ | Buchungen des angezeigten Depots |

Die Dateien haben Semikolon als Trenner, Komma als Dezimalzeichen und
UTF-8 mit Kennung; Excel und LibreOffice öffnen sie direkt. Zeiten stehen in
UTC. In Python: `pandas.read_csv(datei, sep=";", decimal=",", parse_dates=["Zeit"])`.

## Währung

Die Anzeigewährung gilt für Watchlist und Chart. Tageskerzen werden mit dem
EZB-Referenzkurs des jeweiligen Tages umgerechnet, feinere Kerzen und
Echtzeitkurse mit dem aktuellen Kurs.

## Kursquellen

„Quellen“ in der Kopfzeile öffnet die Einstellungen der Kursquellen. Links
steht die Liste in der Reihenfolge des Vorrangs: Der Kurs kommt von der
ersten Quelle, die ihn liefert. Quellen lassen sich verschieben, entfernen
und hinzufügen: Vorlagen für Anbieter mit eigenem Schlüssel (Twelve Data,
Finnhub) oder eine leere eigene Quelle.
Bei einer Vorlage trägst du nur deinen Schlüssel ein. „Kurs testen“ fragt
die gewählte Quelle mit einem Symbol, einer ISIN oder einem Namen ab, ohne
zu speichern.
„Speichern“ schreibt die Datei `quellen.json` neben die Datenbank und wirkt
sofort.

![Fenster Quellen](bilder/beispiel-quellen.png)

Was eine Quelle liefern muss, damit welche Ansicht funktioniert, eine
Anleitung Schritt für Schritt, ein Beispiel und die Felder einer eigenen
Quelle stehen auf der Seite [Datenquellen](datenquellen.md).

Die Einstellungen gelten für die App ohne Sammeldienst. Mit Sammeldienst
zählen dessen Quellen; seine `quellen.json` liegt im Ordner seiner Datenbank
und wird dort von Hand gepflegt.

## Archiv

Alles, was die App abruft, landet in der Datenbank. Fein aufgelöste Kerzen,
die der Anbieter später nicht mehr liefert, bleiben dort erhalten. Wer feine
Daten lückenlos haben will, richtet den [Sammeldienst](sammeldienst.md) ein.

## Sammeldienst

Trägst du in der Kopfzeile unter „Sammeldienst“ eine Adresse ein und drückst
„Verbinden“, arbeitet die App mit den Benutzern, Watchlists, Depots und
Kursen dieses Dienstes. Der Knopf heißt dann „Trennen“.

„Trennen“ schaltet zurück auf die Datenbank auf deinem Rechner. Die App
verhält sich dann so, als gäbe es keinen Sammeldienst: Sie holt die Kurse
selbst und zeichnet nur auf, solange sie läuft. Benutzer, Watchlist und
Depot sind dort eigene, sie haben mit denen des Sammeldienstes nichts zu
tun; beim ersten Mal ist die lokale Datenbank leer. Die Adresse bleibt im
Feld stehen, „Verbinden“ führt wieder zurück. Die Wahl gilt auch nach einem
Neustart.

Läuft ein Sammeldienst, lassen sich Kurse, Charts und Depots auch im Browser
ansehen, etwa auf dem Handy: einfach die Adresse des Dienstes öffnen, zum
Beispiel `http://raspberrypi:5177/`.

Wer einen Sammeldienst betreibt, tut das in eigener Verantwortung: Er
speichert Kurse dauerhaft und gibt sie an alle weiter, die Zugang haben.
Viele Anbieter erlauben das nicht oder nur mit ihrer Zustimmung. Kläre das
mit deinem Anbieter, bevor du anderen Zugang gibst; mehr dazu auf der Seite
[Sammeldienst](sammeldienst.md).
