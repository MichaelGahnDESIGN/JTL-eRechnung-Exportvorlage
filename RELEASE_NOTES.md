## JTL eRechnung Exportvorlage 1.0.1

Korrigierte XRechnungs-Exportvorlage für JTL-Wawi im Format XRechnung 3.0 CII / UN/CEFACT.

### Enthalten

- Importierbares `.vlg`-Vorlagenpaket und vollständiger DotLiquid-Code als `.txt`.
- Korrigierte Preisbezugsmenge, Positionsrundung und Rabattbehandlung.
- Verarbeitung fehlender optionaler Werte ohne den zuvor aufgetretenen Parameteranzahlkonflikt.
- Überarbeitete README mit MGD-Banner, Schnellstart, Download-Links und aufklappbaren Detailabschnitten.
- Schritt-für-Schritt-Anleitung für Backup, Import, manuelles Einfügen, XML-Export und Validierung.
- Impressum, MIT-Lizenz für eigene Beiträge und Hinweise zur JTL-Herkunft.
- Rote Warnbox zur Nutzung auf eigene Gefahr mit Kontakt zu gegebenenfalls kostenpflichtigem Support durch Michael Gahn DESIGN.

### Prüfstand

Zwei echte JTL-Exportbelege wurden lokal erfolgreich gegen XML-Schema, EN 16931 und XRechnung 3.0.2 geprüft. Eine erzeugte Beispielrechnung wurde am 12.12.2026 zusätzlich im [service-bw-Validator](https://erechnungsvalidator.service-bw.de) als konform bewertet, ohne Fehler und Warnungen. Zusätzlich wurden **drei weitere erfolgreiche Praxistests von Kunden zurückgemeldet**. Dabei kamen unter anderem Online-Prüfwerkzeuge, darunter der [E-Rechnungs-Validator von munich enterprise](https://www.munich-enterprise.com/e-rechnung-validator), sowie **Lexware** zum Einsatz. Insgesamt sind damit **fünf erfolgreiche Praxistests** dokumentiert: zwei direkt geprüfte Exportbelege und drei weitere Tests laut Kundenrückmeldung. Die drei zusätzlichen Kundentests beruhen auf Rückmeldungen und wurden hier nicht anhand vollständiger Prüfberichte nachgeprüft. Die konkrete Lexware-Produktvariante und Version wurden nicht dokumentiert.

Zusätzlich wurden 16 simulierte Fälle geprüft. Das ist keine Zertifizierung sämtlicher Rechnungsfälle oder Wawi-Versionen.

### Installation

Zuerst die bisherige Vorlage in JTL als `.vlg` sichern. Danach das Vorlagenpaket importieren oder den vollständigen Textcode in den Hauptbereich der Exportvorlage einfügen. Die ausführliche Anleitung steht in der [README](https://github.com/MichaelGahnDESIGN/JTL-eRechnung-Exportvorlage/blob/v1.0.1/README.md).

[Vorlagenpaket herunterladen](https://github.com/MichaelGahnDESIGN/JTL-eRechnung-Exportvorlage/raw/refs/tags/v1.0.1/vorlagen/JTL-Wawi-XRechnung-MGD-v1.vlg) · [Vorlagencode herunterladen](https://github.com/MichaelGahnDESIGN/JTL-eRechnung-Exportvorlage/raw/refs/tags/v1.0.1/vorlagen/JTL-Wawi-XRechnung-MGD-v1.txt)

Die Vorlagendateien sind gegenüber MGD v1 unverändert; 1.0.1 aktualisiert die Veröffentlichungs- und Versionsdokumentation.