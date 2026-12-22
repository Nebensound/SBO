# SBO – Schmalspurbahn-Ordnungswerk

**Technische Spezifikation für Planung, Bau und Betrieb von Schmalspur-Bahnen**

## Was ist SBO?

SBO ist eine private, offene technische Spezifikation für eine Schmalspurbahn mit **287 mm** Spurweite, also Normalspur im Maßstab 1:5. Sie fasst in einem Dokument zusammen:

* **Grundlagen:** Begriffe, Klassen, Lasten und Sicherheiten
* **Strecke:** Spurweite, Bögen, Steigung, Schiene, Schwellen und Bettung
* **Fahrzeuge:** Räder, Fahrgestell, Bremse und Lokomotive
* **Betrieb und Prüfung:** Bedienung, Prüfungen und Verschleißgrenzen

Jede technische Angabe trägt einen Reifegrad: festgelegt, Arbeitswert oder offen.

## 📖 Dokumentation

Die vollständige, aktuelle Dokumentation finden Sie hier:

### **→ [nebensound.github.io/SBO](https://nebensound.github.io/SBO/)**


## 📦 Downloads

PDF-Versionen der Spezifikationen können Sie bei den [Releases](../../releases) herunterladen.

## 📋 Versionierung

Das Projekt folgt [Semantic Versioning](https://semver.org/lang/de/). Änderungen stehen in der Änderungshistorie im Anhang des Dokuments.

## 🏗️ Für Entwickler

Dieses Repository enthält die AsciiDoc-Quelldateien. Die Struktur:

```
docs/
├── chapters/              # Kapitel 1 bis 16 und Anhänge
└── specs/sbo-287/
    ├── sbo-287.adoc       # Hauptdatei, bindet alle Kapitel ein
    ├── attributes.adoc    # alle Zahlenwerte
    └── images/            # Zeichnungen als SVG
```

### Lokal bauen

```bash
# HTML Preview
asciidoctor docs/specs/sbo-287/sbo-287.adoc

# PDF
asciidoctor-pdf docs/specs/sbo-287/sbo-287.adoc -o sbo-287.pdf
```

### GitHub Actions

* **Push/PR:** Testet Build-Fähigkeit
* **Release:** Baut PDFs und publiziert auf GitHub Pages

## ⚖️ Rechtliches

Private technische Spezifikation ohne rechtliche Bindung. Nutzung auf eigenes Risiko. Keine Gewährleistung, keine Haftung.

