# Modul_114

# README – Modul Daten codieren, komprimieren und verschlüsseln

Dieses Repository enthält die Zusammenfassungen und Lerninhalte zum Modul über:

- **Daten codieren**
- **Daten komprimieren**
- **Daten verschlüsseln (Kryptografie)**

Das Ziel des Moduls ist es, zu verstehen, **wie Daten dargestellt, gespeichert, übertragen, verkleinert und geschützt werden**.

---

## Inhalte des Moduls

### 1. Grundlagen der Datendarstellung

- Bit, Byte
- SI- und IEC-Präfixe (kB vs. KiB)
- Parallele und serielle Datenübertragung
- Taktsignal (Data-Clock)
- Zahlensysteme BIN, DEZ, HEX
- Binär addieren, Data Overflow
- 2er-Komplement (negative Zahlen)
- Fliesskommazahlen
- Datentypen und Wertebereiche
- Speicherberechnung mit Adress- und Datenbus
- Dateisystem, Clustergrösse

---

### 2. Zeichencodierungen

- ASCII, ANSI, ISO 8859-x
- Unicode
- UTF-8 und UTF-16
- Byte Order, BOM

---

### 3. Daten komprimieren (verlustlos)

- Morsecode (Grundprinzip)
- Huffman-Code
- RLE / RLC (Run Length Encoding)
- LZW (Lempel-Ziv-Welch)
- BWT (Burrows-Wheeler-Transformation)
- ZIP und Effizienz

---

### 4. Bilder codieren und komprimieren

- DPI und PPI
- Farbsysteme: RGB, CMYK, YCbCr
- RGB → Graustufen (Luminanz)
- Rastergrafik vs. Vektorgrafik
- Bildformate: JPG, GIF, PNG, WEBP, SVG, TIF
- Alphakanal / Transparenz
- JPG-Komprimierung mit DCT (8×8-Blöcke, Blockartefakte)
- Subsampling
- Intraframe-Komprimierung

---

### 5. Video und Audio

- Videonormen (720p, 1080p, fps, interlaced/progressiv)
- Unkomprimierten Speicherbedarf berechnen
- Interframe-Komprimierung
- GOP-Sequenz, Differenzbilder
- Analog-Digital-Wandlung
- Audiosampling (Hz, Bittiefe, Kanäle)

---

### 6. Kryptografie – Symmetrisch

- Rotationschiffre (Caesar)
- Vigenère
- XOR
- AES (qualitativ)
- Problem des Schlüsseltauschs
- Schlüsselanzahl

---

### 7. Kryptografie – Asymmetrisch

- Diffie-Hellman (Schlüsseltausch)
- RSA
- Hybride Verfahren (RSA + AES)
- Digitale Signatur
- Hashfunktionen und Sicherheit

---

### 8. Zertifikate und Vertrauen

- Web of Trust (OpenPGP)
- PKI / X.509 (S/MIME)
- CA, RA, VA
- Validierungsarten (DV, OV, EV)
- HTTPS, TLS, Zertifikatsprüfung im Browser

---

### 9. Praktische Werkzeuge

- CrypTool 1
- gpg4win / GnuPG
- Kleopatra (Schlüsselverwaltung, Signieren, Verschlüsseln)
- Grundlagen E-Mail (SMTP, POP3, IMAP)

---

## Prüfungen

### Prüfung Nr. 1 – Daten codieren & komprimieren
- Zahlensysteme, Binärrechnung
- Codierungen
- Komprimierungsverfahren
- Speicherberechnungen

### LB2 – Bilder, Video, Audio
- Farbsysteme, DPI/PPI
- Bild- und Videoformate
- Komprimierungsarten
- Speicherbedarf berechnen

### LB3 – Kryptografie
- Symmetrisch / Asymmetrisch
- Hash, Signatur
- PKI, Web of Trust
- Praktische Anwendung mit Kleopatra

---

## Ziel

Nach diesem Modul kannst du:

- Daten korrekt darstellen und umrechnen
- Speicherbedarf berechnen
- Bilder, Videos und Texte effizient komprimieren
- Verschlüsselungsverfahren verstehen und anwenden
- Zertifikate und HTTPS einordnen
- Mit OpenPGP praktisch arbeiten
