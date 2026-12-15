# Path::Tiny- und JSON::MaybeXS-Migration – Umsetzungsplan

> **Für agentische Worker:** ERFORDERLICHER SUB-SKILL: `superpowers:subagent-driven-development` (empfohlen) oder `superpowers:executing-plans`. Die Schritte werden über Checkboxen verfolgt.

**Ziel:** Die aktive Perl-Codebasis vollständig von direktem `IO::All` und `JSON::PP` auf produktives `Path::Tiny` und `JSON::MaybeXS` migrieren, ohne Ausgabe- oder Fehlersemantik zu ändern.

**Architektur:** Die vorhandenen öffentlichen Interfaces bleiben unverändert. Datei-I/O wird an den bestehenden Call-Sites auf `Path::Tiny` umgestellt; JSON wird über `JSON::MaybeXS` erzeugt und gelesen, wobei der byteorientierte Scraper seine bestehende Kodierungssemantik behält. Tests, Runtime, Release-Helfer, Binary-Packaging und aktive Projektdokumentation werden von ihren Lane-Eigentümern nacheinander geändert.

**Tech Stack:** Perl, `Path::Tiny >= 0.060`, `JSON::MaybeXS >= 1.001000`, Test::More, Dist::Zilla, PAR::Packer-Skripte

**Spec:** `docs/superpowers/specs/2026-12-15-path-tiny-json-maybexs-design.md`

## Globale Randbedingungen

- `Path::Tiny >= 0.060` wird Runtime-Prerequisite; `IO::All` entfällt vollständig aus aktiver Nutzung und Metadaten.
- `JSON::MaybeXS >= 1.001000` wird Runtime-Prerequisite; direkte aktive `JSON::PP`-Nutzung entfällt.
- `JSON::MaybeXS` darf intern `JSON::PP` als Backend laden; Tests dürfen dieses Backend deshalb nicht verbieten.
- Kanonisches/pretty JSON, Newline-Verhalten, Fehlermeldungen und UTF-8-Bytes bleiben unverändert.
- Das Byte-Modell des Scraper-Parsers wird nicht umgebaut; die Encoder-Konfiguration verhindert Mojibake mit XS-Backends.
- Lane-Worker ändern nacheinander und committen nicht. Erst der grüne Gesamt-Review erlaubt dem `locale-simple-release-manager` einen Commit.
- Kein Push, Tag, Upload oder Release.

## Review-Fokus

- **Nicht-ASCII-Scraper-Text:** `Größe` muss nach JSON-Encoding und Decoding unverändert sein; `t/71-cli.t` hält dies fest.
- **Dry-Run-Log unter CRLF-PerlIO:** Auf Platte müssen exakt LF und UTF-8-Bytes stehen; `t/21-dryrun.t` hält dies fest.
- **Fehlende oder ungültige PO-Dateien:** Die bestehenden nutzergerichteten Fehlermeldungen dürfen nicht durch rohe `Path::Tiny`-Fehler ersetzt werden; `t/70-po2json.t` hält dies fest.
- **Pretty und canonical JSON:** Sortierung, Einrückung und fehlender abschließender Newline bleiben stabil; `t/70-po2json.t` hält dies fest.
- **Backend-Fallback:** Die Anwendung muss `JSON::MaybeXS` direkt laden, aber weiterhin funktionieren, wenn dieses intern `JSON::PP` auswählt; Lade-Assertion in `t/70-po2json.t`, kein Verbot von `%INC{'JSON/PP.pm'}`.

---

### Task 1: Regressionstests auf die neuen produktiven Abhängigkeiten ausrichten

**Eigentümer:** `locale-simple-test-writer`

**Files:**
- Modify: `t/21-dryrun.t:6,50,96,132,149`
- Modify: `t/25-sprintf.t:9,22-25`
- Modify: `t/25-sprintf-small-iv.t:10,117-120`
- Modify: `t/70-po2json.t:9-29`
- Modify: `t/71-cli.t:10,20-23,136-197`

**Interfaces:**
- Consumes: bestehende öffentliche Funktionen `l_dry`, `l`, `po2data`, `data2json` und CLI-Aufrufe.
- Produces: Regressionstests, die Runtime-Laden von `Path::Tiny`/`JSON::MaybeXS` sowie bestehende Byte-/JSON-Semantik festhalten.

- [ ] **Step 1: `t/21-dryrun.t` test-first umstellen**

  `Locale::Simple` laden, bevor der Test `Path::Tiny` selbst zur Fixture-Verarbeitung lädt. Dann assertieren, dass `%INC{'Path/Tiny.pm'}` bereits durch die Runtime gesetzt wurde. Test-Lesezugriffe verwenden anschließend `slurp_utf8` für Text und `slurp_raw` für Bytevergleiche; bestehende Mehrfach-Append-, UTF-8- und LF-Assertions bleiben erhalten.

