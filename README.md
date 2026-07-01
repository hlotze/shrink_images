# shrink_images

Ein Bash-Script zur Optimierung von Bildern für Buchprojekte. Verkleinert PNG-, JPG-, JPEG- und GIF-Dateien und speichert sie als JPEG im Zielverzeichnis mit gleicher Unterordnerstruktur.

## Übersicht

**shrink_images** ist speziell für illustrierte Buchprojekte konzipiert. Es konvertiert verschiedene Bildformate zu komprimierten JPEG-Dateien und reduziert dabei die Dateigröße erheblich, während die visuelle Qualität für Buchillustrationen erhalten bleibt.

### Besonderheiten

- **Qualitätsoptimiert für Buchdruck**: Standardmäßig Qualität 65 (Farbe) bzw. 55 (Graustufen)
- **Intelligentes Resizing**: Bilder werden auf max. 1600 Pixel Breite begrenzt, kleinere Bilder bleiben unverändert
- **EXIF-Ausrichtung**: Wird automatisch angewendet
- **Transparenz-Handling**: Transparente Flächen werden vor der JPEG-Konvertierung weiß hinterlegt
- **Farbraumoptimierung**: sRGB für Farbbilder, Rec709Luminance für Graustufen
- **GIF-Support**: Bei animierten GIFs wird nur das erste Einzelbild verwendet
- **Trockenlauf-Modus**: Mit `--dry-run` können Sie die Ersparnis vorher prüfen

## Voraussetzungen

Das Script benötigt **ImageMagick** (Befehl: `magick`).

### Installation

**macOS (Homebrew)**:
```bash
brew install imagemagick
```

**Ubuntu / Debian**:
```bash
sudo apt install imagemagick
```

**Fedora**:
```bash
sudo dnf install ImageMagick
```

## Installation des Scripts

### Systemweit installieren

Das Script sollte in ein Verzeichnis kopiert werden, das sich im Shell-Suchpfad (`PATH`) befindet.

**macOS**:
```bash
# Mit Homebrew-konventionen
sudo cp shrink_images /usr/local/bin/
sudo chmod +x /usr/local/bin/shrink_images
```

**Linux (Ubuntu/Debian)**:
```bash
sudo cp shrink_images /usr/local/bin/
sudo chmod +x /usr/local/bin/shrink_images
```

**Linux (Fedora/RHEL)**:
```bash
sudo cp shrink_images /usr/local/bin/
sudo chmod +x /usr/local/bin/shrink_images
```

Nach der Installation können Sie das Script einfach von überall aufrufen:
```bash
shrink_images -i bilder -o bilder_optimiert
```

### Lokal installieren (ohne sudo)

Wenn Sie keine Administratorrechte haben, können Sie das Script lokal in einem benutzerdefinierten Verzeichnis installieren:

```bash
# Lokales Bin-Verzeichnis erstellen
mkdir -p ~/.local/bin

# Script kopieren
cp shrink_images ~/.local/bin/

# Ausführbar machen
chmod +x ~/.local/bin/shrink_images

# Den Pfad zur PATH-Umgebungsvariable hinzufügen (in ~/.bashrc oder ~/.zshrc)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Nach dieser Konfiguration können Sie das Script wie ein systemweit installiertes Programm nutzen.

### Direkter Aufruf

Alternativ können Sie das Script auch direkt von seinem Speicherort aufrufen:
```bash
/path/to/shrink_images -i bilder -o bilder_optimiert

# Oder im Repository-Verzeichnis:
./shrink_images -i bilder -o bilder_optimiert
```

## Installation der Manpage

Die Manpage-Datei `shrink_images.1` kann in ein Manpage-Verzeichnis des Systems kopiert werden, damit sie mit `man shrink_images` verfügbar ist.

### Systemweit installieren

**macOS**:
```bash
sudo cp shrink_images.1 /usr/local/share/man/man1/
```

**Linux (Ubuntu/Debian)**:
```bash
sudo cp shrink_images.1 /usr/share/man/man1/
```

**Linux (Fedora/RHEL)**:
```bash
sudo cp shrink_images.1 /usr/share/man/man1/
```

Nach der Installation kann die Manpage mit folgendem Befehl angezeigt werden:
```bash
man shrink_images
```

### Lokal installieren (ohne sudo)

Wenn Sie keine Administratorrechte haben, können Sie die Manpage auch lokal installieren:

```bash
# Lokales Manpage-Verzeichnis erstellen
mkdir -p ~/.local/share/man/man1

# Manpage kopieren
cp shrink_images.1 ~/.local/share/man/man1/

