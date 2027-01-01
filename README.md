# TECHO5 Dot – Einstieg auf Deutsch (Echo Dot 2. Gen.)
Inoffizielle deutsche Anleitung: vom originalen **Echo Dot 2. Generation (2016, `biscuit`)** zum
**Home-Assistant-Sprachassistenten** mit [TECHO5 Dot](https://github.com/HuskerMinion/techo5-dot) –
ohne Amazon-Cloud, ohne Alexa.

> **Stand:** TECHO5 Dot **v1.0.122** (01.01.2027), TECHO5-Daemon **v1.6.94**, Home Assistant 2026.12,
> ESPHome 2026.5. Diese Seite ist seit v1.0.73 auch im englischen Dot-README verlinkt (techo5#637).
> TECHO5 ändert sich fast wöchentlich. Maßgeblich ist immer die
> [englische Anleitung](https://github.com/HuskerMinion/techo5/blob/main/docs/getting-started.md);
> diese Seite ergänzt sie um deutsche Hinweise und die Stolperstellen, die mir beim Aufbau
> begegnet sind. Ich bin nicht Teil des Projekts.

> ⚠️ **Zuerst lesen.** Das Entsperren nutzt Bootloader-Exploits. Es kann das Gerät **unbrauchbar
> machen**, die Garantie erlischt, und alle Daten auf dem Gerät werden gelöscht. Nur an Geräten
> machen, die du notfalls verlierst. Während des Vorgangs am USB-Kabel bleiben und es **nie
> abziehen, solange geschrieben wird**.

---

## Inhalt

1. [Was du brauchst](#1-was-du-brauchst)
2. [Rechner vorbereiten](#2-rechner-vorbereiten)
3. [Der Weg in sieben Schritten](#3-der-weg-in-sieben-schritten)
4. [In Home Assistant einrichten (Deutsch!)](#4-in-home-assistant-einrichten-deutsch)
5. [Mikrofone](#5-mikrofone)
6. [Bekanntes Problem: Wake Word nach HA-Neustart oder Firmware-Update](#6-bekanntes-problem-wake-word-nach-ha-neustart-oder-firmware-update)
7. [Neue Funktionen (v1.0.73 bis v1.0.122)](#7-neue-funktionen-v1073-bis-v10122)
8. [Wenn etwas nicht klappt](#8-wenn-etwas-nicht-klappt)
9. [Quellen und Dank](#9-quellen-und-dank)

---

## 1. Was du brauchst

- **Echo Dot 2. Generation**, Modell **RS03QR**. Das Modell steht auf der Unterseite. Der Dot der
  3. Generation und die anderen Echos sind ein eigenes Kapitel im Projekt, hier geht es nur um den 2.
- **USB-Datenkabel** (Micro-USB). Ein reines Ladekabel funktioniert nicht.
- **Home Assistant** mit der ESPHome-Integration (ist eingebaut).
- Für deutsche Sprache: ein Assist-Setup mit Spracherkennung und Sprachausgabe, z. B.
  **faster-whisper** (STT) und **Piper** (TTS) als Add-ons.
- Ein Windows-, Linux- oder macOS-Rechner.

Kostenloses **XDA-Konto**: Die Entsperr-Dateien hängen als Anhang im XDA-Thread.

## 2. Rechner vorbereiten

Die Installer sind Python-3-Skripte und laufen auf allen drei Systemen gleich. Du brauchst Python 3,
die Android-Platform-Tools (`adb`, `fastboot`) und `git`.

| System | Vorbereitung |
|--------|--------------|
| **macOS** | `xcode-select --install`, dann `brew install android-platform-tools` |
| **Linux** (Ubuntu/Debian) | `sudo apt install python3 git adb fastboot`, `sudo usermod -aG dialout $USER`, neu anmelden. Falls ModemManager läuft: `sudo systemctl stop ModemManager` |
| **Windows** | [Python 3](https://www.python.org/downloads/) („Add python.exe to PATH" anhaken), [Git for Windows](https://git-scm.com/download/win), [Platform-Tools](https://developer.android.com/tools/releases/platform-tools) entpacken und in den PATH. Statt `python3` gilt `python`. |

Test: `python3 --version` und `adb version`.

### Wichtig für Mac-Nutzer: BootROM vs. Fastboot

Beim **Echo Show** braucht der Entsperr-Exploit den *BootROM*-Weg, und auf dem Mac nimmt man dafür
einen Linux-Live-USB-Stick (beim **Echo Spot** gibt es zusätzlich einen Sonderweg über `fastboot -S 1G`,
siehe die englische Anleitung). Beim **Dot 2** ist das **nicht** nötig: Der
Exploit läuft hier über den **Fastboot-Modus**, nicht über den BootROM. Das Entsperren funktioniert
deshalb direkt am Mac mit `fastbrick.sh` aus **`amonet-biscuit-v2.0.1.zip`** (dem Release-Anhang im
XDA-Thread). Der ZIP-Anhang bleibt der erprobte Weg. Der Branch `mt8163-biscuit` auf GitHub ist
inzwischen weiter: Er bringt `fastbrick.ps1`/`fastbrick.bat` für Windows mit und greift auf ein
`fastboot` aus dem `PATH` zurück, wenn keins im `bin/`-Ordner liegt – zur Not geht also auch das
bloße Git-Repository. Am Mac und unter Linux nimm, was im Thread erprobt ist: den ZIP-Anhang (v2.0.1).

## 3. Der Weg in sieben Schritten

Die Schritte folgen dem [Write-up von @proffalken](https://gist.github.com/proffalken/377ae50146affe1886dddaaacb87926b),
der den passenden Fire-OS-Stand gefunden hat, der Boot-Schleifen durch SELinux vermeidet.

**Dateien:**
- `amonet-biscuit-v2.0.1.zip` (Anhang im
  [XDA-Thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-2nd-gen-2016-biscuit.4761416/)).
  Darin: `fastbrick.sh` / `fastbrick.bat` / `fastbrick.ps1` und `boot-root.zip`.
- Fire-OS-Update `update-kindle-biscuit_puffin-NS6574_user_7623_0013121734532.bin` (im selben Thread verlinkt).
- Der Installer: `git clone https://github.com/HuskerMinion/techo5-dot`.

### Schritt 1 – Entsperren mit amonet-biscuit

1. Den Dot **nur über Micro-USB am Rechner** anschließen (nicht an einem Netzteil). Das Kabel ist
   zugleich Stromversorgung und Datenleitung.
2. **Action-Taste gedrückt halten**, während das Kabel in den Dot gesteckt wird. Der Ring leuchtet
   **grün** (Amazons Werks-Fastboot).
3. `./fastbrick.sh` (macOS/Linux) bzw. `fastbrick.bat` (Windows) starten, das gefundene Gerät
   prüfen und `YES` eingeben. Am Ende steht `Exploit most likely successful!`, und der Dot startet
   in **TWRP** (**weißer** Ring).
4. Später zurück ins TWRP: Kabel ab, **Lauter** halten, Kabel wieder anstecken, auf Weiß warten.

✅ Prüfung: `adb devices` zeigt den Dot als `recovery`.

### Schritt 2 – Fire OS 6574.1 in beide Slots

TECHO5 Dot nutzt Kernel und WLAN-Treiber, die zu genau diesem Build (NS6574, 7623) passen. Andere
Builds passen nicht. Aus dem TWRP:

```bash
adb shell twrp wipe cache
adb shell twrp wipe data
adb push update-kindle-biscuit_puffin-NS6574_user_7623_0013121734532.bin /sdcard/update.zip
adb shell twrp install /sdcard/update.zip
adb reboot recovery
adb shell twrp install /sdcard/update.zip
```

Zweimal installieren heißt: in **beide** A/B-Slots. Erscheint im Log *„no selinux policy
bundled"*, passt der Build nicht – **abbrechen** und die richtige Datei holen.

### Schritt 3 – Root

```bash
adb push boot-root.zip /sdcard/
adb shell twrp install /sdcard/boot-root.zip
```

### Schritt 4 – adb-Schlüssel dieses Rechners vertrauen

Der Dot hat keinen Bildschirm für die Freigabe-Abfrage, also wird der Schlüssel vorab hinterlegt:

```bash
adb push ~/.android/adbkey.pub /sdcard/adbkey.pub
adb shell "mkdir -p /data/misc/adb && cp /sdcard/adbkey.pub /data/misc/adb/adb_keys && chown 1000:2000 /data/misc/adb/adb_keys && chmod 640 /data/misc/adb/adb_keys"
adb shell restorecon -v /data/misc/adb/adb_keys
adb reboot
```

Unter Windows liegt der Schlüssel in `%USERPROFILE%\.android\adbkey.pub`. Existiert er noch nicht,
einmal `adb devices` ausführen.

### Schritt 5 – WLAN (optional)

Entweder einmal in Fire OS das WLAN über die Alexa-App einrichten (den Rest der Alexa-Einrichtung
darf man überspringen), oder dem Installer das Netz mit `--wifi "<Netzwerkname>"` mitgeben. Er fragt
dann nach dem Passwort.

Hat Fire OS noch ein Netz gespeichert – etwa von einem Vorbesitzer –, nennt der Installer es beim
Namen und fragt vorher, ob er es nehmen soll (seit v1.0.74). Für Skripte gibt es
`--wifi-passphrase-file`.

✅ Prüfung: `adb devices` zeigt `device`, und `adb shell id` meldet `uid=0`.

### Schritt 6 – TECHO5 Dot installieren

```bash
git clone https://github.com/HuskerMinion/techo5-dot
cd techo5-dot
python3 tools/install-dot.py --dry-run     # prüft, sichert, lädt, baut – schreibt nichts
python3 tools/install-dot.py
```

Der Trockenlauf sichert **alle Boot-Partitionen** nach `backups/<Seriennummer>/`. **Diesen Ordner
unbedingt aufbewahren**, er ist der Weg zurück und enthält auch den Home-Assistant-Schlüssel. Der
zweite Lauf installiert und wartet, bis der erste Start „healthy" meldet.

Hat der Dot noch keinen Namen, fragt der Installer, wie er in Home Assistant heißen soll. Aus einem
Skript heraus geht das ohne Rückfrage:

```bash
python3 tools/install-dot.py --serial <adb-Seriennummer> --name "Küche"
python3 tools/install-dot.py --for-someone-else           # Gerät für jemand anderen
python3 tools/install-dot.py --release dot-v1.0.82        # statt der neuesten Release
```

`--for-someone-else` gibt den Dot weiter: kein gespeichertes WLAN, kein Name, kein Schlüssel – ein
früherer Stand wird dabei gelöscht. Beim ersten Einschalten pulsiert der Ring nach etwa 45 Sekunden
türkis, der neue Besitzer gibt ihm per Improv (Home Assistant oder
[improv-wifi.com](https://www.improv-wifi.com)) sein WLAN, danach findet Home Assistant ihn ohne
tippen. Mit `--no-bluetooth-kernel` bleibt der Kernel des Geräts ohne Bluetooth.

✅ Prüfung: Der Installer endet mit „healthy", und der Home-Assistant-Port antwortet.

### Schritt 7 – In Home Assistant hinzufügen

Siehe nächstes Kapitel.

## 4. In Home Assistant einrichten (Deutsch!)

1. **Hinzufügen:** Home Assistant findet den Dot als ESPHome-Gerät (Einstellungen → Geräte &
   Dienste). Den **Verschlüsselungsschlüssel** einfügen, den der Installer ausgegeben hat (auch in
   `backups/<Seriennummer>/home-assistant.key`).
2. **Aktionen erlauben:** Beim ESPHome-Eintrag → Konfigurieren: **„Allow the device to perform Home
   Assistant actions"** einschalten.
3. **Wake Word wählen** am Assist-Satelliten: Okay Nabu, Hey Jarvis, Hey Mycroft, Alexa und weitere.
   Die ersten vier sind die leichten.
4. **Updates** kommen danach über die Update-Karte in HA (signiert, mit automatischem Rollback).
   Seit v1.0.74 gibt es dort zusätzlich **Roll back**, das auf die vorher gelaufene Version
   zurückgeht. Updates tragen nur das Root-Dateisystem; das Bluetooth-Kernel-Image holt man mit
   `python3 tools/update-boot.py --serial <Seriennummer> --address <Adresse>` nach (SSH dafür in Home
   Assistant einschalten).

### Sprache: `de_DE`, nicht `de`

Damit der Dot **deutsch spricht**, muss die Sprachpipeline stimmen (Einstellungen → Sprachassistenten):

- **Sprache der Pipeline:** Deutsch.
- **Text-zu-Sprache:** Piper mit einer deutschen Stimme.
- **TTS-Sprache `de_DE`** (mit Region), **nicht** die Kurzform `de`. Bei mir kam mit `de` von Piper
  ein „nicht unterstützt"-Fehler, und es wurde **nichts gesprochen**. (Das ist meine Erfahrung mit
  Piper in Home Assistant; ob die Kurzform bei jeder Konstellation scheitert, habe ich nicht geprüft.)

**Er hört, antwortet aber nicht laut?** Das liegt fast immer an der Pipeline, nicht am Gerät:

1. Einstellungen → Sprachassistenten → die Pipeline öffnen, die der Dot nutzt.
2. Bei **Text-zu-Sprache** prüfen: steht dort *Keine*, eine Engine wählen (Piper), „Aktualisieren".
3. Test: Entwicklerwerkzeuge → Aktionen → `tts.speak` mit deiner TTS-Entität und der
   Media-Player-Entität des Dots.
   - Spricht er, liegt es an der Pipeline.
   - Bleibt er stumm, hilft auf der Setup-Seite des Dots **Status → Download diagnostics**.

**Findet HA den Dot nicht?** mDNS überquert keine Subnetze/VLANs; HA im Docker-Container braucht
`network_mode: host`. Alternativ von Hand hinzufügen: ESPHome → Gerät hinzufügen → IP, Port
**6053**, Schlüssel.

## 5. Mikrofone

Manche ältere Anleitungen und Forenbeiträge empfehlen, das **Center-Mikrofon** zu verwenden. Das ist
**überholt**. Der Dot mittelt inzwischen **alle sieben Mikrofone** und rechnet das Echo des eigenen
Lautsprechers heraus; das ist die Standardeinstellung (Auswahl **Mix** in Home Assistant:
*All microphones*). In den Messungen des Projekts war der Durchschnitt in jeder Aufnahme besser als
das Center-Mikrofon allein. Hintergrund: Issue
[#46](https://github.com/HuskerMinion/techo5-dot/issues/46) und PR #48, beides inzwischen behoben.

Wer noch auf *Center mic* steht und leise Aufnahmen hat, stellt auf *All microphones* zurück.

## 6. Bekanntes Problem: Wake Word nach HA-Neustart oder Firmware-Update

Es gibt zwei verwandte, aber unterschiedliche Bugs:

**Bug 1 – nach HA-Neustart** ([techo5-dot#51](https://github.com/HuskerMinion/techo5-dot/issues/51), **behoben in v1.0.74**, am 21.11.2026 geschlossen):
Nach einem Neustart von Home Assistant sprang die Aktivierungswort-Auswahl mancher Dots auf
`no_wake_word`. Das Gerät selbst behielt sein Wake Word, aber HA verlor die Zuordnung
*Wake Word → Pipeline*. HuskerMinion hat festgestellt, dass der Verlust auf diesem Weg
(Slots leer, danach schickt HA nur noch das, was seine Auswahlfelder halten) von demselben Fehler
kam wie Bug 2. Der Fix aus v1.0.74 deckt deshalb beide Fälle ab. Springt das Wake Word nach einem
HA-Neustart trotzdem wieder zurück, das Issue bitte wieder öffnen.

**Bug 2 – nach Firmware-Update** ([techo5#657](https://github.com/HuskerMinion/techo5/issues/657), **behoben in v1.0.74**):
Nach einem TECHO5-Firmware-Update standen beide Aktivierungswort-Slots auf `No wake word` bzw.
`unavailable`. Der Fix ist in v1.0.74 enthalten: Das Gerät liest seine gespeicherten Modelle und
die gewählten Wörter neu ein, sobald Home Assistant danach fragt – die Slots bleiben beim Update
erhalten. Wer noch auf einer älteren Version läuft und diesen Bug trifft, schützt sich mit der
Automation unten, bis das Update eingespielt ist.

Auf **v1.0.74 oder neuer** sollte keine Automation mehr nötig sein. Wer noch eine ältere Version
nutzt oder als Absicherung eine haben möchte: Diese Automation prüft vier Minuten nach dem
HA-Start, ob die Wörter stimmen, und setzt sie ggf. zurück:
[`ha/wake-word-nach-neustart.yaml`](ha/wake-word-nach-neustart.yaml).

> **Entity-IDs:** Bei deutschsprachiger HA-Oberfläche heißen die Selects
> `select.<name>_aktivierungswort` und `select.<name>_aktivierungswort_2`.
> Bei englischer Oberfläche `select.<name>_wake_word` / `select.<name>_wake_word_2`.
> Die Automation im Repo ist für eine deutsche Oberfläche eingerichtet und muss
> an die eigenen Gerätenamen angepasst werden.

## 7. Neue Funktionen (v1.0.73 bis v1.0.122)

TECHO5 Dot erscheint fast täglich in neuen Versionen. Hier steht, was seit v1.0.73 für den
Echo Dot 2. Gen. dazugekommen ist (Stand 01.01.2027). Vollständig und verbindlich sind die
[Release-Notizen auf GitHub](https://github.com/HuskerMinion/techo5-dot/releases) (Englisch).

> **Update einspielen:** In Home Assistant über die Update-Karte des Dots (Auto-Update ist
> standardmäßig aus). Danach kurz prüfen, ob beide Aktivierungswörter noch gesetzt sind.

### v1.0.122 (01.01.2027)
[Release dot-v1.0.122](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.122) und
[Daemon v1.6.94](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.94):

- **Eigener Klingelton ([techo5#1460](https://github.com/HuskerMinion/techo5/issues/1460)):** Auf der
  Einrichtungsseite laesst sich eine eigene Aufnahme hochladen, die dann als Klingelton abgespielt wird.
- **Gemeinsame Anweisungen fuer alle Geraete ([techo5#1469](https://github.com/HuskerMinion/techo5/issues/1469)):**
  Der Text unter "Was der Assistent wissen sollte" kann jetzt zwischen den eigenen TECHO5-Geraeten
  verknuepft oder kopiert werden, statt ihn fuer jedes Geraet einzeln zu pflegen.
- **Fix: "Alexa, wie spaet ist es" in einem Atemzug ([techo5#1472](https://github.com/HuskerMinion/techo5/issues/1472)):**
  Das erste Wort geht nicht mehr verloren, wenn Home Assistant auf das Aktivierungswort wartet.
- **Fix: Das erste Wort einer Anfrage** geht seltener verloren, wenn Home Assistant das
  Aktivierungswort bestaetigt ([techo5#1444](https://github.com/HuskerMinion/techo5/issues/1444)).
- **Fix: Das Aktivierungswort waehrend einer Antwort** wird jetzt erkannt, ein im selben Atemzug
  gesprochener Befehl wird gehoert, und der Leuchtring bleibt an
  ([techo5#1462](https://github.com/HuskerMinion/techo5/issues/1462)).
- **Fix: Antworten auf einem anderen TECHO5-Lautsprecher** sind jetzt genauso laut wie dessen
  eigene Antworten. Dafuer muessen beide Geraete auf dieser Version sein
  ([techo5#1481](https://github.com/HuskerMinion/techo5/issues/1481)).
- **Fix: Antworten beginnen schneller.** Die Stille vor dem ersten Wort wird nicht mehr
  mit abgespielt ([techo5#1447](https://github.com/HuskerMinion/techo5/issues/1447)).
- **Fix: Die Erkennung des naechstgelegenen Geraets** unterscheidet Geraete in einem ruhigen
  Raum jetzt besser ([techo5#1415](https://github.com/HuskerMinion/techo5/issues/1415)). Alle
  eigenen Geraete sollten zusammen aktualisiert werden, da ein aktualisiertes Geraet sonst ein
  nicht aktualisiertes, naeheres Geraet uebertoenen kann. Wer die Einstellung
  **Confirm below nearest-device score** nutzt, muss den Wert moeglicherweise erhoehen, da die
  Punktwerte jetzt hoeher ausfallen.
- **Fix: Der Bluetooth-Proxy** zaehlt eine Verbindung ohne Ergebnis jetzt als fehlgeschlagen,
  sodass Home Assistant einen anderen Proxy verwendet
  ([techo5#1470](https://github.com/HuskerMinion/techo5/issues/1470)).
- **Fix: Weniger Prozessorlast** bei der Aktivierungswort-Erkennung und ein schnellerer
  FLAC-Dekoder fuer die Musikwiedergabe
  ([techo5#1456](https://github.com/HuskerMinion/techo5/issues/1456),
  [techo5#1458](https://github.com/HuskerMinion/techo5/issues/1458),
  [techo5#1459](https://github.com/HuskerMinion/techo5/issues/1459)).
- Weitere Aenderungen in diesem Release betreffen vor allem Echo Pop, Echo Plus 2. Gen.,
  Echo Dot 3./4./5. Gen. und Echo 4. Gen.

### v1.0.121 (31.12.2026)
[Release dot-v1.0.121](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.121) und
[Daemon v1.6.93](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.93):

- **Realtime-Sprachfunktion merkt sich den Kontext ([techo5#1392](https://github.com/HuskerMinion/techo5/issues/1392)):**
  Fuenf Minuten nach einer Antwort kennt das naechste Aktivierungswort noch das vorherige Thema.
  Befehle wie "schalte es wieder aus" funktionieren dadurch ohne erneute Nennung des Geraets.
- **Hausautomations-Werkzeuge fuer Realtime-Sprachfunktion ([techo5#1391](https://github.com/HuskerMinion/techo5/issues/1391)):**
  Home-Assistant-Skripte lassen sich auswaehlen und koennen innerhalb eines Gespraechs
  nacheinander ausgefuehrt werden.
- **Laengere Anweisungen ([techo5#1434](https://github.com/HuskerMinion/techo5/issues/1434)):** Der Assistent
  akzeptiert jetzt Anweisungen mit bis zu 6.000 Zeichen. Die Einrichtungsseite prueft die Laenge
  beim Speichern.
- **Fix: Das erste Wort einer Anfrage** geht nicht mehr verloren, wenn Home Assistant das
  Aktivierungswort bestaetigt ([techo5#1444](https://github.com/HuskerMinion/techo5/issues/1444)).
- **Fix: Weniger Prozessorlast** bei Aktivierungswort-Erkennung, Echo-Unterdrueckung und
  Sendspin-Musikwiedergabe
  ([techo5#1425](https://github.com/HuskerMinion/techo5/issues/1425),
  [techo5#1426](https://github.com/HuskerMinion/techo5/issues/1426),
  [techo5#1427](https://github.com/HuskerMinion/techo5/issues/1427)).
- **Fix: Die WLAN-Signalstaerke** wird jetzt ohne Warnung im Kernel-Protokoll ausgelesen
  ([techo5#1439](https://github.com/HuskerMinion/techo5/issues/1439)).
- **Fix: Die Helligkeitsanzeige der Stummschalt-LED** erscheint nicht mehr dort, wo sich die
  Leuchte gar nicht dimmen laesst ([techo5#1448](https://github.com/HuskerMinion/techo5/issues/1448)).
- **Fix: Die Statusleuchte waehrend eines Updates** bleibt an, bis das Update abgeschlossen ist
  ([techo5#1437](https://github.com/HuskerMinion/techo5/issues/1437)).
- **Fix: Das Protokoll** zeigt jetzt an, welche Home-Assistant-Werkzeuge in der
  Realtime-Sprachfunktion gekuerzt oder weggelassen wurden
  ([techo5#1450](https://github.com/HuskerMinion/techo5/issues/1450)).
- Weitere Aenderungen in diesem Release betreffen vor allem Echo Dot 3./4./5. Gen., Echo Pop,
  Echo 2./4. Gen. und andere Lautsprecher.

### v1.0.120 (30.12.2026)
[Release dot-v1.0.120](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.120) und
[Daemon v1.6.92](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.92):

- **Stummschaltung durch Home Assistant aufheben:** Der Dot kann eine von Home Assistant gesetzte
  Stummschaltung jetzt selbst wieder aufheben ([techo5#1373](https://github.com/HuskerMinion/techo5/issues/1373)).
  Eine ueber die Taste gesetzte Stummschaltung braucht weiterhin die Taste: Wurde per Home Assistant
  stummgeschaltet und wird stattdessen die Taste genutzt, schaltet der erste Tastendruck per Taste
  stumm, der zweite hebt die Stummschaltung auf.
- **Bluetooth-Verbindungen fuer Home Assistant (Echo Dot 2. Gen.):** Der Dot kann seine
  Bluetooth-Verbindung jetzt an Home Assistant verleihen, so wie der Echo 2. Gen. es bereits kann.
  Die Funktion ist standardmaessig aus und muss erst aktiviert werden
  ([techo5#236](https://github.com/HuskerMinion/techo5/issues/236),
  [techo5#1119](https://github.com/HuskerMinion/techo5/issues/1119),
  [techo5#1389](https://github.com/HuskerMinion/techo5/issues/1389)).
- **Eigene Ruhezeiten:** Auf der Einrichtungsseite laesst sich "Benutzerdefiniert" waehlen und ein
  eigener Start- und Endzeitpunkt setzen ([techo5#1379](https://github.com/HuskerMinion/techo5/issues/1379)).
- **Laengere Anweisungen:** Der Assistent akzeptiert jetzt Anweisungen mit bis zu 4.000 Zeichen
  ([techo5#1369](https://github.com/HuskerMinion/techo5/issues/1369)).
- **Fix: Aktivierungswort "Home Assistant"** war zu streng eingestellt und weckt das Geraet jetzt
  wieder zuverlaessig. Wer die Schwelle selbst eingestellt hat, behaelt die eigene Einstellung
  ([techo5#1385](https://github.com/HuskerMinion/techo5/issues/1385)).
- **Fix: Home Assistant bleibt verbunden,** wenn ein Medienplayer hinzukommt oder verschwindet
  ([techo5#1380](https://github.com/HuskerMinion/techo5/issues/1380)).
- **Fix: Antworten, die wie "stop" klingen,** brechen sich seltener selbst ab
  ([techo5#1219](https://github.com/HuskerMinion/techo5/issues/1219)).
- **Fix: Nachrichtenquellen** mit Namen in anderen Alphabeten funktionieren jetzt
  ([techo5#1383](https://github.com/HuskerMinion/techo5/issues/1383)).
- **Fix: Zuruecksetzen fuer eine andere Person** leert jetzt auf jedem Geraet das Protokoll
  ([techo5#1368](https://github.com/HuskerMinion/techo5/issues/1368),
  [techo5#1371](https://github.com/HuskerMinion/techo5/issues/1371)).
- **Fix: Das Mikrofon** wird wieder geoeffnet, wenn es nicht startet.
- Weitere Aenderungen in diesem Release betreffen vor allem andere Geraete (Echo Plus 2. Gen.,
  Echo Dot 3./4./5. Gen., Echo Pop, Echo 4. Gen.) und sind in den englischen Release-Notizen
  aufgefuehrt.

### v1.0.119 (29.12.2026)
[Release dot-v1.0.119](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.119) und
[Daemon v1.6.91](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.91):

- **Live-Sprache fuer Add-ons ([techo5#1276](https://github.com/HuskerMinion/techo5/issues/1276)):** Ein Add-on kann jetzt
  ein Live-Sprachgespraech fuehren. Das Aktivierungswort wird auf der Add-on-Karte vergeben, das Add-on
  fragt vorher nach und sagt, wohin der Ton geht. Kein Add-on im Katalog nutzt das bisher, und
  Hineinsprechen in eine laufende Antwort ist nicht auf allen Geraeten geprueft.
- **Amazon-Aktivierungswoerter importieren ([techo5dot#127](https://github.com/HuskerMinion/techo5-dot/issues/127)):**
  Der Import listet jetzt alle Woerter einer Datei samt Sprachen auf und akzeptiert auch die
  Modell-Datei, die echo-dot-assist speichert. Er braucht dabei weniger freien Speicher.
- **Fix: Erste Anfrage nach Stummschaltung wieder laut genug** – konnte Home Assistant viel zu leise
  erreichen ([techo5dot#182](https://github.com/HuskerMinion/techo5-dot/issues/182)).
- **Fix: Tap kurz nach einer Antwort** startet wieder zuverlaessig das Zuhoeren
  ([techo5#1242](https://github.com/HuskerMinion/techo5/issues/1242)).
- **Fix: Wecker bei Zeitumstellung** klingeln am naechsten Tag wieder korrekt
  ([techo5#1306](https://github.com/HuskerMinion/techo5/issues/1306)).
- **Fix: Nachtlautstaerke gilt jetzt auch fuer DLNA-Apps** waehrend der Ruhezeiten
  ([techo5#1307](https://github.com/HuskerMinion/techo5/issues/1307)).
- **Fix: Realtime-Sprache findet benannte Geraete wieder ueber den Namen**
  ([techo5#1250](https://github.com/HuskerMinion/techo5/issues/1250)); lehnt der Anbieter das
  gewaehlte Modell ab, antwortet stattdessen dessen eigenes Modell
  ([techo5#1284](https://github.com/HuskerMinion/techo5/issues/1284)).
- **Fix: Netzwerkfreigaben** kommen von selbst zurueck, nachdem die Freigabe kurz nicht erreichbar war
  ([techo5#1268](https://github.com/HuskerMinion/techo5/issues/1268)).
- **Fix: Log waechst nicht mehr unbegrenzt** auf Geraeten, die monatelang laufen
  ([techo5#1343](https://github.com/HuskerMinion/techo5/issues/1343)).
- **Fix: Chat-Modelle, die eine Temperatur-Einstellung ablehnen,** antworten jetzt wieder
  ([techo5#1342](https://github.com/HuskerMinion/techo5/issues/1342)).
- **Fix: Snapcast spielt einen 24-Bit-PCM-Stream** als Musik statt als Rauschen
  ([techo5#1352](https://github.com/HuskerMinion/techo5/issues/1352)).
- **Fix: Installer unter Windows** bleiben nicht mehr mit „certificate has expired“ stehen
  ([techo5dot#215](https://github.com/HuskerMinion/techo5-dot/issues/215)).
- **Fix: Zuruecksetzen fuer eine andere Person** loescht jetzt auch den aelteren Teil des Logs.
- **SSH ist sicherer** durch ein Sicherheits-Update des SSH-Programms, bleibt aber standardmaessig
  aus, bis es aktiviert wird.
- Weitere Geraete wie Echo Show, Echo Pop oder Echo Dot 3./4./5. Gen. erhalten mit diesem Release
  ebenfalls Neuerungen und Fehlerbehebungen, siehe die Release-Notizen.

### v1.0.118 (28.12.2026)
[Release dot-v1.0.118](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.118) und
[Daemon v1.6.90](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.90):

- **Echo 2. Gen.: Bluetooth-Proxy für Home Assistant** – optional, standardmäßig aus
  ([TECHO5 #1274](https://github.com/HuskerMinion/techo5/issues/1274)).
- **Bass, Höhen und Lautsprecher-EQ** jetzt im Reiter „Sound“ der Setup-Seite
  ([TECHO5 #1247](https://github.com/HuskerMinion/techo5/issues/1247)).
- **Fix: Erste Anfrage nach Stummschaltung wieder laut genug** – konnte HA viel zu leise
  erreichen ([#182](https://github.com/HuskerMinion/techo5-dot/issues/182)).
- **Fix: Tap kurz nach einer Antwort** startet wieder zuverlässig das Zuhören
  ([TECHO5 #1242](https://github.com/HuskerMinion/techo5/issues/1242)).
- **Fix: Wecker bei Zeitumstellung** klingeln am nächsten Tag wieder korrekt
  ([TECHO5 #1306](https://github.com/HuskerMinion/techo5/issues/1306)).
- **Fix: Nachtlautstärke gilt jetzt auch für DLNA-Apps** während der Ruhezeiten
  ([TECHO5 #1307](https://github.com/HuskerMinion/techo5/issues/1307)).
- **Fix: Bluetooth-Proxy** – iBeacon kommt nach einer Verbindung zurück
  ([TECHO5 #1273](https://github.com/HuskerMinion/techo5/issues/1273)).

### v1.0.117 (27.12.2026)
[Release dot-v1.0.117](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.117) und
[Daemon v1.6.89](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.89):

- **"Stop" wird deutlich besser erkannt ([techo5#1261](https://github.com/HuskerMinion/techo5/issues/1261)):**
  Waehrend das Geraet spricht oder Musik abspielt, reagiert es zuverlaessiger auf "Stop". Gelegentlich
  kann es dabei versehentlich stoppen; in dem Fall hilft ein hoeherer Wert bei **Stop-Wort-Schwelle**.
- **Einstellungen bleiben beim Installieren offen:** Waehrend ein Add-on oder das Geraet selbst etwas
  installiert, schliesst sich die Einstellungsseite nicht mehr alle paar Sekunden von selbst.
- **Eigener Schalter je Add-on in Home Assistant ([techo5#1262](https://github.com/HuskerMinion/techo5/issues/1262)):**
  Jedes Add-on bekommt einen eigenen Schalter in Home Assistant.
- **Reactor, ein neuer Aufwach-Effekt fuer den Lichtring ([techo5#1260](https://github.com/HuskerMinion/techo5/issues/1260)):**
  Der Effekt durchlaeuft den Ring einmal vollstaendig, waehrend das Geraet aufwacht.
- **Musik blieb nach einem Neustart manchmal stumm:** Das trat auf, wenn Musik startete, bevor die Uhr
  gestellt war. Musik spielt jetzt wieder zuverlaessig ab.
- **Spotify:** Nach einer Antwort des Geraets konnte ein Song zunaechst als lautes Rauschen beginnen.
  Rueckmeldungen dazu bitte in [techo5#120](https://github.com/HuskerMinion/techo5/issues/120).
- **Musik laeuft nach einer Ansage weiter:** Wenn Home Assistant oder openHAB einen Stopp fuer die Ansage
  sendet, wird jetzt auch die Musik korrekt fortgesetzt ([techo5#120](https://github.com/HuskerMinion/techo5/issues/120)).
- **Music Assistant** findet das Geraet wieder, nachdem der Sendspin-Schalter aus- und wieder eingeschaltet wurde.
- **Realtime Voice:** Zischen bei jedem "s"-Laut ist behoben ([techo5#1271](https://github.com/HuskerMinion/techo5/issues/1271)).
- **Add-ons:** Starten funktioniert jetzt auch, waehrend ein Add-on noch beendet wird
  ([techo5#1251](https://github.com/HuskerMinion/techo5/issues/1251)).
- **Installationsprogramme** versuchen es erneut, wenn ein Downloadserver ausgelastet ist oder die
  Verbindung abbricht, und melden es, wenn ein Geraet keine Netzwerkadresse hat.
- **Deutsch:** Die Schaltflaeche zum Ueberspringen des Sonnenaufgangs und ihre Meldungen sind korrigiert
  ([techo5#1265](https://github.com/HuskerMinion/techo5/issues/1265)).
- **Kleinere Updates:** Nicht genutzte Werkzeuge wurden entfernt, `apk` ist nicht mehr vorhanden.
- **Weitere kleine Korrekturen** aus der Durchsicht vor der Veroeffentlichung.

Fuer den Echo Dot 2. Generation ohne eigenen Punkt: Neuerungen beim Echo 4. Gen. (Bluetooth,
Klinkenbuchse, Zigbee/Thread-Funk), beim Echo Pop, beim Echo Dot 3., 4. und 5. Gen. sowie beim
Echo Show 5 betreffen andere Hardware.

### v1.0.116 (25.12.2026)
[Release dot-v1.0.116](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.116) und
[Daemon v1.6.88](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.88):

- **WLAN-Zugangsdaten von einem anderen TECHO5-Geraet uebernehmen:** Bei der Installation kann mit
  `--wifi-from <Adresse>` das WLAN eines anderen Geraets kopiert werden, ohne das Passwort erneut
  einzugeben. Das Quellgeraet muss SSH aktiviert haben und den eigenen SSH-Schluessel kennen.
- **Kleinere Updates:** Das TECHO5-Programm ist auf dem Echo Dot 3. Generation und 5. Generation rund
  2 MB kleiner. Der Helfer fuer Amazons Aktivierungswoerter ist auf jedem Dot, der ihn nutzt, ebenfalls
  rund 2 MB kleiner.
- **Updates ohne Internet (techo5-spot#22, danke @tilas711):** Ein Geraet kann aus einem Ordner im
  eigenen Netzwerk aktualisiert werden, ohne eine Verbindung nach aussen.

Fuer den Echo Dot 2. Generation ohne eigenen Punkt: Linux 6.18 fuer den Dot 4, mehr unterstuetzte
Flash-Chips und eine kleinere Update-Groesse fuer den Dot 3 (2019) betreffen andere Hardware.

### v1.0.115 (25.12.2026)
[Release dot-v1.0.115](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.115) und
[Daemon v1.6.88](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.88):

- **Sprachbefehle und laengeres Zuhoeren fuer Add-ons ([techo5#1191](https://github.com/HuskerMinion/techo5/issues/1191),
  [techo5#1182](https://github.com/HuskerMinion/techo5/issues/1182), danke @Micha7719):** Ein erlaubtes
  Add-on kann dem Assistenten eigene Befehle geben oder nach einer Antwort weiter zuhoeren, sodass es
  ohne erneutes Aktivierungswort weitergeht.
- **Die Stummschalt-Taste** spielt ihren Ton direkt beim Druecken und nur noch einmal ([techo5#1189](https://github.com/HuskerMinion/techo5/issues/1189),
  danke @louis-lau).
- **Timer nach einem Stromausfall ([techo5#1235](https://github.com/HuskerMinion/techo5/issues/1235),
  danke @ksuvar):** Ein Timer, der nach dem Ausfall wiederkam, konnte stumm auf null laufen. Er klingelt
  jetzt wieder.
- **Kopplungsmodus:** Er endet jetzt auch, wenn der Dot gerade einen Lautsprecher in der Naehe testet und
  ein Telefon sich koppelt ([techo5-dot#163](https://github.com/HuskerMinion/techo5-dot/issues/163), danke
  @pat-ricochet).
- **Snapcast:** Der Dot unterbricht die Musik nicht mehr fuer die WLAN-Reparatur ([techo5#1230](https://github.com/HuskerMinion/techo5/issues/1230),
  danke @gr33nh07n). Ein Stream, den der Lautsprecher nicht abspielen kann, wird abgelehnt, auch mitten
  im Lied ([techo5#1207](https://github.com/HuskerMinion/techo5/issues/1207), danke @gitze).
- **Zu leise Antworten:** Woerter in einer Antwort, die wie "Stopp" klingen, machen sie nicht mehr leiser
  ([techo5#1219](https://github.com/HuskerMinion/techo5/issues/1219), danke @JDFS404).
- **Direct Voice:** Antworten behalten ihre volle Lautstaerke ([techo5#1213](https://github.com/HuskerMinion/techo5/issues/1213),
  danke @coo-ona).
- **Lieder mit grossem Cover** in der MP3-Datei spielen jetzt ab ([techo5#1214](https://github.com/HuskerMinion/techo5/issues/1214),
  danke @ksuvar).
- **Alexa als Aktivierungswort** meldet, wenn Amazons Engine noch nicht eingerichtet ist ([techo5#1221](https://github.com/HuskerMinion/techo5/issues/1221),
  danke @gitze).
- **Geraet umbenennen:** Ein Stromausfall direkt danach kann den Dot nicht mehr ohne Namen zuruecklassen
  ([techo5#1203](https://github.com/HuskerMinion/techo5/issues/1203), danke @gitze).

Fuer den Echo Dot 2. Generation ebenfalls enthalten, aber andere Hardware betreffend: kleinere Updates
fuer den Dot 4/5, eine Option zum Entfernen von Fire-OS-Sprachansagen auf dem Dot 4/5 sowie ein WLAN-Fix
fuer den Echo 2. Generation.

### v1.0.114 (23.12.2026)
[Release dot-v1.0.114](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.114) und
[Daemon v1.6.87](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.87):

- **Laufende Timer auf dem Dashboard ([techo5#1152](https://github.com/HuskerMinion/techo5/issues/1152),
  danke @proletentoaster):** Name und Restzeit des naechsten Timers erscheinen als kleines Element unten
  rechts. Ein Tipp darauf fuehrt zu Alarme & Timer.
- **Durch lange Antworten zurueckwischen ([techo5#1181](https://github.com/HuskerMinion/techo5/issues/1181),
  danke @Micha7719):** Auf dem klassischen Sprachbildschirm laesst sich nach Ende der Antwort durch die
  Seiten wischen. Eine Anzeige zeigt die aktuelle Seite.
- **Hauseigene Ansage startet frueher nach einer Frage ([techo5#970](https://github.com/HuskerMinion/techo5/issues/970),
  danke @rabacen):** Die Aufnahme beginnt direkt nach Ende der Frage, ohne Ton, sodass die ersten Worte
  nicht verloren gehen.
- **Kalender fuer Add-ons ([techo5#1147](https://github.com/HuskerMinion/techo5/issues/1147), danke
  @caboosesw):** Ein erlaubtes Add-on kann Titel und Zeiten der angezeigten Termine lesen. Welcher
  Kalender, Ort und Beschreibung bleiben verborgen.
- **Amazon-Aktivierungswoerter werden aufgelistet ([techo5#1162](https://github.com/HuskerMinion/techo5/issues/1162),
  danke @BlackRapsbeere):** Die Setup-Seite zeigt auch Woerter, die aus der Datei eines anderen Echo
  hinzugefuegt wurden.
- **Add-ons koennen die Aktionstaste nutzen ([techo5#1143](https://github.com/HuskerMinion/techo5/issues/1143),
  danke @rhd944dot1):** Nach Freigabe kann ein Add-on die Aktionstaste des Geraets auswerten.
- **WLAN verbindet, bekommt aber keine Adresse ([techo5#1193](https://github.com/HuskerMinion/techo5/issues/1193),
  danke @Flyerrrr):** Manche Router antworten nicht auf die bisherige Anfrage. Kommt keine Antwort,
  wird nun die andere Methode versucht und gemerkt. Der erste Start kann dadurch etwas laenger dauern.
- **Amazons Aktivierungswoerter ([techo5#1155](https://github.com/HuskerMinion/techo5/issues/1155), danke
  @mnbf9rca; [techo5#866](https://github.com/HuskerMinion/techo5/issues/866), danke @chrisby4563 und
  @k-a-r-g):** Der letzte Laut des Aktivierungswortes landet nicht mehr in der eigenen Anfrage. Eine zu
  alte, nicht funktionsfaehige Variante wird abgeschaltet; **Problem mit Aktivierungswort** erklaert das
  weitere Vorgehen. Eine aus einer Datei uebernommene Variante bleibt jetzt auch nach einem Neustart
  erhalten.
- **Aufgenommene Ansagen werden nicht mehr zu frueh abgeschnitten:** Die Aufnahme stoppte bisher nach
  rund 2 Sekunden, weil das Geraet seinen eigenen Ton hoerte. Jetzt wird auf das erste Wort gewartet.
- **Bluetooth-Lautsprecher mit einer Play-Taste ([techo5#1128](https://github.com/HuskerMinion/techo5/issues/1128),
  danke @dr-nero):** Diese Taste kann die Wiedergabe jetzt auch pausieren.
- **Philips-Hue-Lampen ([techo5#1131](https://github.com/HuskerMinion/techo5/issues/1131), danke
  @dominik3459):** Das Koppeln ueber den Bluetooth-Proxy funktioniert.
- **Direktsprache ([techo5#1148](https://github.com/HuskerMinion/techo5/issues/1148), danke @coo-ona):**
  Das richtige Tonformat wird in mehr Faellen beibehalten.
- **Alarme ([techo5#1165](https://github.com/HuskerMinion/techo5/issues/1165), danke @gitze):** Eine
  gleichzeitige zweite Aenderung an der Weckart macht die erste nicht mehr rueckgaengig.
- **"Ausschalten" auf der Setup-Seite ([techo5#1172](https://github.com/HuskerMinion/techo5/issues/1172),
  danke @gitze):** Es schaltet einen Alarm nicht mehr versehentlich wieder ein.
- **"Schlummern" ([techo5#1170](https://github.com/HuskerMinion/techo5/issues/1170), danke @drjjr2):**
  Funktioniert weiterhin, wenn die Antwort laenger als 8 Sekunden braucht.
- **"Sprachtext senden" auf Aus ([techo5#1161](https://github.com/HuskerMinion/techo5/issues/1161), danke
  @gitze):** Haelt nun auch Werkzeug-Fragen und -Antworten sowie Namen von Timern, Alarmen und
  Erinnerungen aus dem Protokoll.
- **Zugangsdaten und Tokens in einer Medienadresse ([techo5#1180](https://github.com/HuskerMinion/techo5/issues/1180),
  danke @gitze):** Bleiben aus dem Protokoll.
- **Verschiedenes:** Kleinere Korrekturen aus der Veroeffentlichungs-Pruefung sowie weitere Neuerungen
  und Fehlerbehebungen, die vor allem Echo Dot 3./4./5. Gen., Echo 4. Gen., Echo Show, Echo Pop und den
  Lenovo Smart Clock betreffen.

### v1.0.113 (22.12.2026)
[Release dot-v1.0.113](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.113) und
[Daemon v1.6.86](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.86):

- **Eigene Sprachantworten starten frueher ([techo5#1096](https://github.com/HuskerMinion/techo5/issues/1096),
  danke @coo-ona):** Mit einem eigenen Text-zu-Sprache-Server beginnt die Antwort schon zu spielen,
  waehrend der Rest noch erzeugt wird.
- **Eigene Sounds fuer Add-ons ([techo5#962](https://github.com/HuskerMinion/techo5/issues/962), danke
  @Noursme):** Eigene WAV-Dateien lassen sich auf der Karte des Add-ons auf der Setup-Seite hochladen
  und wieder loeschen. Ein erlaubtes Add-on kann diese Sounds dann abspielen.
- **"Antworten spielen auf" jetzt auch als Home-Assistant-Einstellung (danke @WOBIK497):** Eine
  Automatisierung kann damit festlegen, wo Antworten ausgegeben werden.
- **Lautstaerke nach einer Ansage korrigiert ([techo5#1121](https://github.com/HuskerMinion/techo5/issues/1121),
  danke @udomichel):** Eine Ansage ueber Music Assistant senkt die Lautstaerke nicht mehr bei jeder
  Wiederholung um eine Stufe.
- **Zu kurz abgeschnittene Antworten behoben ([techo5#1116](https://github.com/HuskerMinion/techo5/issues/1116),
  danke @coo-ona):** Nur noch das Stoppwort kuerzt die eigene Antwort des Geraets; andere Ursachen
  tun dies nicht mehr.
- **Praesenzerkennung gegen Luftbewegung ([techo5#1077](https://github.com/HuskerMinion/techo5/issues/1077),
  danke @mactron254):** Die Erkennung ignoriert jetzt mehr Luftbewegung. Dies betrifft vor allem den
  Echo Dot 4./5. Gen.; der Hersteller empfiehlt weiterhin Abstand zu Luefterquellen.
- **Bluetooth-Lautsprechertasten ([techo5#1128](https://github.com/HuskerMinion/techo5/issues/1128),
  danke @dr-nero):** Play/Pause und die Lautstaerketasten eines verbundenen Lautsprechers steuern das
  Geraet. Getestet wurde dies bisher nicht am Dot selbst, sondern an anderen Geraeten.
- **Updates warten auf den Wechsel des Kernels:** Ein Update schreibt nicht mehr gleichzeitig zum
  laufenden System.
- **Externe ASP-Helfer ([techo5#1130](https://github.com/HuskerMinion/techo5/issues/1130), danke
  @deegabesz):** Sie koennen den Geraetezustand jetzt bei jedem Bild abfragen.
- **Verschiedenes:** Kleinere Korrekturen aus der Veroeffentlichungs-Pruefung sowie weitere Neuerungen
  und Fehlerbehebungen, die vor allem Echo 4. Gen., Echo Dot 4./5. Gen. mit beibehaltenem Fire OS,
  Echo Show, Echo Pop und den Lenovo Smart Clock betreffen.

### v1.0.112 (21.12.2026)
[Release dot-v1.0.112](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.112) und
[Daemon v1.6.85](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.85):

- **Zeitserver aus dem eigenen Netzwerk ([techo5#1098](https://github.com/HuskerMinion/techo5/issues/1098),
  [techo5#1099](https://github.com/HuskerMinion/techo5/issues/1099), danke @kquinsland01):** Ist auf der
  Setup-Seite kein Zeitserver eingetragen, nutzt der Dot die NTP-Server, die der Router per DHCP anbietet.
  Die Karte "Zeitserver" zeigt an, wann die Uhr zuletzt synchronisiert wurde.
- **Wetter fuer Add-ons ([techo5#973](https://github.com/HuskerMinion/techo5/issues/973), danke
  @caboosesw):** Ein Add-on, dem der Zugriff erlaubt wird, erhaelt die Vorhersage, die das Geraet
  ohnehin anzeigt (aktuelle Lage, Tageshoechst- und -tiefstwert, Regenwahrscheinlichkeit und die
  kommenden Stunden), aus Home Assistant oder der eigenen Vorhersage des Geraets.
- **Nächstes Geraet in grossen Haeusern ([techo5#1090](https://github.com/HuskerMinion/techo5/issues/1090),
  danke @robertregina59):** Ein Aktivierungswort wird jetzt mit bis zu 64 statt 16 anderen Geraeten
  geteilt, sodass das Geraet antwortet, das es am besten gehoert hat.
- **Update-Pruefung mit Fehlergrund ([techo5#1101](https://github.com/HuskerMinion/techo5/issues/1101)):**
  Schlaegt die Pruefung auf ein Update fehl, nennt die Meldung jetzt den Grund, in jeder Sprache.
- **Einrichtung per Bluetooth (Improv,
  [techo5#1104](https://github.com/HuskerMinion/techo5/issues/1104), danke @tioan):** Funktioniert
  jetzt auch mit Apps, die nur ein Scan-Ergebnis erwarten; die Adresse der Setup-Seite erscheint vor
  dem Status "eingerichtet".
- **Verschiedenes:** Kleinere Korrekturen aus der Veroeffentlichungs-Pruefung sowie weitere Verbesserungen,
  die vor allem andere Geraete wie Echo Dot 4./5. Gen., Echo Show, Echo Pop und Echo Spot betreffen.

### v1.0.111 (19.12.2026)
[Release dot-v1.0.111](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.111) und
[Daemon v1.6.84](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.84):

- **Eigenes Add-on installieren ([techo5#966](https://github.com/HuskerMinion/techo5/issues/966)):**
  Die Setup-Seite zeigt im Add-ons-Bereich zu einer eingegebenen Adresse eines selbst
  erstellten oder erhaltenen Add-ons an, was es verlangt, und installiert es erst nach
  Bestaetigung, dass man ihm vertraut. Es laeuft nie als root, Home Assistant kann es weder
  installieren noch aktualisieren, und es erhaelt eine eigene Zertifizierungsstelle.
- **Geraetename im Router ([techo5#1010](https://github.com/HuskerMinion/techo5/issues/1010),
  danke @meerkatzenwildschein):** Der Dot sendet seinen Namen jetzt als DHCP-Hostname, sodass
  er in der Geraeteliste des Routers mit Namen statt nur mit IP-Adresse auftaucht.
- **Dashboard-Text in Bildschirmsprache
  ([techo5#1093](https://github.com/HuskerMinion/techo5/issues/1093), danke @matzZz):** Eine
  Kachel zeigt den Zustand einer Entitaet, etwa bei Rolllaeden und Fenstern, jetzt in der
  Sprache des Bildschirms an und nutzt dafuer die Uebersetzungen von Home Assistant selbst.
- **Nachtuhr wandert ([techo5#1065](https://github.com/HuskerMinion/techo5/issues/1065), danke
  @gurrier):** Die Uhrzeit auf der Nachtuhr verschiebt sich ueber die Nacht hinweg um wenige
  Pixel, wie bei den Taguhren auch, um Einbrennen des Displays vorzubeugen.
- **Sprachsteuerung:** Echtzeit- und Direktsprache erhalten das lokale Datum mit
  UTC-Versatz ([techo5#1089](https://github.com/HuskerMinion/techo5/issues/1089)); eine
  Home-Assistant-Aktion, die laenger als 10 Sekunden braucht, bricht die Antwort nicht mehr ab.
- **Ultraschall-Praesenz ([techo5#129](https://github.com/HuskerMinion/techo5/issues/129),
  danke @alekspere):** Der Verstaerker bleibt fuer den Praesenzton wach, Bewegung zaehlt nur,
  wenn zwei Mikrofone sie erfassen, und es wird nichts gemessen, waehrend der Lautsprecher
  etwas anderes abspielt. Insgesamt arbeitet die Praesenzerkennung dadurch stabiler und mit
  weniger Fehlmeldungen.
- **Amazons eigene Engine aus einer Update-Datei
  ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866),
  [techo5#1066](https://github.com/HuskerMinion/techo5/issues/1066)):** Das Einlesen einer
  Datei im Browser laeuft auch nach 20 Minuten weiter, solange noch gelesen wird, und
  groessere Dateien werden jetzt akzeptiert.
- **Testlauf zum Nachlesen ([techo5#113](https://github.com/HuskerMinion/techo5/issues/113)):**
  Beim ersten Start einer neuen Version wird jeder Schritt in eine Protokolldatei auf dem
  Geraet geschrieben (ohne Adressen darin); wird eine Version innerhalb von 10 Minuten nicht
  fertig, startet das Geraet von selbst wieder mit der vorherigen Version.
- **Musikbibliothek, Music Assistant und weitere kleinere Korrekturen** aus der
  Release-Pruefung betreffen vor allem andere Geraete wie Echo Show, Echo Pop und die
  Echo-Dot-Modelle 3 bis 5, nicht den Echo Dot 2. Generation.

### v1.0.110 (18.12.2026)
[Release dot-v1.0.110](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.110) und
[Daemon v1.6.83](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.83):

- **Andere Amazon-Aktivierungswoerter:** "Alexa (Amazon's engine)" kann jetzt auch die
  weiteren Woerter aus Amazons eigener Engine nutzen, etwa "Computer", "Echo" oder "Amazon" –
  je nachdem, welche die eigene Fire OS enthaelt. Beim Hochladen eines Fire-OS-Backups oder
  einer Update-Datei zeigt die Setup-Seite die enthaltenen Woerter als Ankreuzliste, und nur
  die angekreuzten werden neben Alexa uebernommen. Die Datei wird dabei vom Browser auf dem
  eigenen Rechner gelesen statt vom Geraet ueber das Netzwerk, wodurch eine 1,4 GB grosse
  Update-Datei nach rund 40 Sekunden statt rund 10 Minuten aufgelistet ist. An das Geraet wird
  nur das geschickt, was es am Ende behaelt.
- **Aktivierungswoerter von einem anderen Echo uebernehmen:** Ein Backup oder eine
  Update-Datei von einem anderen Echo-Modell kann dessen Aktivierungswoerter zu den bereits
  vorhandenen hinzufuegen; uebernommen werden nur die angekreuzten Woerter, nie die Engine
  selbst. Zusaetzlich lassen sich die vorhandenen Amazon-Aktivierungswoerter eines Geraets als
  Wortdatei fuer andere Geraete sichern.
- **Nur-IPv6-WLAN ([techo5#1063](https://github.com/HuskerMinion/techo5/issues/1063),
  danke @samphonic):** In einem WLAN ohne IPv4-Adresse bleibt ein Dot mit eigener
  IPv6-Adresse jetzt verbunden, statt das WLAN jede Minute neu zu starten. Die IPv6-Adresse
  bleibt von Start zu Start gleich und wird auf der Setup-Seite sowie im Einstellungsmenue
  angezeigt, sodass sich damit auch ein nur per IPv6 erreichbares Home Assistant einrichten
  laesst. Ein solches Netzwerk liefert noch keinen DNS-Server, Home Assistant muss daher ueber
  seine Adresse statt ueber seinen Namen erreicht werden; die Uhr wird gestellt, sobald die
  Verbindung zu Home Assistant steht. Der Dot 2 mit seinem 3.18-Kernel kann dies im Unterschied
  zu anderen Modellen noch nicht.
- **"Alexa (Amazon's engine)" am Groessenlimit behoben
  ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866), danke @mactron254):**
  Passten die regionalen Varianten von Alexa nicht alle in das Groessenlimit, schlug das
  Hochladen zuvor fehl. Jetzt werden die am wenigsten bevorzugten Varianten weggelassen, Alexa
  in der Sprache des Bildschirms sowie alle angekreuzten Woerter bleiben erhalten.
- **Einstellungsmenue: Nachtuhr-Ziffern wieder bedienbar
  ([techo5#1037](https://github.com/HuskerMinion/techo5/issues/1037), danke @Mentai87):** Der
  Eintrag fuer die Helligkeit der Nachtuhr-Ziffern oeffnete seine Auswahlliste nicht mehr beim
  Antippen; das ist jetzt behoben.
- **Weitere Modelle:** Dieses Firmware-Release bringt zudem Unterstuetzung fuer den Echo Pop
  1. Gen. sowie Verbesserungen fuer Echo Dot 4./5. Gen. und den Echo Show 8 2. Gen., die den
  Echo Dot 2. Gen. nicht betreffen.

### v1.0.107 (17.12.2026)
[Release dot-v1.0.107](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.107) und
[Daemon v1.6.80](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.80):

- **"Alexa (Amazon's engine)" aus einer Update-Datei:** Ein Dot, dessen Fire OS entfernt
  wurde, kann die Amazon-Engine aus Amazons vollstaendiger Update-Datei fuer dasselbe Modell
  uebernehmen, ausgewaehlt auf der Setup-Seite. Es wird dabei nichts mitgeliefert oder
  heruntergeladen.
- **Eigenes Aktivierungswort direkt ersetzen:** Schickt man ein erneut trainiertes Wort unter
  derselben Phrase, wird dessen Modell ersetzt, auch waehrend der Dot gerade darauf hoert –
  ueber die Setup-Seite oder per Skript ueber die Remote-API des Geraets.
- **Mehr Zeit zum Hereinlassen ([techo5#1059](https://github.com/HuskerMinion/techo5/issues/1059),
  danke @greenmoos3):** Nach "Ask to be let in" auf der Setup-Seite stehen jetzt drei statt
  einer Minute zur Verfuegung, um die Aktionstaste zu druecken oder in Home Assistant zu
  antworten.
- **Fehler bei "Alexa (Amazon's engine)" auf dem Echo 2. Gen. behoben
  ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866), danke @TimHorgan):** Die
  Engine wachte zuvor nur beim ersten "Alexa" nach dem Start auf, weil ihre aeltere Engine die
  Endposition eines Worts falsch meldete und der Filter gegen doppelte Meldungen dem vertraute.
  Jetzt wacht sie bei jedem "Alexa" zuverlaessig auf.
- **Nachtuhr-Helligkeit einstellbar ([techo5#1037](https://github.com/HuskerMinion/techo5/issues/1037),
  danke @gurrier):** Eine neue Einstellung von 1 bis 5 macht nur die Ziffern der Nachtuhr
  dunkler oder heller, ohne den Bildschirm drumherum zu veraendern (3 entspricht dem bisherigen
  Aussehen). Verfuegbar im Einstellungsmenue und in Home Assistant.
- **WLAN-Verbindung wird bei Routerausfall wiederhergestellt
  ([techo5#1040](https://github.com/HuskerMinion/techo5/issues/1040), danke @MallosWho):**
  Antwortet der Router voruebergehend nicht mehr, wird die WLAN-Verbindung neu aufgebaut; bringt
  das nichts, wird WLAN so neu gestartet wie beim Booten.
- **WLAN-Einrichtung per Bluetooth jetzt auch unter Windows und Android
  ([techo5-dot#122](https://github.com/HuskerMinion/techo5-dot/issues/122), danke @SkaFUU):**
  Ein Browser auf diesen Systemen kann sich fuer die Einrichtung koppeln und sie abschliessen.
  Die Kopplung ist nur waehrend des Einrichtungsfensters offen und wird danach entfernt.
- **Home-Assistant-Aktivierungswortpruefung korrigiert
  ([techo5#1043](https://github.com/HuskerMinion/techo5/issues/1043), danke @rabacen):** Das
  Geraet fragt Home Assistant nur noch nach automatischer Verstaerkung ohne Geraeuschunterdrueckung
  ab, da diese zuvor die Erkennungswerte echter Aktivierungsworte verschlechtert hat.
- Weitere kleinere Korrekturen aus der Release-Pruefung; zusaetzliche Neuerungen dieser
  Versionen betrafen vor allem Echo Dot 4./5. Gen., Echo Show und andere Geraete.

### v1.0.105 (15.12.2026)
[Release dot-v1.0.105](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.105) und
[Daemon v1.6.78](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.78):

- **Echo Wall Clock: Letzte Synchronisierung und Jetzt synchronisieren
  ([techo5-dot#117](https://github.com/HuskerMinion/techo5-dot/issues/117), danke
  @dzats2019):** Ein diagnostischer Zeitstempel zeigt an, wann die Uhr zuletzt die Zeit
  erhalten hat, dazu gibt es eine Taste, die das sofort erneut anstoesst. Die Uhr stellt sich
  weiterhin beim Verbinden, nach 5 und 30 Sekunden sowie alle 30 Minuten automatisch.
- **Sicherheitsalarm holt sich den Bildschirm zurueck:** Wechselt ein Alarm in Home Assistant
  auf "scharf werdend" oder "ausgeloest", nimmt das Entsperr-Tastenfeld dem Add-on (z. B.
  Browser, Spiele) jetzt den Bildschirm ab, statt verdeckt dahinter zu oeffnen. Auch eine
  aufgenommene Ansage holt den Bildschirm zurueck.
- **Antworten auf einem anderen Player:** Eine Antwort, die an einen Music-Assistant-Player
  geschickt wird, wird nicht mehr zusaetzlich auf dem Echo abgespielt, wenn sie laenger als
  15 Sekunden dauert. Lehnt ein Player die Antwort ab – auch verspaetet – spielt sie stattdessen
  auf dem Echo, statt verloren zu gehen (danke @appsmj).

### v1.0.104 (15.12.2026)
[Release dot-v1.0.104](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.104) und
[Daemon v1.6.77](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.77):

- **"Alexa, stop" ueber Amazons eigene Engine
  ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866), danke @xSzamanx):** Der
  Modus "Alexa (Amazon's engine)" beherrscht nun auch den Stopp-Befehl. Die Engine laedt das
  Aktivierungswort-Modell fuer die Sprache, die das eigene Fire OS des Geraets dafuer hat
  ([techo5#1009](https://github.com/HuskerMinion/techo5/issues/1009), danke @gungun974); beim
  Echo Dot 2. Gen. ist das ausschliesslich en-US.
- **Der Aktivierungs-Ton wartet auf Voice Support
  ([techo5#954](https://github.com/HuskerMinion/techo5/issues/954), danke @gurrier):** Prueft
  Home Assistants Voice Support eine Aktivierung, spielt der Ton erst, wenn sie akzeptiert
  wurde, oder nach einer Sekunde ohne Antwort. Wird die Aktivierung abgelehnt, ertoent gar kein
  Ton. Bei abgeschalteter Echo-Unterdrueckung beginnt der Ton bereits mit dem Start der
  Spracherkennung und kann dadurch das erste Wort abschneiden.
- **Telefonkonten hinter einem Session Border Controller einer PBX** (z. B. 3CX):
  `phone_account` akzeptiert jetzt zusaetzlich `auth_id`, `outbound_proxy` und `transport`
  ([techo5#1019](https://github.com/HuskerMinion/techo5/issues/1019), danke @DialupEcho).
- **Gegensprechanlage zwischen TECHO5-Geraeten
  ([techo5#948](https://github.com/HuskerMinion/techo5/issues/948), danke @gungun974):** Jedes
  Geraet meldet dem anderen, wann es ein Aktivierungswort gehoert hat, sodass der Befehl in dem
  Raum ankommt, in dem er tatsaechlich gesagt wurde.
- **"Setup-Seite nur ueber VPN"** heisst der Schalter jetzt, da er neben Tailscale auch NetBird
  abdeckt; Entitaets-ID und Einstellung bleiben unveraendert
  ([techo5#1018](https://github.com/HuskerMinion/techo5/issues/1018), danke @tioan).
- **Add-ons passen wieder auf den Echo Dot
  ([techo5#1020](https://github.com/HuskerMinion/techo5/issues/1020), danke @gitze):** Die
  Dots behalten dafuer 80 statt 160 MB frei.
- **update-boot.py:** `--dry-run` und `--forget-previous` werden auf dem Echo Dot 2. Gen. jetzt
  mit einer Fehlermeldung abgelehnt, statt stillschweigend ignoriert zu werden.

### v1.0.103 (14.12.2026)
[Release dot-v1.0.103](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.103) und
[Daemon v1.6.76](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.76):

- **Alarmanlagen-Panels im Dashboard ([techo5#999](https://github.com/HuskerMinion/techo5/issues/999),
  danke @karlbofinger):** Ein Tipp auf die Kachel einer Alarmanlage oeffnet eine Karte mit den
  Scharf-/Unscharf-Tasten, die das Panel bietet, sowie einem Zifferntastenfeld, falls ein Code
  verlangt wird. Der Code geht direkt an Home Assistant und wird nie gespeichert, protokolliert
  oder in einem Screenshot gezeigt. Nach 3 falschen Codes sperrt das Tastenfeld 30 Sekunden,
  danach steigend bis 5 Minuten; ein Neustart setzt das nicht zurueck. Fuer ein Geraet mit
  codepflichtigem Panel muss "Dem Geraet erlauben, Home-Assistant-Aktionen auszufuehren"
  aktiviert sein, ausser Home Assistant laeuft ueber HTTPS.
- **Add-ons koennen Lautstaerke und Stummschaltung setzen
  ([techo5#994](https://github.com/HuskerMinion/techo5/issues/994),
  [techo5#965](https://github.com/HuskerMinion/techo5/issues/965), danke @gitze):** Die neue
  Faehigkeit `volume.set` erlaubt Add-ons, die Lautstaerke zu aendern oder den Dot
  stummzuschalten. Der eingestellte Pegel wird gespeichert, sobald er sich stabilisiert hat.
- **Neuer Aktivierungswortmodus "Alexa (Amazon's engine)"
  ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866), danke @xSzamanx):** Die
  Erkennung nutzt Amazons eigene Engine, die beim Auswaehlen einmalig vom Fire OS des Geraets
  kopiert wird – Amazon-Code wird also nicht mit TECHO5 ausgeliefert – und laeuft dann
  isoliert, ohne Netzwerkzugriff, mit eigenem Benutzer und fest begrenzten Systemaufrufen. Sie
  ist vorerst eine zusaetzliche Option; Standard bleibt weiterhin das eigene "Alexa" von
  TECHO5. Dank an abort-retry-ignore fuer technolexa, dessen Helfer dafuer genutzt wird (MIT).
- **Niederlaendisch wieder vollstaendig uebersetzt
  ([techo5#997](https://github.com/HuskerMinion/techo5/issues/997), danke @christianschmidt).**
- **Setup-Seite nur ueber das Tailnet zuverlaessiger abgesichert:** Die Firewall-Regel bleibt
  auch dann einmalig bestehen, wenn die Firewall kurzzeitig nicht gelesen werden kann, und wird
  nicht mehr versehentlich entfernt, wenn ein anderes Programm zwischenzeitlich eine eigene
  Regel gesetzt hat.
- **Build-Probleme behoben:** dbus ist jetzt auf Version 1.16.6 festgelegt, passend zur aktuell
  von Alpine ausgelieferten Version, sodass ein frischer Build wieder gelingt.

### v1.0.102 (13.12.2026)
[Release dot-v1.0.102](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.102) und
[Daemon v1.6.75](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.75):

- **Add-on-Audio kennt den Lautsprecherbedarf des Geraets
  ([techo5#995](https://github.com/HuskerMinion/techo5/issues/995),
  [techo5#981](https://github.com/HuskerMinion/techo5/issues/981), danke @gitze):** Ein Add-on
  mit eigener Audioausgabe erfaehrt ueber `audio.state`, wenn das Geraet den Lautsprecher
  braucht, etwa bei einem Anruf, anderer Musik oder – sofern "Musik waehrend eines
  Sprachdurchgangs" auf Pause steht – bei einer Sprachanfrage oder einem Alarm. So kann das
  Add-on pausieren oder weiterspielen. Der Hinweistext zu `audio.play` erklaert dies nun in
  jeder Sprache.
- **Anmeldebanner mit mehr Angaben:** Beim Anmelden auf dem Geraet werden jetzt Kernel,
  CPU-Temperatur, stummgeschaltete Mikrofone und der Boot-Slot angezeigt.
- **WLAN-Verbindungen zuverlaessiger ([techo5#894](https://github.com/HuskerMinion/techo5/issues/894),
  danke @jukoe55):** Eine Verbindung, die erst im letzten Moment zustande kommt, wird
  beibehalten statt verworfen. Eine Verbindung, die zunaechst gelingt und dann abbricht, wird
  nicht mehr faelschlich als falsches Passwort gemeldet.
- **Setup-Seite ueber HTTPS:** Wird HTTPS fuer die Setup-Seite ausgeschaltet oder das
  Zertifikat entfernt, leitet der Browser zur gewoehnlichen Seite weiter statt eine fehlerhafte
  Verbindung anzuzeigen.
- **Add-on-Updates praeziser geprueft ([techo5#983](https://github.com/HuskerMinion/techo5/issues/983)):**
  Home Assistant stimmt neuen Leserechten eines Add-on-Updates nur zu, wenn sie bereits in der
  angezeigten Zusammenfassung standen.

### v1.0.101 (13.12.2026)
[Release dot-v1.0.101](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.101) und
[Daemon v1.6.74](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.74):

- **Lautstaerke bei Toenen, Alarmen und Klingeln begrenzt
  ([techo5#951](https://github.com/HuskerMinion/techo5/issues/951), danke
  @thegreentoolboxguy):** Beim Echo Dot 2. Gen. klang ein Antipp-Ton ab Stufe 28 scharf. System-
  toene, Audioclips, Alarme, Timer und Anrufklingeln steigen nun mit der Lautstaerke nur bis zum
  Pegel von Stufe 25 und bleiben dort stehen; auf den obersten Stufen sind sie dadurch rund 9 dB
  leiser als zuvor. Musik und Sprache sind davon nicht betroffen.
- **Anrufe am Echo Dot 2. Gen. verbessert
  ([techo5#948](https://github.com/HuskerMinion/techo5/issues/948), danke @gungun974):**
  Waehrend eines Anrufs wird wieder eine Stimme im Raum gehoert, und das Aktivierungswort der
  Gegenseite aus dem Lautsprecher startet keinen Sprachdurchgang mehr.
- **Wettersuche beschleunigt ([techo5#985](https://github.com/HuskerMinion/techo5/issues/985),
  danke @KrX3D):** Wetterquellen werden schneller gefunden, auch wenn Home Assistant seine
  vollstaendige Entitaetenliste nicht liefern kann.
- **Setup-Seite ueber HTTPS ([techo5#976](https://github.com/HuskerMinion/techo5/issues/976),
  danke @tioan):** Die Setup-Seite kann optional mit einem eigenen Zertifikat ueber HTTPS
  aufgerufen werden.
- **Alarmdauer einstellbar ([techo5#977](https://github.com/HuskerMinion/techo5/issues/977),
  danke @m-h-a):** Wie lange ein Alarm klingelt, ist jetzt einstellbar, standardmaessig 15
  Minuten.
- **Add-ons:** Neue Faehigkeit `audio.play` fuer eigene Audioausgabe eines Add-ons auf einem Dot
  ([techo5#963](https://github.com/HuskerMinion/techo5/issues/963), danke @gitze); Updates, die
  nur zusaetzliche Home-Assistant-Leserechte hinzufuegen, lassen sich direkt aus Home Assistant
  installieren ([techo5#983](https://github.com/HuskerMinion/techo5/issues/983), danke
  @nachtschatt3n); das Aktivierungswort-Modul eines Add-ons kann "<Wort>, stop" melden
  ([techo5#988](https://github.com/HuskerMinion/techo5/issues/988), danke @xSzamanx).
- **Ressourcen-Karte auf der Setup-Seite ([techo5#950](https://github.com/HuskerMinion/techo5/issues/950),
  danke @borky):** Der Status-Reiter der Setup-Seite zeigt jetzt eine Ressourcen-Karte.

### v1.0.100 (11.12.2026)
[Release dot-v1.0.100](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.100) und
[Daemon v1.6.73](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.73):

- **Aktivierungswoerter aus Add-ons ([techo5#866](https://github.com/HuskerMinion/techo5/issues/866)):**
  Ein Add-on kann eigene Aktivierungswoerter mitbringen (neue Faehigkeit `wake.detect`, beim
  Installieren fett angezeigt). Sie erscheinen als "<Wort> (<Add-on>)" in den
  Aktivierungswort-Listen in Home Assistant, auf dem Bildschirm und auf der Setup-Seite; wird
  eines gewaehlt, startet ein erkanntes Wort einen Sprachdurchgang genauso wie das eigene
  Aktivierungswort von TECHO5. Das Stopp-Wort bleibt weiterhin TECHO5s eigenes.
- **Eigene Zertifizierungsstelle ([techo5#918](https://github.com/HuskerMinion/techo5/issues/918),
  [techo5#949](https://github.com/HuskerMinion/techo5/issues/949), danke @zstinnett):** Unter
  "Netzwerk -> Eigene Zertifizierungsstelle" laesst sich auf der Setup-Seite eine eigene
  Zertifizierungsstelle eintragen. Das Geraet vertraut dann entsprechend signierten Servern fuer
  eigene HTTPS-Verbindungen, etwa zu Home Assistant, Music Assistant, Videostreams, dem
  Aktivierungswort-Trainer und Tailscale. Updates nutzen weiterhin ausschliesslich die
  oeffentlichen Zertifikate.
- **Add-ons erkennen, wenn eine Antwort zu hoeren ist
  ([techo5#962](https://github.com/HuskerMinion/techo5/issues/962), danke @Noursme):** Das
  Sprachereignis `replying` wird erneut mit `audio: true` gesendet, sobald der Ton der Antwort
  tatsaechlich beginnt. So kann ein Add-on die Wartezeit einer langsamen Sprachausgabe von der
  eigentlichen Antwort unterscheiden.
- **Installierte Add-ons als Zeilen:** Die Setup-Seite listet installierte Add-ons wie den Katalog
  als eingeklappte Zeilen mit einem farbigen Punkt und einem Wort zum Zustand (rot bei Problem,
  blau bei Update, gruen laufend, grau gestoppt); Probleme stehen zuerst.
- **Schnelle Antwort behaelt ihr erstes Wort
  ([techo5#960](https://github.com/HuskerMinion/techo5/issues/960), danke @gitze):** Stellt Home
  Assistant eine Rueckfrage, beginnt der folgende Sprachdurchgang schon, waehrend die Frage noch
  zu Ende klingt. Dadurch wird etwa ein sofortiges "ausschalten" nicht mehr als "Schalte" erkannt.
- **Gespeicherte WLAN-Netzwerke
  ([techo5#894](https://github.com/HuskerMinion/techo5/issues/894), danke @jukoe55):** Das Geraet
  behaelt das zuletzt gewaehlte Netzwerk, statt bei gleicher Priorität auf ein aelteres
  zurueckzufallen. Nach einem Update aus einer frueheren Version bleibt die alte Reihenfolge
  erhalten, bis das Netzwerk einmal erneut auf der Setup-Seite ausgewaehlt wird.
- **Zertifikatspruefung uebersprungen gilt jetzt fuer jeden Download ([techo5#953]
  (https://github.com/HuskerMinion/techo5/issues/953), danke @mzsven):** Der Schalter wirkt jetzt
  auch auf eigene Mediastreams des Geraets, sodass etwa ein selbstsigniertes
  Home-Assistant-Media-Proxy abspielt. Er gilt ab dem Start, noch bevor Einstellungen
  wiederhergestellt werden.
- **Kalender-Termine mit Dauer in Tagen
  ([techo5#952](https://github.com/HuskerMinion/techo5/issues/952), danke @Xeltic69):** Solche
  Termine enden weiterhin zur richtigen Uhrzeit, auch wenn in diesem Zeitraum die Uhren
  umgestellt werden.
- Weitere Aenderungen in diesem Release betreffen vor allem andere Geraete (Echo Show, Spot,
  Lenovo ThinkSmart View) und sind fuer den Echo Dot 2. Gen. nicht relevant.

### v1.0.99 (10.12.2026)
[Release dot-v1.0.99](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.99) und
[Daemon v1.6.72](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.72):

- **Anrufe: die eigene Stimme kommt durch, waehrend die Gegenseite spricht
  ([techo5#484](https://github.com/HuskerMinion/techo5/issues/484), danke @rabacen;
  [techo5#948](https://github.com/HuskerMinion/techo5/issues/948), danke @gungun974):** Waehrend
  eines Anrufs oder Drop-In unterscheidet das Geraet jetzt eine im Raum sprechende Person vom Ton
  der Gegenseite, selbst wenn dort etwa ein Fernseher laeuft. Ist "Aktivierungswort waehrend
  Anrufen" eingeschaltet, funktionieren das Aktivierungswort und das Auflegen-Wort auch dann,
  wenn die Gegenseite gerade spricht; der Ton der Gegenseite kann weiterhin weder den Anruf
  beenden noch das Geraet aufwecken. Ein stummgeschaltetes Mikrofon zaehlt dabei nie als Stimme.
- **Installierte Add-ons als Zeilen:** Die Setup-Seite zeigt installierte Add-ons als eingeklappte
  Zeilen mit einem farbigen Punkt zum Zustand; Probleme stehen zuerst.
- **Zertifikatspruefung uebersprungen gilt jetzt fuer jeden Download, Mediastreams
  eingeschlossen ([techo5#953](https://github.com/HuskerMinion/techo5/issues/953), danke
  @mzsven):** Dadurch spielt etwa ein selbstsigniertes Home-Assistant-Media-Proxy ab; die
  Einstellung gilt bereits ab dem Start des Geraets.
- **Kalender:** Termine mit einer in Tagen angegebenen Dauer enden weiterhin zur richtigen
  Uhrzeit, auch wenn in diesem Zeitraum die Uhren umgestellt werden
  ([techo5#952](https://github.com/HuskerMinion/techo5/issues/952), danke @Xeltic69).

### v1.0.98 (09.12.2026)
[Release dot-v1.0.98](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.98) und
[Daemon v1.6.71](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.71):

- **Diashow: Fotoquelle an einem Ort einstellen:** Die Setup-Seite bekommt unter "Bildschirm" den
  Bereich "Fotoquelle": Ordner durchsuchen, einen oder mehrere Ordner bzw. Alben fuer dieselbe
  Diashow nutzen, Ordner ausschliessen (einer pro Zeile, `*` funktioniert innerhalb eines
  Ordnernamens) und die Trefferzahl des letzten Scans sehen. Dieselben Einstellungen gibt es als
  Home-Assistant-Entitaeten (`text.*_slideshow_source`, `text.*_slideshow_sources`,
  `text.*_slideshow_exclude`); eine Aenderung scannt sofort neu. NAS-eigene Ordner (`@eaDir`,
  `#recycle`, `.@__thumb`, Snapshots, Papierkorb) werden automatisch uebersprungen
  ([techo5#940](https://github.com/HuskerMinion/techo5/issues/940), danke @rubenzori86).
- **Diashow: Foto oder Ordner ausblenden:** Langes Druecken auf ein Diashow-Foto zeigt "Dieses
  Foto ausblenden" bzw. "Diesen Ordner ausblenden"; das Zuruecknehmen erfolgt auf der Setup-Seite.
- **Diashow: "An diesem Tag":** Bei aktivierten Erinnerungen zeigt die Diashow etwa einmal pro
  Stunde Fotos, die am heutigen Datum in frueheren Jahren aufgenommen wurden – zuerst als Collage,
  dann einzeln mit Hinweisen wie "vor 8 Jahren". Die Uebergaenge zwischen Fotos sind zudem
  weicher.
- **Timer des Geraets in der Home-Assistant-Timerliste:** Am Geraet gesetzte Timer erscheinen in
  der Timerliste von Home Assistant; Pausieren, Fortsetzen, Zeit hinzufuegen oder Abbrechen dort
  wirkt sich auch am Geraet aus
  ([techo5#755](https://github.com/HuskerMinion/techo5/issues/755), danke @tioan). Ein neues
  Blueprint setzt und steuert die Timer des Geraets per Sprache
  ([techo5#880](https://github.com/HuskerMinion/techo5/issues/880), danke @gurrier).
- **Werks-Aktivierungswoerter: entfernen, zuruecksetzen, ersetzen:** "Cache leeren" loescht die
  mitgelieferten Aktivierungswoerter nicht mehr. Auf der Setup-Seite laesst sich eines entfernen
  (bleibt nach einem Neustart entfernt), alle zuruecksetzen oder eines durch ein eigenes Modell
  mit gleichem Namen ersetzen – die ID fuer die Aktivierungswort-Pruefung in Home Assistant bleibt
  dabei erhalten.
- **Spotify verweigert die Wiedergabe:** Verweigert Spotify bei Spotify Connect den Schluessel
  fuer einen Titel, meldet das Geraet dies mit einem leisen Hinweis auf dem Bildschirm; die
  Setup-Seite zeigt bei "Play to this device" eine Warnung mit Verweis auf die
  Workaround-Beschreibung in setup.md.
- **Home Assistants Aktivierungswort-Pruefung hoert das ganze Wort:** Das an Home Assistant
  gesendete Audio laeuft nun 300 ms ueber die Erkennung hinaus, bis das Wort zu Ende ist – zu kurz
  abgeschnitten wurde es zuvor oft abgelehnt.
- **Spotify Connect: ein in einer Playlist gewaehlter Titel spielt,** nicht der erste Titel der
  Playlist ([techo5#945](https://github.com/HuskerMinion/techo5/issues/945), danke @heidrich76).
- **Sendspin ueber VPN:** Der Player wird verfuegbar, sobald seine Uhr einen ersten Zeitwert hat,
  sodass ein Music-Assistant-Server ueber eine langsame Verbindung wiedergibt
  ([techo5#943](https://github.com/HuskerMinion/techo5/issues/943), danke @rajil).
- **"Naechstgelegenes Geraet":** Ein leises Aktivierungswort, das auf die Zustimmung von Home
  Assistant wartet, lenkt ein Geraet nicht mehr von einem Geraet ab, das es besser gehoert hat –
  so antworten nicht mehr zwei Geraete gleichzeitig
  ([techo5#944](https://github.com/HuskerMinion/techo5/issues/944), danke @rabacen).
- **Schnellere Lautsprecherverarbeitung**
  ([techo5#856](https://github.com/HuskerMinion/techo5/issues/856), danke @b0bs0n).
- Zusaetzlich betreffen einige Aenderungen vor allem andere Geraete: eigene Lautsprecher- und
  Verstaerkereinstellungen fuer den Echo Dot 4. Gen., ein Watchdog-Neustart fuer Show 5/8, eine
  Kalenderkorrektur fuer Skylight Calendar 15 und Fixes bei Kalenderwiederholungen
  ([techo5#947](https://github.com/HuskerMinion/techo5/issues/947),
  [techo5#942](https://github.com/HuskerMinion/techo5/issues/942), danke @Xeltic69).

### v1.0.97 (09.12.2026)
[Release dot-v1.0.97](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.97) und
[Daemon v1.6.70](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.70):

- **Raumton für Add-ons bleibt aus Gesprächen heraus:** Ein Add-on, das den Raum hören darf
  (`mic.listen`, siehe v1.0.96), bekommt bei einem Anruf, Drop In oder einer Gegensprechverbindung
  nichts mehr – und noch eine Sekunde danach ebenfalls nicht. Der Daemon v1.6.70 nimmt dabei
  auch das erste Klingeln eines Anrufs und den Beginn eines Gesprächs über eine Kamera mit auf.
- Nur für die Show-Displays: Schnelles Vor- und Zurückschalten der Radiosender (drei schnelle
  Taps) lässt nicht mehr den zuletzt gewählten Sender als einfaches Medium weiterlaufen
  (Daemon v1.6.70, danke @rajil).

### v1.0.96 (09.12.2026)
[Release dot-v1.0.96](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.96) und
[Daemon v1.6.69](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.69):

- **Raumton für Add-ons (`mic.listen`):** Ein Add-on, dem du es erlaubst, kann über den
  Mikrofonstream des Wake Words den Raum hören, zum Beispiel für Geräuschalarme. Bei
  stummgeschalteten Mikrofonen kommt nichts an. Der Home-Assistant-Sensor „Add-on listening“
  zeigt an, wenn eines zuhört. Beim Installieren eines solchen Add-ons wird die Berechtigung
  ausdrücklich abgefragt.
- **Ton-Filter für Add-ons (`sound.tone`):** Add-ons können den Klang mit bis zu fünf Filtern
  formen, ohne eine Frequenz insgesamt um mehr als 6 dB anzuheben. Das erste ist das
  **EQ-Add-on** im Katalog: drei Mittenbänder (500 Hz, 1,2 kHz, 3 kHz) als Zahlenregler in
  Home Assistant, nach einer Idee von gitze
  ([techo5#927](https://github.com/HuskerMinion/techo5/issues/927)).
- **Ogg-Radiostreams ([techo5#928](https://github.com/HuskerMinion/techo5/issues/928)):**
  Ogg-Vorbis- und Ogg-Opus-Streams und -Dateien spielen jetzt, auch von Sendern, die pro Lied
  einen neuen Stream aneinanderhängen.
- **Nächstes Gerät antwortet
  ([techo5-dot#102](https://github.com/HuskerMinion/techo5-dot/issues/102)):** Ein Wake Word,
  das noch einmal gesagt wird, während ein anderes Gerät gerade antwortet, wird fair gewertet.
  So antwortet das Gerät, das es am besten gehört hat.
- **„Stop“ über dem eigenen Klingelton
  ([techo5#852](https://github.com/HuskerMinion/techo5/issues/852)):** Solange das Gerät selbst
  klingelt, genügt ein leiseres „Stop“, um es zu beruhigen.
- **Echo Dot 2. Gen., Start
  ([techo5-dot#101](https://github.com/HuskerMinion/techo5-dot/issues/101)):** Das Boot-Image
  fordert Fastboot nur noch bei dem kaeru-Build an, von dem bekannt ist, dass er es behält.
  Andere kaeru-Builds bleiben nach einem Neustart dadurch nicht mehr im Fastboot hängen.
- **Radioname:** Eine einfache Medien-URL, eine Durchsage oder empfangenes Audio zeigt nicht
  mehr den zuletzt gespielten Sender an.
- **Installer unter Windows:** In Git Bash sagt die Frage nach dem WLAN-Passwort jetzt, dass man
  stattdessen die Eingabeaufforderung oder PowerShell (oder winpty) nutzen soll, statt
  stumm zu warten.
- Der Daemon v1.6.69 bringt außerdem vor allem Neues für die Show-Displays (zum Beispiel
  Add-on-Startbildschirme, Wischen zwischen Kameras, ein WLAN-Treiber-Fix für Show 5 und
  Show 8); Einzelheiten stehen in den Release-Notizen.

### v1.0.95 (08.12.2026)
[Release dot-v1.0.95](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.95) und
[Daemon v1.6.68](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.68):

- **Zweite Wake-Word-Pruefung durch Home Assistant
  ([techo5#795](https://github.com/HuskerMinion/techo5/issues/795)):** Mit der Vorschau
  „Next-generation voice“ in Home Assistant 2026.12 und der Voice-Support-App schickt der Dot
  die zwei Sekunden vor einem erkannten Wake mit, sodass Home Assistant das Wort ein zweites
  Mal prueft. Ein falsch erkannter Wake endet dann still; hoeren mehrere Satelliten dasselbe
  Wake Word, antwortet der Dot, der es am klarsten gehoert hat. Einzustellen gibt es am Dot
  nichts – Home Assistant fragt nur ab, wenn alle Wake Words des Dots von der App geprueft
  werden koennen (derzeit „Okay Nabu“, „Hey Jarvis“, „Hey Mycroft“); sonst aendert sich nichts.
  Telefonate, Stummschaltung und Aufnahmen bleiben von der Pruefung ausgenommen
  (danke @nachtschatt3n und @Skwerl23).

### v1.0.94 (08.12.2026)
[Release dot-v1.0.94](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.94) und
[Daemon v1.6.67](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.67):

- **AirPlay ohne Ruckler am Echo Dot 2. Gen.
  ([dot#96](https://github.com/HuskerMinion/techo5-dot/issues/96)):** AirPlay haelt jetzt
  600 ms Vorlauf statt 300 ms vor, was einen Ruckler alle paar Sekunden beendet hat (79 Luecken
  in fuenf Minuten vorher, danach keine); die Wiedergabe bleibt dabei synchron zum Telefon
  (danke @thach1093-ai).
- **AirPlay-Fortsetzung:** Wird ein auf dem Telefon pausierter Titel fortgesetzt, spielt der Dot
  nicht mehr kurz den Moment vor der Pause an.
- **Woechentlicher Flash-Trim:** Einmal pro Woche wird nachts, waehrend der Dot nicht genutzt
  wird, der freie Speicherplatz von /data getrimmt; der Sensor fuer geschriebene Flash-Daten
  zaehlt diesen Trim nicht mit.
- **Music Assistant ([techo5#762](https://github.com/HuskerMinion/techo5/issues/762)):** Ein
  Sender aus Music Assistant wird jetzt als „Radio“ gemeldet (danke @udomichel).

### v1.0.93 (07.12.2026)
[Release dot-v1.0.93](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.93) und
[Daemon v1.6.66](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.66):

- **„Stop“ leiser sprechen
  ([techo5#901](https://github.com/HuskerMinion/techo5/issues/901)):** Der Echo-Canceller lernt
  jetzt auch während einer laufenden Antwort weiter. Beim Echo Dot 2. Gen. wird zusätzlich das
  Echosignal aus dem gebildet, was der Lautsprecher tatsächlich ausgespielt hat, statt aus dem
  Loopback-Signal, das den Raumklang enthielt. „Stop“ stoppt eine laute Antwort nun mit
  normaler Stimmstärke; ein Befehl, der knapp nicht erkannt wurde, dämpft die Wiedergabe kurz,
  damit der nächste Versuch Gehör findet (danke @Skwerl23).
- **Kürzeres Rauschen nach Tönen am Echo Dot 2. Gen.
  ([dot#93](https://github.com/HuskerMinion/techo5-dot/issues/93)):** Der Verstärker geht
  3 Sekunden nach dem letzten Ton in den Ruhezustand statt nach 10, sodass das Nachzieh-Rauschen
  spürbar kürzer ist (danke @thegreentoolboxguy).
- **AirPlay stabiler
  ([dot#96](https://github.com/HuskerMinion/techo5-dot/issues/96)):** Der WLAN-Wächter baut
  die Verbindung nicht neu auf, solange ein Telefon oder Rechner per AirPlay auf den Dot
  streamt – was bisher bei jedem Home-Assistant-Verbindungsabfall Lieder unterbrach. AirPlay-
  Warnungen und Lücken sind jetzt im Diagnose-Download enthalten (danke @thach1093-ai).
- **Confirm Wake auf langsameren Servern
  ([techo5#795](https://github.com/HuskerMinion/techo5/issues/795)):** Home Assistant bekommt
  3 Sekunden ab dem Moment, in dem sein Wake-Word-Engine zu hören beginnt (vorher 1,5 s, was
  auf Servern langsamer als ein Pi 5 die meisten echten Wakes ablehnte). Ein vom Verifier
  abgelehntes Wake endet jetzt still; die Mikrofone puffern 10 Sekunden, sodass eine späte
  Bestätigung den Anfang der Aussage noch enthält (danke @kikostefanov-lab, @nachtschatt3n
  und @Skwerl23).
- **Nächstes Gerät: kein doppelter Aufruf bei Trial-Wake-Word:** Geräte vergleichen Wake Words
  ohne angehängte Trial-Kennung, sodass nur ein Dot antwortet, wenn auf einem Gerät gerade
  eine neue Wortversion erprobt wird.
- **Fehlerbehebungen:** Der Diagnose-Download enthält jetzt den letzten Kernel-Absturz;
  Fragen nach der Raumtemperatur werden nicht mehr als Wetterfrage gezählt. Echo Dot 4. Gen.:
  korrigierte Mikrofongeometrie, Speaker-ID wie Fire OS und halbierte Beamforming-Zeit –
  betrifft den Dot 2 nicht.

### v1.0.92 (06.12.2026)
[Release dot-v1.0.92](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.92) und
[Daemon v1.6.65](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.65):

- **Wecker per HA-Aktion ändern
  ([techo5#881](https://github.com/HuskerMinion/techo5/issues/881)):** Die neue Aktion
  `alarm_update_id` in Home Assistant ändert die Uhrzeit eines bestehenden Weckers oder
  schaltet ihn ein und aus, ohne die übrigen Felder anzutasten (danke @udomichel).
- **Gemini-Live-Folgefragen
  ([techo5#889](https://github.com/HuskerMinion/techo5/issues/889)):** Eine Folgefrage bleibt
  nicht mehr im Denkzustand hängen (danke @bostoneboy).
- **SSH-Anmeldebanner:** Nach dem Login über SSH zeigt der Dot seinen Namen, Modell, Version,
  Adresse, Speicher und Laufzeit.
- **Installer – Echo 2. Gen. unter Fire OS 5
  ([techo5-dot#92](https://github.com/HuskerMinion/techo5-dot/issues/92)):** Steckt ein Echo
  2. Gen. noch unter Fire OS 5 statt Fire OS 6, benennt der Installer das jetzt ausdrücklich
  und erklärt, was zu tun ist.
- **Weitere Neuerungen im Daemon v1.6.65:** Schnellerer Start ohne Home-Assistant-Zugang (nach
  15 statt 60 Sekunden, [techo5#896](https://github.com/HuskerMinion/techo5/issues/896)), neue
  Add-on-Fähigkeiten (Geräteereignisse, Vollbild-Seiten, gestaltete Turn-Looks, Namensleisten-Chips)
  sowie Dashboard-Graphen und Kalender-Auswahl auf der Einrichtungsseite – das meiste davon
  betrifft den Dot 2 noch nicht (kein Bildschirm, Add-ons im Dot-Katalog noch ausstehend).
- **Echo Dot 5. Gen. (cannoli):** Lautsprecher-Abstimmung wie Original-Firmware, geringere
  Latenz, Mainline-Kernel-Hardwarepfade – betrifft den Dot 2 nicht. Echo Dot 4. Gen.
  (brownie): optionaler TECHO5-only-Modus.

### v1.0.91 (04.12.2026)
[Release dot-v1.0.91](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.91) und
[Daemon v1.6.64](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.64):

- **Klarere Sprachantworten
  ([techo5#858](https://github.com/HuskerMinion/techo5/issues/858)):** Antworten werden jetzt
  mit der nativen Rate des Lautsprechers (48 kHz) abgespielt – so wie Ankündigungen –, statt
  mit den 16 kHz, die Home Assistant für einen Sprachsatelliten erzeugt. **Reply-Delivery**
  behält seine drei Auswahlmöglichkeiten. Kann der Dot die HA-Adresse für eine Antwort nicht
  erreichen, holt er sie bis zum nächsten Neustart über die Sprachverbindung. Ein Dot, der sich
  aus diesem Grund bereits selbst auf „Streamed" umgestellt hatte, bleibt beim ersten Neustart
  nach dem Update für eine Antwort stumm, während er zurückschaltet.
- **„Stopp" stoppt Music Assistant
  ([techo5#868](https://github.com/HuskerMinion/techo5/issues/868)):** Ein Sprachbefehl „Stopp"
  oder ein Druck auf den Action-Button beendet jetzt auch die Wiedergabe von Music Assistant
  (danke @dmit2k).
- **Home-Assistant-Logs
  ([techo5#871](https://github.com/HuskerMinion/techo5/issues/871)):** Wenn Home Assistant die
  Logs des Dots abonniert, werden gepufferte Zeilen jetzt mit einer einzigen Zusammenfassungszeile
  übergeben, statt mit rund 256 einzelnen „1 log lines dropped"-Warnungen (danke @hoschy1987).
- **Wake Words:** Ein microWakeWord-Modell, das den Front-End-Namen enthält, für den es
  trainiert wurde, läuft auf genau diesem Front-End.
- **Echo Dot 4. Gen. (brownie):** Erster Port, läuft auf einer Einheit.
  `tools/install-brownie.py` bringt den Dot 4 in einem Durchlauf von Fire OS zu TECHO5; Fire
  OS bleibt in Slot A als Rückweg erhalten. Wake Word, Assist, Lautsprecher, vier Mikrofone,
  Lichtring, Tasten und WLAN funktionieren; Bluetooth, signierte Updates aus HA und einige
  weitere Punkte fehlen noch. Betrifft den Dot 2 nicht.

### v1.0.90 (04.12.2026)
[Release dot-v1.0.90](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.90) und
[Daemon v1.6.63](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.63):

- **Lichtring-Looks aus Add-ons (turn1):** Ein Add-on kann jetzt einen eigenen Lichtring-Look
  für Sprach-Turns hinzufügen. Er erscheint in Home Assistant neben **Wake-Word-Effekt**,
  **Denkeffekt** und **Antworteffekt** unter dem Namen des Add-ons. Wird er als
  Wake-Word-Effekt gewählt (die anderen beiden auf „Standard“), spielt er für den gesamten
  Turn. Das Add-on sieht dabei nicht, was gesagt wird; eigene Signale des Dots (Stummschalten,
  Wecker, Fehler, Lautstärke) überlagern ihn weiterhin. Läuft das Add-on nicht, zeigt der Ring
  den eingebauten Pulse-Effekt, die Auswahl bleibt gespeichert. Das Beispiel-Add-on
  [Pulse](https://github.com/HuskerMinion/techo5-turn-pulse) im Katalog zeigt die
  Implementierung.
- **Remote-API – leere Entitätsliste behoben
  ([techo5#851](https://github.com/HuskerMinion/techo5/issues/851)):** `GET /api/v1/entities`
  lieferte eine leere Liste, wenn ein Sensor oder eine Zahl keinen gültigen Messwert hatte;
  solche Zustände sind jetzt `null` (danke @Tonkolab).
- **Netzwerkbibliotheken für Add-ons und Turn-Screen-Looks (Daemon v1.6.63):** Der Daemon
  bringt gemeinsam genutzte Netzwerkordner (SMB 2/3) für Add-ons sowie Turn-Screen-Looks aus
  Add-ons – beides betrifft den Dot 2 noch nicht direkt (kein Bildschirm, Add-ons im
  Dot-Katalog noch ausstehend).

### v1.0.89 (03.12.2026)
[Release dot-v1.0.89](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.89) und
[Daemon v1.6.62](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.62):
- **Klingelnden Alarm oder Timer per Stimme stoppen
  ([techo5#852](https://github.com/HuskerMinion/techo5/issues/852)):** Ein „Stopp“ über einem
  klingelnden Alarm oder Timer unterbricht den Ton sofort, damit das nächste Wort gehört wird;
  auch ein leiseres „Stopp“ zählt, solange der Dot selbst klingelt (danke @rabacen).
- **`media_stop` aus Home Assistant
  ([techo5#847](https://github.com/HuskerMinion/techo5/issues/847)):** Beendet einen lokalen
  Stream oder Radiosender und leert die Uhr; Music-Assistant-Titel pausieren weiterhin statt
  zu stoppen (danke @Open-Supporter).
- **SIP ohne Verschlüsselung
  ([techo5#849](https://github.com/HuskerMinion/techo5/issues/849)):** Anrufe von einem
  SIP-Server ohne Verschlüsselung (z. B. einer FRITZ!Box oder einem Home-Assistant-VoIP-Stack)
  klingeln jetzt; die Firewall lässt diesen Server während der Anmeldung auf den Leitungs-Port
  durch (danke @ngoc-minh-do).
- **Userdata-Prüfung beim Start:** Die Boot-Prüfung überspringt eine bereits gemountete
  Partition. Betrifft den Echo Dot 3. Gen.; am Dot 2 keine Auswirkung.

### v1.0.88 (03.12.2026)
[Release dot-v1.0.88](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.88) und
[Daemon v1.6.61](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.61):
- **Add-on-Scratchordner im RAM (`tmp_mb` / `tmp1`):** Nicht privilegierte Add-ons können einen
  größenbegrenzten `tmpfs`-Ordner unter `/run/techo5-addons/<id>/tmp` anfordern
  (`TECHO5_ADDON_TMP`, `nosuid,nodev,noexec`), der temporäre Dateien vom Flash fernhält und
  beim Beenden des Add-ons automatisch ausgehängt wird. Für den Dot 2 relevant, sobald
  Add-ons im Katalog erscheinen.
- **Bluetooth-Pairing-Stabilität:** Das Audio-Pairing für Android-Telefone mit zwei UUIDs
  (Audio + HID) bleibt erhalten; Nicht-Audio-HID-Profile bleiben auf Geräten ohne Bildschirm
  deaktiviert.
- **Weitere Neuerungen im Daemon v1.6.61:** Bluetooth-Gamepads und -Tastaturen (Echo Show),
  Multi-Touch in `panel.touch`, Video-Fortsetzen per `start_ms`, arabisches RTL-Rendering,
  katalanische Wortuhr – betreffen den Dot 2 nicht.

### v1.0.87 (02.12.2026)
[Release dot-v1.0.87](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.87) und
[Daemon v1.6.60](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.60):
- **Partition-Sicherung per SSH (`tools/backup-dot.py`):** Das neue Skript sichert verifizierte
  Partitions-Backups (`preloader`, `lk`, `tee`, `boot`, `recovery`/`swdl`, `persist`) über SSH vom
  laufenden Dot 2 (auch Echo 2, Dot 3, Echo Input) auf den Rechner
  ([techo5-dot#81](https://github.com/HuskerMinion/techo5-dot/issues/81)).
- **Dateisystem-Prüfung beim Start und neuer Sensor:** `boot.sh` prüft `/data` jetzt vor dem
  Mounten mit `e2fsck`. In Home Assistant erscheinen ein Diagnosesensor **filesystem_errors** und
  eine Schaltfläche **Check filesystem and reboot**; auf der Einrichtungsseite kommt eine
  **Storage**-Karte dazu.
- **Quiet-Hours: LED-Ring-Animationen dimmen:** Während der ruhigen Stunden werden jetzt auch
  Bewegungsanimationen des LED-Rings gedimmt, nicht nur Dauerlichter
  ([techo5-dot#83](https://github.com/HuskerMinion/techo5-dot/issues/83)).
- **Ansagen mit Text:** `announce_house`-Aufrufe mit Reintext sprechen den Text jetzt über die
  TTS-Pipeline, statt nur den Ankündigungs-Ton zu spielen.
- **Weitere Fixes (Daemon v1.6.60):** `AnnounceFinished` wartet auf das Ende des abgespielten
  Tons, bevor der nächste `tts.speak`-Aufruf ausgelöst wird
  ([techo5#830](https://github.com/HuskerMinion/techo5/issues/830)); die Nächstes-Gerät-Auswahl
  berücksichtigt Peer-Wecksignale, die Home Assistant bereits bestätigt hat
  ([techo5#832](https://github.com/HuskerMinion/techo5/issues/832)); External-ASP-Mikrofon-Capture
  versucht nach Fallback auf rohe Mikrofone mit exponentiellem Backoff erneut, statt bis zum
  Neustart ungetuned zu bleiben
  ([techo5#841](https://github.com/HuskerMinion/techo5/issues/841)); Bluetooth-Pairing hält den
  BLE-Proxy-Scan für 30 Sekunden, damit klassische Bluetooth-Suche und Verbindungsaufbau nicht
  ausgehungert werden
  ([techo5#836](https://github.com/HuskerMinion/techo5/issues/836)).
- **Dot 5 (`cannoli`):** OTA-Updates über Home Assistant, Lautsprecher-Mixer-Steuerung und
  Installer-Verbesserungen – betrifft den Dot 2 nicht direkt.

### v1.0.86 (02.12.2026)
[Release dot-v1.0.86](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.86) und
[Daemon v1.6.59](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.59):
- **Dot 2 unverändert:** Dieses Release bringt ausschließlich Neuerungen für den Echo Dot 5. Gen.
  (`cannoli`): eingebauter Lautsprecher (TAS2764-Verstärker), `techo5-only`-Boot, Dual-Slot-OTA
  und aktualisierter `firebreak`-Installer-Ablauf. Für den **Dot 2 sind keine Änderungen
  enthalten**.

### v1.0.85 (01.12.2026)

[Release dot-v1.0.85](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.85) und
[Daemon v1.6.58](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.58):

- **Lautstärke-Regler in Home Assistant:** ein Hauptregler **Volume** (`0`–`30`) auf der Steuerungskarte
  des Geräts.
- **DLNA-Quelle benennen:** Ein DLNA-Sender kann sich mit `techo5:source` selbst benennen. Der Name
  erscheint im Sensor `now_playing_source` in Home Assistant.
- **Sprache und Brücken:** LLM-Werkzeugaufrufe und Assistenten-Nachrichten behalten `extra_content` über
  mehrere Runden (#828). Brücken zu anderen Satelliten-Systemen (`calls=0`, z. B. `t5ks-bridge`) nehmen an
  „Nächstes Gerät" teil, tauchen aber nicht bei Anrufen, Ansagen oder Freigaben auf.
- **Wake Word „Terminator":** Das mitgelieferte Wort wird bei Neuinstallationen nicht mehr ausgeliefert.
  Wer es schon nutzt, behält es; über `custom_wake_words` in Home Assistant lässt es sich weiter
  bereitstellen.
- **Add-ons:** Die Update-Karte in Home Assistant sagt jetzt im Titel, wenn ein Update über die
  Einrichtungsseite installiert werden muss, hier nicht installiert werden kann oder zurückgerollt wurde.
  Die Entitäten eines Add-ons werden nach einem Update sofort neu an Home Assistant gemeldet.
- **Fehlerbehebungen und Härtung:** `/etc/mdev.conf` behält `/dev/null`, `/dev/urandom`, `/dev/ptmx` und
  gemeinsame Gerätedateien auf `0666`, auch wenn `mdev -s` läuft (techo5-dot#74). Der Slot-Speicher
  (`/store/techo5`), `/` und die Installer-Dateien gehören über Starts und Updates hinweg root, damit
  Dienste und Add-ons ohne Root-Rechte dort nichts lesen oder schreiben können (techo5-dot#75).
  Außerdem aktualisierte Alpine-v3.24-Paketstände.

### v1.0.84 (30.11.2026)

[Release dot-v1.0.84](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.84) und
[Daemon v1.6.57](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.57):

- **Hotel- und Gäste-WLAN mit Anmeldeseite:** Verlangt das Netz eine Anmeldung auf einer Webseite, sagt
  der Dot das. Hält man die Aktionstaste, öffnet er ein kurzlebiges eigenes WLAN und liest dessen Namen
  und ein neues Passwort **nur über den eigenen Lautsprecher** vor. Mit dem Handy verbinden und auf der
  Seite anmelden, die sich öffnet. Es kommt genau ein Handy durch, nur zur Anmeldeseite und ins Internet.
  Das WLAN endet, sobald der Dot online ist, spätestens nach 10 Minuten. Beim Echo Dot 2. Gen. braucht
  das den Kernel dieses Releases, der mit dem Update kommt.
- **Echo (2. Gen.), Klang:** Der Lautsprecher spielt seine Abstimmung wie die Original-Firmware, mit
  Mehrband-Kompressor und Limitern (#803, #804).
- **Fehl-Aufwachen beim Echo Dot 2. Gen. und Echo 2. Gen.:** Hinkt die Aufwach-Schleife hinterher, was
  openWakeWord-Wörter wie `computer` auslösen können, werden Erkennungen 1,5 s zurückgehalten. Ein Wort
  zählt nur noch in Audio ohne Lücke (techo5-dot#72).
- **Mikrofon-Pegelung für Home Assistant 2026.6 und neuer:** Ein Satz geht sowohl unbearbeitet als auch
  gepegelt an Home Assistant. Das hilft der Spracherkennung, wenn man quer durch den Raum spricht (#817).
- **Medien:** Überspringen aus Home Assistant (#812). Der Music-Assistant-Player wird wieder gefunden,
  wenn das Gerät in Home Assistant umbenannt wurde (#672; #827 wird in den Release-Notizen genannt).
- **Add-ons:** Add-ons können der Stimme folgen, die gesprochenen Wörter erhalten und Home-Assistant-
  Entitäten lesen und schalten, jeweils mit eigener Zustimmung. Siehe `docs/addon-api.md` im Projekt.
- **Fehlerbehebungen:**
  - Nach dem Wechsel in ein anderes Netz gibt der Dot die alte Adresse zurück, bevor er eine neue
    anfordert. Ein Router, der die alte Adresse verweigerte, lässt ihn nicht mehr eine Stunde ohne
    Adresse.
  - Dots, Echo 2. Gen. und Echo Input starten weiter TECHO5, wenn ein Reset den Start abgebrochen hat,
    statt auf die Alexa-Einrichtung von Fire OS zurückzufallen (techo5-dot#57, #37, #69).
  - Der Echo Dot 5. Gen. startet standardmäßig TECHO5, Fire OS mit gehaltener Lauter-Taste
    (techo5-dot#61).
  - Eine gehaltene Lautstärketaste bleibt am Ende des Bereichs still, statt zu klingeln.

### v1.0.83 (29.11.2026)

[Release dot-v1.0.83](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.83):

- **Hauswort übergeben:** Ein neuer Dot bekommt das Hauswort von einem Gerät, das schon im Haus ist.
  Am neuen Dot auf der Einrichtungsseite **Join a house** wählen, am Hausgerät **Add to this house**,
  dann am Dot die Aktionstaste drücken, solange der Ring pulsiert. Der Dot lauscht nur 3 Minuten.
  Vorher prüfen, ob der Code auf beiden Seiten übereinstimmt (#786).
- **Hauswort-Sensor:** zeigt in Home Assistant nur **Set** oder **Not set** (#785).
- **Echo 2. Gen.:** *Microphone mixing → Beamformer* nutzt den Beamformer des Geräts, die Lautstärke
  folgt den Kurven von Fire OS. Die oberen Stufen sind lauter: gespeicherte Lautstärke, Nacht- und
  Weckerlautstärke ggf. neu prüfen (#797, #798).
- **Fehlerbehebungen:** bestätigtes Gerät antwortet nicht mehr doppelt (#802), Sendspin-Aussetzer (#801),
  Nicht-Admin-Token wird nicht mehr gesperrt (#796), Echo Wall Clock bekommt die Zeit (#793),
  Ansagen enden in lauter Umgebung (#787).
- **Weitere Änderungen am selben Tag:** Beim Dot 2 und Dot 3 zählt jeder Start als ein Versuch (der
  Zähler geht nach etwa anderthalb Minuten Laufzeit zurück auf null); die Hinweise zur Rettung des
  Dot 3 stehen in Abschnitt 8.

> **Nachtrag (01.12.2026):** Das Music-Assistant-Problem nach einer Umbenennung in Home Assistant
> ([#672](https://github.com/HuskerMinion/techo5/issues/672)) ist seit v1.0.84 behoben, siehe unten.

### v1.0.82 (27.11.2026)

[Release dot-v1.0.82](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.82) und
[Daemon v1.6.55](https://github.com/HuskerMinion/techo5/releases/tag/v1.6.55):

- **Kernel-Fix für den Dot 2 – der wichtigste Punkt dieses Releases.** dot-v1.0.81 ging mit
  **älteren Kernels** out, denen der Group-Key-Rekey-Fix aus techo5-dot#49 fehlte
  ([techo5-dot#60](https://github.com/HuskerMinion/techo5-dot/issues/60)). Wer noch auf v1.0.81
  steht, sollte auf v1.0.82 gehen. Der *optionale* 6.1-Kernel für den Echo 2. Gen. hat den Fix
  noch nicht.
- **Aufwecksignal sofort:** Mit „Nächstes Gerät" gibt jedes Gerät, das das Aktivierungswort klar
  hört, seinen Ton sofort – die übrigen bleiben still. Dadurch sind jetzt **zwei Töne** möglich
  ([#727](https://github.com/HuskerMinion/techo5/issues/727)).
- **Nächstes Gerät:** Bei fast gleichem Pegel gewinnt das Gerät, das das Wort besser über sein
  eigenes Hintergrundgeräusch gehört hat
  ([#716](https://github.com/HuskerMinion/techo5/issues/716)).
- **Beamformer am Dot 2:** Die Einstellung **Mikrofon-Mixing → Beamformer** liest die Gewichte
  von Fire OS 6 jetzt an der richtigen Stelle und steuert damit tatsächlich
  ([#774](https://github.com/HuskerMinion/techo5/issues/774)).
- **Flash-Verschleiß:** Neue Diagnose-Sensoren **Flash life used**, **Flash spare blocks** und
  **Flash data written**. Interessant, weil die Dots auf ihre eMMC schreiben
  ([#771](https://github.com/HuskerMinion/techo5/issues/771)).
- **Add-on-Bildschirme** (Daemon): Ein Add-on kann eine eigene Seite unter dem Reiter
  **Add-ons** und eine kleine Karte über der Uhr zeichnen. Für die Dots ist weiterhin nichts
  im Katalog ([#720](https://github.com/HuskerMinion/techo5/issues/720)).
- **Wetterwarnungen für Europa** (Daemon).
- **Behoben:**
  - MP3-Streams, die mitten in einem Frame beginnen, spielen jetzt
    ([#777](https://github.com/HuskerMinion/techo5/issues/777)).
  - Das Kernel-Log des vorigen Starts bleibt nach einem Watchdog-Reset erhalten, damit ein
    Hänger seine letzten Worte hinterlässt (passt zum Crash-Log-Pfad aus v1.0.81).

> **Offen im Blick behalten:** [techo5-dot#57](https://github.com/HuskerMinion/techo5-dot/issues/57)
> – ein Dot 2 kann nach einem Watchdog-Reset wieder in Fire OS/Alexa starten, obwohl die
> Bootloader-Meldung gesetzt ist. Bisher ein Einzelfall; wenn es hier passiert, hilft nur neu
> flashen.

### v1.0.81 (25.11.2026)

[Release dot-v1.0.81](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.81):

- **Eigenes Stopp-Wort – für Deutsch der interessanteste Punkt.** Neben der Schwelle gibt es jetzt
  ein Select **Stop word**. Statt des eingebauten englischen Modells kann dort ein eigenes Modell
  lauschen, etwa ein deutsches „Stopp". Nach dem Aktivierungswort stoppen „Stopp", „Aus" und die
  Stopp-Wörter der übrigen TECHO5-Sprachen einen klingelnden Alarm oder Timer
  ([#741](https://github.com/HuskerMinion/techo5/issues/741)).
- **Nächstes Gerät:** Ein Aktivierungswort, das über die eigene Antwort eines Dots gesagt wird,
  beantwortet dieses Gerät – nicht eines, das es nur nebenbei gehört hat
  ([#737](https://github.com/HuskerMinion/techo5/issues/737)).
- **Timer:** Die Timer-Aktionen nehmen Längen auch in Worten an („zehn Minuten", „anderthalb
  Stunden"); `alarms_list` sagt mit `kind`, ob Timer oder Alarm klingelt – eine Automatisierung, die
  jedes Klingeln als Alarm gewertet hat, muss das prüfen. Der Blueprint „stop alarm by voice" stoppt
  auch einen Timer (Blueprint neu importieren).
- **Lichtring:** Eine ausgeschaltete Ringfarbe kommt nach einem Neustart in ihrer eigenen Farbe
  zurück, statt bis zum nächsten Farbsetzen aus Home Assistant weiß zu leuchten
  ([#726](https://github.com/HuskerMinion/techo5/issues/726)).
- **Bluetooth-Lautsprecher:** Ein Lautsprecher mit festem PIN ungleich `0000` lässt sich jetzt
  koppeln (ein Gecko in.stream 2 will `5555`) ([techo5-dot#56](https://github.com/HuskerMinion/techo5-dot/issues/56)).
- **Absturz-Logs am Dot 2:** Nach einem Watchdog-Reset oder Kernel-Panic liegt das Kernel-Log des
  vorigen Starts unter `/data/techo5-linux/crash` (die letzten fünf). Ein Hänger hinterlässt damit
  seine letzten Worte ([techo5-dot#57](https://github.com/HuskerMinion/techo5-dot/issues/57)).
- **Add-ons:** Ein Add-on kann zusätzliche Dateien mitbringen; die Karte **Add-ons** listet sie mit
  Name und Größe vor der Installation. Für die Dots ist weiterhin nichts im Katalog.
- **Systempakete:** OpenSSL 3.5.9, zlib 1.4, GLib 2.88.4, expat 2.10, libffi 3.8, zstd 1.6, PCRE2,
  libtiff, Zeitzonen-Datenbank 2026f und Shairport Sync 5.5.1 aktualisiert.
- **Behoben:**
  - **Deutsche Privatradios** (und andere Sender) schickten einen Zehn-Sekunden-Schnipsel und dann
    Stille – sie laufen jetzt live ([#730](https://github.com/HuskerMinion/techo5/issues/730)).
  - Music Assistant findet ein Gerät über verschlüsseltes Sendspin wieder, URL und Token werden
    gespeichert und Sprachantworten spielen ([#738](https://github.com/HuskerMinion/techo5/issues/738)).
  - Das Audio eines gehaltenen Aktivierungsworts kommt wieder bei Home Assistant an
    ([#728](https://github.com/HuskerMinion/techo5/issues/728), gemeldet von chr-braun).
  - Ein Fast-Treffer dreht die Musik nach dem Zug nicht mehr leise stehen
    ([#725](https://github.com/HuskerMinion/techo5/issues/725)).
- **Härtung:** Der Port der Setup-Seite wird gehalten, solange der Daemon läuft; der Ordner im
  Speicher für wartende Wake-Clips wird nur benutzt, wenn er root gehört.
- **Stromausfall beim Start:** Das README beschreibt jetzt, was wiederholte Stromausfälle in den
  ersten anderthalb Minuten eines Starts am Echo Dot 2. Gen. anrichten und wie `techo5-retry` das
  Gerät aus seiner Rettungsumgebung zurückholt. **Netzteil nicht achtlos vom Strom trennen.**

### v1.0.80 (24.11.2026)

[Release dot-v1.0.80](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.80):

- **Speicher schonen – der eMMC:** Das eingebaute Flash ist bei einem alten Echo das Teil, das
  zuerst verschleißt, und TECHO5 schreibt jetzt deutlich weniger darauf: Das Log wird alle **fünf
  Minuten** gesichert (sofort bei Warnung oder Fehler) statt alle fünf Sekunden, die Datenpartition
  committet **einmal pro Minute** (`commit=60`), die „wake frames"-Zeile steht alle **zehn Minuten**
  im Log, und Wake-Clips für einen Trainer warten im **RAM**, bis sie gesendet sind. Der
  Geräte-Cache von BlueZ liegt im RAM, nicht mehr auf `userdata`. Auf einem Show waren das rund
  **95 % weniger** (etwa 770 MB/Tag vorher, 35 MB/Tag jetzt); ein Dot schreibt von Haus aus
  weniger, sein größter Posten – das Log – fällt aber genauso weg.
- **Preis dafür:** Nach einem **Stromausfall** können bis zu **eine Minute** nicht gesicherter Daten
  verloren gehen. Einstellungen sichern sich sofort.
- **Add-ons:** Die Setup-Seite hat eine Karte **Add-ons** (Tab *System*) für Add-ons aus dem
  signierten Katalog von TECHO5 – installieren, aktualisieren, starten, stoppen, entfernen. Jede
  Installation zeigt eine Warnung und braucht ein Häkchen, jedes Add-on läuft als **eigener
  Benutzer** und bekommt nur die Ports, die es angibt, und Home Assistant erhält pro Add-on eine
  Update-Entität. **Für die Dots ist noch nichts im Katalog** – eine leere Liste ist kein Fehler.
  Erstes Add-on ist der Plex-Player
  ([techo5-plex](https://github.com/HuskerMinion/techo5-plex)) für die Shows. Eigene Programme über
  `rc.local` laufen weiter und stehen auf der Karte unter *Found on this device*.
- **Härtung:** Logs und State-Ordner sind **nur noch für root** lesbar, `/tmp` ist auf **32 MB**
  begrenzt, Bluetooth und Avahi auf dem Systembus bekommen nur die Benutzer, die sie brauchen.
  Eigene Skripte, die große Dateien in `/tmp` ablegen, sollen sie nach `/data` verschieben.
- **Echo Wall Clock:** Läuft jetzt auch am Dot 2 und am Echo 2
  ([#722](https://github.com/HuskerMinion/techo5/issues/722)).
- **Antworten auf einem anderen Lautsprecher:** Mit **Reply player** macht Home Assistant die
  Antworten in 48 kHz statt 16 kHz ([#715](https://github.com/HuskerMinion/techo5/issues/715)).
- **Music Assistant:** Der Dot springt nicht mehr zwischen seinem alten und dem neuen
  Sendspin-Player hin und her. Automatisierungen auf den **neuen** Player umziehen und den alten
  löschen ([#721](https://github.com/HuskerMinion/techo5/issues/721)) – siehe v1.0.76.
- **Timer:** `alarms_list` sagt, welche Timer still sind, „cancel timers" des eingebauten
  Assistenten lässt einen stillen Timer in Ruhe, und „stop time" über einem klingelnden Timer
  stoppt ihn ([#723](https://github.com/HuskerMinion/techo5/issues/723),
  [#724](https://github.com/HuskerMinion/techo5/issues/724)).

### v1.0.79 (24.11.2026)

[Release dot-v1.0.79](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.79):

- **Spulen aus DLNA-Apps:** Ein Sprung in der App bewegt sich jetzt durch MP3, WAV oder FLAC von
  einem Server, der Byte-Bereiche ausliefert.
- **Stream-Adressen:** Die Adresse eines Streams sieht nur die App vollständig, die ihn geschickt
  hat; andere Geräte im Netz sehen sie mit ausgeblendeten Login-Tokens.

### v1.0.78 (23.11.2026)

[Release dot-v1.0.78](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.78):

- **Helligkeit:** Der Dot meldet die Raumhelligkeit an Home Assistant, sobald sie sich ändert, und
  nicht mehr nur alle fünf Minuten. Ändert sich das Licht ständig (z. B. durch einen Fernseher),
  kommt höchstens alle 15 Sekunden ein Wert ([techo5-dot#54](https://github.com/HuskerMinion/techo5-dot/issues/54)).
- **Antworten auf einem anderen Lautsprecher:** Steht **Reply delivery** auf *Early*, markierte
  eine abgebrochene Antwort die nächste fälschlich als „auf dem anderen Lautsprecher gespielt".
  Das ist behoben.
- **Stopp-Wort:** Das Log vermerkt, wenn die Antwort auf einem anderen Lautsprecher lief
  ([#709](https://github.com/HuskerMinion/techo5/issues/709), [#710](https://github.com/HuskerMinion/techo5/issues/710)).

### v1.0.77 (23.11.2026)

[Release dot-v1.0.77](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.77):

- **Frühe Antworten auf einem anderen Lautsprecher:** Mit **Reply delivery** = *Early* beginnt die
  Wiedergabe auf dem anderen Media Player schon, während der Agent noch schreibt, statt erst
  nach der kompletten Antwort. Wird die Runde gestoppt, stoppt sie dort auch
  ([#707](https://github.com/HuskerMinion/techo5/issues/707)).
- **Nächstes Gerät antwortet:** Ein von Home Assistant bestätigtes Wake Word zählt jetzt bei der
  Entscheidung mit, welches Gerät antwortet – in beide Richtungen. Ein weiter entferntes Gerät
  antwortet dadurch nicht mehr mit ([#685](https://github.com/HuskerMinion/techo5/issues/685)).
- **Room floor** (Ruhepegel des Raums) folgt dem tatsächlichen Raum und klebt nicht mehr an der
  alten Untergrenze ([#377](https://github.com/HuskerMinion/techo5/issues/377)).
- **„Let in from Home Assistant"** funktioniert auch für einen Browser im Heimnetz mit geöffneter
  Setup-Seite, ohne dass **Remote setup** eingeschaltet sein muss.
- **„Leave Home Assistant"** vergisst jetzt auch die Sendspin-Identität und das Pairing-Token,
  das der Music Assistant des alten Besitzers bekommen hatte. Wichtig, wenn ein Dot den
  Besitzer oder die HA-Instanz wechselt.

### v1.0.76 (22.11.2026)

[Release dot-v1.0.76](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.76):

- **Music Assistant – verschlüsseltes Sendspin:** Die Verbindung ist jetzt verschlüsselt (wie in
  der Sendspin-1.0-Spezifikation), das Pairing läuft von selbst: Home Assistant gibt Music
  Assistant das Pairing-Token des Dots. Voraussetzungen für das automatische Pairing:
  **Home Assistant 2026.11 oder neuer** und ein **API-Verschlüsselungsschlüssel** am Dot. Das Token
  steht auch auf der Setup-Seite unter *Music Assistant*, falls man manuell koppeln will.
  Ein Dot mit eingerichtetem Music Assistant wählt diesen zuerst, ein Dot hinter einem VPN spielt
  deshalb schon Sekunden nach dem Start ([#679](https://github.com/HuskerMinion/techo5/issues/679)).
  **Music Assistant 2.10** zeigt nach der ersten verschlüsselten Verbindung einen **zweiten Player**
  für den Dot – den alten, nicht verfügbaren Player einfach löschen
  ([music-assistant/support#7199](https://github.com/music-assistant/support/issues/7199)).
- **Kritische Benachrichtigungen:** `notify_critical` klingelt auch nachts und in den Ruhezeiten
  mit eigener Lautstärke, bis das Stopp-Wort oder die Aktionstaste es beendet. Solange es klingelt,
  ist der Sensor **Sounding** an; das Stopp-Wort oder **Stop alarm or timer** beendet es. Der
  einfache Gong nimmt jetzt ebenfalls eine `volume` an ([#686](https://github.com/HuskerMinion/techo5/issues/686), [#687](https://github.com/HuskerMinion/techo5/issues/687)).
- **WLAN:** Der Watchdog las bei jedem Wiederverbinden das gesamte Kernel-Log; das kostete die
  Mikrofone etwa 16 ms Audio. Er folgt dem Log jetzt fortlaufend, dadurch gehen beim
  Wiederverbinden keine Audiodaten mehr verloren ([#690](https://github.com/HuskerMinion/techo5/issues/690)).
- **Wake Word:** Fällt das Modell eines Wake Words bei Live-Audio aus, wird es von selbst wieder
  eingesetzt. Der neue Sensor **Wake word problem** nennt den Grund, wenn ein gewähltes Wake Word
  nicht zuhört (z. B. ein Modell, das der Dot ablehnt) ([#692](https://github.com/HuskerMinion/techo5/issues/692)).

### v1.0.75 (21.11.2026)

[Release dot-v1.0.75](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.75):

- **Stimme:** Mit eingeschalteter **Microphone noise reduction** wurden die ruhigen Momente einer
  Anfrage zu reiner digitaler Stille, das Gerät hörte „Lücken" zwischen den Wörtern. Die
  Rauschminderung senkt einen ruhigen Raum jetzt um die beabsichtigten 20 dB (vorher 40) ab
  ([#662](https://github.com/HuskerMinion/techo5/issues/662)).
- **Home Assistant:** Bei einem in der Music-Assistant-Bibliothek gespeicherten Titel nennt der
  Sensor **Now playing source** den echten Dienst (YouTube Music, Spotify …) statt „Library".
  Dafür braucht das Gerät das Music-Assistant-Token, sonst steht dort „Music Assistant"
  ([#674](https://github.com/HuskerMinion/techo5/issues/674)).

### v1.0.74 (21.11.2026)

[Release dot-v1.0.74](https://github.com/HuskerMinion/techo5-dot/releases/tag/dot-v1.0.74) vom 21.11.2026 bringt mehrere nützliche Ergänzungen:

#### Wecker mit Musik

Ein Alarm kann jetzt mit einer Radio-Station oder einem Music-Assistant-Favoriten wecken, nicht nur
mit einem Ton. Die Musik startet mit der Wecker-Lautstärke; Snooze setzt sie genau dort fort, wo
sie gestoppt wurde. Spielt die Musik nicht an, greift der normale Weckton als Fallback.

Einzurichten über die Aktion `alarm_wake_with` oder (bei den Echo Shows) direkt im Alarm-Editor
unter **Wake with**. Der HA-Schalter **Wake light minutes** setzt die Standardzeit für das
Aufwachlicht.

#### Wake Words bleiben beim Update erhalten ✅

Nach einem Firmware-Update standen bisher beide Aktivierungswort-Slots manchmal auf
„No wake word" oder „unavailable", bis das Gerät neu gestartet wurde
([techo5#657](https://github.com/HuskerMinion/techo5/issues/657)). Das Gerät liest seine
Modelle und die gespeicherten Wörter jetzt neu ein, sobald Home Assistant danach fragt.
Der Bug ist damit behoben.

#### Wake Words aus dem Home-Assistant-Ordner

Wake Words, die im `custom_wake_words`-Ordner von Home Assistant liegen, werden jetzt auch gehört –
zusätzlich zu demselben Wort, das über die Setup-Seite geladen wurde.

#### Nächstes Gerät: kein doppelter Aufruf

Reagierten zwei Geräte auf dasselbe Wake Word, öffnete sich auf einem zweiten Gerät manchmal ein
zweiter Gesprächskanal. Das passiert nicht mehr.

#### NetBird: integrierter Client entfernt → Add-on

Der eingebaute NetBird-Client ist entfernt. An seiner Stelle tritt
[tioan's techo5-netbird Add-on](https://github.com/tioan/techo5-netbird), das die bestehende
Verbindung übernimmt. **Wer NetBird nutzt**, sollte das Add-on installieren, bevor oder direkt
nachdem das Update eingespielt wird. Die alten NetBird-Entitäten (Switch, Status) in Home
Assistant zeigen danach „unavailable" – diese Entitäten können dort gelöscht werden.

---

## 8. Wenn etwas nicht klappt

- **Vor der TECHO5-Installation:** Im XDA-Thread gibt es einen Unbrick-Abschnitt. **Nicht mit
  Bootloader-Images herumprobieren**, so werden Echos endgültig unbrauchbar.
- **Danach:** Der Dot fällt auf den vorherigen Slot und dann in eine Rettungsumgebung mit
  USB-Seriell-Konsole zurück, wenn ein Start nicht „healthy" wird.
- **Dot 3 landet in der Alexa-Einrichtung von Fire OS (orangefarbener Ring):** Er hat die
  Bootloader-Nachricht verloren, die ihn nach `swdl` schickt. Ohne Root-adb führt der Weg zurück über
  die Fastboot-Route des Unlock-Kits (techo5-dot#69): mit angelöteten USB-Leitungen erscheint der Dot
  als Fastboot-Gerät (`0bb4:0c01`), `fastboot-step.sh` des Kits setzt TWRP wieder in `swdl` ein und
  startet es, danach `python3 tools/install-dot.py --dry-run` und `python3 tools/install-dot.py`. Die
  Sicherungen der Erstinstallation bleiben erhalten, der Installer behält die Home-Assistant-Identität,
  den Schlüssel, die Wake-Word-Modelle und das WLAN. Fehlgeschlagene Updates oder Starts führen laut
  Upstream auf den anderen Slot oder in die Rettungsumgebung, nie nach Fire OS. (Betrifft den Dot 3,
  nicht den Dot 2.)
- **Installer meldet Prüfsummenfehler:** Der Download wird einmal wiederholt. Passt die Byte-Zahl
  nicht zur Release-Seite, ist die Verbindung abgebrochen (weniger) oder Virenscanner/Proxy haben die
  Datei verändert (gleiche Zahl).
- **Dot hängt oder startet neu:** Seit v1.0.81 liegt das Kernel-Log des vorigen Starts unter
  `/data/techo5-linux/crash` (die letzten fünf) – das ist die erste Stelle zum Nachsehen
  (Kapitel 7, v1.0.81).
- **Add-on-Karte ist leer:** Für die Dots ist noch nichts im Katalog – kein Fehler (Kapitel 7,
  v1.0.80).
- **Dot steht doppelt in Music Assistant:** den alten Player löschen (Kapitel 7, v1.0.76/v1.0.80).
- **Music Assistant findet den Dot nach einer Umbenennung in HA nicht mehr (Resume nach Pause
  bleibt stumm):** Music Assistant 2.10 benennt seinen Player nach dem HA-Gerätenamen um. Workaround:
  dem Dot ein Music-Assistant-Token geben (dann läuft die Suche über die MAC statt den Namen).
  Behoben seit v1.0.84 (Kapitel 7); auf älteren Ständen gilt der Workaround.
- **Fehler melden:** In den GitHub-Issues des Projekts, mit Gerät, Schritt und Ausgabe.

### Hinweise für den Betrieb mehrerer Dots (Stand v1.0.105)

Praxis-Hinweise, keine offiziellen Aussagen des Projekts.

- **Mehrere Dots auf einmal aktualisieren:** Die Update-Karten in HA lassen sich auch per Aktion
  auslösen, für mehrere Dots gleichzeitig. Ein Update dauert wenige Minuten, danach sollten alle
  Satelliten wieder `idle` sein:
  ```yaml
  action: update.install
  target:
    entity_id:
      - update.dot_wohnzimmer_firmware
      - update.dot_kueche_firmware
  ```
  Die Dots starten dabei neu – den Zeitpunkt entsprechend wählen.
- **Nach Update oder Neustart das Mikrofon prüfen:** Ein stummes Mikrofon bleibt über Neustarts
  stumm und fällt leicht nicht auf. Prüfen: `switch.<name>_microphone_microphone_mute` muss `off`
  sein. Ein leerer Sensor „Zuletzt gehört“ ist ein guter Hinweis.
- **Dot nur als Lautsprecher:** Wer einen Dot nur zum Abspielen nutzt, schaltet das Mikrofon
  dauerhaft stumm (`switch.<name>_microphone_microphone_mute` auf `on`). Die Wiedergabe über
  Music Assistant/Sendspin läuft weiter. Automationen, die das Mikrofon wieder einschalten,
  dann abschalten.
- **Kopfhörerbuchse:** Steht der Audioausgang auf *Automatic* und steckt etwas in der Buchse
  (`binary_sensor.<name>_playback_headphones` = `on`), geht der Ton an die Buchse statt an den
  Lautsprecher. Den eingebauten Lautsprecher erzwingt bei `select.<name>_playback_audio_output`
  die Option *Internal speaker*.
- **Ruhezeiten je Dot prüfen:** `select.<name>_playback_quiet_hours` wird pro Gerät eingestellt
  und kann bei einzelnen Dots auf *Off* stehen.
- **SSH nach der Fehlersuche wieder aus:** Der Schalter `switch.<name>_ssh` bleibt sonst an.
  Danach prüfen, dass Port 22 zu ist. Die Schlüssel entfernt die Aktion
  `esphome.<name>_ssh_keys` mit leerem `keys`.
- **Hohe Last:** Steigt `sensor.<name>_load_average` nach längerer Laufzeit deutlich an, kann ein
  Neustart helfen.

## 9. Quellen und Dank

Diese Seite fasst die Arbeit anderer zusammen und ergänzt sie. Alles Wesentliche stammt von:

- **HuskerMinion** – [TECHO5](https://github.com/HuskerMinion/techo5) und
  [TECHO5 Dot](https://github.com/HuskerMinion/techo5-dot) (MIT-Lizenz)
- **R0rt1z2** – [amonet](https://github.com/R0rt1z2/amonet), der Entsperr-Exploit
- **@proffalken** – [Write-up zur Installation unter Linux](https://gist.github.com/proffalken/377ae50146affe1886dddaaacb87926b)
- Die Entwickler hinter **EchoLocal** und **EchoMuse**, auf denen TECHO5 aufbaut

Lizenz dieser Anleitung: MIT. Keine Gewähr; Nutzung auf eigenes Risiko.
