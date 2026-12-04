# Publikationen – Auslieferung vom 4. Dezember 2026

## Auftrag und Umfang

Die abgenommene deutsche Publikationsseite für Galatea AI veröffentlichen. Reihenfolge: NZZ-Beiträge, zweiteilige IEE-Magazinserie und sechs Forschungsarbeiten. Originaldesign und vorhandene Schriften bewahren. Die Local-AI-Veröffentlichung wurde vom Besitzer als demnächst in der NZZ erscheinend bestätigt; gezeigt werden ausschließlich Titel, Kurzfassung und Ankündigung. Kein vollständiges Manuskript, kein Manuskriptbild und kein Manuskriptdownload werden ausgeliefert.

Basis: `8befda06eef0339956bb0bf65391c12f9ccb13fd`.

## Dateisatz

17 Webdateien: `publications.html`, `publications.css`, sechs Paperbilder unter `img/publications`, die NZZ-Seitenvorschau dort, `downloads/nzz-2026-04-01.pdf`, sechs deutsche Bestandsseiten und `sitemap.xml`. Die sechs Bestandsseiten sind `index.html`, `projects.html`, `local-ai.html`, `avatar.html`, `demo.html` und `future.html`. Jede erhält genau einen Hauptnavigationslink und einen Link im vorhandenen Footerlinkbereich. Diese Dokumentation ist die 18. Datei.

Englische und chinesische Seiten, deren Navigation und bestehendes Bilibili-Routing bleiben unverändert. Die neue Seite ist ausschließlich deutsch; Bilder werden lokal gehostet. Öffentliche externe Forschungsquellen können in China anders erreichbar sein.

## Inhalt und Quellen

NZZ: Gastkommentar vom 1. April 2026 sowie angekündigter Local-AI-Beitrag. IEE: zwei Beiträge von Bernhard Nebel und Alexander Kleiner aus 2012. Die IEE-Originalvolltexte sind nicht verfügbar und werden nicht als Download angeboten; verlinkt werden Universitätsnachweise. Ihre KARIS-Themenbilder stammen ausdrücklich aus verwandten Forschungsarbeiten und werden nicht als Magazinabbildungen bezeichnet.

Die sechs Forschungsarbeiten behandeln VLA-Lernen aus industriellen Videos, VDA5050, Flotten-Benchmarking, koordinierte Wegeplanung, Kollisionsvermeidung und ARMO. Bildquellen, Abbildungsnummern und IEEE-Jahresangaben stehen auf den Karten. Paperdownloads führen auf öffentliche Originalquellen.

## Gezielte Prüfungen

- 17 Webdateien anhand des Auslieferungsmanifests per SHA-256 geprüft.
- Alle sechs Bestandsseiten sind nach Entfernen genau der zwei ergänzten Links identisch mit der gesicherten Basis.
- `git diff --check` erfolgreich.
- Zehn Publikationskarten, sechs konkrete Originalpaperabbildungen und keine fehlenden HTML-Bild-/Stylesheet-Abhängigkeiten.
- Local-AI-Karte enthält weder Bild noch Downloadlink.
- Bestehendes `consent.js` unverändert eingebunden; vorhandene Google-Analytics- und Schriftmechanik wiederverwendet. Kein direkter Schriftlink umgeht diese Mechanik.
- Kanonische deutsche Publikations-URL und genau ein Sitemap-Eintrag vorhanden; Vorschau-noindex entfernt.
- Lokale Browseraktion Homepage → Publikationen durch Orchestrator geprüft. Unabhängige Prüfung des Dateisatzes und der letzten Footer-/Credit-Ergänzungen erfolgreich abgeschlossen.

## Rechte und verbleibende Grenzen

Die Autorenrechte zur Wiederverwendung eigener IEEE-Arbeiten wurden im Projekt geprüft; die Quellen- und Copyrightangaben bleiben erhalten. Daraus folgt keine pauschale Lizenz für alle enthaltenen Fremdfotos oder sämtliche Verlagsmaterialien. Die konkreten Verträge zur Wiederveröffentlichung des NZZ-Zeitungsseiten-PDFs und der enthaltenen AP-Fotografie sind nicht abschließend belegt. Der ursprüngliche Fotocredit Vincent Thian/AP steht auf der Seite. Eine Quellenangabe ersetzt eine erforderliche Lizenz nicht.

Die Live-Veröffentlichung und der tatsächlich ausgelieferte Commit sind zum Zeitpunkt dieser Dokumentation noch nicht geprüft. Orchestrator dokumentiert Commitkennung und Livebeleg nach Veröffentlichung außerhalb dieses Repository-Standes, um keinen zweiten Deploymentlauf allein für diese Angaben auszulösen.

## Wiederherstellung

Die zehn neuen Webdateien gezielt entfernen und die sechs Navigationen sowie `sitemap.xml` aus dem Basiscommit wiederherstellen. Keine anderen Seiten oder Assets ersetzen. Veröffentlichung und Wiederherstellung führt ausschließlich der Orchestrator nach dem vorgesehenen Verfahren aus.
