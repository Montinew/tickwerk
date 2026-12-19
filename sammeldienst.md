# Sammeldienst

Der Sammeldienst (`tickwerk-collector`) ist ein Programm ohne Oberfläche. Er
läuft dauerhaft auf einem Rechner und

- fragt alle 5 Sekunden den Kurs jedes Papiers ab, das irgendein Benutzer
  beobachtet, und speichert jede Änderung;
- holt alle 6 Stunden die Kerzen der Anbieter in allen Auflösungen, sodass
  auch fein aufgelöste Kerzen dauerhaft erhalten bleiben, die ein Anbieter
  nur für begrenzte Zeit liefert;
- stellt Benutzer, Watchlists, Depots und das Archiv über HTTP bereit.

Apps, die mit dem Dienst verbunden sind, fragen keine Kursanbieter mehr
selbst ab. Alle Benutzer teilen sich ein Archiv.

Ohne Sammeldienst arbeitet die App vollwertig mit ihrer eigenen Datenbank.
Fein aufgelöste Historie gibt es dann nur so weit, wie der Anbieter sie
liefert, plus das, was die App im laufenden Betrieb gespeichert hat.

## Eigene Verantwortung: Bedingungen der Anbieter

Den Sammeldienst betreibst du in eigener Verantwortung. Er speichert die
Kurse deiner Kursquellen dauerhaft und gibt sie an jedes Gerät und jeden
Benutzer weiter, der Zugang zu ihm hat. Viele Anbieter erlauben das
Speichern und das Weitergeben an andere Personen nicht oder nur mit ihrer
Zustimmung, auch bei kostenlosen Zugängen.

- Lies die Bedingungen deines Anbieters, bevor du den Dienst einrichtest.
- Hol seine Zustimmung ein, bevor du anderen Personen Zugang gibst, wenn
  seine Bedingungen das Weitergeben nicht ausdrücklich erlauben.
- Nutzt du den Dienst nur selbst auf eigenen Geräten, bleibt die Frage, ob
  der Anbieter das dauerhafte Speichern erlaubt.

Das ist ein Hinweis, keine Rechtsberatung.

> Erprobt ist die Einrichtung auf einem Raspberry Pi 4 (Debian 12, systemd)
> und unter Windows im Vordergrund. Die Schritte für Windows-Dienst und Mac
> folgen den üblichen Verfahren, sind aber noch nicht durchgespielt.

## Programm

Der Sammeldienst liegt als eigenes Paket vor (`Tickwerk-Sammeldienst-…`),
je eines für Windows, Linux (`linux-x64`, für Raspberry Pi 3, 4 und 5 mit
64-Bit-System `linux-arm64`) und Mac (`osx-arm64` für Apple-Chip, `osx-x64`
für Intel). Entpacke es in einen Ordner; in den Beispielen unten heißt er
`publish/linux-arm64`. Er enthält alles Nötige; .NET muss nicht installiert
sein.

## Einstellungen

In `appsettings.json` neben dem Programm, Abschnitt `Tickwerk`:

| Einstellung | Bedeutung | Vorgabe |
| --- | --- | --- |
| `Database` | Pfad der SQLite-Datei | Benutzerprofil, Ordner `Tickwerk` |
| `Urls` | Adresse und Port, auf denen der Dienst lauscht | `http://0.0.0.0:5177` |
| `QuoteIntervalSeconds` | Abstand der Kursabfragen | 5 |
| `HistoryIntervalHours` | Abstand der Kerzenabrufe | 6 |

Jede Einstellung lässt sich auch als Umgebungsvariable setzen, zum Beispiel
`Tickwerk__Database=/var/lib/tickwerk/tickwerk.db` (zwei Unterstriche).

## Linux am Beispiel Raspberry Pi

```
sudo useradd --system --no-create-home tickwerk
sudo mkdir -p /opt/tickwerk
sudo cp -r publish/linux-arm64/* /opt/tickwerk/
sudo chmod +x /opt/tickwerk/tickwerk-collector
```

Datei `/etc/systemd/system/tickwerk.service`:

```
[Unit]
Description=Tickwerk-Sammeldienst
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
User=tickwerk
WorkingDirectory=/opt/tickwerk
ExecStart=/opt/tickwerk/tickwerk-collector
StateDirectory=tickwerk
StateDirectoryMode=0700
UMask=0077
Environment=Tickwerk__Database=/var/lib/tickwerk/tickwerk.db
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now tickwerk
systemctl status tickwerk
journalctl -u tickwerk -f
```

`StateDirectory` legt `/var/lib/tickwerk` an; mit Modus 0700 und `UMask`
kann nur der Dienst selbst (und root) die Datenbank lesen.

#### Aktualisieren

