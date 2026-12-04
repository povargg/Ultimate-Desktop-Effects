<div align="center">

<img src="docs/images/ultimate-desktop-effects-icon.png" alt="Symbol von Ultimate Desktop Effects" width="112" height="112">

# Ultimate Desktop Effects

**schöne Effekte für den Desktop**

[**Für Windows herunterladen**](https://github.com/povargg/Ultimate-Desktop-Effects/releases/latest/download/Ultimate-Desktop-Effects-x64.exe) · [**Portable Version**](https://github.com/povargg/Ultimate-Desktop-Effects/releases/latest/download/Ultimate-Desktop-Effects-Portable.exe) · [**Alle Releases**](https://github.com/povargg/Ultimate-Desktop-Effects/releases)

[English](README.md) · **Deutsch** · [Русский](README.ru.md)

Windows 10 / 11 · x64 · C++17 · MIT-Lizenz

</div>

## Kurzbeschreibung

Die Anwendung wurde dafür entwickelt, den Desktop ein wenig zu verschönern
und passend zum Hintergrundbild oder zu beliebigen anderen Umständen die
gewünschte Stimmung zu erzeugen. Tatsächlich gibt es in der Anwendung 4
Effekte, die man sehr flexibel an die eigenen Wünsche anpassen kann. Das
sind Schnee, Regen, fallendes Laub und Halloween-Dekorationen. Bei jeder
Effektart gibt es eine Physiksimulation für das Fallen und Ansammeln oben
auf den Fenstern und auf der Taskleiste. Jeden der Effekte kann man mit dem
Mauszeiger abschütteln, wenn er sich angesammelt hat :). Ich wünsche allen
viel Spaß bei der Nutzung! Eine detailliertere Beschreibung und Beispiele
findet man weiter unten.

| Schnee | Regen |
| :---: | :---: |
| <img src="docs/figures/desktop-snow.webp" alt="Schneeflocken und eine Schneewehe auf einem winterlichen Desktop" width="380"> | <img src="docs/figures/desktop-rain.webp" alt="Regen auf einem Desktop mit Sonnenuntergang" width="380"> |

| Blätter | Halloween |
| :---: | :---: |
| <img src="docs/figures/desktop-leaves.webp" alt="Fallende Blätter vor einer sonnigen Landschaft" width="380"> | <img src="docs/figures/desktop-halloween.webp" alt="Pixel-Süßigkeiten und Spinnen an Fäden" width="380"> |

## Die Effekte im Detail

| Effekt | Beschreibung des Effekts |
| --- | --- |
| **Schnee** | Der Schnee fällt ziemlich langsam, Wind und Bewegungen des Mauszeigers wirken sich stark auf ihn aus, und die Schneeflocken sind unterschiedlich geformt, damit es nicht so langweilig ist. Der Schnee sammelt sich zu ungleichmäßigen Schneewehen und fällt schön von den Fenstern herunter. |
| **Regen** | Eine Regensimulation mit verschiedenen Einstellungen. Die Tropfen spritzen nicht so wie der Schnee und haben eine kürzere Fallzeit. Außerdem kann man Blitze einschalten, die den Eindruck eines Wolkenbruchs erzeugen und den Bildschirm erhellen. |
| **Blätter** | Der Effekt lässt einen die Atmosphäre nachempfinden, wenn man bei einer Windböe unter einem Baum steht, sei es unter einer Sakura, unter einem gewöhnlichen Baum im Sommer oder bei einer Wanderung in einen herbstlichen Wald. Die Blätter sammeln sich zu dichten Haufen, die man mit dem Mauszeiger zum Spaß herumkicken kann! |
| **Halloween** | Der Modus wurde speziell für Halloween gemacht, um eine besondere Atmosphäre zu schaffen. Deshalb sind alle wesentlichen Elemente dabei — Süßigkeiten fallen vom Himmel, und auch Spinnen können sich sogar abseilen. Falls man keine Spinnen mag, kann man ihren Faden per Mausklick durchtrennen oder sie ganz abschalten. |

