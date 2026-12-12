<!-- MGD-HEADER -->
<p align="center"><a href="https://michael-gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD XRechnung: Exportvorlage für JTL-Wawi" width="100%"></p>

<p align="center">
  <a href="#downloads"><img alt="Version 1.0.1" src="https://img.shields.io/badge/Version-1.0.1-2f6fed"></a>
  <img alt="Format XRechnung 3.0 CII" src="https://img.shields.io/badge/Format-XRechnung%203.0%20CII-0e9aa7">
  <a href="#pruefstand"><img alt="Beispielrechnung: service-bw konform" src="https://img.shields.io/badge/Beispielrechnung-service--bw%20konform-22863a"></a>
  <a href="#lizenz"><img alt="Lizenz eigener Beiträge: MIT" src="https://img.shields.io/badge/Eigene%20Beitr%C3%A4ge-MIT-555"></a>
  <a href="https://michael-gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

<div align="center">

# XRechnung für JTL-Wawi

**Sauber exportieren. Einfach einrichten. Nachvollziehbar prüfen.**

Korrigierte Exportvorlage im Format **XRechnung 3.0 CII / UN/CEFACT**  
von **Michael Gahn DESIGN** · Version **1.0.1**

[**Vorlage herunterladen ↓**](vorlagen/JTL-Wawi-XRechnung-MGD-v1.vlg?raw=true) &nbsp;·&nbsp;
[**Code zum Kopieren**](vorlagen/JTL-Wawi-XRechnung-MGD-v1.txt?raw=true) &nbsp;·&nbsp;
[**Zur Installation**](#installation)

</div>

---

| 🧮 Korrigierte Berechnung | 🛟 Sicherer Wechsel | ✅ Dokumentierte Praxistests |
|:---:|:---:|:---:|
| Preisbezugsmenge, Positionsrabatt<br>und Rundung angepasst | Erst die eigene Vorlage sichern,<br>dann importieren oder Code einfügen | **2 direkt geprüfte Exportbelege**<br>und **3 erfolgreiche Kundenrückmeldungen** |

Eine angepasste JTL-Standardvorlage für deinen Rechnungsalltag: Einzelpreise behalten ihre Genauigkeit, Positionssummen werden mit zwei Nachkommastellen ausgegeben und fehlende optionale Werte werden vor der Textverarbeitung abgefangen.

> [!NOTE]
> **Prüfstand: fünf erfolgreiche Praxistests.** Zwei JTL-Exportbelege wurden direkt gegen XML-Schema, EN 16931 und XRechnung geprüft. Drei weitere erfolgreiche Tests wurden von Kunden zurückgemeldet, unter anderem mit Online-Prüfwerkzeugen, dem [munich enterprise Validator](https://www.munich-enterprise.com/e-rechnung-validator) und **Lexware**. Eine erzeugte Beispielrechnung bestand außerdem am **12.12.2026** den [service-bw-Validator](https://erechnungsvalidator.service-bw.de): **konform, keine Fehler, keine Warnungen**. [Details zum Prüfstand](#pruefstand)

<p align="center">
  <a href="#schnellstart">Schnellstart</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#backup">Backup</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#validieren">Validierung</a> ·
  <a href="#pruefstand">Prüfstand</a> ·
  <a href="#impressum">Impressum</a>
</p>

<a id="schnellstart"></a>
## In vier Schritten zur ersten XML

| Schritt | Was du tust | Anleitung |
|:---:|---|---|
| **01** | Bisherige XRechnungs-Vorlage als `.vlg` sichern | [Backup erstellen](#backup) |
| **02** | MGD-Vorlage importieren oder den vollständigen Code einfügen | [Vorlage installieren](#installation) |
| **03** | Einen vorhandenen Beleg als XML exportieren | [Rechnung ausgeben](#exportieren) |
| **04** | Die fertige XML validieren und das Ergebnis kontrollieren | [Rechnung prüfen](#validieren) |

<a id="downloads"></a>
## Downloads

| Datei | Verwendung |
|---|---|
| [JTL-Wawi-XRechnung-MGD-v1.vlg](vorlagen/JTL-Wawi-XRechnung-MGD-v1.vlg?raw=true) | Vorlagenpaket zum Import in JTL-Wawi |
| [JTL-Wawi-XRechnung-MGD-v1.txt](vorlagen/JTL-Wawi-XRechnung-MGD-v1.txt?raw=true) | Vollständiger DotLiquid-Code für den Hauptbereich der Exportvorlage |
| [SHA256SUMS](SHA256SUMS) | Prüfsummen der beiden Vorlagendateien |
| [CHANGELOG.md](CHANGELOG.md) | Änderungen dieser Veröffentlichung |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | Beschreibung der Version 1.0.1 mit aktuellem Prüfstand |

**Download auf GitHub:** Öffne die gewünschte Datei und klicke bei Bedarf auf **Download raw file**. Alternativ kannst du das gesamte Repository über **Code → Download ZIP** herunterladen und entpacken. Eine `.vlg` bleibt für den JTL-Import unverändert; die Repository-ZIP ist keine JTL-Vorlagendatei.

<details>
<summary><strong>🧩 Alle Korrekturen im Detail</strong></summary>


| Bereich | Verhalten der MGD-Vorlage |
|---|---|
| Preisbezugsmenge | Bei Einzelpreisen pro Stück steht `BasisQuantity` auf `1`, unabhängig von der bestellten Menge. |
| Positionsrabatt | Der Rabatt reduziert einmal den Einzelpreis. Ein zusätzlicher doppelter Positionsnachlass entfällt. |
| Nachkommastellen | Einzelpreise erhalten acht Nachkommastellen; Positions- und Belegsummen werden auf zwei Stellen ausgegeben. |
| Negative Einzelpreise | Positive Preisangabe mit umgekehrtem Mengenvorzeichen, damit negative Positionen nicht verschwinden. |
| Optionale Werte | Textwerte werden vor String-Filtern normalisiert; Filterketten sind in einzelne Aufrufe aufgeteilt. |
| XML-Sonderzeichen | Textfelder werden mit `XmlEscape` ausgegeben. |
| Beschreibung und Adresse | Die Positionsbeschreibung und der Lieferadresszusatz nutzen die zugehörigen Positions- und Adressvariablen. |
| Zahlungsart | Eindeutig erkanntes PayPal wird mit Code `68`, bestimmte Überweisungsbezeichnungen mit `58` und Barzahlung mit `10` ausgegeben. |
| Referenzen | Die eigene Auftragsnummer wird nicht mehr zusätzlich als Bestellnummer des Käufers ausgegeben. Die eigene Debitorennummer entfällt als vermeintliche Buchungsreferenz des Käufers. |

Die JTL-Positions- und Belegwerte bleiben maßgeblich. Die Vorlage ändert keine Rechnung in der Datenbank. Die Verarbeitung erfolgt in JTL-Wawi; die Vorlage enthält keine HTTP-Aufrufe und sendet keine Rechnungsdaten an Michael Gahn DESIGN.

</details>

## Voraussetzungen

Du benötigst JTL-Wawi mit **Ausgabe 2.0**, Unterstützung für XRechnung 3.0 und Zugriff auf die Druck-/E-Mail-/Exportvorlagen. Die Vorlage verwendet `Report`-Variablen und lesende SQL-Abfragen über `DirectQueryScalar` gegen die vorhandene JTL-Datenbankstruktur.

Mindestens eine Rechnung muss vorhanden sein, damit JTL die Vorschau mit Belegdaten erzeugen kann. Die konkrete Wawi-Versionsnummer der erfolgreichen Praxistests wurde nicht protokolliert. Eine pauschale Kompatibilität mit allen Wawi-Versionen wird deshalb nicht zugesichert.

<a id="backup"></a>
## 1. Zuerst die vorhandene Standardvorlage sichern

> [!IMPORTANT]
> **Zuerst das Backup, dann die Änderung.** Sichere deine vorhandene Vorlage vor dem Import oder Bearbeiten als `.vlg`. So kannst du auch eigene Anpassungen später wiederherstellen.

1. Öffne in JTL-Wawi **Admin → Druck-/E-Mail-/Exportvorlagen**.
2. Wähle links unter **Beleg Verkauf → Rechnung** das Vorlagenset aus, das du bisher verwendest.
3. Wechsle rechts auf die Registerkarte **Exportieren**.
4. Markiere in der Vorlagenliste deine vorhandene XRechnungs-Exportvorlage, beispielsweise **XRechnung 3.0 CII (UNCEFACT)**.
5. Klicke auf die Schaltfläche **Exportieren** unterhalb der Vorlagenliste. Gemeint ist hier der Export der **Vorlage**, nicht die Ausgabe einer Rechnung.
6. Wähle einen sicheren Ordner und speichere die Datei beispielsweise als `Backup-XRechnung-vor-MGD-2026-12-12.vlg`.
7. Prüfe im Windows-Explorer, dass die `.vlg` tatsächlich vorhanden ist. Behalte sie unverändert.
8. Wenn du zusätzlich produktive Druck- oder Mailvorlagen ändern möchtest, sichere auch diese vorher über die Vorlagenverwaltung.

Verwende für das Backup die Exportfunktion der JTL-Vorlagenverwaltung. **„Speichern als“ im Formulardesigner ersetzt dieses Backup nicht**, weil dabei die JTL-Verknüpfungen fehlen können. Die bisherige Vorlage bleibt beim Export in JTL erhalten.

<a id="installation"></a>
## 2. Vorlage installieren

Du kannst das Vorlagenpaket importieren oder nur den Exportcode austauschen. Für ein bestehendes produktives Vorlagenset, dessen Druck- und Mailkonfiguration erhalten bleiben soll, ist der **manuelle Weg B** besonders gezielt.

### Weg A: Fertige `.vlg` importieren

1. Erstelle zuerst das [Backup deiner bisherigen Vorlage](#backup).
2. Lade [JTL-Wawi-XRechnung-MGD-v1.vlg](vorlagen/JTL-Wawi-XRechnung-MGD-v1.vlg?raw=true) herunter.
3. Öffne **Admin → Druck-/E-Mail-/Exportvorlagen** und wähle den Vorlagentyp **Rechnung** aus.
4. Verwende für den ersten Test möglichst ein separates Vorlagenset. Ein solches kannst du links über **Anlegen** für die Belegart Rechnung erstellen.
5. Klicke auf **Importieren**, wähle die heruntergeladene `.vlg` und bestätige mit **Öffnen**.
6. Prüfe im Importdialog die Zuordnung zu Firma, Sprache und Kundengruppe. Wenn JTL bestehende produktive Vorlagen ersetzen möchte, verwende stattdessen Weg B, um ausschließlich den Exportcode zu ändern.
7. Wähle anschließend im betreffenden Vorlagenset die Registerkarte **Exportieren**. Markiere die importierte XRechnungs-Vorlage und öffne **Bearbeiten**.
8. Kontrolliere den Dateinamen und den Speicherort wie im Abschnitt [Ausgabepfad](#ausgabepfad) beschrieben.
9. Speichere den Editor und die Vorlagenverwaltung jeweils mit **OK**.

Die `.vlg` ist ein aus JTL exportiertes Paket. Es enthält neben dem Exportcode auch Einstellungen des Vorlagensets und eine leere Mailvorlage. Es ist **keine vollständige Druckvorlage** und richtet den E-Mail-Versand einer XRechnung nicht automatisch ein. Prüfe nach dem Import die tatsächlich verwendeten Ausgabewege und Zuordnungen.

### Weg B: Nur den vollständigen Code einfügen

1. Erstelle zuerst das [Backup deiner bisherigen Vorlage](#backup).
2. Lade [JTL-Wawi-XRechnung-MGD-v1.txt](vorlagen/JTL-Wawi-XRechnung-MGD-v1.txt?raw=true) herunter und öffne die Datei in einem Texteditor, beispielsweise Windows-Editor oder VS Code.
3. Markiere mit **Strg+A** den gesamten Inhalt und kopiere ihn mit **Strg+C**.
4. Öffne in JTL **Admin → Druck-/E-Mail-/Exportvorlagen**.
5. Wähle dein Rechnungs-Vorlagenset und rechts die Registerkarte **Exportieren**.
6. Markiere deine XRechnungs-Exportvorlage und klicke auf **Bearbeiten**. Falls noch keine vorhanden ist, lege sie über den Pfeil neben **Hinzufügen → XRechnung** an.
7. Wechsle auf **Hauptbereich** und unten auf **Rohdaten**.
8. Klicke in das Codefeld, markiere den bisherigen Inhalt mit **Strg+A** und ersetze ihn mit **Strg+V** durch den vollständigen Code. Füge keine Markdown-Codezäune wie ` ```xml ` mit ein.
9. Kontrolliere **Kopfzeile** und **Fußzeile**: Bei dieser vollständigen Vorlage bleiben beide leer, damit keine zweite XML-Deklaration oder zusätzlicher Inhalt ausgegeben wird.
10. Öffne **Vorschau (Text)**. Es darf keine Meldung wie `Liquid error` oder **Vorlage fehlerhaft** erscheinen.
11. Speichere den Editor und anschließend die Vorlagenverwaltung jeweils mit **OK**.

In einer Windows-Remoteverbindung auf dem Mac gelten innerhalb von JTL die Windows-Tastenkombinationen. Falls Kopieren und Einfügen nicht funktionieren, prüfe die Zwischenablagefreigabe deiner Windows App.

<a id="ausgabepfad"></a>
### Ausgabepfad kontrollieren

Im Feld **Dateiname** der Exportvorlage ist dieser Ausdruck vorgesehen:

```liquid
{{ Directories.Desktop }}\xrechnung_{{ Report.OperationId }}.xml
```

Die XML landet damit auf dem Desktop des Windows-Benutzers, unter dem JTL läuft. Bei einer Remoteverbindung ist das in der Regel der **Windows-Desktop**, nicht der Desktop deines Macs.

Bei **Aktion bei vorhandener Datei** ist **Automatische Nummerierung** vorgesehen. So wird eine bereits vorhandene Datei bei einem erneuten Testexport nicht überschrieben.

<a id="exportieren"></a>
## 3. Eine Rechnung als XML ausgeben

1. Öffne in JTL den Bereich **Verkauf → Rechnungen**.
2. Suche eine vorhandene Rechnung und markiere sie. Für den ersten Test eignet sich eine Rechnung mit mindestens einer Position, deren Menge größer als `1` ist.
3. Klicke auf den Pfeil neben **Ausgabe** und wähle **Rechnung → Exportieren**. Wenn deine Wawi-Version die Auswahl unter **Erweitert…** anbietet, wähle dort den Ausgabeweg **Exportieren**.
4. Achte darauf, dass das Vorlagenset mit der MGD-Exportvorlage verwendet wird.
5. Öffne den konfigurierten Windows-Ausgabeordner und suche die gerade erzeugte `xrechnung_….xml` anhand von Datum und Uhrzeit.

**Exportieren** erzeugt hier die XML-Datei. Der Ausgabeweg **Speichern** erzeugt üblicherweise die PDF und ersetzt den XML-Export nicht.

<a id="validieren"></a>
## 4. Die erzeugte Rechnung validieren

Eine fehlerfreie Vorschau bedeutet, dass JTL den Vorlagencode verarbeiten konnte. Ob die erzeugte Rechnung die technischen Regeln erfüllt, prüfst du anschließend an der **fertigen XML-Datei**.

### Direkt in JTL-Wawi

1. Öffne **Verkauf → XRechnung/ZUGFeRD validieren**.
2. Klicke neben **Dateiname** auf die **drei Punkte**.
3. Wähle die gerade exportierte `.xml` und bestätige mit **Öffnen**.
4. Klicke auf **Validieren…**.
5. Lies im **XRechnung/ZUGFeRD Prüfbericht** die Bewertung und gegebenenfalls die einzelnen Fehlermeldungen.

### Zusätzlich über service-bw

1. Öffne den [E-Rechnungs-Validator Baden-Württemberg](https://erechnungsvalidator.service-bw.de).
2. Wähle die exportierte XML-Datei aus und starte die Prüfung gemäß der dortigen Oberfläche.
3. Prüfe das Ergebnis. Beim dokumentierten erfolgreichen Test lautete es **„konform“ / „Validierung bestanden“**, ohne Fehler und Warnungen.

Der Online-Validator prüft Syntaxschema, EN-16931-Regeln und XRechnungsregeln. Dabei übermittelst du die ausgewählte Rechnung an den externen Dienst. Beachte dessen Datenschutzhinweise und verwende für öffentliche Fehlerberichte ausschließlich anonymisierte Daten.

Eine formale Validierung ist keine steuerliche Prüfung des zugrunde liegenden Geschäftsfalls und kein amtliches Gütesiegel für die Vorlage.

<a id="pruefstand"></a>
## Prüfstand und Grenzen

Stand: **12.12.2026**. Öffentliche Version: **1.0.1 / MGD v1**, auf Basis der korrigierten Code-Revision 2.

| Prüfung | Ergebnis |
|---|---|
| Verarbeitung in der eingesetzten JTL-Wawi-Installation | Nach Revision 2 ohne den zuvor aufgetretenen Parameteranzahlkonflikt |
| ✅ Zwei direkt geprüfte JTL-Exportbelege | XML-Schema, EN 16931 und XRechnung 3.0.2 jeweils ohne gemeldeten Regelverstoß geprüft |
| ✅ Drei weitere Praxistests laut Kundenrückmeldung | Erfolgreiche Tests laut Kundenrückmeldungen; zusätzlich zu den zwei direkt geprüften Exportbelegen |
| Weitere eingesetzte Prüfwerkzeuge | Unter anderem [E-Rechnungs-Validator von munich enterprise](https://www.munich-enterprise.com/e-rechnung-validator) sowie weitere Online-Prüfwerkzeuge, mit positivem Ergebnis laut Kundenrückmeldung |
| 💬 Lexware | Erfolgreicher Test laut Kundenrückmeldung; konkrete Produktvariante, Version und Testablauf wurden nicht dokumentiert |
| Praxisfall mit Menge `2` | Preisbezugsmenge `1`, Positionsbetrag und Belegsummen korrekt |
| ✅ E-Rechnungs-Validator service-bw | Eine erzeugte Beispielrechnung am 12.12.2026 als konform bewertet, keine Fehler und keine Warnungen; durch den Anwender mit Screenshot belegt |
| 16 zusätzliche simulierte Fälle | Schema, EN 16931, XRechnung und Betragsprüfungen erfolgreich, unter anderem Mengen, Rabatt, negative Preise, gemischte Steuersätze und fehlende optionale Werte |

**Einordnung der Rückmeldungen:** Für die drei zusätzlichen Kundentests liegen uns die positiven Rückmeldungen vor; die einzelnen Testbelege und vollständigen Prüfberichte wurden hier nicht selbst nachgeprüft. Daraus wird keine pauschale Freigabe sämtlicher Lexware-Produkte oder Rechnungsfälle abgeleitet.

Die Simulationen bilden JTL-Daten und SQL-Ergebnisse nach; sie ersetzen keine Prüfung aller Abläufe in einer echten Wawi-Installation. Die verwendeten lokalen XRechnungsregeln stammen aus der Konfiguration **XRechnung 3.0.2, Stand 31.08.2026**. Reale Kundenrechnungen und deren personenbezogene Daten sind nicht Bestandteil dieses Repositories.

**Vor produktiver Nutzung gesondert prüfen:** echte Rabattbelege, Gutscheine und deren steuerliche Behandlung, Schluss- und Anzahlungsrechnungen, Kleinunternehmerfälle, SEPA-Lastschrift sowie abweichende Wawi-Versionen und Datenbankstrukturen. Die normalen Steuerfälle, Export, innergemeinschaftliche Lieferung und Reverse Charge stammen aus der Ausgangsvorlage; ihre steuerlich richtige Zuordnung muss zum tatsächlichen Geschäft passen.

Insbesondere gilt: Die Ausgabe von Steuerkategorie `Z` bei einem Steuersatz von `0` ersetzt keine gesonderte Abbildung einer Steuerbefreiung, etwa für Kleinunternehmer. Bei SEPA-Lastschrift müssen zusätzliche Mandats- und Gläubigerdaten passend ergänzt werden.

<details>
<summary><strong>⚙️ Zahlungsarten und feste Vorgaben anpassen</strong></summary>


Am Anfang des Codes steht:

```liquid
{%- assign paymentMeansOverride = '' -%}
```

Ein leerer Wert aktiviert die Erkennung. Grundlage ist der Name der ersten Zahlung. Wenn kein solcher Name vorhanden ist, wird der exakte Rechnungs-Kommentar `PayPal` beziehungsweise `PayPal Checkout` als PayPal erkannt. Nicht eindeutig erkannte Zahlungsarten erhalten Code `1`.

| Code | Bedeutung |
|---|---|
| `1` | Zahlungsinstrument nicht spezifiziert |
| `10` | Barzahlung |
| `58` | SEPA-Überweisung |
| `68` | Online-Zahlungsdienst, beispielsweise PayPal |

Eine feste Vorgabe ist beispielsweise mit `paymentMeansOverride = '68'` möglich. Setze einen festen Code nur in einer Vorlage, die tatsächlich ausschließlich für diese Zahlungsart verwendet wird. Ein positiver offener Betrag benötigt außerdem ein passendes Fälligkeitsdatum oder Zahlungsbedingungen.

</details>

## Backup wiederherstellen

1. Öffne **Admin → Druck-/E-Mail-/Exportvorlagen** und den Vorlagentyp **Rechnung**.
2. Klicke auf **Importieren** und wähle die zuvor gesicherte eigene `.vlg`.
3. Kontrolliere die Zielzuordnung und gegebenenfalls die Bestätigung zum Ersetzen der dafür vorgesehenen Vorlage.
4. Speichere mit **OK** und kontrolliere anschließend, welches Vorlagenset beim Rechnungsexport verwendet wird.
5. Exportiere einen Testbeleg und prüfe das Ergebnis erneut.

## Hilfe und Fehler melden

Öffne ein [GitHub-Issue](https://github.com/MichaelGahnDESIGN/JTL-eRechnung-Exportvorlage/issues) und beschreibe deine Wawi-Version, den verwendeten Importweg, den betroffenen Geschäftsfall sowie die vollständigen Fehlercodes des Validators. Bei einem Vorschaufehler hilft der genaue `Liquid error`-Text.

Bitte lade keine echten Kundenrechnungen, Zugangsdaten, Zahlungsreferenzen oder Datenbank-Backups öffentlich hoch. Ein anonymisiertes Beispiel und die relevanten Prüfmeldungen genügen meist.

<details>
<summary><strong>📚 Offizielle Dokumentation und weiterführende Links</strong></summary>


Die Installation und Sicherung orientieren sich an diesen JTL-Anleitungen:

- [Vorlagen aus JTL-Wawi exportieren](https://guide.jtl-software.com/jtl-wawi/vorlagen/vorlagen-exportieren/)
- [Vorlagen in JTL-Wawi importieren](https://guide.jtl-software.com/jtl-wawi/vorlagen/vorlagen-importieren/)
- [Druck-/E-Mail-/Exportvorlagen verwalten](https://guide.jtl-software.com/jtl-wawi/vorlagen/druck-e-mail-exportvorlagen-verwalten/)
- [XRechnungen ausstellen und validieren](https://guide.jtl-software.com/jtl-wawi/verkauf/xrechnungen-ausstellen/)
- [E-Rechnungs-Validator Baden-Württemberg](https://erechnungsvalidator.service-bw.de)
- [E-Rechnungs-Validator von munich enterprise](https://www.munich-enterprise.com/e-rechnung-validator)

</details>

## Weitere MGD-Projekte

| Projekt | Thema |
|---|---|
| [MGD WordPress MCP](https://github.com/MichaelGahnDESIGN/MGD_WordPress-MCP) | WordPress mit MCP-kompatiblen KI-Clients verbinden |
| [MGD Slider für JTL-Shop](https://github.com/MichaelGahnDESIGN/MGD-JTL-Shop-Slider-Plugin) | Bild- und Artikelslider für JTL-Shop |
| [MGD WP-SEO-Tool](https://github.com/MichaelGahnDESIGN/MGD-WP-SEO-Tool) | Werkzeuge für Metadaten und Website-Analysen |

Weitere Angebote findest du auf [michael-gahn.de](https://michael-gahn.de) und im [MGD-Plugin-Katalog](https://theme.michael-gahn.de/plugins).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Prüfe vor dem produktiven Einsatz, ob die Vorlage zu deiner JTL-Wawi-Version und deinen Rechnungsfällen passt. Sichere vorher deine vorhandene Vorlage und validiere die erzeugten XML-Dateien. Die dokumentierten Tests garantieren nicht, dass jeder Geschäftsfall fehlerfrei abgebildet wird. Die Vorlage ersetzt keine steuerliche oder rechtliche Beratung.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---


<a id="lizenz"></a>
## Lizenz

Die eigenen Anpassungen und die Dokumentation von Michael Gahn DESIGN stehen unter der **MIT-Lizenz**. Nutzung, Änderung und Weitergabe sind nach Maßgabe der [LICENSE](LICENSE) auch kommerziell erlaubt.

Die Vorlage basiert auf einer JTL-Standardvorlage. Diese Veröffentlichung behauptet keine ausschließlichen Rechte an der Ausgangsvorlage und lizenziert keine Rechte Dritter neu. Herkunft, Lizenzumfang und die Abgrenzung zu JTL-Wawi und den Marken sind in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dokumentiert. Die MIT-Lizenz erteilt keine Markenrechte am MGD-Logo.

Die Vorlage wird ohne vertragliche Zusicherung einer Eignung für jeden Rechnungsfall bereitgestellt. Dieses Projekt ist eine unabhängige Anpassung von **Michael Gahn DESIGN**, kein offizielles JTL-Produkt und keine steuerliche oder rechtliche Beratung.

<a id="impressum"></a>
## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen, Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de)  
Website: [michael-gahn.de](https://michael-gahn.de)

Steuernummer: 223/222/02451  
Umsatzsteuer-Identifikationsnummer gemäß § 27a UStG: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:** Michael Gahn, Michael Gahn DESIGN, Anschrift und Kontakt wie oben.

[Impressum auf michael-gahn.de](https://michael-gahn.de/impressum/)
<!-- /MGD-LEGAL -->