Das neue Paket auf den Rechner kopieren und über das alte entpacken:

```
sudo systemctl stop tickwerk
sudo tar -xzf tickwerk-collector-arm64.tgz -C /opt/tickwerk
sudo chmod 755 /opt/tickwerk /opt/tickwerk/tickwerk-collector
sudo systemctl start tickwerk
```

Das `chmod` ist nötig, wenn das Archiv unter Windows gepackt wurde: Dort geht
das Ausführungsrecht verloren, und der Dienst startet mit „Permission
denied“ nicht. Die Datenbank bleibt beim Aktualisieren unberührt.

#### Datenbank auf einem anderen Datenträger

Eine SD-Karte ist klein und verträgt dauerndes Schreiben schlecht. Hat der
Rechner eine SSD, gehört die Datenbank dorthin. Am Beispiel einer SSD, die
unter `/srv/ssd` eingehängt ist:

```
sudo systemctl stop tickwerk
sudo install -d -o tickwerk -g tickwerk -m 0700 /srv/ssd/tickwerk
sudo cp -a /var/lib/tickwerk/. /srv/ssd/tickwerk/
```

In der Dienstdatei die drei Zeilen `StateDirectory`, `StateDirectoryMode`
und `Environment=Tickwerk__Database=…` ersetzen durch:

```
Environment=Tickwerk__Database=/srv/ssd/tickwerk/tickwerk.db
```

und im Abschnitt `[Unit]` ergänzen:

```
RequiresMountsFor=/srv/ssd
ConditionPathIsMountPoint=/srv/ssd
```

Die beiden Zeilen verhindern, dass der Dienst startet, wenn die SSD fehlt;
sonst legte er eine leere Datenbank auf der SD-Karte an. Danach
`sudo systemctl daemon-reload` und `sudo systemctl start tickwerk`. Läuft
alles, kann `/var/lib/tickwerk` gelöscht werden.

## Windows

Am einfachsten kommt der Sammeldienst mit dem Setup der App auf den Rechner:
dort „Vollständig“ wählen oder unter „Benutzerdefiniert“ den Sammeldienst
ankreuzen. Er liegt dann unter `C:\Program Files\Tickwerk\Sammeldienst`,
und im Startmenü steht „Tickwerk Sammeldienst“; das startet ihn in einem
Fenster, mit der Datenbank des angemeldeten Benutzers. Zum Ausprobieren
reicht das. Die App verbindest du dann mit `http://localhost:5177`.

Soll er dauerhaft und ohne Anmeldung laufen, richte ihn als Dienst ein. Die
folgenden Schritte gehen vom Archiv aus; nach dem Setup steht statt
`C:\Tickwerk` der Ordner oben.

Programmordner nach `C:\Tickwerk` kopieren und in `appsettings.json` einen
festen Datenbankpfad eintragen, zum Beispiel `C:\\Tickwerk\\tickwerk.db`
(ein Dienst läuft unter einem Systemkonto mit eigenem Profil). Dann in einer
PowerShell mit Administratorrechten:

```
sc.exe create Tickwerk binPath= "C:\Tickwerk\tickwerk-collector.exe" start= auto
sc.exe start Tickwerk
New-NetFirewallRule -DisplayName "Tickwerk" -Direction Inbound -Protocol TCP -LocalPort 5177 -Action Allow
```

Zum Ausprobieren genügt ein Doppelklick auf `tickwerk-collector.exe`.

## Mac

Programmordner zum Beispiel nach `~/Tickwerk` kopieren. Falls macOS das
Programm sperrt: `xattr -dr com.apple.quarantine ~/Tickwerk`.

Datei `~/Library/LaunchAgents/de.tickwerk.collector.plist` (Benutzernamen
anpassen):

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>de.tickwerk.collector</string>
  <key>ProgramArguments</key>
  <array><string>/Users/NAME/Tickwerk/tickwerk-collector</string></array>
  <key>WorkingDirectory</key><string>/Users/NAME/Tickwerk</string>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
</dict>
</plist>
```

```
launchctl load ~/Library/LaunchAgents/de.tickwerk.collector.plist
```

## Prüfen

Im Browser `http://RECHNER:5177/api/info` öffnen. Die Antwort nennt Version,
Zahl der Benutzer und Zahl der beobachteten Papiere.

## Webseite für Handy und Browser

Der Sammeldienst liefert unter seiner Adresse eine Webseite aus, zum Beispiel
`http://raspberrypi:5177/`. Sie zeigt nach der Anmeldung

- **Kurse**: die eigene Watchlist mit der Veränderung seit dem
  Vortagesschluss, alle 5 Sekunden aktualisiert,
