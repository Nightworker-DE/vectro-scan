# Vectro Scan 🖨️📄

**Vectro Scan** ist eine moderne, benutzerfreundliche Desktop-Scananwendung für Linux auf Basis von **Python**, **PyQt6** und **SANE**. Sie richtet sich an Anwender, die sowohl alltägliche Dokumente (inkl. ADF-Stapelverarbeitung, Duplex und Texterkennung/OCR) als auch Fotos oder Negative/Dias unkompliziert digitalisieren möchten.

## ✨ Hauptfunktionen

* **Umfangreiche Hardware- & Netzwerkunterstützung (SANE):**
  * Automatische Erkennung von USB- und Netzwerkscannern.
  * **Intelligente eSCL-/AirScan-Priorisierung:** Netzwerk-Multifunktionsgeräte werden bevorzugt über das moderne `eSCL`-Protokoll vorausgewählt, um den vollen Funktionsumfang (z. B. Duplex-ADF) unter Debian 13, Linux Mint und Ubuntu auszuschöpfen – manuelles Umschalten zwischen mehreren Scannern bleibt jederzeit möglich.
* **Flexibler Duplex-Support (Doppelseitiges Scannen):**
  * **Hardware-Duplex (DADF):** Automatische Erkennung und Ansteuerung von Scannern mit echtem beidseitigem Einzug.
  * **Manueller Duplex-Assistent:** Unterstützt der Scanner kein Hardware-Duplex, führt ein interaktiver Assistent durch das Wenden des Papierstapels und verzahnt Vorder- und Rückseiten automatisch in der richtigen Reihenfolge.
* **Durchsuchbare PDFs (Native OCR):**
  * Integrierte Texterkennung über **Tesseract OCR** (`deu+eng`), um gescannte Dokumente direkt als durchsuchbares PDF abzuspeichern.
* **Intelligente Bildoptimierung & Foto-/Filmmodus:**
  * **Auto-Geraderücken (Deskew):** Korrigiert schief eingezogene Dokumente automatisch per OpenCV.
  * **Multi-Foto-Erkennung & Zuschnitt (Autocrop):** Erkennt mehrere auf dem Flachbett liegende Fotos automatisch, schneidet sie frei und richtet sie perspektivisch aus.
  * **Durchlicht- & Negativ-Modus:** Invertiert Farb- oder SW-Negative direkt in Positive (inkl. Live-Vorschau).
  * Feinanpassung von Helligkeit, Kontrast sowie X/Y-Scan-Offsets.
* **Scan-Profile & Seitenverwaltung:**
  * Vorkonfigurierte Profile für Dokumente, Stapelscans, Duplex, Fotos, Kopien und Dias/Negative.
  * Eigene Profile lassen sich speichern (`~/.config/scanner_app/profiles.json`).
  * Interaktive Vorschau mit frei skalierbarem Auswahlrahmen sowie Seitenübersicht (Thumbnails) zum Drehen und Löschen einzelner Seiten vor dem Speichern.
* **Natives Debian-Paket (`.deb`) & AppImage-kompatibel:**
  * Alle Python- und Systemabhängigkeiten werden sauber über die Paketverwaltung der Distribution aufgelöst (kein `pip` erforderlich).

## 🚀 Installation (Debian 13 / Linux Mint / Ubuntu)

### Option 1: Installation über das fertige `.deb`-Paket (Empfohlen)