- [ ] **Step 2: JSON-Tests test-first umstellen**

  In `t/70-po2json.t` `Locale::Simple::PO2JSON` vor jeder testseitigen JSON-Abhängigkeit laden und anschließend `%INC{'JSON/MaybeXS.pm'}` prüfen. Danach Decoder vollqualifiziert über `JSON::MaybeXS` verwenden. `t/25-sprintf*.t` und `t/71-cli.t` ebenfalls auf `JSON::MaybeXS` und `Path::Tiny` für Fixture-I/O umstellen; der Nicht-ASCII-Fall `Größe` bleibt explizit.

- [ ] **Step 3: Fehler- und Formatregressionen schärfen**

  In `t/70-po2json.t` einen unsortierten Eingabefall `{ b => ..., a => ... }` ergänzen und für plain/pretty die sortierte Ausgabe, das Fehlen eines abschließenden Newlines sowie die bestehenden Fehlertexte für fehlende/ungültige PO-Dateien prüfen.

- [ ] **Step 4: Red-Phase ausführen**

  Run: `prove -lv t/21-dryrun.t t/25-sprintf.t t/25-sprintf-small-iv.t t/70-po2json.t t/71-cli.t`

  Expected: FAIL mindestens an den neuen Runtime-Lade-Assertions für `Path::Tiny` und `JSON::MaybeXS`; bestehende Semantiktests bleiben ansonsten grün.

- [ ] **Step 5: Checkpoint melden, nicht committen**

  Geänderte Testdateien und den beobachteten roten Grund berichten. Keine Board-Übergabe, solange weitere Implementierungs-Lanes ausstehen.

### Task 2: Perl-Runtime auf Path::Tiny und JSON::MaybeXS migrieren

**Eigentümer:** `locale-simple-worker`

**Files:**
- Modify: `lib/Locale/Simple.pm:233-240`
- Modify: `lib/Locale/Simple/PO2JSON.pm:10,41-52,160-166`
- Modify: `lib/Locale/Simple/Scraper.pm:213-215`

**Interfaces:**
- Consumes: Regressionstests aus Task 1; öffentliche Signaturen bleiben unverändert.
- Produces: Runtime, die `Path::Tiny` direkt lädt und Datei-I/O darüber ausführt; PO2JSON/Scraper laden `JSON::MaybeXS` direkt.

- [ ] **Step 1: Dry-Run-Append minimal auf `Path::Tiny` umstellen**

  `lib/Locale/Simple.pm` lädt `path` compile-time. Der bestehende Dry-Run-Eintrag wird über `path($dry)->append_utf8(...)` angehängt; Inhalt und LF bleiben bytegenau wie bisher.

- [ ] **Step 2: PO-Datei-Slurp auf `Path::Tiny` umstellen**

  `Locale::Simple::PO2JSON::po2data($path)` liest über `slurp_raw`. Fehler werden an der bestehenden Grenze abgefangen und weiterhin als `Cannot read PO file ...` ohne neue Perl-Quellposition ausgegeben.

- [ ] **Step 3: PO2JSON-Encoder auf `JSON::MaybeXS` umstellen**

  Encoderoptionen `canonical`, `convert_blessed` und `utf8` beibehalten; pretty/plain sowie das Entfernen des abschließenden Newlines bleiben identisch.

- [ ] **Step 4: Scraper-Encoder kompatibel umstellen**

  Lazy `require JSON::PP` durch compile-time `use JSON::MaybeXS ();` ersetzen. Der Encoder verwendet weiterhin `canonical` und `convert_blessed` sowie `latin1`, damit die ungeflaggten UTF-8-Bytes des Parsers mit XS-Backends nicht doppelt kodiert werden.

- [ ] **Step 5: Green-Phase für Runtime ausführen**

  Run: `prove -lv t/21-dryrun.t t/25-sprintf.t t/25-sprintf-small-iv.t t/70-po2json.t t/71-cli.t t/50-scrape.t`

  Expected: PASS; insbesondere laden beide neuen Module produktiv, Fehlertexte bleiben gleich und `Größe` wird ohne Mojibake dekodiert.

- [ ] **Step 6: Checkpoint melden, nicht committen**

  Runtime-Dateien und Testausgabe berichten; keine benachbarten Refactorings.

### Task 3: Release-Helfer, Prerequisites und Changes aktualisieren

**Eigentümer:** `locale-simple-release-manager` (Änderungsphase, noch kein Commit)