# Den Pfad zur MANPATH-Umgebungsvariable hinzufügen (in ~/.bashrc oder ~/.zshrc)
echo 'export MANPATH="$HOME/.local/share/man:$MANPATH"' >> ~/.zshrc
source ~/.zshrc
```

Danach können Sie die lokale Manpage mit `man shrink_images` abrufen.

## Verwendung

### Grundlegende Syntax

```bash
shrink_images -i QUELLVERZEICHNIS -o ZIELVERZEICHNIS [OPTIONEN]
```

### Optionen

| Option | Langform | Beschreibung |
|--------|----------|-------------|
| `-i DIR` | `--input DIR` | **Erforderlich**: Eingangsverzeichnis mit den zu verarbeitenden Bildern |
| `-o DIR` | `--output DIR` | **Erforderlich**: Ausgabeverzeichnis (darf nicht innerhalb des Quellverzeichnisses liegen) |
| `-f MASKE` | `--filter MASKE` | Nur Dateinamen verarbeiten, die zur Shell-Maske passen (mehrfach verwendbar) |
| `-x MASKE` | `--exclude MASKE` | Dateinamen ausschließen, die zur Shell-Maske passen (mehrfach verwendbar) |
| `-r GEOMETRIE` | `--resize GEOMETRIE` | ImageMagick-Resize-Geometrie (Standard: `1600x>`) |
| `-g` | `--grayscale` | Graustufen-Modus (Rec709Luminance, Gamma 0.85, Qualität 55) |
| `-n` | `--dry-run` | Probelauf: Berechnet erwartete Dateigröße und Ersparnis, legt aber keine Dateien an |
| `-h` | `--help` | Hilfe anzeigen |

### Standardwerte

**Farbmodus (Standard)**:
- Farbraum: sRGB
- JPEG-Qualität: 65

**Graustufenmodus** (`-g` / `--grayscale`):
- Farbraum: Rec709Luminance
- Gamma: 0.85
- JPEG-Qualität: 55

**Resize-Geometrie**: `1600x>` (max. 1600 Pixel breit, ohne Hochskalieren kleinerer Bilder)

### Einsparung mit default Werten

Das Beispiel in examples/ zeigt bei ausreichender Qualität ein Einsparung von > 90 % 

- 📦 Originalgröße : 3.22 MB
- 🗜️  Neue Größe   : 295.08 KB
- 💾 Ersparnis     : 2.94 MB
- 📉 Reduktion     : 91.1 %

## Beispiele

### Einfache Verwendung
```bash
shrink_images -i bilder -o bilder_optimiert
```

### Mit benutzerdefinierten Dimensionen
```bash
# Breite auf max. 1200 Pixel begrenzen
shrink_images -i bilder -o bilder_optimiert --resize '1200x>'

# Proportionales Einpassen in 1200×800 Rahmen
shrink_images -i bilder -o bilder_optimiert -r '1200x800'

# Proportionales Einpassen in 1920×1080, ohne Hochskalieren
shrink_images -i bilder -o bilder_optimiert -r '1920x1080>'
```

### Mit Filtern
```bash
# Nur JPG-Dateien verarbeiten
shrink_images -i bilder -o out -f '*.jpg'

# JPG und PNG verarbeiten
shrink_images -i bilder -o out -f '*.jpg' -f '*.png'

# Nur Dateien, die mit "sw_" beginnen
shrink_images -i bilder -o out -f 'sw_*'

# Nur Dateien, die "Rigi" enthalten
shrink_images -i bilder -o out -f '*Rigi*'

# Alle außer Vorschaubildern
shrink_images -i bilder -o out -x '*_thumb*'

# Nur JPG, aber keine "sw_"-Bilder
shrink_images -i bilder -o out -f '*.jpg' -x 'sw_*'
```

### Probelauf und Graustufen
```bash
# Erst testen, um die erwartete Ersparnis zu prüfen
shrink_images -i bilder -o bilder_optimiert --dry-run

# Graustufen-Ausgabe
shrink_images -i bilder -o out --grayscale
```

## Resize-Geometrie (ImageMagick)

Die Geometrie verwendet das Format `BREITExHÖHE` mit optionalen Operatoren:

| Operator | Bedeutung |
|----------|-----------|
| `>` | Verhindert Hochskalieren kleinerer Bilder. Beispiel: `1200x800>` |
| `!` | Erzwingt exakt die angegebene Breite und Höhe (kann zu Verzerrungen führen) |
| (kein Operator) | Skaliert das Bild proportional, um es in den Rahmen einzupassen |

**Beispiele**:
- `1600x>` – Max. 1600 Pixel breit, kein Hochskalieren
- `1200x800` – Proportional in 1200×800 Rahmen einpassen
- `1920x1080!` – Exakt 1920×1080 Pixel (ggf. verzerrt)

## Tipps

✓ **Empfehlung**: Führen Sie zuerst einen `--dry-run` durch, um die erwartete Platzersparnis zu prüfen, bevor Sie das Script produktiv einsetzen.

✓ Masken bei Filtern sollten in einfache Anführungszeichen gesetzt werden, um vorzeitige Shell-Expansion zu vermeiden.

✓ Das Zielverzeichnis darf sich nicht innerhalb des Quellverzeichnisses befinden.

## Help-Auszug

```
📚 shrink_images - für illustrierte Buchprojekte

