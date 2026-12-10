# Local EMS — eigenständiges Marketplace-Repository

Stand 10.12.2026. Eigenständiges Zielrepository `riederch/ha-local-ems`. Importgrundlage ist der geprüfte Auslagerungscommit [128256b331773d948da0773b9403b84afddcdcdb](https://github.com/riederch/ha-apps/commit/128256b331773d948da0773b9403b84afddcdcdb), basierend auf ha-apps `dfb18e7c8a487aa0b668a44e7c5d7cfec3cd244e` (0.5.0b9). Der gemischte Quellstand bleibt als unveränderter Kompatibilitäts- und Rückfallstand erhalten. Neue Local-EMS-Entwicklung findet nach dem Import im eigenständigen Repository statt; keine parallele Codepflege.

## Grund

Home Assistant 2026.11 führt Marketplace statt HACS ein. Marketplace lehnt HA-OS-App-Repositories ab. Quelle: https://contributors.home-assistant.io/marketplace/reference/repository-structure/ und https://www.home-assistant.io/integrations/marketplace . Die eigenständige Quelle benötigt `custom_components/local_ems/`, `hacs.json`, Manifest mit Version, Dokumentation und Issue-Tracker, Lizenz und Brand-Assets.

## Repository-Übertragung und Freigabe

- Öffentliches Zielrepository: [riederch/ha-local-ems](https://github.com/riederch/ha-local-ems). Übernommen wird der vollständige geprüfte Integrations-Arbeitsbaum, nicht die gemischte Git-Historie. Originale Quellcommits und Nachweise bleiben über `riederch/ha-apps` nachvollziehbar. Domain `local_ems`, Version `0.5.0b9`, Geräte- und Frontend-Verträge sowie Lizenztexte bleiben erhalten. Nur Repository-Verweise, Migrationsdokumentation und CI-Metadatenvalidierung werden auf die eigenständige Quelle angepasst.
- GitHub-Description setzen: Local, vendor-neutral Home Energy Management System for Home Assistant. Topics: home-assistant, hacs, energy-management, ems. Vollständige CI im Zielrepository ohne Description-/Topics-/Lizenz-Ausnahmen bestehen lassen.
- Keine öffentliche Katalogaufnahme allein aufgrund der Repository-Übertragung. Vor einer Beta-Veröffentlichung Manifestversion und Release-Tag abgleichen; Betaversion ausdrücklich als Pre-release kennzeichnen. Keinen stabilen Release vortäuschen. Die produktive Quelle erst nach isolierter Abnahme wechseln.

## Abnahme auf isoliert wiederhergestellter HA-Instanz

- Vollständige konsistente HA-Sicherung erstellen, einschließlich Recorder und `custom_components`; externe Datenbank separat sichern. Wiederherstellung isoliert nachweisen; keine realen Aktoren, produktiven Webhooks oder Cloud-Verbindungen freigeben.
- Vorher: Config-Entry-ID, Domain `local_ems`, alle Entity-IDs und Unique-IDs, Optionen, Quellsensor, Monatsaggregat samt Abdeckung, Recorder-Historie und Dashboard-Konfiguration erfassen. Nur Testdaten in CI.
- Neue Quelle über Marketplace hinzufügen. Den Vorgang für den Repository-Wechsel auf dem Klon erproben; nicht die Integration aus Geräte & Dienste entfernen, keinen zweiten Config-Entry anlegen, keine manuellen Änderungen an `.storage`. Falls die UI den Quellenwechsel nicht ohne Dateilöschung/Config-Entry-Verlust anbietet, nicht improvisieren; vorerst alten Stand behalten und den sicheren Datei-/Katalogwechsel auf der Testinstanz klären. Die CI prüft sowohl 0.5.0b8 → 0.5.0b9 als auch einen Quellenwechsel 0.5.0b9 → 0.5.0b9 bei gestopptem Core; der neue optionale Sensor bleibt bei Altbeständen zunächst deaktiviert. Die Marketplace-Metadatenmigration und echte Produktionsdaten sind nicht Bestandteil dieser Testsimulation.
- Exakt einen Integrationsordner verwenden. Bei gestopptem HA den verifizierten Integrationsbaum atomar ersetzen (alte Dateien separat sichern, nicht in `custom_components` belassen); Config-Entry und Recorder unverändert. HA starten; Domain, Registry, Historie, Optionen, Monatswert und `/local_ems/` Frontend-Ressourcen prüfen. Bestehende Karten `custom:local-ems-flow-card` und `custom:local-ems-peak-gauge-card` prüfen; neuer Katalog-Eintrag muss den gleichen Ordner aktualisieren.
- Neue Marketplace-Quelle muss Update- und Rollback-Pfad nachweisbar beherrschen. Bei Fehler altes vollständiges Backup restaurieren; alte Version und ursprüngliche Repo-Verknüpfung wiederherstellen. Nicht löschen oder neu einrichten, solange Identität und Historie nicht erhalten sind.
- Erst nach erfolgreicher isolierter und produktiver Abnahme, Nutzerfreigabe und Dokumentation den alten Integrationscode/hacs.json aus `ha-apps` in eigenem PR entfernen und dort auf `riederch/ha-local-ems` verweisen. HA-OS-Apps nicht ändern.

## Abgrenzung

Keine Steuerungsaktivierung, kein Rebranding der Domain, keine Änderung von Entity-IDs, keine Migration von Benutzer-Daten außerhalb der isolierten Testinstanz. GitHub-Katalogmetadaten und produktive Marketplace-Migration bleiben bis zur tatsächlichen Prüfung offen.
