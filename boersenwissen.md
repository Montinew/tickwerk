# Börsenwissen

Kurze Einführung für alle, die mit Tickwerk Kurse beobachten und selbst
handeln. Stand Dezember 2026; die Steuerangaben wurden am 16.12.2026 gegen
die Gesetzestexte geprüft (EStG §§ 20, 32d, 43a, 44a, 45a; InvStG §§ 18, 20).

> Das ist keine Anlage- und keine Steuerberatung. Die Angaben zu Steuern
> gelten für Privatanleger in Deutschland, sind nach bestem Wissen
> zusammengestellt und können sich ändern. Vor einer Entscheidung, bei der
> es um Geld geht, die aktuelle Rechtslage prüfen oder eine Steuerberatung
> fragen.

## Kurse lesen

### Geld, Brief und Spanne

- **Geld** (Bid) ist der Preis, zu dem du jetzt verkaufen kannst.
- **Brief** (Ask) ist der Preis, zu dem du jetzt kaufen kannst.
- Die **Spanne** (Spread) dazwischen sind Kosten, die auf keiner Abrechnung
  stehen: Wer kauft und sofort wieder verkauft, verliert sie.

Tickwerk zeigt beide Werte in der Watchlist. Ein Chart zeigt meist die Mitte
oder den letzten gehandelten Preis; kaufen kannst du nur zum Brief.

Die Spanne ist nicht immer gleich. Sie ist eng, solange die Heimatbörse des
Papiers offen ist (Xetra 9:00 bis 17:30 Uhr, US-Börsen 15:30 bis 22:00 Uhr
deutscher Zeit), und weitet sich davor, danach und bei wenig gehandelten
Papieren deutlich. Der Direkthandel läuft zwar bis in den späten Abend, aber
ein Kauf einer US-Aktie um 9 Uhr morgens kostet oft spürbar mehr Spanne als
um 16 Uhr.

### Kerzen

Eine Kerze fasst einen Zeitabschnitt zusammen, etwa eine Minute oder einen
Tag:

- Der **Körper** reicht von der Eröffnung zum Schluss. Grün: Schluss über
  Eröffnung. Rot: darunter.
- Die **Dochte** oben und unten zeigen Hoch und Tief des Abschnitts.

Ein langer Körper heißt: Der Kurs ist in eine Richtung gelaufen. Lange
Dochte bei kleinem Körper heißen: Es ging hin und her, am Ende blieb wenig.
Ein langer unterer Docht nach einem Rückgang zeigt, dass Käufer den Kurs
wieder hochgezogen haben.

Aus einzelnen Kerzenformen wird viel herausgelesen („Hammer“, „Doji“,
„Engulfing“). Die Belege dafür, dass sie Kurse zuverlässig vorhersagen, sind
schwach. Als Beschreibung dessen, was passiert ist, taugen sie; als Signal
allein nicht.

### Gleitende Durchschnitte

Der Durchschnitt der letzten 20, 50 oder 200 Schlusskurse glättet den
Verlauf. Üblich gelesen:

- Kurs über dem 200-Tage-Durchschnitt: langfristiger Aufwärtstrend, darunter
  Abwärtstrend.
- Der kurze Durchschnitt kreuzt den langen nach oben: Trendwechsel nach oben
  („Golden Cross“), nach unten entsprechend („Death Cross“).

Durchschnitte laufen dem Kurs hinterher. Sie zeigen einen Trend, nachdem er
begonnen hat, und liefern in Seitwärtsphasen viele Fehlsignale.

### RSI

Der RSI (Relative-Stärke-Index) vergleicht die Gewinne und Verluste der
letzten 14 Tage und liegt zwischen 0 und 100. Über 70 gilt ein Papier als
überkauft, unter 30 als überverkauft. In einem starken Trend kann der RSI
wochenlang über 70 bleiben; „überkauft“ heißt nicht „fällt gleich“.

### Schwankung und größter Rückgang

