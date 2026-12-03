# AES Crypto Tool

**AES Crypto Tool v1.4.5** ist ein Python-basiertes Werkzeug zur
Verschlüsselung und Entschlüsselung von Dateien, Ordnerinhalten und
Texten. Es bietet eine grafische Oberfläche (Tkinter) sowie einen
Kommandozeilenmodus.

Die Dateiverschlüsselung verwendet ein chunk-basiertes Format
(AESCRYPT3). Das ältere AESCRYPT2-Format wird weiterhin zum
Entschlüsseln unterstützt. Die Textverschlüsselung verwendet AESCRYPT2
und gibt die verschlüsselten Daten als Base64-Text aus.

> **Versionshinweis:** Diese README beschreibt den bereitgestellten
> Quellcode mit `APP_VERSION = "1.4.5"`.

## Funktionen

### Dateiverschlüsselung

-   Einzelne Dateien oder ganze Ordner zur Verarbeitung hinzufügen.
-   Dateien per Drag & Drop hinzufügen, sofern `tkinterdnd2` installiert
    ist.
-   Automatische Auswahl des Vorgangs anhand der Dateiendung:
    -   Dateien ohne `.enc` werden verschlüsselt.
    -   Dateien mit `.enc` werden entschlüsselt.
-   Fortschrittsanzeige mit aktueller Datei und Prozentangabe.
-   Laufende Verarbeitung kann angehalten werden.
-   Optionales Löschen der Quelldatei nach erfolgreicher Verarbeitung.
-   Optionale Tarnung des Dateinamens durch einen zufälligen Namen mit
    `.enc`-Endung.
-   Bereits vorhandene Zieldateien werden nicht überschrieben;
    stattdessen wird ein freier Konfliktname verwendet.

### Textverschlüsselung

-   Klartext eingeben und verschlüsseln.
-   Base64-kodierten AESCRYPT2-Text einfügen und entschlüsseln.
-   Die Anwendung erkennt anhand des dekodierten Formats automatisch, ob
    der eingegebene Text verschlüsselt ist.
-   Ergebnis in die Zwischenablage kopieren.
-   Beim Kopieren wird die Zwischenablage nach 60 Sekunden geleert,
    sofern ihr Inhalt bis dahin nicht verändert wurde.
-   Eingabe, Ausgabe und Passwort können über „Felder leeren"
    zurückgesetzt werden.

## Screenshots

Die Textansicht besteht aus drei nebeneinanderliegenden Bereichen:
Eingabetext links, Schaltfläche „Ver-/Entschlüsseln" in der Mitte und
Ergebnis rechts. Das Passwortfeld befindet sich oberhalb; die
Aktionsschaltflächen liegen darunter.

Lege die beiden aufgenommenen Programm-Screenshots im Repository unter
`screenshots/` ab, damit GitHub sie hier anzeigen kann:

  Ansicht                Datei
  ---------------------- -----------------------------------------
  Dateiverschlüsselung   `screenshots/dateiverschluesselung.png`
  Textverschlüsselung    `screenshots/textverschluesselung.png`

``` markdown
![Dateiverschlüsselung](screenshots/dateiverschluesselung.png)

![Textverschlüsselung](screenshots/textverschluesselung.png)
```

## Kryptografische Details

### Verwendete Verfahren

-   **Verschlüsselung:** AES-256-GCM
-   **Schlüsselableitung:** scrypt
-   **Salt:** 16 Byte, zufällig erzeugt
-   **GCM-Nonce:** 12 Byte
-   **Authentifizierungs-Tag:** 16 Byte
-   **Textkodierung:** UTF-8; Text-Chiffretext wird Base64-kodiert
    ausgegeben.

Der AES-Schlüssel hat eine Länge von 32 Byte. Für neu erzeugte Daten
gelten standardmäßig folgende scrypt-Parameter:

  Parameter          Standardwert
  ---------------- --------------
  `N`                      `2^16`
  `r`                         `8`
  `p`                         `1`
  Schlüsselgröße          32 Byte

Die Implementierung prüft scrypt-Parameter aus Dateiköpfen gegen
definierte Ressourcen-Obergrenzen, um übermäßig hohe Parameterwerte
abzuweisen.

### AESCRYPT3 -- Dateiformat

Neue Dateien werden im chunk-basierten Format **AESCRYPT3** gespeichert.
Die aktuelle Implementierung schreibt Header-Version 2; sie kann
außerdem AESCRYPT3-Header-Version 1 lesen.