### Gemeinsame Einstellungen

- Effekte können vor oder hinter Fenstern angezeigt werden.
- Partikel können sich auf den Oberkanten der Fenster und auf der Taskleiste ansammeln.
- Für jeden Effekt gibt es eigene Einstellungen für Dichte, Fallgeschwindigkeit, Wind, Größe, Höhe der Ansammlungen, Deckkraft und Bildrate.
- Ansammlungen lassen sich mit dem Mauszeiger wegfegen, abschütteln oder entfernen.
- Das Overlay lässt sich in Anwendungen und Spielen im Vollbildmodus pausieren und ausblenden.
- Mehrere Monitore mit unterschiedlicher Skalierung werden unterstützt.
- Der Autostart mit Windows sowie ein helles und ein dunkles Design für das Einstellungsfenster sind verfügbar.
- Die Oberfläche ist auf Russisch, Englisch, Deutsch, Ukrainisch und Rumänisch verfügbar.

## Download

**Aktuelle Version 1.0.5 · Windows x64**

Seit Version 1.0.3 gibt es im Menü des Infobereichs den Eintrag
**Nach Updates suchen**. Die Anwendung sucht im Hintergrund auf GitHub nach
Updates, überprüft die SHA-256-Prüfsumme der heruntergeladenen Datei und
startet nach Bestätigung der Installation neu. Bei Versionen vor 1.0.3 muss
das aktuelle Release einmalig manuell installiert werden.