**Files:**
- Modify: `cpanfile:3-14`
- Modify: `xbin/release.pl:37,91`
- Modify: `Changes` unter `{{$NEXT}}`

**Interfaces:**
- Consumes: Runtime-Modulwahl aus Task 2.
- Produces: korrekte Distributions-Metadaten und Release-JSON-Decoding über `JSON::MaybeXS`.

- [ ] **Step 1: Prerequisites korrigieren**

  `IO::All` und `JSON::PP` entfernen. `Path::Tiny` aus `on test` in Runtime verschieben und auf `0.060` setzen. `JSON::MaybeXS` als Runtime-Prerequisite mit `1.001000` ergänzen. `dist.ini` unverändert lassen, weil der Bundle die `cpanfile`-Prereqs übernimmt.

- [ ] **Step 2: Release-Helfer umstellen**

  `xbin/release.pl` lädt `JSON::MaybeXS` und decodiert Registry-Antworten darüber; die vorhandenen Fehlerpfade und Rückgabewerte bleiben unverändert.

- [ ] **Step 3: Release-Regression ausführen**

  Run: `prove -lv t/72-release-pypi.t`

  Expected: PASS für gültige, ungültige und unvollständige PyPI-Antworten.

- [ ] **Step 4: Changes-Eintrag ergänzen**

  Unter `{{$NEXT}}` knapp dokumentieren, dass aktive direkte `IO::All`-/`JSON::PP`-Nutzung durch `Path::Tiny`/`JSON::MaybeXS` ersetzt wurde und UTF-8-Ausgabe kompatibel bleibt. Historische Einträge nicht ändern.

- [ ] **Step 5: Checkpoint melden, nicht committen**

  Geänderte Metadaten und t/72-Ergebnis berichten.

### Task 4: Standalone-Binary auf die neue JSON-Abhängigkeit umstellen

**Eigentümer:** `locale-simple-binary-worker`

**Files:**
- Modify: `scripts/build-binary.sh:11`
- Modify: `scripts/verify-binary.sh:88-89`
- Modify: `.claude/agents/locale-simple-binary-worker.md:43`

**Interfaces:**
- Consumes: direkte Runtime-Abhängigkeit `JSON::MaybeXS` aus Task 2 und Prerequisite aus Task 3.
- Produces: PAR-Build und Verify-Prüfung, die `JSON::MaybeXS` packen und direktes `JSON::PP` nicht mehr voraussetzen.

- [ ] **Step 1: Binary-Buildliste umstellen**

  Den expliziten JSON-Packeintrag von `JSON::PP` auf `JSON::MaybeXS` ändern; Backend-Auflösung `JSON::MaybeXS` überlassen.

- [ ] **Step 2: Packed-module-Verifikation umstellen**

  Prüfen, dass `JSON::MaybeXS` im Archiv vorhanden ist; keine Assertion einführen, die ein mögliches `JSON::PP`-Backend verbietet.

- [ ] **Step 3: Aktive Agent-Metadaten korrigieren**

  Die Aussage „`JSON::PP` als einziges JSON-Modul“ durch die korrekte `JSON::MaybeXS`-Packaging-Regel ersetzen.

- [ ] **Step 4: Binary-Skripte verifizieren**

  Run: `bash -n scripts/build-binary.sh scripts/verify-binary.sh`

  Wenn die lokale PAR-Toolchain vollständig vorhanden ist, zusätzlich den projektüblichen Build/Verify-Lauf ausführen; andernfalls den fehlenden Toolchain-Schritt ausdrücklich als **skipped** melden, nicht als bestanden.

- [ ] **Step 5: Checkpoint melden, nicht committen**

  Änderungen und ausgeführte beziehungsweise übersprungene Checks berichten.

### Task 5: Aktive POD- und Projektkenntnis aktualisieren

**Eigentümer:** `locale-simple-doc-writer`

**Files:**
- Modify: `lib/Locale/Simple/Scraper.pm:320` (nur POD)
- Modify: `.claude/skills/locale-simple-core/SKILL.md:43`

**Interfaces:**
- Consumes: Runtime-Entscheidungen aus Task 2.
- Produces: aktive Dokumentation ohne falsche direkte `JSON::PP`-Aussage.

- [ ] **Step 1: Scraper-POD korrigieren**

  Direkte `JSON::PP`-Aussage durch `JSON::MaybeXS` ersetzen, ohne Verhalten oder weitere POD-Struktur zu ändern.

- [ ] **Step 2: Projekt-Skill korrigieren**

  Die Layoutbeschreibung von `Locale::Simple::PO2JSON` auf `JSON::MaybeXS` aktualisieren. Keine anderen Skill-Inhalte verändern.

