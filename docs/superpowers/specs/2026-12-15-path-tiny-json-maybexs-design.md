# Path::Tiny- und JSON::MaybeXS-Migration

## Absicht

Die Perl-Seite von locale-simple soll keine direkte aktive Nutzung oder Abhängigkeit von `IO::All` beziehungsweise `JSON::PP` mehr enthalten. `Path::Tiny` soll produktiv für die verbleibenden Dateioperationen verwendet und deshalb vom Test- zum Runtime-Prerequisite hochgezogen werden. `JSON::MaybeXS` soll die direkte JSON-Implementierung für Runtime, Release-Helfer, Tests und das Standalone-Binary sein.

## Ziele

- Die letzte `IO::All`-Nutzung in `t/21-dryrun.t` und die verbleibenden produktiven `open`-Dateizugriffe in `Locale::Simple.pm` und `Locale::Simple::PO2JSON` durch `Path::Tiny` ersetzen.
- `Path::Tiny >= 0.060` als Runtime-Prerequisite deklarieren und `IO::All` entfernen.
- Alle direkten aktiven `JSON::PP`-Nutzungen durch `JSON::MaybeXS >= 1.001000` ersetzen.
- Bestehende Fehlermeldungen, kanonisches und pretty JSON, das abschließende Newline-Verhalten sowie die UTF-8-Bytes unverändert erhalten.
- Beim byteorientierten Scraper verhindern, dass ein XS-Backend Nicht-ASCII-Text doppelt kodiert.
- Aktive Projekt- und Binary-Metadaten an die neuen Abhängigkeiten anpassen.
- Die Migration mit gezielten Regressionstests, der vollständigen Perl-Suite, dem Projekt-Build und einer Negativsuche absichern.

## Nicht-Ziele

- Kein Umbau des byteorientierten Scraper-Parsers.
- Keine Änderung der öffentlichen Helper-API.
- Keine Änderung der Python-, JavaScript-, PHP-, Go- oder Rust-Runtime.
- Historische `Changes`-Einträge werden nicht umgeschrieben.
- Kein Push, Tag oder Release.

## Randbedingungen

- `Path::Tiny >= 0.060` und `JSON::MaybeXS >= 1.001000` sind die festgelegten Untergrenzen.
- Der Scraper behält sein bisheriges Byte-Modell; die JSON-Konfiguration muss das bestehende UTF-8-Ergebnis erhalten.
- Ein Test darf das Laden von `JSON::PP` nicht verbieten, da `JSON::MaybeXS` dieses Modul als Backend wählen darf. Verboten bleibt nur die direkte aktive Nutzung im Projekt.
- Die Lane-Eigentümer ändern ihre Dateien nacheinander. Der `locale-simple-reviewer` prüft den vollständigen Kandidaten, bevor ausschließlich der `locale-simple-release-manager` committet.

## Erwogene Ansätze

1. **Runtime-Migration (gewählt):** Auch die produktiven Dateioperationen werden auf `Path::Tiny` umgestellt. Damit ist das Hochziehen zum Runtime-Prerequisite sachlich korrekt und die gewünschte Dependency-Bereinigung vollständig.
2. **Nur direkte Ersetzungen (verworfen):** Nur `t/21-dryrun.t` würde von `IO::All` auf `Path::Tiny` wechseln. Dann müsste `Path::Tiny` Test-Prerequisite bleiben und die ausdrücklich gewünschte Hochstufung wäre sachlich falsch.
3. **Nur Metadaten hochstufen (verworfen):** `Path::Tiny` als Runtime-Prerequisite ohne produktive Nutzung wäre unnötige und irreführende Metadaten.

## Umsetzungsskizze

Zuerst werden Regressionstests so angepasst, dass sie das Laden der neuen produktiven Module sowie die vorhandene UTF-8-/JSON-Semantik festhalten und auf dem aktuellen Stand fehlschlagen. Danach folgen nacheinander Runtime, Release-Helfer, Binary-Skripte und aktive Dokumentation. Abschließend laufen gezielte Tests, `prove -lr t/`, alle projektüblichen Suites, `dzil build` sowie eine Suche nach verbleibenden aktiven Direktnennungen. Ein neuer `{{$NEXT}}`-Eintrag dokumentiert die Migration.