Der Header enthält:

  Feld                           Länge
  -------------------------- ---------
  Magic (`AESCRYPT3`)           9 Byte
  Formatversion                 1 Byte
  Salt                         16 Byte
  Basis-Nonce                  12 Byte
  Chunk-Größe                   4 Byte
  Ursprüngliche Dateigröße      8 Byte
  Anzahl der Daten-Chunks       8 Byte
  scrypt `N` (Version 2)        4 Byte
  scrypt `r` (Version 2)        4 Byte
  scrypt `p` (Version 2)        4 Byte

Mehrbyte-Zahlen werden in Big-Endian-Reihenfolge gespeichert. Bei
Header-Version 1 fehlen die drei scrypt-Felder; zum Lesen werden die
festgelegten Standardwerte verwendet. Bei Header-Version 2 sind die
tatsächlich verwendeten scrypt-Parameter im Header enthalten.

Auf den Header folgen authentifizierte Records:

1.  **Metadaten-Record (Index 0):** enthält die Länge des ursprünglichen
    Dateinamens als 4-Byte-Big-Endian-Wert, gefolgt vom
    UTF-8-Dateinamen.
2.  **Daten-Records (Index 1 bis n):** enthalten die Datei in Chunks.
    Die Standard-Chunk-Größe beträgt 1 MiB.

Jeder Record besteht aus:

  Feld                              Länge
  ---------------------------- ----------
  Chunk-Index                      8 Byte
  Klartextgröße                    4 Byte
  Chiffretextgröße                 4 Byte
  Chiffretext                    variabel
  GCM-Authentifizierungs-Tag      16 Byte

Die Nonce eines Chunks wird aus den ersten 8 Byte der Basis-Nonce und
dem 4-Byte-Chunk-Index gebildet. Als Additional Authenticated Data (AAD)
werden der vollständige Header, der Chunk-Index und die Klartextgröße
verwendet. Dadurch sind Header- und Record-Metadaten an die
Authentifizierung gebunden.

Die Implementierung prüft unter anderem Chunk-Reihenfolge, Chunk-Größen,
erwartete Chunk-Anzahl, Dateigröße und zusätzliche Daten am Dateiende.
Unvollständige oder manipulierte Daten werden zurückgewiesen.

### AESCRYPT2 -- Legacy-Format und Textformat

AESCRYPT2 bleibt für die Abwärtskompatibilität erhalten.

Der AESCRYPT2-Header besteht aus:

  Feld                      Länge
  --------------------- ---------
  Magic (`AESCRYPT2`)      9 Byte
  Versionsbyte             1 Byte
  Salt                    16 Byte
  Nonce                   12 Byte

Bei der Textverschlüsselung wird der UTF-8-Klartext mit AES-256-GCM
verschlüsselt. Der Header wird als AAD authentifiziert. Gespeichert bzw.
ausgegeben wird:

`Header || Chiffretext || Authentifizierungs-Tag`

Die gesamte Bytefolge wird Base64-kodiert. Beim Entschlüsseln werden
Zeilenumbrüche im Base64-Eingabetext ignoriert.

Bei AESCRYPT2-Dateien wird zusätzlich der ursprüngliche Dateiname
verschlüsselt im Datenbereich gespeichert: 4 Byte Längenangabe (Big
Endian), danach der UTF-8-Dateiname und anschließend der Dateiinhalt.
Der Header wird als AAD authentifiziert.

Die Dateientschlüsselung erkennt AESCRYPT3 und AESCRYPT2 anhand des
Magic-Werts automatisch.

## Sicherheit und Dateiverarbeitung

-   Jede Verschlüsselung erzeugt einen neuen zufälligen Salt und eine
    neue Nonce.
-   AES-GCM bietet Vertraulichkeit und
    Integritäts-/Authentizitätsschutz. Falsche Passwörter oder
    veränderte Daten führen zu einem Authentifizierungsfehler.
-   Bei AESCRYPT3 wird die Datei in Chunks verarbeitet, statt die
    gesamte Datei auf einmal in den Arbeitsspeicher zu laden.
-   Bei der Entschlüsselung werden Daten zunächst in eine temporäre
    Datei geschrieben. Die endgültige Ausgabedatei wird erst nach
    erfolgreicher Authentifizierungsprüfung installiert.