- **Chart**: Kerzen oder Linie für 1 Tag bis Maximum, gefärbt wie in der
  App: grün über dem Bezugskurs, rot darunter, grau außerhalb der
  Handelszeit der Heimatbörse; dazu Vortagesschluss, Hoch und Tief. Zeiten
  ohne Handel sind ausgeblendet. Ein Tipp oder die Maus setzt einen
  senkrechten Cursor, ein Kästchen zeigt Zeit und Kurs an dieser Stelle,
- **Depot**: Wert, Gewinn und Verlust des eigenen Depots und der
  freigegebenen Depots anderer.

Die Seite liest nur. Benutzer anlegen, Papiere hinzufügen, Buchungen
erfassen und Freigaben ändern geht in der App. Es gelten dieselben
Zugriffsregeln wie dort (siehe „Wer sieht was“).

Auf dem Handy lässt sich die Seite über das Browser-Menü („Zum
Startbildschirm hinzufügen“) wie eine App ablegen. Die Anmeldung bleibt im
Browser gespeichert, bis man sich abmeldet oder das Kennwort ändert.
Außerhalb des Heimnetzes braucht das Handy Tailscale.

Die Seite kommt ohne fremde Dienste aus; sie lädt nichts aus dem Internet
nach. Ihre Dateien liegen im Programmordner unter `wwwroot`.

## App verbinden