- **Schwankung** (Volatilität) sagt, wie stark der Kurs üblicherweise
  ausschlägt. 30 % im Jahr heißt grob: In zwei von drei Jahren liegt das
  Ergebnis in einem Band von plus oder minus 30 % um den Erwartungswert.
- **Größter Rückgang** (Maximum Drawdown) sagt, wie viel man im schlechtesten
  Fall vom Hoch bis zum Tief verloren hätte. Die Zahl hilft bei der Frage,
  ob man einen solchen Rückgang aushält, ohne im Tief zu verkaufen.

## Kaufen und verkaufen

### Orderarten

| Order | Wirkung | Wofür |
| --- | --- | --- |
| Market (bestens, billigst) | sofort zum nächsten Preis | nur bei viel gehandelten Papieren zur Haupthandelszeit |
| Limit | höchstens (Kauf) oder mindestens (Verkauf) zum genannten Preis | der Normalfall |
| Stop-Loss | wird zur Market-Order, sobald der Kurs die Schwelle unterschreitet | Verlust begrenzen |
| Stop-Limit | wird zur Limit-Order, sobald die Schwelle erreicht ist | wie Stop-Loss, aber nicht um jeden Preis |
| Trailing Stop | die Schwelle zieht mit steigendem Kurs nach | Gewinne laufen lassen |

Ein Stop-Loss garantiert keinen Preis. Fällt der Kurs über Nacht unter die
Schwelle, wird zum nächsten Preis verkauft, der weit darunter liegen kann.

### Direkthandel oder Börse

- **Direkthandel**: Die Bank holt einen festen Preis von einem Handelspartner
  (einem Market Maker); du nimmst ihn binnen Sekunden an oder nicht. Meist
  ohne Börsenentgelt, lange Handelszeiten, aber keine Limit-Order, die auf
  einen Preis wartet.
- **Börse** (Xetra und andere): Limit- und Stop-Orders sind möglich, dazu
  kommen je nach Bank Börsenentgelte.

Zur Haupthandelszeit unterscheiden sich die Preise kaum. Außerhalb lohnt der
Vergleich von Geld und Brief vor dem Annehmen.

### Kosten im Blick

- Ordergebühr der Bank: bei kleinen Beträgen der größte Posten. 4,90 € auf
  500 € sind knapp 1 %, die das Papier erst verdienen muss.
- Spanne zwischen Geld und Brief.
- Bei fremder Währung: der Wechselkurs steckt im Euro-Preis; ein eigenes
  Entgelt fällt beim Handel in Euro an deutschen Plätzen nicht an.

Tickwerk rechnet Gebühren in den Einstand ein, wenn du sie bei der Buchung
angibst.

### Gewohnheiten, die sich bewährt haben

- Vor dem Kauf festlegen, bei welchem Kurs man aussteigt, nach oben wie nach
  unten.
- Nicht alles auf ein Papier setzen. Ein einzelner Wert kann dauerhaft
  ausfallen, ein breiter ETF praktisch nicht.
- In Teilen kaufen statt alles auf einmal, wenn man beim Zeitpunkt unsicher
  ist.
- Häufiges Handeln kostet Gebühren und Spanne und löst Steuern früher aus.

## Steuern in Deutschland

### Grundregel

Auf Kursgewinne, Dividenden und Zinsen behält die Bank **Abgeltungsteuer**
ein: 25 % plus Solidaritätszuschlag, zusammen 26,375 %; mit Kirchensteuer
rund 28 %. Bei einer deutschen Bank geschieht das automatisch.

Besteuert wird erst beim Verkauf. Solange du hältst, fällt auf Kursgewinne
nichts an (Ausnahme: Vorabpauschale bei Fonds, siehe unten).

### Sparer-Pauschbetrag und Freistellungsauftrag

1.000 € Kapitalerträge im Jahr sind steuerfrei, bei Zusammenveranlagung
2.000 €. Die Bank berücksichtigt das nur mit einem **Freistellungsauftrag**.
Bei mehreren Banken lässt sich der Betrag aufteilen. Ohne Auftrag holt man
sich die zu viel gezahlte Steuer über die Steuererklärung zurück.