- [ ] **Step 3: Dokumentationsdiff prüfen**

  Run: `git diff --check -- lib/Locale/Simple/Scraper.pm .claude/skills/locale-simple-core/SKILL.md`

  Expected: keine Whitespace-Fehler; ausschließlich die beiden aktiven Aussagen ändern sich.

- [ ] **Step 4: Arbeit an Review übergeben**

  Nach Abschluss aller Lanes k33 mit einer zusammenfassenden Notiz in `review` übergeben und den Claim freigeben; Board-Schreibvorgang seriell ausführen.

### Task 6: Vollständigen Kandidaten unabhängig reviewen

**Eigentümer:** `locale-simple-reviewer` (read-only)

**Files:**
- Review: gesamter Working-Tree-Diff für k33

**Interfaces:**
- Consumes: Tasks 1–5.
- Produces: grünes oder rotes Review-Verdikt; keine Änderungen.

- [ ] **Step 1: Spec-, Lane- und Diff-Review durchführen**

  Prüfen, dass keine API-/Parser-Änderung eingeflossen ist, alle aktiven Direktverwendungen entfernt sind, Versionsgrenzen und Fehlersemantik der Spec entsprechen und keine fremden Änderungen im Diff liegen.

- [ ] **Step 2: Aktive Altverwendungen negativ suchen**

  Run: `git grep -nE 'IO::All|JSON::PP' -- ':!Changes'`

  Expected: keine aktive Code-, Test-, Script-, POD-, Agent- oder Skill-Nennung; nur ausdrücklich begründete historische/Fixture-Ausnahmen wären separat zu melden.

- [ ] **Step 3: Perl-Suite und Build ausführen**

  Run: `prove -lr t/`

  Expected: PASS ohne still übersprungene Tests.

  Run: `dzil build`

  Expected: PASS; erzeugte Metadaten enthalten `Path::Tiny >= 0.060` und `JSON::MaybeXS >= 1.001000`, aber kein direktes `IO::All`/`JSON::PP`-Prerequisite.

- [ ] **Step 4: Alle sechs Suites ausführen**

  Run: `python python/test.py`

  Run: `cd js && npm install && npm test`

  Run: `composer install && composer test`

  Run: `go test ./go/...`

  Run: `cargo test --manifest-path rust/Cargo.toml`

  Expected: alle sechs Runtimes grün. Jede fehlende Toolchain oder selbst übersprungene Suite ausdrücklich als **skipped** melden; ein Skip ist kein grünes Gesamtverdikt.

- [ ] **Step 5: Review-Verdikt abgeben**

  Bei jedem Fehler k33 zurück an den zuständigen Worker geben. Nur bei vollständig grünem, unverändertem Kandidaten für den Commit freigeben.

### Task 7: Geprüften Kandidaten committen und Karte schließen

**Eigentümer:** `locale-simple-release-manager`

**Files:**
- Commit: ausschließlich die in Tasks 1–5 geprüften Dateien sowie diese Spec und diesen Plan

**Interfaces:**
- Consumes: grünes Review aus Task 6 auf exakt demselben Diff.
- Produces: einen lokalen Commit und abgeschlossene Karte k33.

- [ ] **Step 1: Writer stoppen und Arbeitsbaum prüfen**

  Sicherstellen, dass kein Worker/Test-Writer mehr läuft. `git status --short` und vollständigen Diff lesen; fremde Änderungen nicht aufnehmen.

- [ ] **Step 2: Dateien einzeln nach Pfad stagen**

  Kein `git add -A`, `git add .`, `git add -u` oder `git commit -a`. Nur die geprüften k33-Dateien stagen.

- [ ] **Step 3: Vollständigen staged Diff lesen**

  Run: `git diff --cached --check && git diff --cached`

  Expected: ausschließlich der reviewte Kandidat, keine Whitespace-Fehler.

- [ ] **Step 4: Einen lokalen Commit erstellen**

  Commit-Betreff: `Use Path::Tiny and JSON::MaybeXS in Perl tooling`

  Body verweist auf `k33` und endet mit:

  `Co-Authored-By: Claude Code <noreply@anthropic.com>`

- [ ] **Step 5: k33 auf done setzen**

  Commit-Hash in der Board-Notiz nennen, Review-Claim freigeben und Karte seriell nach `done` bewegen/synchronisieren.

- [ ] **Step 6: Nicht pushen oder veröffentlichen**

  Lokalen Commit, Test-/Build-Ergebnisse, Reviewerstatus, Skips und Restbefunde berichten. Kein Push, Tag oder Release ohne separate ausdrückliche Freigabe.