Lade die aktuelle `.deb`-Datei aus den [GitHub Releases](https://github.com/Nightworker-DE/vectro-scan/releases) herunter und installiere sie über `apt` (dadurch werden alle benötigten System- und Python-Pakete automatisch mitinstalliert):

```bash
sudo apt update
sudo apt install ./vectro_*_all.deb
```

Anschließend kann die Anwendung über das Anwendungsmenü oder im Terminal gestartet werden:

```bash
vectro
```

### Option 2: `.deb`-Paket selbst aus dem Quellcode bauen

Falls du das Paket selbst erstellen möchtest:

```bash
git clone https://github.com/DEIN-BENUTZERNAME/vectro-scan.git
cd vectro-scan
sudo apt install -y debhelper devscripts build-essential
dpkg-buildpackage -us -uc -b
sudo apt install ../vectro_*_all.deb
```

### Option 3: Direkter Start ohne Paketinstallation

Falls du das Skript direkt ausführen möchtest, installiere vorab alle Abhängigkeiten über `apt`:

```bash
sudo apt update
sudo apt install -y \
    python3 \
    python3-pyqt6 \
    python3-sane \
    python3-numpy \
    python3-opencv \
    python3-pil \
    python3-pypdf \
    libsane1 \
    sane-utils \
    sane-airscan \
    avahi-daemon \
    libnss-mdns \
    tesseract-ocr \
    tesseract-ocr-deu \
    tesseract-ocr-eng
```

Danach kannst du das Skript direkt starten:

```bash
python3 vectro.py
```

> **Demo-Modus:** Falls beim Start kein physischer Scanner angeschlossen ist, wechselt Vectro Scan automatisch in einen Demo-Modus, sodass die Benutzeroberfläche und alle Funktionen getestet werden können.

## 📦 Enthaltene Abhängigkeiten

Das Debian-Paket (`vectro`) nutzt ausschließlich offizielle Pakete aus den Debian-/Ubuntu-Repositories:

* **Python & GUI:** `python3`, `python3-pyqt6`
* **Scanner-Anbindung & Netzwerk-Erkennung:** `python3-sane`, `libsane1`, `sane-utils`, `sane-airscan`, `avahi-daemon`, `libnss-mdns`
* **Bildverarbeitung & PDF:** `python3-numpy`, `python3-opencv`, `python3-pil`, `python3-pypdf`
* **Texterkennung (OCR):** `tesseract-ocr`, `tesseract-ocr-deu`, `tesseract-ocr-eng`

## 📖 Bedienung im Überblick

1. **Profil & Scanner wählen:**
   * Wähle oben links ein passendes **Scan-Profil** (z. B. *Dokument (PDF + OCR)* oder *Dokument (ADF Doppelseitig / Duplex)*).
   * Unter **Hardware** wird dein Scanner (bevorzugt `eSCL` bei Netzwerkgeräten) automatisch ausgewählt. Bei Bedarf kannst du hier jederzeit auf einen anderen Scanner (z. B. USB-Flachbettscanner) wechseln.
2. **Vorschau & Bereich festlegen (bei Flachbett):**
   * Klicke auf **1. Vorschau scannen**.
   * Ziehe bei Bedarf mit der Maus einen Auswahlrahmen auf der Vorschau auf.
3. **Seiten erfassen:**
   * Klicke auf **2. Seite / Stapel erfassen**.
   * Alle gescannten Seiten erscheinen rechts in der **Seitenübersicht**. Über einen Rechtsklick auf ein Vorschaubild lassen sich einzelne Seiten um 90° drehen oder löschen.
4. **Dokument speichern:**
   * Klicke auf **3. Dokument speichern**, wähle das gewünschte Format (`PDF`, `JPG` oder `PNG`) und den Speicherort. Bei aktivierter OCR-Option wird automatisch ein durchsuchbares PDF erstellt.

## ⚙️ Konfiguration & Pfade

* **Benutzerdefinierte Profile:** Werden unter `~/.config/scanner_app/profiles.json` gespeichert.
* **Icons:** Werden systemweit unter `/usr/share/pixmaps/` (bzw. lokal unter `./icons/`) gesucht:
  * `vectro-preview.png`
  * `vectro-add.png`
  * `vectro-save.png`
  * `vectro-reset.png`
  * `vectro-quit.png`

## 🛠️ Fehlerbehebung

* **Netzwerkscanner wird nicht als `eSCL` gefunden:**
  Prüfe im Terminal mit `scanimage -L`, ob der Scanner erkannt wird und der Dienst `avahi-daemon` läuft (`systemctl status avahi-daemon`). Stelle außerdem sicher, dass mDNS/Avahi (UDP Port 5353) sowie HTTP/HTTPS im lokalen Netzwerk nicht durch eine Firewall blockiert werden.
* **OCR schlägt fehl:**
  Prüfe im Terminal mit `tesseract --list-langs`, ob die Sprachpakete `deu` und `eng` korrekt installiert sind.