Bevor du anderen Personen die Adresse gibst: Das Weitergeben von Kursen
braucht in der Regel die Zustimmung des Anbieters; siehe
[Eigene Verantwortung](#eigene-verantwortung-bedingungen-der-anbieter).

In der Kopfzeile der App unter „Sammeldienst“ den Rechnernamen oder die
Adresse eintragen und „Verbinden“ drücken. `http://` und der Port 5177 werden
ergänzt. Ein leeres Feld schaltet zurück auf die lokale Datenbank. Die App
merkt sich die Einstellung.

Nach dem Verbinden zeigt die Benutzerwahl die Benutzer des Dienstes. Jeder
wählt seinen Namen oder legt sich einen an, am besten mit Kennwort. Lokale
Watchlists und Buchungen werden nicht übertragen; sie bleiben in der lokalen
Datenbank und sind nach dem Zurückschalten wieder da.

## Wer sieht was

| Daten | Sichtbar für |
| --- | --- |
| Kurse, Kerzen, Charts, Liste aller beobachteten Papiere | alle, ohne Anmeldung |
| Namen der Benutzer und ob sie ein Kennwort haben | alle, ohne Anmeldung |
| Watchlist eines Benutzers | nur dieser Benutzer |
| Depot eines Benutzers | dieser Benutzer und alle, denen er es freigegeben hat (nur lesend) |

Die Freigabe stellt jeder selbst ein, im Reiter „Depot“ unter „Sichtbarkeit
und Kennwort“: für alle Benutzer oder für einzelne. Neue Benutzer geben
nichts frei. Freigegebene Depots erscheinen bei den anderen in der Auswahl
„Depot von“.

Ein Profil **ohne Kennwort** kann jeder wählen, der den Dienst erreicht, und
damit dessen Watchlist und Depot sehen und ändern. Die Freigabe schützt also
nur Profile mit Kennwort.

### Warnung für alle, die einen fremden Sammeldienst nutzen

**Wer den Sammeldienst betreibt, kann alle Daten darin lesen**, auch Depots,
die nicht freigegeben sind: Sie liegen unverschlüsselt in seiner
Datenbankdatei. Kennwort und Freigabe schützen vor den anderen Benutzern,
nicht vor dem Betreiber. Der Betreiber kann außerdem Kennwörter zurücksetzen.
Wer das nicht möchte, trägt auf einem fremden Dienst keine Buchungen ein und
nutzt ihn nur für Kurse und Charts, oder betreibt einen eigenen.

Weitere Grenzen:

- Die Verbindung ist unverschlüsseltes HTTP. Über Tailscale ist der Weg
  trotzdem verschlüsselt; im Heimnetz ohne Tailscale kann mitgelesen werden,
  auch das Kennwort bei der Anmeldung.
- Kennwörter werden nur als Hash gespeichert (PBKDF2, SHA-256). Ein kurzes
  Kennwort lässt sich trotzdem erraten.
- Die App merkt sich die Anmeldung in ihrer lokalen Datenbank. Wer Zugriff
  auf das Benutzerkonto des Rechners hat, ist damit angemeldet.

### Kennwort vergessen

Der Betreiber entfernt das Kennwort auf dem Rechner des Dienstes:

```
tickwerk-collector --reset-password NAME
```

Unter Linux mit derselben Datenbank wie der Dienst, zum Beispiel:

```
sudo -u tickwerk env Tickwerk__Database=/var/lib/tickwerk/tickwerk.db /opt/tickwerk/tickwerk-collector --reset-password NAME
```

Danach ist das Profil ohne Kennwort wählbar, und der Benutzer setzt ein neues.

## Zugriff für Familie und Freunde über Tailscale

1. Tailscale auf dem Rechner mit dem Sammeldienst und auf den Geräten der
   anderen installieren.
2. Die anderen ins eigene Tailnet einladen oder ihnen nur diesen einen
   Rechner freigeben (in der Tailscale-Verwaltung: „Share“ am Gerät).
3. In der App als Sammeldienst den Tailscale-Namen des Rechners eintragen,
   zum Beispiel `raspberrypi`, oder seine Tailscale-Adresse (`100.x.y.z`).

Wichtig:

- Mit der Vorgabe `0.0.0.0` ist der Dienst auch im Heimnetz erreichbar. Soll
  er nur über Tailscale erreichbar sein, in `Urls` die Tailscale-Adresse des
  Rechners eintragen: `http://100.x.y.z:5177`.
- Den Port nie am Router ins Internet weiterleiten.

## Schnittstelle

Antworten sind JSON, Fehlermeldungen Klartext. `instrument` ist die Kennung
des Papiers, wie sie die Suche liefert, meist die ISIN.
Aufrufe unter `/api/me` und `/api/depots` brauchen die
Kopfzeile `Authorization: Bearer <Kennzeichen>`; das Kennzeichen liefert die
Anmeldung. Statuscodes: 401 nicht angemeldet, 403 nicht erlaubt, 400
ungültige Angabe.

Ohne Anmeldung:

| Aufruf | Zweck |
| --- | --- |
| `GET /api/info` | Version, Zahl der Benutzer und Papiere |
| `GET /api/users` | Namen aller Benutzer |
| `POST /api/users` | Benutzer anlegen (`name`, `displayCurrency`, `password`); liefert Kennzeichen |
| `POST /api/login` | anmelden (`userId`, `password`); liefert Kennzeichen |
| `GET /api/watchlist` | alle beobachteten Papiere, ohne Bezug zu Benutzern |
| `GET /api/search?q=…` | Papier suchen |
| `GET /api/quote?instrument=…` | aktueller Kurs |
| `GET /api/candles?instrument=…&resolution=60&from=…&to=…` | Kerzen; `resolution` in Sekunden (60, 300, 3600, 86400), Zeiten als Unix-Sekunden |
| `GET /api/realtime?instrument=…` | Echtzeit-Reihe der letzten 24 Stunden |
| `GET /api/realtime/history?instrument=…&from=…&to=…` | Echtzeit-Reihe eines vergangenen Zeitraums aus dem Archiv (Unix-Sekunden, höchstens 31 Tage); damit blättert die App in der Tagesansicht zurück |
| `GET /api/market?instrument=…&from=…&to=…` | Heimatbörse: Name, geöffnet oder nicht, Vortagesschluss mit Währung und die regulären Handelszeiten im Zeitraum (Unix-Sekunden, höchstens 40 Tage; ohne `from`/`to` leer) |
| `GET /api/fx?from=USD&to=EUR` | aktueller Wechselkurs |
| `GET /api/fx/history?from=…&to=…&start=JJJJ-MM-TT&end=JJJJ-MM-TT` | EZB-Tageskurse |

Mit Anmeldung:

| Aufruf | Zweck |
| --- | --- |
| `GET /api/me` | der angemeldete Benutzer |
| `PUT /api/me/password` | Kennwort setzen oder entfernen (`password`); beendet andere Sitzungen |
| `PUT /api/me/currency?value=USD` | Anzeigewährung setzen |
| `GET`, `POST /api/me/watchlist`, `DELETE /api/me/watchlist?instrument=…` | eigene Watchlist |
| `PUT /api/me/watchlist/order` | Reihenfolge der eigenen Watchlist: Liste der Papier-Kennungen als JSON |
| `POST /api/me/transactions`, `DELETE /api/me/transactions/{id}` | eigene Buchungen |
| `GET`, `PUT /api/me/sharing` | Freigabe des eigenen Depots (`everyone`, `viewers`) |
| `GET /api/me/shared-depots` | Benutzer, deren Depot ich sehen darf |
| `GET /api/depots/{id}` | eigenes oder freigegebenes Depot |
| `GET /api/depots/{id}/summary?currency=EUR` | Bestand mit aktuellem Kurs, Wert, Gewinn und Verlust |

## Speicherbedarf

Einzelkurse werden nur bei Änderung gespeichert, mindestens aber einmal je
Minute. Als grobe Schätzung: bei lebhaftem Handel bis etwa 0,5 MB je Papier
und Handelstag. Gemessene Langzeitwerte gibt es noch nicht.