| Datei | Zweck |
| --- | --- |
| [**Ultimate-Desktop-Effects-x64.exe**](https://github.com/povargg/Ultimate-Desktop-Effects/releases/latest/download/Ultimate-Desktop-Effects-x64.exe) | Installationsprogramm. Nach der Installation lässt sich die Anwendung über das Startmenü starten. |
| [**Ultimate-Desktop-Effects-Portable.exe**](https://github.com/povargg/Ultimate-Desktop-Effects/releases/latest/download/Ultimate-Desktop-Effects-Portable.exe) | Direkter Start ohne Installation. Der Dateiname muss `Portable` enthalten. |
| [**ZIP mit Quellcode**](https://github.com/povargg/Ultimate-Desktop-Effects/releases/latest/download/Ultimate-Desktop-Effects-Source.zip) | C++-Quellcode, Ressourcen, Buildskripte, Tests und Dokumentation. |

Erforderlich ist die 64-Bit-Version von **Windows 10 (Version 1703 oder
neuer) oder Windows 11** mit Direct3D-11-Unterstützung. Die C++-Laufzeit ist
in der ausführbaren Datei enthalten. Zum Starten ist keine Installation von
.NET, Python oder einem separaten Visual-C++-Paket erforderlich.

Die ausführbaren Dateien des Releases werden ohne digitale Signatur
bereitgestellt.

## Erster Start

1. Das Installationsprogramm oder die portable Datei herunterladen und starten.
2. Bei Verwendung des Installationsprogramms die Installation mit dem aktuellen Benutzerkonto abschließen. Administratorrechte sind nicht erforderlich.
3. Das **UE**-Symbol im Infobereich suchen.
4. Mit der linken Maustaste darauf klicken, um die Einstellungen zu öffnen, oder mit der rechten, um das Menü zu öffnen.
5. Oben im Fenster **Schnee**, **Regen**, **Blätter** oder **Halloween** auswählen.

Für Regen gibt es zusätzliche Optionen in den Wettereinstellungen. Blätter
und Halloween haben eigene Fenster für die Darstellungseinstellungen. In den
Halloween-Einstellungen lässt sich das Durchtrennen von Fäden deaktivieren
oder der zulässige Abstand zwischen dem Klick und dem Faden ändern.

## Installation und Speicherung der Einstellungen

Standardmäßig wird die Anwendung im folgenden Verzeichnis installiert.

```text
%LOCALAPPDATA%\Programs\UltimateDesktopEffects
```

Die Einstellungen werden in dieser Datei gespeichert, auch beim portablen
Start.

```text
%APPDATA%\UltimateDesktopEffects\settings.ini
```

Beim ersten Start lassen sich die Parameter aus den Verzeichnissen der
bisherigen Effekte `LayerSnow` oder `SnowLayer`, `LayerRain`, `LayerLeaves`
und `LayerHalloween` importieren. Die neuen Profile werden in Ultimate
Desktop Effects gespeichert. Die Oberflächensprache und der Autostart gelten
für die gesamte Anwendung, und die Einstellungen der einzelnen Effekte sind
voneinander unabhängig.

Szenen und Ansammlungen bleiben beim Wechsel zwischen Effekten im Speicher
erhalten. Die Einstellungen und der zuletzt ausgewählte Effekt werden
zwischen den Programmstarts gespeichert. Nach einem Neustart wird die Szene
neu gerendert.

Die Deinstallation ist in Windows unter „Installierte Apps“, über die
Verknüpfung im Startmenü oder über `uninstall.exe` im Installationsverzeichnis
möglich. Im normalen Deinstallationsdialog kann man wählen, ob die
Einstellungen erhalten bleiben sollen.

| Startparameter | Aktion |
| --- | --- |
| `/portable` | Start ohne Öffnen des Installationsprogramms. |
| `/uninstall` | Öffnen des Deinstallationsdialogs. |
| `/uninstall /quiet` | Entfernen der Anwendung und der Einstellungen ohne Dialog. |
| `/autostart` | Start im Windows-Autostartmodus. |

## Darstellung und Leistung

Die Anwendung ist in **C++17** geschrieben und nutzt **Direct3D 11, Direct2D,
DirectWrite und DirectComposition**. Es laufen ein Prozess, ein Overlay und
eine aktive Simulation. Die Zustandsdaten inaktiver Effekte bleiben in
begrenztem Umfang im Speicher. Beim Wechsel werden die Grafikressourcen des
vorherigen Effekts und der geschlossenen Einstellungsfenster freigegeben.

Die Partikellimits, der Cache für Ansammlungen, die Aktualisierung bei
Fensterereignissen und die Reduzierung der Bildrate für statische Szenen
wurden von den einzelnen Effekten übernommen. In einem Test auf dem Build-Rechner
wich die Ausführungszeit des gemeinsamen Dispatchers um wenige Prozent von
der Ausführungszeit direkter Simulationsaufrufe ab. Die Messung bezieht sich
auf die Simulation auf der CPU. Ergebnisse und Grenzen der Messungen
stehen im [Prüfbericht](docs/VALIDIERUNG.md).

Die Effekte laufen lokal. Benutzerkonten und Telemetrie kommen dabei nicht
zum Einsatz, und zur Laufzeit werden keine Effekte heruntergeladen.
GitHub-Links öffnen sich bei einem Klick im Browser.

## Aus dem Quellcode bauen

Die Effektgrafiken und das Windows-Symbol sind im Repository enthalten.
Die mitgelieferten Ressourcen reichen für den Build aus.

### MinGW-w64 unter Windows oder Linux

```sh
python3 build_mingw.py --cxx x86_64-w64-mingw32-g++-posix
```

Die veröffentlichte ausführbare Datei wurde mit MinGW-w64 und statisch
eingebundener C++-Laufzeit erstellt.

### Visual Studio unter Windows

Für den Build werden die Visual Studio 2022 Build Tools mit der Workload
„Desktopentwicklung mit C++“ und das Windows SDK benötigt.

```bat
build.bat
```

Bei Verwendung von MinGW-w64 direkt unter Windows wird der Befehl
`python build_mingw.py --cxx g++` verwendet.

Die Build-Ausgaben werden in `dist/` abgelegt. Das Installationsprogramm,
die portable Datei und das Deinstallationsprogramm haben denselben Inhalt.
Der Modus wird anhand des Dateinamens oder der Startparameter ausgewählt.

## Tests und Prüfergebnisse

```sh
sh run-tests.sh
python3 tests/release_checks.py
```

Die Verarbeitung der Ereignisse des Infobereichssymbols wird unter Windows
mit MinGW-w64 geprüft, nachdem das Verzeichnis `build/` angelegt wurde.

```powershell
g++ -std=c++17 tests/tray_tests.cpp -o build/tray_tests.exe
.\build\tray_tests.exe
```

Für die Simulationstests ist ein C++17-Compiler mit AddressSanitizer und
UndefinedBehaviorSanitizer erforderlich. Für die Releaseprüfungen werden
Python 3, Pillow und die erstellten ausführbaren Windows-Dateien benötigt.

- In Version **1.0.0** wurden 185 C++-Simulationstests und 15 Prüfungen der Ressourcen, der Integration und des Pakets bestanden.
- In Version **1.0.1** wurden 15 Releaseprüfungen und vier Prüfungen der Texte und des Symbols bestanden. Die Simulationslogik blieb unverändert.
- In Version **1.0.2** wurden 188 Tests der Simulation und der Einstellungen, 11 Tests zur Verarbeitung der Ereignisse des Infobereichssymbols und 15 Paketprüfungen bestanden. Auf einem isolierten Windows-Desktop wurde geprüft, dass beide Ereignisformate die Anwendungsfenster öffnen und der Renderer den Schnee bei einem maximierten Fenster abschneidet.
- Die Tests decken den Wechsel zwischen den Effekten, unabhängige Profile, Ansammlungen, das Verschieben von Fenstern, unterschiedliche Bildschirmskalierungen, Blitze, Spinnenzustände und das Durchtrennen von Fäden ab.

Für die Prüfung von Version 1.0.2 auf einem isolierten Desktop schickten
die Tests der Anwendung dieselben Nachrichten wie die Windows-Shell und
WinDock. Die statischen Releaseprüfungen deckten die Auswahl des
Installationsmodus und die Registrierung des Maus-Hooks ab.

[Prüfbericht](docs/VALIDIERUNG.md) · [Testprotokoll der Basisversion](docs/testprotokoll.txt) · [Änderungen in 1.0.1](docs/PATCH-1.0.1.md) · [Testprotokoll für 1.0.1](docs/patch-1.0.1-testprotokoll.txt)

## Projektstruktur

| Verzeichnis | Inhalt |
| --- | --- |
| `src/` | Anwendung, Einstellungen, Rendering-Dispatcher und Effektmodule. |
| `res/` | Windows-Ressourcen, Pixelgrafiken und Anwendungssymbol. |
| `tests/` | Simulationstests und Releaseprüfungen. |
| `tools/` | Aufbereitung von Ressourcen, lokale Vorschauen und Prüfwerkzeuge. |
| `docs/` | Architektur, Herkunft, Prüfergebnisse und Bilder. |
| `licenses/` | Lizenzhinweise zur Laufzeitumgebung. |

## Autoren und Lizenz

[flipkips](https://github.com/flipkips) entwickelte
[LayerSnow](https://github.com/flipkips/desktop-snow-overlay), aus dem der
ursprüngliche Schneeeffekt, das Windows-Overlay und die Grundlage für die
Fenstererkennung, die Arbeit mit dem Infobereich und die Installation stammen.

Die drei übrigen Effekte wurden von mir entwickelt, Tests und Simulationen
durchgeführt, die wichtigsten Bugs behoben und die Optimierung verbessert.
Außerdem habe ich alle vier Effekte in einer Anwendung zusammengeführt.

Die ursprünglichen Angaben zu den Autoren und die Urheberrechtshinweise sind
erhalten. Das Projekt wird unter der [MIT-Lizenz](LICENSE) verbreitet. Die
Lizenzhinweise zur Laufzeitumgebung von MinGW-w64 und GCC stehen in
[`licenses/`](licenses/). Die Prompts zur Generierung und die Quelldateien
zur Aufbereitung der Grafiken liegen den Ressourcen bei.