Verkleinert PNG-, JPG-, JPEG- und GIF-Dateien und speichert sie als JPEG,
im Zielverzeichnis mit gleicher Unterordnerstruktur.
Standardmäßig in Farbe mit sRGB-Farbraum und Qualität 65, optional als
Graustufen mit Rec709Luminance und Qualität 55.
Die Ausgabequalität ist bewusst moderat gewählt, um die Dateigröße
deutlich zu reduzieren, während die visuelle Qualität für Buchillustrationen
erhalten bleibt. Standardmäßig wird die maximale Breite auf 1600 Pixel
begrenzt; kleinere Bilder werden nicht hochskaliert. Die Resize-Geometrie
kann über eine Option angepasst werden.
Die EXIF-Ausrichtung wird angewendet, transparente Flächen werden vor der
JPEG-Konvertierung weiß hinterlegt und bei animierten GIFs wird nur das erste
Einzelbild verwendet.
```

## Manpage

Vollständige Dokumentation (auch im System verfügbar mit `man shrink_images`):

```
SHRINK_IMAGES(1)                Dienstprogramme                SHRINK_IMAGES(1)

NAME
    shrink_images - Bilder verkleinern und als JPEG speichern

SYNOPSIS
    shrink_images -i QUELLVERZEICHNIS -o ZIELVERZEICHNIS [OPTIONEN]

BESCHREIBUNG
    shrink_images verarbeitet PNG-, JPG-, JPEG- und GIF-Dateien aus einem
    Quellverzeichnis und speichert sie als JPEG im Zielverzeichnis.
    Die Unterordnerstruktur bleibt erhalten.

    Standardmäßig werden Farbbilder im sRGB-Farbraum mit JPEG-Qualität 65
    erzeugt. Im Graustufenmodus werden Rec709Luminance, Gamma 0.85 und
    JPEG-Qualität 55 verwendet.

    Die Ausgabequalität ist bewusst moderat gewählt, um die Dateigröße
    deutlich zu reduzieren und zugleich die visuelle Qualität für
    Buchillustrationen zu erhalten.

    Die voreingestellte Resize-Geometrie ist 1600x>.
    Damit wird die Breite auf höchstens 1600 Pixel begrenzt, ohne kleinere
    Bilder hochzuskalieren. Eine andere ImageMagick-Geometrie kann mit
    -r oder --resize angegeben werden.

    Die EXIF-Ausrichtung wird angewendet. Transparente Flächen werden vor der
    JPEG-Konvertierung weiß hinterlegt. Bei animierten GIF-Dateien wird
    nur das erste Einzelbild verarbeitet.

OPTIONEN
    -i DIR, --input DIR
        Quellverzeichnis mit den zu verarbeitenden Bildern. Diese Option ist
        erforderlich.

    -o DIR, --output DIR
        Zielverzeichnis für die erzeugten JPEG-Dateien. Diese Option ist
        erforderlich. Das Zielverzeichnis darf nicht innerhalb des
        Quellverzeichnisses liegen.

    -f MASKE, --filter MASKE
        Nur Dateinamen verarbeiten, die zur angegebenen Shell-Maske passen.
        Die Option kann mehrfach angegeben werden. Masken sollten in einfache
        Anführungszeichen gesetzt werden, damit die Shell sie nicht vorzeitig
        auflöst.

    -x MASKE, --exclude MASKE
        Dateinamen ausschließen, die zur angegebenen Shell-Maske passen.
        Die Option kann mehrfach angegeben werden.

    -r GEOMETRIE, --resize GEOMETRIE
        ImageMagick-Geometrie für die Größenänderung.
        Der Standardwert ist 1600x>.
        Das Seitenverhältnis bleibt erhalten, sofern die Geometrie nicht den
        Operator ! enthält.

    -g, --grayscale
        Graustufenmodus mit Rec709Luminance, Gamma 0.85 und JPEG-Qualität 55
        verwenden.

    -n, --dry-run
        Probelauf durchführen. Die erwarteten Dateigrößen und die Ersparnis
        werden berechnet, aber es werden keine Dateien oder Verzeichnisse
        angelegt.

    -h, --help
        Kurzhilfe anzeigen und das Programm beenden.
```

## Lizenz und Autor

**Autor**: hlotze@yahoo.com

**Lizenz**: MIT License

Script zur Bildoptimierung für Buchprojekte.

```
MIT License

Copyright (c) 2026 hlotze

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
