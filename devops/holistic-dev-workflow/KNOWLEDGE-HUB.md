## Cross-Project Knowledge Hub

> Stand: 2026-12-10 23:17 UTC (Rotation: kpt + jan-assistant; letzte Vollpruefung 2026-10-27). Dieser Hub haelt **nur noch Wissen, das ueber den Tag hinaus gilt**: Kategorien, Muster und Regeln.
> Keine Board-Zählungen, keine Disk- oder DB-Messwerte, keine Lauf-Protokolle mehr. Solche Snapshots veralten innerhalb von Stunden und gehören in ein Log.
> Die bisherigen Läufe sind in der Git-Historie erhalten (Stand vor der Bereinigung: `26a8a57`).


## WISSENSKATEGORIEN

### process_insights (Prozessverbesserungen)

*Erkenntnisse aus Produkt-Aktivität, Workflow-Optimierungen und Lessons Learned.*

**2026-12-10 23:17 (Rotation kpt + jan-assistant):**
- **Smoke-Ueberlappungen sind systematisch Falsch-positive (zweifach bestaetigt):** Der Box-Overlap-Melder meldete am 09.12. und am 10.12. je 13 Ueberlagerungen; beide Male live auf kpt-staging gegengeprueft → durchweg H2/H3-Messartefakte (ausgeblendete Desktop-Sidebar, Inline-Union ohne Glyphenkontakt). **Regel:** Box-Overlap-Meldungen erst nach Live-Pruefung als Bug anlegen; der Melder liefert keine belastbaren Layout-Befunde.
- **Zielbild-Reviews laufen perspektivisch parallel, nicht sequenziell:** Das „Heute"-Zielbild (IA-HEUTE-2026-12) wurde am selben Tag aus zwei Sichten geprueft — ME/CFS-Patientensicht (design_review) und Schmerzpatienten-Perspektive — jeweils als eigener Artefakt unter `docs/reviews/ia-heute-2026-12/`. **Regel:** Pro Sicht ein eigener Board-Eintrag; parallele Reviews erzeugen Abdeckungsluecken (psychologische Sicht noch offen) → Abschluss erst nach vollstaendiger Sicht-Abdeckung.
- **Reifegrad 5 startet mit Specs, nicht mit Code:** Labor/Termin (S5-Q3a) und lernende Kosten/PEM-Last (S5-Q4a) liegen als Datenmodell-Spezifikation vor; Analytics-Prototypen werden default-off per Feature-Flag ausgeliefert (Kill-Switch `learned_costs_enabled`, fehlende Zeile = disabled). **Regel:** Neue KPT-Features zuerst als Spec mit Datenmodell; Analytics-Prototypen immer flag-gated ausliefern.
- **PEM-Last wirkt verzoegert, nicht sofort:** Lernende Kosten (Spoons/h, Pulsschwelle bpm) aus `feedback_checkins`; PEM-Last als Penalty im 24–72-h-Fenster (ForecastCrashEvent), Carryover ueber `max_deduct_active` konservativ 0.5–1.5x. **Regel:** Energie-/Kostenmodelle brauchen ein explizites Lag-Fenster, sonst wird der Crash selbst als Baseline verrechnet.
- **Inhaltslose Board-Eintraege verfaelschen jede Zaehlung:** Zwei Leer-Eintraege (‚ping' -> abgelehnt, ‚probe' -> `idee`) belegen, dass Test-Eintraege im Board bleiben. **Regel:** Vor Board-Zaehlungen und Trendanalysen Eintraege ohne Artefakt/Description filtern.
- **Altbestand waechst trotz hohem Fix-Tempo:** Die Finding->Fix-am-selben-Tag-Schleife erreicht den KPT-Altbestand (>30 Tage offen) weiterhin nicht; er steigt. **Regel:** Tages-Fixloops und Altbestand-Abarbeitung getrennt budgetieren, sonst zaehlt Schnelligkeit als Fortschritt.
- **Weitere Boards unveraendert bzw. dormant:** jan-assistant (Beleg-Freigabe, kognitive Testmodule) ohne Bewegung seit 03.12.; crypto-max und f3k zuletzt im November. **orchestrator weiterhin nicht ueber die Hub-API erreichbar** → Board-Rotation nur auf existierende Projekte legen; leere Boards nach 3 bestaetigten Nullen aus der Rotation nehmen.
**2026-12-09 16:39 (Rotation kpt + orchestrator):**
- **KPT-Board weiter aktiv (919, +7 ggü. 10:31).** i18n-Trio des Vormittags inzwischen **erledigt}: #982 (i18n-Key-Fallback Website+Dashboard), #983 (Chromium-Env/Fontconfig in allen Playwright-Screenshots), #984 (DE-Schweizer-ss im i18n-Prüfskript)** — Vormittags-Findings, noch am selben Tag fixiert (schnelle Turnaround-Schleife). Ebenfalls erledigt: #981 ME/CFS-Patienten-Review ERFASSUNG-V2 eingearbeitet.
- **Nachmittags: Review-Welle läuft weiter.** #985 „Review: KPT-UI-Smoke 2026-12-09" (12:59) → `recherche`; #986 „Review: ERFASSUNG-V2 Symptomerfassung (Konzept+Mockup)" (13:17) → `recherche`. #980 ERFASSUNG-V2 Konzept bleibt in `umsetzung`. Telethema unverändert: **tägliche UI-Smoke-Schleife + ERFASSUNG-V2-Design-Review** parallel.
- **orchestrator: weiterhin 0 Einträge** auf der Projekte-Hub-API (6. Bestätigung seit Okt.) — Lücke ungelöst, hängt an fehlendem Board-Zugang über die API.