Der Pauschbetrag verfällt am Jahresende. Wer ihn nicht ausschöpft, kann vor
dem Jahreswechsel Gewinne in dieser Höhe verkaufen und das Papier wieder
kaufen: Der Gewinn ist steuerfrei, und der Einstand liegt danach höher. Es
kosten die Ordergebühren und die Spanne.

### Verluste

- Die Bank führt **Verlusttöpfe**: einen für Aktien, einen für alles andere.
  Verluste aus Aktien werden nur mit Gewinnen aus Aktien verrechnet;
  Verluste aus ETFs, Fonds und Anleihen mit allen Kapitalerträgen.
  Diese Trennung hat das Bundesverfassungsgericht mit Beschluss vom
  17.11.2026 (2 BvL 3/21) für verfassungswidrig erklärt. Sie gilt weiter,
  bis der Gesetzgeber sie neu regelt, längstens bis Ende 2027.
- Nicht verrechnete Verluste trägt die Bank ins nächste Jahr vor.
- Bei Depots bei mehreren Banken verrechnet sich nichts von selbst. Dafür
  braucht man eine **Verlustbescheinigung** der Bank und die Anlage KAP. Der
  Antrag muss bis zum 15. Dezember des Jahres bei der Bank sein und lässt
  sich nicht zurücknehmen; der bescheinigte Verlust wird bei der Bank dann
  nicht mehr vorgetragen.
- Wer im Jahr schon Gewinne versteuert hat und auf Verlusten sitzt, kann
  diese vor Jahresende durch Verkauf verwirklichen und bekommt Steuer
  zurück. Ein sofortiger Rückkauf ist in Deutschland für Privatanleger
  grundsätzlich möglich; eine Sperrfrist wie in den USA gibt es nicht.

### Welche Stücke werden verkauft

Es gilt **FIFO** je Depot: Die zuerst gekauften Stücke gelten als zuerst
verkauft. Tickwerk rechnet genauso. Wer gezielt später gekaufte Stücke
verkaufen will, braucht dafür ein zweites Depot.

### Dividenden aus dem Ausland

Viele Staaten behalten Quellensteuer ein. Bei US-Aktien sind es 15 %, die
die deutsche Bank auf die Abgeltungsteuer anrechnet; es bleibt bei rund
26,4 % insgesamt. Bei manchen Ländern (etwa Frankreich, Schweiz) wird mehr
einbehalten, als anrechenbar ist; den Rest muss man beim ausländischen
Fiskus zurückfordern.

### ETFs und Fonds

- **Teilfreistellung**: Bei Aktienfonds sind 30 % der Erträge steuerfrei.
- **Vorabpauschale**: Bei Fonds, die wenig oder nichts ausschütten (vor
  allem thesaurierende), wird jährlich ein fiktiver Ertrag versteuert. Er
  gilt am ersten Werktag des Folgejahres als zugeflossen; die Bank zieht die
  Steuer dann vom Verrechnungskonto ein. Beim Verkauf wird er angerechnet.
  Die Höhe hängt vom Basiszins ab (2026: 3,20 %).

### Niedriges Einkommen

- Liegt der persönliche Steuersatz unter 25 %, lässt sich über die
  **Günstigerprüfung** in der Steuererklärung der niedrigere Satz anwenden.
- Wer insgesamt keine Einkommensteuer zahlt (etwa Kinder, Studierende,
  manche Rentner), kann eine **Nichtveranlagungsbescheinigung** beantragen;
  dann behält die Bank nichts ein.

### Unterlagen

Die Bank stellt nach Jahresende eine **Jahressteuerbescheinigung** aus. Sie
enthält alles für die Anlage KAP. Die Zahlen in Tickwerk dienen dem
Überblick und ersetzen diese Bescheinigung nicht: Tickwerk kennt weder
Dividenden noch Quellensteuer oder Verlusttöpfe.