-   Temporäre Ausgabedateien werden bei Fehlern entfernt.
-   Die Installation der Ausgabedatei erfolgt ohne Überschreiben einer
    bereits vorhandenen Datei.
-   Symlinks werden bei der Dateisammlung übersprungen; Eingabedateien
    werden mit zusätzlichen Prüfungen geöffnet.
-   Vor der Dateiverschlüsselung wird eine Momentaufnahme erstellt.
    Änderungen an der Quelldatei während der Verarbeitung werden erkannt
    und führen zum Verwerfen der Ausgabe.
-   Das optionale Löschen des Originals prüft vor dem Löschen, ob die
    Quelldatei seit Beginn der Verarbeitung verändert oder ersetzt
    wurde.

**Wichtig:** Das Passwort ist entscheidend. Es wird nicht in der
verschlüsselten Datei gespeichert. Ohne das korrekte Passwort können die
Daten nicht entschlüsselt werden. Verwende ein langes, einzigartiges
Passwort und bewahre es sicher auf.

## Installation

### Voraussetzungen

-   Python 3
-   `cryptography`
-   `Pillow`
-   Tkinter (bei vielen Python-Installationen enthalten)
-   Optional: `tkinterdnd2` für Drag & Drop
-   Optional: `pystray` für das Tray-Symbol (wird im Quellcode unter
    Windows unterstützt)

Installiere die Python-Abhängigkeiten:

``` bash
python -m pip install cryptography Pillow
```

Optionale Pakete:

``` bash
python -m pip install tkinterdnd2 pystray
```

Unter Linux muss Tkinter gegebenenfalls zusätzlich über den Paketmanager
der Distribution installiert werden.

## Start

### Grafische Oberfläche

``` bash
python main.py
```

Die Anwendung öffnet das Fenster mit den Tabs **Dateien / Ordner** und
**Text Verschlüsselung**.

### Kommandozeile

Wird `main.py` mit Argumenten gestartet, wird der CLI-Modus verwendet.
Das Passwort wird interaktiv abgefragt oder -- bei nicht-interaktiver
Eingabe -- über stdin gelesen.

Hilfe anzeigen:

``` bash
python main.py --help
```

Version anzeigen:

``` bash
python main.py --version
```

Datei oder Ordner verarbeiten:

``` bash
python main.py /pfad/zur/datei.pdf
python main.py /pfad/zum/ordner
```

Text verschlüsseln:

``` bash
python main.py --text "Vertraulicher Text"
```

Text entschlüsseln:

``` bash
python main.py --text "BASE64_CHIFFRETEXT" --decrypt
```

Optionale Parameter:

  -----------------------------------------------------------------------
  Parameter                           Bedeutung
  ----------------------------------- -----------------------------------
  `-t`, `--text`                      Text zur Ver- oder Entschlüsselung

  `-d`, `--decrypt`                   Text entschlüsseln

  `--delete`                          Quelldatei nach erfolgreicher
                                      Verarbeitung löschen

  `--enc-name`                        Zufälligen Dateinamen für
                                      verschlüsselte Dateien verwenden

  `--version`                         Programmversion anzeigen
  -----------------------------------------------------------------------

Bei Dateioperationen wird anhand der Endung `.enc` automatisch zwischen
Ver- und Entschlüsselung unterschieden. `--decrypt` ist laut
CLI-Implementierung für den Textmodus vorgesehen.

## Projektstruktur

Die bereitgestellte Implementierung ist in `main.py` enthalten. Sie
umfasst:

-   kryptografische Hilfsfunktionen und Schlüsselableitung,
-   AESCRYPT2-Textverschlüsselung,
-   AESCRYPT2-Legacy-Entschlüsselung,
-   AESCRYPT3-Dateiverschlüsselung und -entschlüsselung,
-   GUI mit Tkinter,
-   CLI-Einstiegspunkt.

## Hinweise

-   Die README bezieht sich auf den bereitgestellten Quellcode `main.py`
    mit Version 1.4.5.
-   AESCRYPT2 wird weiterhin gelesen; neu verschlüsselte Dateien
    verwenden AESCRYPT3.
-   Die README beschreibt die implementierten Funktionen und das
    Dateiformat. Sie ist keine unabhängige Sicherheitszertifizierung
    oder Prüfung des Programms.
-   Vor dem Einsatz mit wichtigen Daten sollten Backups vorhanden sein.
