# Changelog

## 1.0.1 · 12.12.2026

Vorbereitung der Version 1.0.1 mit aktualisierten Versionsangaben und dokumentiertem Prüfstand.

- README und Versionsbadge auf 1.0.1 aktualisiert.
- README neu gestaltet: Banner, Schnellstart, direkte Downloads, Übersichtskarten und aufklappbare Details.
- Rote Warnbox zur Nutzung auf eigene Gefahr oberhalb der Lizenz ergänzt, einschließlich Kontakt zu gegebenenfalls kostenpflichtigem Support durch Michael Gahn DESIGN.
- Prüfstand um drei weitere erfolgreiche Kundentests ergänzt: insgesamt fünf Praxistests, davon zwei direkt geprüfte Exportbelege und drei Kundenrückmeldungen.
- Positive Kundenerfahrungen mit Online-Prüfwerkzeugen, darunter munich enterprise, und mit Lexware dokumentiert.
- Installationsanleitung einschließlich Backup, Import, XML-Export und Validierung mitgeliefert.
- Erfolgreiche service-bw-Validierung einer erzeugten Beispielrechnung dokumentiert.
- Die geprüften `.vlg`- und `.txt`-Vorlagen bleiben gegenüber MGD v1 / 1.0.0 unverändert.

## 1.0.0 / MGD v1 · 12.12.2026

Erste öffentliche Veröffentlichung der korrigierten XRechnungs-Exportvorlage für JTL-Wawi. Grundlage ist die im Praxistest verwendete Code-Revision 2.

- Preisbezugsmenge bei Einzelpreisen auf `1` korrigiert.
- Doppelte Berücksichtigung von Positionsrabatten entfernt.
- Positionssummen und Belegbeträge auf zwei Nachkommastellen begrenzt; Einzelpreise mit acht Nachkommastellen.
- Negative Einzelpreise als positive Preise mit umgekehrter Menge abgebildet.
- Fehlende optionale Werte vor String-Filtern normalisiert und Filterketten aufgeteilt.
- Positionsbeschreibung und Lieferadresszusatz auf die zugehörigen Variablen umgestellt.
- XML-Escaping für Textwerte ergänzt.
- Zahlungsartenzuordnung ergänzt, insbesondere PayPal mit Code `68`.
- Falsche Käufer-Bestellreferenz und eigene Debitorennummer als Käufer-Buchungsreferenz entfernt.
- Aus JTL exportiertes `.vlg`-Paket und inhaltlich identische Textvorlage bereitgestellt.
- Anleitung für Backup, Import, manuelles Einfügen, XML-Export, Validierung und Wiederherstellung ergänzt.
- Zwei reale Exportbelege lokal erfolgreich gegen Schema, EN 16931 und XRechnung geprüft.
- Zusätzlich 16 simulierte Fälle geprüft; JTL-Laufzeit und SQL-Ergebnisse dabei nachgebildet.
- Erfolgreiche service-bw-Prüfung einer erzeugten Beispielrechnung am 12.12.2026 durch den Anwender belegt: konform, ohne Fehler und Warnungen.

Die `.vlg` wird unverändert aus dem bereitgestellten JTL-Export übernommen. Bei der `.txt` wurden ausschließlich die Zeilenumbrüche zu UTF-8/LF normalisiert.