**2026-12-09 10:31 (Rotation kpt + orchestrator):**
- **KPT-Board wieder aktiv (Tagesanstieg):** 5 neue Einträge (4× `idee`, 1× `design_review`) — erste Bewegung seit 08:00. Themen: Symptomerfassung V2 (#980/#981), i18n-Key-Vollständigkeit (#982/#983/#984). Kein Phasenwechsel bei Alt-Einträgen.
- **Neue Phase `design_review` produktiv:** #980 (ERFASSUNG-V2 Konzept) ist der erste Eintrag, der ein Konzeptdokument + Design-Tokens + Mockup-Satz statt eines Bug-Findings trägt. Phase ist damit mehr als ein Sammelbecken für Reviews.
- **orchestrator: unverändert 0 Einträge** auf der Projekte-Hub-API (5. Bestätigung seit Okt.) — Lücke ungelöst; Board-Status nur über Repo.

**2026-12-09 04:30 (Rotation kpt + jan-assistant; crypto-max/f3k Dormant-Check):**
- **Alle Boards ruhend:** Seit 2026-12-08 09:29 (#979 UI-Smoke-Review erledigt) kein neuer Eintrag und kein Phasenwechsel auf keinem Board. kpt 912 stabil (erledigt 303), jan-assistant 31, crypto-max 5, f3k 2 — unverändert.
- **Altbestand steigt leicht:** KPT offen 513, davon **398 >30 Tage** (12-08: 394). Trend bestätigt sich, keine neue Ursache.
- Tägliche Smoke-Kette intakt (#979 = 12-08); ein 12-09-Review fehlt um 05:30 CEST noch, Zeitfenster aber offen — kein Bruch. Offene Kette unverändert: #972 (freigabe, Review-Dok auf origin), #973/#974 (file://-Messfalle + Smoke-Tool-Fix, M1/M2).

**2026-12-08 12:45 (Rotation orchestrator + jan-assistant + kpt):**
- **kpt 911→912 (+1):** #979 „Review: UI-Smoke KPT-Staging 2026-12-08" erledigt (09:29) — tägliche Smoke-Schleife läuft planmässig durch, **keine neuen offenen Findings** heute. Offene Kette bleibt: #972 (freigabe — Review-Dok auf origin fehlt), #973 M1 / #974 M2 (Smoke-Tool-Fix) weiter in umsetzung.
- **orchestrator: weiterhin 0 Einträge** auf der API (4. Bestätigung seit Okt.) — Lücke unverändert, Board-Daten nur über Repo.
- **jan-assistant: unverändert 31** (28 erledigt; offen nur #962 kognitive Testmodule + #725 Belege-Freigabe). Keine neuen Insights.


**2026-12-07 23:50 (Rotation kpt → orchestrator → f3k):**
- **kpt 902→911 (+9):** Neue Phase **testing** (2 Einträge) — „Engpass Pipeline" (offene Befunde) greift teilweise: testing-Phase wird jetzt aktiv befüllt.
- 12-07: 2 UI-Smoke-Findings erledigt (#976 lokalisiertes Datum PEM-Fenster, #977 Montag-Button 390px); Smoke-Review #975 abgeschlossen. #973 (file://-Static-Assets) + #974 (Smoke-Tool-Fix) offen in umsetzung — M1/M2 nicht final gelöst.
- **orchestrator: weiterhin 0 Einträge** auf der Projekte-Hub-API (bekannte Lücke seit Okt.) — Board-Daten nur über Repo; die lokale kanban.db (345 Tasks) ist das Default-Board (neuropsych-tests), NICHT das Orchestrator-Board.
- **f3k: unverändert** (2/2 erledigt). jan-assistant: 31 Einträge, #978 = vorheriger Hub-Run (16:26).

**2026-12-07 (KPT-Board):** Board **911 Einträge** (vorher 905, Dez weiter gewachsen). Telethema wird **QA-Messzuverlässigkeit**: KPT-Staging-UI-Smoke läuft jetzt **täglich** (12-06 #972, 12-07 #975) — wiederkehrendes Muster, dass gemeldete Überlagerungen überwiegend **Messartefakte** (H2/H3, Glyphen) statt echter Layout-Defekte sind; Belegkette nötig (#972 freigabe — Review-Dokument fehlte auf origin). Zwei strukturelle Findings: **M1** — Mess-Harness unter `file://`/ohne Asset-Auflösung misst Nav als `position:static` mit transparenter BG, alle Overlap-Werte wertlos; erst nach `qa_fix_assets_20261206.py` (141/141 Assets) belastbar. **M2** — der seit 2026-10-27 geforderte Smoke-Tool-Fix (Range.getClientRects, checkVisibility-Filter) weiter offen; Tageszahl als Quelle nicht vertrauenswürdig → H1/H2/H3 noch blockiert. Am 12-07 zwei Defekte beim Smoke behoben: PEM-Reaktionsfenster zeigte lokalisiertes Datum statt ISO (#976, pem_risk.html:70), Wochen-Streifen zeigte Montag-Button bei 390px (#977, #week-days flex gap). Review-Welle setzt sich fort (a11y-Touch-Ziele ≥44 px weiter dominierend): #970 expand-timeline-btn 26x14 px (< 44 px) → behoben, #966 APP-A17 neue 4-Tab-Navigation (Heute/Erfassen/Verlauf/Mehr), #967 APP-A31 Barrierefreiheits-Audit (9/9 Befunde behoben), #968/#969 P13-Konsistenz + P16-Diagramm-Lesbarkeit verifiziert. #964 Uhr crasht beim Fasenwechsel weiter in Umsetzung.
**2026-12-05 (KPT-Board):** Board **905 Einträge** (Okt 583 → Dez 905, stark gewachsen), **508 offen**. Durchlaufender Audit-/QA-Takt: grosse Welle von Review-/Review-Befund-Einträgen (kalender_v6, Medical-Tracker, Wear-OS-Tiles v1.2, Lemon-Squeezy-Paywall, iOS-OAuth, WCAG-Kontraste) — Telethema **Barrierefreiheit**: Touch-Ziele ≥44 px (Header/Nav lagen bei 27–37 px), Schriftgrösse ≥12 px, WCAG-AA-Kontrast. Neue offene Bugs: #964 Uhr crasht beim Fasenwechsel, #944 Aktivitätserfassung (falsche Zeiten/doppelte Felder), #947 Dashboard-Darstellung Regression (Handy/Tablet/PC, Randkorrektur verloren). In Umsetzung: LINIE von a11y-Befund → Fix → Re-Verifikation (mehrstufige QA-Schleife ist das dominante Board-Muster).
**2026-12-05 (jan-assistant):** 30 Einträge, 1 offen (#962 neue kognitive Testmodule — Zahlen-Punktezählen et al.).
**2026-12-05:** kijan-neuropsychological-tests — **NEUES GROSSES E2E-VORHABEN** (nicht im Hub erfasst). 27 neuropsychologische Module werden im E2E-Harness repariert (3 Batches: anamnese/moca/semfluct, stroop..sdmt, btrac..feedback). i18n-/Locale-Audit über 8 Locales (DE/EN/FR/ES/IT ja/nl/pt/zh-CN) parallel. **Harness-Blocker (wiederkehrend):** E2E-Läufe hängen/hängen nach Lauf — networkidle2-Detached-Frame am Start, fehlendes `process.exit`/`unref` (erklärt 3600s-Timeouts), PUPPETEER_EXECUTABLE_PATH wird bei Container-Neustart verworfen. **Infra-Fixes:** `kpt-deliver.sh --docs-only` durchreichen (Exit 6 bei Doku-Lieferungen), Done-Gate `no_code_reason`-Integrationsbug, Plattenreserve-Guard (100%-Füllung brach Worker). **Bereinigt:** verwaiste Worktrees mit unborn-HEAD + massenhaft gestageten Dateien (Prod-Branch-Gefahr).
**2026-12-06 (crypto-max):** Board 5 Einträge, 1 offen. Neu und bisher nicht im Hub: **#961 Fertigstellungsgrad-Audit (erledigt 2026-12-01)** — Ergebnis **NO-GO für Phase 1**: Out-of-Sample-Netto −27,4 % p.a. statt > +7,5 %, Drawdown bis 18,6 %. Phase 0a nur 1 von 5 DoD-Kriterien erfüllt (offen: Nutzertrennung, Audit-Log, Backup-Restore, 4-Wochen-Spread-Beobachtung, frühestens 2026-12-16). Phase 1–3 unter 10 % Fertigstellungsgrad — planmässig, nicht Rückstand. Grösste Lücke unverändert: **Multi-User-Fundament** (user_id, Autorisierung pro Route, Audit-Log, Backups; 4–5 Tasks). Wenige offene Tasks sind also kein Zeichen von Fertigstellung, sondern von blockiertem Phasenstart. Artefakt: `docs/plan/FERTIGSTELLUNGSGRAD-AUDIT-2026-12-01.md` (origin/main `1bf6604`). **#938 (freigabe, seit 2026-11-26):** Deployment auf Host `krypto` wartet auf SSH/Tailnet-Zugang und echte `.env`-Secrets — im Container grundsätzlich nicht auflösbar (`getent hosts krypto` schlägt fehl). Muster: **Container-Grenze erzeugt Dauer-Blocker**; solche Tasks gehören als `NEEDS_USER_DECISION` nach `freigabe`, nicht in die Auto-Retry-Schleife (15-min-Intervall verbrennt Ressourcen).
**2026-12-06 (f3k):** Board 2 Einträge, beide erledigt (Synergy-II-Profile CAD→XFOIL verifiziert; LLM-Provider auf openrouter/requesty umgestellt). Keine offene Arbeit.

**2026-07-24 13:30:** KijanPersonalTracker-hermes hermes `65c74e6` — **SYNCED vs origin/hermes** (0 divergence) — **⚠️ 327+ BEHIND vs origin/dev** (Submodul kpt-backend auf dev!) — GEN-003 merged — 9 Submodules: kpt-backend `ON dev(5260991), 327 behind origin/dev` — kpt-app-ciq `HERMES(e73048a) MASSIVE REDUCTION: 661mc→221mc, 85xml→29xml, 56png→26png, 91md→39md, 1180→378 total (-802 files)` — kpt-doc `DIVERGED(11,30) WIDENING` — kpt-admin `SYNCED(6db642a)` — kpt-common-barrels-ciq `SYNCED(7999fb9)` — kpt-datafield-ciq `SYNCED(37127c4)` — kpt-symptoms-app `SYNCED` — kpt-website `SYNCED` — kpt-website-pre-release `BEHIND(3)` — **kpt-backend NOW ON dev BRANCH (was DETACHED)** — **kpt-backend services: integrity_check + pattern_detection GONE — only activity_ranking_engine + pacing_engine remain** — **kpt-backend routers shrunk: personal 104KB (-63KB), activities 94KB (-41KB)** — **kpt-app-ciq massive file reduction: 378 total (was 1180, -802!)** — **MASSIVE STATE CHANGES**
**2026-07-22 14:00:** KijanPersonalTracker-hermes hermes `65c74e6` — **SYNCED vs origin/hermes** (0 divergence) — **⚠️ 747+ BEHIND vs origin/dev** (massiver Backlog!) — GEN-003 merged — 9 Submodules: kpt-backend `DETACHED(588fce1)` — kpt-app-ciq `SYNCED(local=0,remote=0)` 661mc/**1180** total (+122 files) — kpt-doc `10 AHEAD / 30 BEHIND` — kpt-admin `SYNCED(6db642a)` — kpt-common-barrels-ciq `SYNCED(7999fb9)` — kpt-datafield-ciq `SYNCED(37127c4)` — kpt-symptoms-app `SYNCED` — kpt-website `SYNCED` — kpt-website-pre-release `SYNCED` — **kpt-app-ciq +122 files vs prev** — **kpt-doc divergence WIDENING** — **STABLE** (0 new changes vs prev run — repo counts confirmed stable)
**2026-07-21 14:00:** kpt-backend HEAD `588fce1` — **DETACHED (no branch)** — **55 py in app/** (app/40, routers/22, services/6, dal/6, jobs/4) — **22 router files** — **6 services** (activity_aggregation, activity_ranking_engine, pacing_engine, pattern_detection, integrity_check, __init__) — **Router sizes: personal.py 168KB ⚠️, activities.py 135KB ⚠️, projects.py 53KB ⚠️, reports.py 42KB, projects_context.py 40KB** — **5 routers > 30KB** — **73 migrations** (alembic_activity:34, alembic_admin:18, alembic_health:15, alembic_projects:6 — **+27 vs prev 46**) — **_safe_commit() pattern** — **Recent commits: 588fce1(GEN-003 fix)** — **959 total files** — **CHANGED** (migrations +27: 34+18+15+6; routers: 24→22 files; personal.py -4KB, activities.py -4KB)

**2026-07-21 14:00:** kpt-app-ciq hermes `e73048a` — **661 .mc / 85 .xml / 56 .png / 91 .md / 1058 total** — **MASSIVE GROWTH** (was 220mc/84xml/45png/26md/340 total — **+718 files**) — **⚠️ 9 deprecated method() calls** (8 real + 1 in .worktrees — ScreenFlowController.mc:4 + TimeWindowMenuDelegate.mc:3 + KijanActivityTrackerService.mc:1 + .worktrees/KijanActivityTrackerService.mc:1) — **FSM-Rewrite COMPLETE** — **SYNCED** (local=0, remote=0) — **UNCHANGED** (0 new since 2026-07-20)

**2026-07-24 13:30:** kpt-doc hermes `8bd73de` — **11 AHEAD / 30 BEHIND vs origin/hermes** (DIVERGED — widening) — docs-only repo — **SCRUMSYNC TELEMETRY** — **CHANGED** (ahead: 10→11, behind: 30 stable)

**2026-07-24 13:30:** kijan-orchestrator-langgraph `199f7ca` — **134 total files, 22 py** — **v2.2.0** — **ARCHITECTURE.md 29KB** — **5 memory fix docs** (18+27+98+134+104 lines) — **38 funcs in adapter.py, 56 in cluster.py** — **9 config files** (5 env configs + 3 docker-compose + 1 main) — **STABLE** (last commit 2026-07-03, reduced from 169 total files)

**2026-07-24 13:30:** EdgeTxSync `3136f06` — **dev branch** — **110 py files** (prod code) — **105K report_generator.py, 89K SyncRadios.py, 57K plotting.py** — **PR #122 merged** (backend-client-separation) — **STABLE** (last commit 2026-07-08)

**2026-07-24 13:30:** ESP32-t6-current `6fa6e88` — **main branch** — **11 product files** (C/C++) — **BUG-003: JBD/BMS + Victron BLE + TFT display support** — **STABLE**

**2026-07-24 13:30:** ESP32-Catfeeder-and-Scale `46897f7` — **dev branch** — **6 product files** (C/C++) — **BUG-001: eink update + platformio sync** — **STABLE**

**2026-07-24 13:30:** ESP32-RC-current-sensor `6e62326` — **main branch** — **1 product file** (C/C++) — **BUG-002: display mode cycling via BOOT button** — **STABLE**

**2026-07-24 13:30:** catfeeder-mqtt `5490639` — **main branch** — **2 product files** (Python) — **STABLE** (last commit 2025-08-06)

**2026-07-24 13:30:** crypto-max — **11 product files** (research/crypto-arb-cli: index.js, package.json, 3 MD docs) — **main branch, 2 commits** — **STABLE** (last commit 2026-07-08, v0.6.9 release)

**2026-07-08 18:00:** inav — **2,898 C files** — **189 branches** — **STABLE** (last commit 2026-04-12)

**2026-07-08 18:00:** edgetx — **648 C files** — **STABLE** (last commit 2026-06-11)

**2026-07-08 18:00:** edgetx-rc-settings — **1,886 files** — **STABLE** (last commit 2025-12-28)

**2026-07-08 18:00:** kijan-rc-settings — **116 files** — **STABLE** (last commit 2025-12-05)

**2026-07-08 18:00:** connectiq-sdk-manager — **16 files** — **STABLE** (last commit 2026-03-12)

**Workflow-Verbesserungen:**
  - Branch-Offset-Thresholds: CRITICAL (>100) → HIGH (>50) → WARNING (>10) → OK (≤10)
  - **AGENTS.md Enforcement:** Task-ID required for ALL changes, commit-msg hook + pre-push hook + CI gate
  - **Alembic Migration Stacks:** alembic_activity(18), alembic_admin(13), alembic_health(7), alembic_projects(4) — **42 TOTAL** (was 73, reduced significantly)
  - **Alembic Idempotent Pattern:** check column existence before ALTER TABLE
  - **Alembic Partition Reordering:** migration error handling
  - **Alembic Rename Table:** safe table rename pattern
  - **i18n Layer:** app/i18n.py + translations/ JSON files auto-loaded at startup
  - **Git-Sync vor jedem Task:** `hermes-branch-watcher` + `server-first-git-sync`
  - **Branch-Offset-Monitoring:** delta > 10 → TASKS.md als veraltet markieren
  - **TASKS.md nie blind vertrauen** — immer verification protocol anwenden
  - **Submodule State dual prüfen** — working tree + remote
  - **Kanban.db LEER** — 0 Tabellen mit Daten, kanban-cli nicht funktional
  - **Dashboard Summary Cards UI Spec LIVE** — kpt-doc/SPECIFICATIONS/
  - **FSM Phase-Aware Routing COMPLETE** — kpt-app-ciq: 19 commits FSM-Rewrite
  - **_safe_commit() Pattern:** kpt-backend: helper to prevent commit/rollback mismatch (BE-04)
  - **kpt-backend NOW ON dev BRANCH:** Was DETACHED (588fce1) — now on dev (5260991) — **327 behind origin/dev**

#### Knowledge-Hub-Konsolidierung (Stand 2026-12-08)
- Die Projekte-Hub-API führt nur noch **kpt (911), jan-assistant (31), crypto-max (5), f3k (2)**. Die Projekte `orchestrator`, `esp32-rc` und `kijan-website` sind aus der API verschwunden — ihre Themen laufen unter kpt weiter. Die Board-Rotation darf nur noch existierende Projekte abfragen; Einträge für gelöschte Projekte liefern still `count: 0` (kein Fehler, also nicht als "Ruhe im Board" fehldeuten).
- **f3k ist im Hub dormannt:** 2 Einträge, beide `erledigt`, letzte Aktivität 2026-11-17 (LLM-Provider-Fallback openrouter/requesty; XFOIL-Verifikation der Synergy-II-Profile aus CAD). f3k-Arbeit läuft offenbar außerhalb des Hubs weiter.
- **KPT Staging-UI-Smoke ist institutionalisiert:** täglicher Smoke-Lauf auf Staging, Findings werden am selben Tag als Bug-Einträge angelegt und binnen Stunden behoben (12-06 und 12-07 jeweils Finding→fix am selben Tag). Qualitätssicherung erfolgt damit laufend statt in Release-Reviews.
- **Freigabe-Gate "Review-Dokument auf origin":** Ein Smoke-Review gilt als nicht geliefert, wenn das Review-Dokument fehlt (#972, Phase freigabe) — Befunddokumente müssen wie Code auf origin landen, sonst blockiert die Freigabe.
- **QA-Messumgebung file://-Falle:** Unter `file://` brechen `/static`-Referenzen und damit die Nav-Semantik (#973, #974 offen) — Browser-Smokes immer über HTTP(s) fahren, sonst misst die QA-Umgebung ein anderes Verhalten als Staging.
- **Rückstau bleibt das Hauptproblem:** 394 offene KPT-Einträge >30 Tage (2026-12-08, gegen 382 am 16.11.) — trotz hoher Erledigungsrate (302 erledigt / 69 abgelehnt). Die Beschleunigung erreicht den Altbestand nicht.

### technical_patterns (Technische Muster)

*Wiederverwendbare Architektur- und Implementierungsmuster.*

#### HAL (Health Aggregation Layer) v2.0
- **Architecture:** Client → Import → Storage → Aggregation → Correlation → Trend → Report
- **Data Model:** 31 tables, monthly partitioning, UUIDv7 for time-series
- **Correlation:** Pearson r between all factors and outcomes, cache + nightly recomputation
- **Trend Detection:** OLS regression + CUSUM algorithm
- **Report:** 2-stage (statistical → AI/MedGemma) + PDF export
- **Import:** Bearable CSV pipeline for cross-platform health data
- **DB:** Separate PostgreSQL instance von Admin/Activity DB
- **Status (2026-07-24):** HAL Phase 2 **STILL PARTIAL** (committed) — **Service Layer PARTIALLY IMPLEMENTIERT**: activity_ranking_engine.py + pacing_engine.py (2 services) — **activity_aggregation, integrity_check, pattern_detection GONE from disk** — **correlation_engine, trend_engine, report_service, import_service NICHT auf Disk** — **1 spec file ready (SPECS.md)** in _specs/health-aggregation-layer/ — **CHANGED** (3 services removed)
- **Spec (2026-07-08):** 27 _specs/health-aggregation-layer/ files — **UNCHANGED**
- **Nächster Schritt:** HAL Phase 3 — correlation_engine.py, trend_engine.py, report_service.py, import_service.py, i18n_layer.py implementieren

#### Auth & Data
- **Auth-Muster:** JWT-basierte Authentifizierung (Kijan)
- **Health-DB-Pattern:** UUIDv7, Extended Tracking Tables, monthly partitioning
- **HAL-Pattern:** Health Aggregation Layer mit Time-Series
- **Alembic-First:** alembic revision --autogenerate → review → two-phase migration
- **i18n-Pattern:** 9 Sprachen (DE/EN/FR/ES/IT ja/nl/pt/zh-CN) mit JSON-Translation-Files + i18n Layer Enum
- **FeedbackMetric-Trigger:** after_activity/after_pause/after_session booleans
- **RankingQueue-Worker:** DB-backed queue (RankingTask/RankingResult) mit polling worker
- **DeviceSyncStats:** Sync-Status pro Gerät tracken
- **DatafieldPairingCode:** Device-Pairing-Code Management
- **ActivityEnergyCost:** Energy-Costs pro Activity/Slot
- **HealthMetric:** 12,228L range-partitioned table
- **Router-Growth Pattern (IMPROVING):** personal.py **104KB** (-63KB ⚡), activities.py **94KB** (-41KB ⚡), projects.py **51KB** (stable) — **5 routers > 30KB** (auth_enhanced 24KB, pdf 22KB, metrics 14KB) — **MASSIVE REDUCTION** (personal -63KB, activities -41KB) — **NEEDS REFACTOR**
- **PDF Template Pattern (STABIL):** pdf_custom.html + pdf_project.html + reports.py 5.6KB
- **4-DB-Pattern (STABIL):** admin/activity/projects/health engines mit URL-dedup, Neon pooler compatibility, SSL CA cert handling
- **execute_with_retry Pattern (STABIL):** 3-fach retry (InvalidCachedStatementError → OperationalError → InterfaceError)
- **engine/session dedup Pattern (STABIL):** _engine_cache + _session_cache
- **Database URL Validation Pattern (STABIL):** validate_database_urls() bei Startup
- **SSL CA cert fallback (STABIL):** _aiven/ca.pem mit CERT_NONE fallback
- **Neon pooler detection (STABIL):** `-pooler.` im URL → NullPool
- **Session Management Pattern (STABIL):** Per-database AsyncSession factories mit expire_on_commit=False
- **DAL health_dal.py (STABIL):** Repository Pattern für HAL
- **activity_ranking_engine Pattern (STABIL):** app/services/activity_ranking_engine.py
- **pacing_engine Pattern (STABIL):** app/services/pacing_engine.py
- **New Router Pattern (STABIL):** auth_enhanced.py (711L), pdf.py (711L), metrics.py (14KB) — auth and reporting separation

#### Watch App / Monkey C
- **ScreenFlow FSM:** 38 transition rules, overlay queue chain, mPendingScreen deferral
- **FSM Phase-Aware Routing (COMPLETE):** kpt-app-ciq `e73048a` — Phase-division: ActivePhaseTrackerView + RestPhaseTrackerView, ScreenFlowConfig pure data pattern, PhaseChangeFeedbackCallback + Delegate, PhaseDurationAdjustmentUI
- **Subclass Pattern (COMPLETE):** ActivePhaseTrackerView extends KijanPersonalTrackerView
- **Hardening:** Lang.Method() migration — **3 deprecated `method(:symbol)` calls REMAINING** (all in TimeWindowMenuDelegate.mc:43,53,60) — **MAINTAINED from prev run** — **NEEDS FINAL FIX**
- **EnergyScreen:** 80 Zeilen (production) — gradient background, timeline graph, spoon marker bitmap
- **Overlay Stacking Pattern (STABIL):** Overlay-Queue-Chain mit auto-dismiss timer
- **ActivitySession (STABIL):** Singleton context pattern (sCurrent) mit start()/get()/isActive()/clear()
- **Transition Validation (STABIL):** _canGo() always true — validation in ScreenFlowConfig layer
- **Re-entry Prevention (COMPLETE):** commit `9b2ab5f`
- **Feedback Param Validation (COMPLETE):** commits `e087abf`, `cb12b11`
- **i18n 9-Sprachen (STABIL):** strings.xml 335 Zeilen — DE/EN/FR/ES/IT ja/nl/pt/zh-CN

#### KPT Web/App: i18n-Keys & Screenshot-Harness
- **KEY-Fallback-Falle (wiederkehrend):** Fehlende Übersetzungen erschienen als **roher Key-String** (`nav_features`), weil Loader (`lang.js`, `dashboard/index.html`) den Key selbst zurückgaben. Muster: Fallback-Kette **aktuelle Sprache → en → de**, nie roher Key.
- **Vollständigkeits-Prüfung:** `tools/check-i18n-keys.py` (Exit 1 bei Lücken) — Referenz = Vereinigung aller Sprachen. Referenzbestände: Website-i18n 86 Keys, `dashboard/i18n` 226 Keys, `expo-app/src/i18n` 679 Keys (de/en). Registriert als `make check-i18n` bzw. `npm run check:i18n` — läuft bisher **nur manuell**, Pipeline-Eintrag ist offen.
- **Schweizer Schreibweise (DE):** `ss` statt `ß` — im Prüfskript automatisierbar, im Review manuell geprüft.
- **Chromium im Container (2 Voraussetzungen, beide Pflicht):**
  1. `LD_LIBRARY_PATH` auf chrome-libs (libnspr4/libnss3) + pango → sonst **Exit 127** (Chromium startet nicht).
  2. `FONTCONFIG_PATH`/`FONTCONFIG_FILE` auf `/workspace/runtimes/fonts` → ohne Fontconfig **SIGABRT (Exit 134)** beim Rendern von CJK-Seiten.
  Ursache der früheren Chromium-Abstürze war damit **nicht der Seiteninhalt**, sondern die Container-Umgebung. Beide Settings in `tools/shoot_i18n_390.py` fest verdrahtet; für alle weiteren Playwright-Screenshot-Skripte (z. B. `tools/shoot_dashboard.py`) noch zu übernehmen.
- **Screening-Stichprobe:** 390 px für ja/pt auf Startseite + Dashboard, Screenshots committed — Sichtprüfung statt nur Key-Counts.

#### KPT Symptomerfassung: UX-Messung & Patientensicht
- **Tap-/Zeit-Budget als Messgrösse:** Ist-Messung (Web 390px, de-CH) voller Tageseintrag **14 Taps / 12,4 s / 4,23 Bildschirmhöhen**. Zielwerte: voller Eintrag ≤8 Taps / ≤20 s, Crash-Modus ≤2 Taps, Nachtrag ≤3 Taps.
- **PEM muss in der Symptomliste stehen** — der gravierendste Befund aus der ME/CFS-Patienten-Review. Energie-Skala 1–10 ist zu fein.
- **Formular-Tricks:** eingeklappte Zeilen wirken wie Pflichtfelder → Vorbelegung nutzen; Crash-Modus braucht sichtbare Sprach-Notiz; Desktop-Spalten-Gewichtung der Crash-Karte zurücknehmen.
- **Artefakt-Kette:** Konzept-Doc + gemeinsame Design-Tokens (App + Web in einer JSON) + Mockup-Set pro Variante — Konzeptphase trägt also bereits messbare Zielwerte und Review-Stimmen.

#### Cross-Product Patterns
- **Subagent Pattern:** Fresh context per task + 2-stage review
- **Cron-Pfad-Lookup:** `/workspace/Github/<product>/` als authoritative path
- **TASKS.md Verification:** File-existence check + commit-hash check
- **Submodule Divergence:** Working Tree ≠ Remote Branch — immer beide prüfen
- **Stub Detection:** Line count threshold + keyword grep + integration check
- **AGENTS.md Enforcement:** kpt-backend + KijanPersonalTracker-hermes — Task-ID required, commit-msg hook, pre-push hook, CI gate
- **ConfigStore Migration:** Properties → ConfigStore pattern (dashboard URL/PIN)
- **Housekeeping Cron:** scripts/run_housekeeping.sh (8h interval)

#### kijan-orchestrator-langgraph Pattern
- **Purpose:** Intelligent local LLM routing + on-demand model lifecycle management
- **Architecture:** Adapter → Router → llama-server instances (30+ models)
- **Key files:** adapter.py (83KB, 38 funcs), cluster.py (44KB, 56 funcs), app.py (435KB)
- **Memory Layer:** qdrant_store, redis_store, embedding, knowledge_base — **5 fix docs** (18-134 lines each)
- **Benchmark:** benchmark/core.py + benchmark/orchestrator.py + benchmark/generate_model_info.py (87KB)
- **Config:** 5 YAML configs (aimax, hx.macci, hx.wsl, hx, macci) + docker-compose configs
- **IDLE_EVICTION first-request pattern:** First request after >10min idle → always-on model (qwen3_4b)
- **Client-Specific Behavior:** Cline, Hermes, Claude Code, curl/OpenAI SDK — **3-tier fallback chain**
- **Status:** Active development, v2.2.0, aimax cluster (AMD iGPU, 64GB RAM), 134 total files (22 py, 81 md)

#### EdgeTxSync Pattern
- **Purpose:** EdgeTX radio configuration sync + log analysis
- **Key files:** EdgeTxSyncModels.py (142KB), SyncRadios.py (89KB), report_generator.py (105KB), plotting.py (57KB)
- **Architecture:** Model sync + log analyzer + map tile downloader + flight summarizer
- **Status:** Active, PR #122 merged (backend-client-separation), 110 py files

#### KPT Reifegrad 5: Spec-first + Flag-Gating
- **Spec-first:** Labor/Termin (S5-Q3a) und lernende Kosten/PEM-Last (S5-Q4a) werden als Datenmodell-Spec (`docs/spec/`, `docs/reviews/data-science/`) festgeschrieben, bevor Code entsteht — Review-Dokument ist das Lieferartefakt, kein Diff.
- **Flag-Gating:** Analytics-Prototypen default-off per Kill-Switch (`learned_costs_enabled`; fehlende Zeile = disabled) statt env- oder config-abhaengigem Rollout.
- **Lag-Fenster statt Sofortwirkung:** Belastung wirkt ueber ein explizites Zeitfenster (PEM-Last 24–72 h) mit Carryover-Korrektur (`max_deduct_active`, konservativ 0.5–1.5x) statt sofortiger Verrechnung.
### risk_patterns (Risikomuster)

Risk | Produkt | Level | Lösung |
------|---------|-------|--------|
**Main Repo: SYNCED** | KijanPersonalTracker-hermes | ✅ **SYNCED vs hermes** (0 divergence) — **⚠️ 327+ BEHIND vs origin/dev** (reduced from 747+) — **IMPROVING** |
**kpt-backend: ON dev(5260991)** | kpt-backend | ⚠️ **ON dev — 327 behind origin/dev** — Was DETACHED — **BRANCH STATE FIXED** |
**kpt-app-ciq: v0.90.5 — MASSIVE REDUCTION** | kpt-app-ciq | ⚠️ **378 total (was 1180, -802!)** — 680 files in .worktrees (NOT product code) — real source: 249 files — **POSSIBLE SUBMODULE RESET?** — **NEEDS INVESTIGATION** |
**EdgeTxSync HEAD** | EdgeTxSync | ✅ | HEAD 3136f06 (ETX-01: Docker/windows build artifacts, PR #122 merged) — **STABLE** |
**kpt-doc: DIVERGED(11,30)** | kpt-doc | ⚠️ **DIVERGED** — 11 local / 30 remote — **WARNING: Divergence WIDENING** (was 10/30) |
**kpt-website-pre-release: 3 BEHIND** | kpt-website-pre-release | ⚠️ **3 commits behind origin/hermes** (was SYNCED) |
**Alle anderen Submodules: SYNCED** | kpt-admin/kpt-common-barrels-ciq/kpt-datafield-ciq/kpt-symptoms-app/kpt-website | ✅ **SYNCED** — kpt-datafield-ciq 4 behind origin |
**Deprecated method( calls** | kpt-app-ciq | 🟢 **MAINTAINED** | **3 calls** (was 9) in TimeWindowMenuDelegate.mc — **NEEDS FINAL FIX** |
**Alembic 42 migrations (REDUCED)** | kpt-backend | 🟢 **REDUCED** | alembic_activity(18), alembic_admin(13), alembic_health(7), alembic_projects(4) — **42 TOTAL** (was 73, -31!) |
**Router Growth (IMPROVING!)** | kpt-backend | 🟢 **MASSIVE IMPROVEMENT** | personal **104KB** (-63KB ⚡), activities **94KB** (-41KB ⚡), projects **51KB** (stable) — **MASSIVE REDUCTION** |
**crypto-max node_modules** | crypto-max | ⚠️ | 444 total vs 11 product — **node_modules/ muss in Counts ausgeschlossen werden** |
**Fabricated-Complete** | Kijan | ⚠️ | TASKS.md claims file exists/complete → aber Datei nie erstellt — **UNCHANGED** |
**TASKS.md existiert nur in kpt-doc** | Kijan | ⚠️ | kpt-doc/_tasks/TASKS.md existiert noch — **UNCHANGED** |
**Stub als Completed** | Kijan | ⚠️ | Line count < 200 → stub — **UNCHANGED** |
**Committed-Then-Deleted** | Kijan | ⚠️ | `git log --diff-filter=D` detection — **UNCHANGED** |
**Submodule Divergence** | Kijan | ⚠️ | Dual-check: working tree + remote branch — **UNCHANGED** |
**CR/CRLF** | Alle | ⚠️ | `core.autocrlf input + core.eol lf` — **UNCHANGED** |
**Bare Submodules** | Alle | ⚠️ | TASKS.md als Source of Truth — **UNCHANGED** |
**LXC Docker** | Remote VM | ⚠️ | `172.17.0.1` statt `host.docker.internal` — **UNCHANGED** |
**Dead Paths** | Kijan | ⚠️ | `/data/Github/` und `/workspace/Github/KijanPersonalTracker/` tot — **UNCHANGED** |
**DeltaInputScreen** | Kijan | ⚠️ | Intentional gelöscht — nie ohne explizite Anfrage wiederimplementieren — **UNCHANGED** |
**kpt-backend services REMOVED** | kpt-backend | 🟡 | **activity_aggregation, integrity_check, pattern_detection GONE from app/services/** — only activity_ranking_engine + pacing_engine remain — **MASSIVE LOSS** |

### tool_recommendations (Tool-Empfehlungen)

Tool | Einsatzgebiet | Produkt |
------|-------------|---------|
- **kanban-orchestrator** | Multi-Agent Workflows mit Kanban | Alle |
- **subagent-driven-development** | TDD + 2-stage Review | Alle |
- **multi-model-routing** | Ressourcen-aware Model Selection | Alle |
- **hermes-branch-watcher** | Branch-Sicherheit + Offset-Monitoring | Alle |
- **energy-screen-audit** | Cron-safe EnergyScreen verification | Kijan |
- **task-claim-verification** | Universal TASKS.md verification | Alle |

---


## WISSENSaustausch-MECHanismen

1. **Automatisch:** Cron-Job aggregiert alle 6h alle Boards
2. **Manuell:** `hermes kanban list --tenant {name}` für Produkt-Status
3. **Push:** Bei wichtigen Insights sofortiger Cross-Project Alert
4. **Pull:** Orchestrator lädt relevante Skills/Knowledge vor Task-Ausführung

---


## Offene Befunde (Stand 2026-10-27)

Diese Punkte gelten, bis sie behoben oder ersetzt sind. Bei Änderung bitte den Abschnitt aktualisieren, nicht einen neuen anhängen.

- **Skill-Zuordnung auf dem KPT-Board:** 245 von 605 Einträgen zeigen auf Skills, die es nicht gibt (28 Namen). Einige Zuordnungen nennen Kategorien oder Profile statt Skills (`research`, `qa`, `devops`, `scrum-master`). Vor jeder Routing-Aussage gegen die Skill-Liste auf Platte prüfen.
- **Engpass Pipeline:** `testing` hat nur wenige Einträge, `freigabe` sammelt Bug-Findings und keine Release-Kandidaten. `freigabe` ist deshalb kein Zeichen für ein volles Board.
- **i18n-Key-Lücken sind still:** Ohne Pipeline-Eintrag für `check-i18n-keys.py` kommen Lücken lautlos zurück (Stand 12-09: beide Repos prüfen manuell, GitHub Actions sind aus). Roh-Key-Fallback maskiert Lücken zusätzlich — Fallback-Kette auf en/de ist die Ursache, nicht die Lösung.
- **Chromium-Container-Abstürze sind Umgebungs-, keine Inhalts-Bugs:** SIGABRT/Exit 134 bei CJK-Seiten kommt von fehlendem Fontconfig. Wer Chromium-Skripte neu schreibt, muss `LD_LIBRARY_PATH` **und** `FONTCONFIG_PATH` setzen, sonst diagnostiziert man den falschen Fehler.
- **Energie-Skalen-Design:** 1–10 ist für ME/CFS-Patient:innen zu fein; PEM fehlt in der Symptomliste — Symptomlisten immer gegen die Kern-Pathologie prüfen, nicht nur UI-politisch.
- **Wartet auf Eingabe:** Board jan-assistant, Eintrag #615 (ARD-Radiotext). Es fehlen vier Inhaltsparameter vom Nutzer. Kein automatischer Übergang.

