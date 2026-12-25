## Cross-Project Knowledge Hub

> Stand: 2026-12-25 07:50 UTC (Rotation: kpt; letzte Vollpruefung 2026-10-27). Dieser Hub haelt **nur noch Wissen, das ueber den Tag hinaus gilt**: Kategorien, Muster und Regeln.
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
- **KPT-Skalierung 2026-12-17:** 1020 Eintraege (gegenueber 911 am 12-08, +109 in 10 Tagen). Erledigungsrate bleibt hoch: 255 erledigt + 243 archiviert in 7 Tagen (~86 Tage/Schliessung). **Regel:** Bei >1000 Eintraegen priorisieren Altbestand-Abbau vor Feature-Work — sonst verschiebt sich die Aenderungsrate zugunsten von Altlasten.
- **kpt-Board-Rotation aktualisiert:** orchestrator liefert 0 Eintraege (bereits am 12-08 aus der API entfernt). jan-assistant hat nur noch 32 Eintraege (2 erledigt + 1 in Umsetzung in 7 Tagen) — sehr niedrige Durchsatzrate, konsolidiert. **Regel:** Projekte mit <50 Eintraegen und <5 aktiven in 7 Tagen als dormannt einstufen; Rotation nur noch auf Projekte mit substantieller Aktivitaet beschraenken.
- **Weitere Boards unveraendert bzw. dormant:** jan-assistant (Beleg-Freigabe, kognitive Testmodule) ohne Bewegung seit 03.12.; crypto-max und f3k zuletzt im November. **orchestrator weiterhin nicht ueber die Hub-API erreichbar** → Board-Rotation nur auf existierende Projekte legen; leere Boards nach 3 bestaetigten Nullen aus der Rotation nehmen.
**2026-12-18 05:47 (Rotation kpt + jan-assistant):**
- **KPT 1020→1051 (+31 seit 12-17).** Telethema wechselt von UI-Smoke zu **Datenschutz/DSGVO**: strukturierte F-Nummern-Serie (#1109–1126) fuer die KPT-Datenschutzseite (CH/EU), nahezu alle neu in `umsetzung` — #1109 (F-06 automatische Loeschung nicht implementiert, **hoch**), F-08 Profiling, F-09 DSFA, F-10 Drittland-Uebermittlung, F-11 DSGVO/EU-Vertreter, F-12 Server-/IP-Logdaten, F-13 Google Fonts, F-14 Auftragsverarbeiter-Vertraege unbelegt, F-15 Stand-Datum hart codiert, F-16 Sprachversion weicht ab (Platzhalter-Zaehlung) u. a. Dazu #1104 (Review Datenschutzseite) und #1037 (Entscheidung: 18 oeffentliche Platzhalter fuellen). **Regel:** Rechtskonformitaets-Audits laufen als nummerierte Befund-Serie (F-nn) und muessen komplett abgearbeitet werden — die automatisierte Loeschungszusage (F-06) ist der einzige echte Code-Eingriff, der Rest ist Text/Doku-Pflege.
- jan-assistant unveraendert (32 Eintraege, 2 in umsetzung: #962 kognitive Testmodule, #995 letzter Hub-Run). orchestrator weiterhin 0 ueber die API.
**2026-12-18 17:59 (Rotation kpt + jan-assistant):**
- **KPT 1051→1059 (+8).** Telethema wechselt von DSGVO-Seite zurück auf **kpt-backend-Security/Hardening**: #1131 „Review: Backend Security Findings Audit\" (t_b685e5c1) plus #1132–1135 als direkte Follow-up-Bugs (Health-Daten unverschluesselt at rest #60, `str(e)`-Leaks in HTTP-Fehlerantworten #408, keine Warning/Notification bei Force-Reauth/Secret-Rotation #410, entity_id unredacted / keine Log-Redaction #440). **Regel:** Security-Audits werden als nummerierte Befund-Serie (F-nn DSGVO/Rechtstext, R-nn Hosting/CH-EU, jetzt clean-Bugs am kpt-backend-Code) abgearbeitet; die Code-Follow-ups hängen alle am Review-Task t_b685e5c1.
- **Dashboard-Root HTTP 500 = einziger echter Defekt im 12-18-Smoke:** #1128 „KPT-UI-Smoke 2026-12-18\" (38 Befunde → 1 echter) → #1129 Bug `GET /d/{device_id}/` liefert 500 auf kpt-staging. Erneute Bestaetigung der Box-Overlap-Regel: 37 der 38 UI-Befunde sind Messartefakte.
- **#1130 freigabe:** Entscheidung noetig — KPT-App-Binary **<131072 B (128 KiB) auf fenix6** (Grössenlimit, Watch-App). Erfordert Jan-Freigabe, kein Code-Rest.
- Overnight-Review-Welle (Gruppen R/G/D, erstellt 00:15–01:30 12-18, bisher nicht im Hub): **R-Serie Hosting CH/EU** (R-1 CDN self-hosted, R-2 AdSense/Tailwind-CDN pruefen, R-3 LLM-Anbieter CH/EU, R-4 Klartext-DB-Passwort rotieren + Historie bereinigen, R-5 Prod-Dump-Zugriff regeln; Review #1097), **G-Serie App-Link-Flow** (G1/G2 auf einen Durchgang reduzieren, G6 40-Zeichen-PIN permanent sichtbar = Barrierefreiheits-Defekt, G7 kein Abbruch-/Timeout-Handling), **D1** Geräte-ID/PIN wird ohne Serverpruefung als „verbunden\" uebernommen. Hosting-Befundmuster: CH/EU-Konformitaet jetzt durchgehend auditiert (DSGVO/nDSG + No-Tracking + Hosting-Region).
|**2026-12-19 00:13 (Rotation kpt + jan-assistant):**
|- **KPT 1059→1072 (+13).** Telethema schliesst den Security-Audit ab: **#1145 „Review: Frontend/Auth Security Findings” (#42/#169/#527)** legt die drei altbekannten Findings zur Bestaetigung offen, und #1146/#1147/#1148 melden sie als **BEHOBEN — jeweils mit Live-Nachweis/Commit-Belegg** (#42 HMAC SECRET_KEY aus .env.staging.example, #169 auth.js-Wiring 2 CRITICAL, #527 Voice-Pipeline Schema-Mismatch 'type' vs 'domain') → die Legacy-Eintraege wurden daraufhin **archiviert**. **Regel:** Security-Befunde mit Nachweis (Commit/Beleg) schliessen als `todo_offen`-Closure-Serie inkl. Archivierung des Legacy-Eintrags, nicht nur als Statuswechsel; Closures werden als Review-Eintrag gebuendelt statt einzeln gemeldet.
|- **DSGVO/Hosting-Umsetzung anhaltend:** R-1 (CDN self-hosted), R-4 (DB-Passwort rotieren), F-04/07/10/11/14/15 sowie Review #1104 Datenschutzseite weiter in `umsetzung` — der Audit-Takt geht nahtlos vom Befund- ins Fix-Stadium ueber (kein Rueckstau an neuen offenen Findings).
|- jan-assistant unveraendert (33 Eintraege, 30 erledigt) — nur der eigene Hub-Run als letzte Aktivitaet. orchestrator weiterhin 0 ueber die API.
|**2026-12-19 06:22 (Rotation kpt + jan-assistant):**
|- **fenix6-Binary-Reduktion wird zum strukturierten Ingenieurs-Thema (#1149–#1154, alle `todo_offen`):** Nach der offenen Freigabe #1130 (<131072 B auf fenix6) startet die Reduktion als nummerierte P-Serie: **P0** Test*.mc aus release-`sourcePath` entfernen (monkey.jungle) — ohne diesen Schritt baut fenix6 ueberhaupt nicht; **P2-Korrektur** Locale-Reduktion wirkt nur ueber `resources-<lang>`-Verzeichnisse, nicht ueber `<iq:include>`; **P5** `Data`-Anteil = 121895 B = **93 % des fenix6-Budgets** → Ressourcen-Reduktion hat Vorrang; **P6** Core-Split der drei grossen Services (53 KB) in Fachmodule. **Regel:** Bei Garmin-CIQ-Binärgrenzen zuerst `Data`/Resources und Test-Dateien aus dem release-Pfad angehen, bevor Code umgeschrieben wird — der Grossteil des Budgets steckt in Daten, nicht im Code.
- **KPT-Board weiter aktiv (919, +7 ggü. 10:31).** i18n-Trio des Vormittags inzwischen **erledigt}: #982 (i18n-Key-Fallback Website+Dashboard), #983 (Chromium-Env/Fontconfig in allen Playwright-Screenshots), #984 (DE-Schweizer-ss im i18n-Prüfskript)** — Vormittags-Findings, noch am selben Tag fixiert (schnelle Turnaround-Schleife). Ebenfalls erledigt: #981 ME/CFS-Patienten-Review ERFASSUNG-V2 eingearbeitet.
- **Nachmittags: Review-Welle läuft weiter.** #985 „Review: KPT-UI-Smoke 2026-12-09" (12:59) → `recherche`; #986 „Review: ERFASSUNG-V2 Symptomerfassung (Konzept+Mockup)" (13:17) → `recherche`. #980 ERFASSUNG-V2 Konzept bleibt in `umsetzung`. Telethema unverändert: **tägliche UI-Smoke-Schleife + ERFASSUNG-V2-Design-Review** parallel.
- **orchestrator: weiterhin 0 Einträge** auf der Projekte-Hub-API (6. Bestätigung seit Okt.) — Lücke ungelöst, hängt an fehlendem Board-Zugang über die API.
**2026-12-19 12:27 (Rotation kpt + jan-assistant):**
- **KPT 1072→1079 (+7).** Telethema: **wiederkehrender 500er-Block im kpt-backend (DB-Partition-/i18n-Klasse).** Vier neue Live-reproduzierte Bugs an einem Vormittag: **#1142** `get_activity_costs` fragt `devices`/`device_links` in der `activity_db` (Tabellen existieren nur in der Admin-Partition → `UndefinedTable`, 500 in 0,10 s), **#1143** `energy_cost.py` filtert auf `Activity.status`, das das SQLAlchemy-Modell gar nicht hat (`AttributeError`, 500), **#1144** `/qr` rendert `qr.html` ohne `t` (13× `t.get(...)`, `UndefinedError`, 500), **#1141** Staging-Root-Dashboard 500 wegen einer Datenzeile im nächtlichen Prod→Staging-Restore. **Regel:** kpt-backend läuft mit getrennten DB-Partitionen (activity/admin); Routen, die Tabellen/Spalten aus einer anderen Partition oder aus dem Modell adressieren, sind eine wiederkehrende 500-Klasse — beim Empfang von 500ern zuerst DB-Partition/Modell-Schema des Queries prüfen, nicht den Handler.
- **#1155 freigabe:** Freigabe-Verifikation „Reibungsloses Verlinken” (t_a96a4a09) liegt zur Jan-Freigabe vor (Artefakt `docs/qa/t_a96a4a09-…-2026-12-19.md`). Closure-Serie aus #1146–#1148 (Security-Findings#42/#169/#527) weiter in todo_offen.
- jan-assistant unveraendert (33 Einträge, 30 erledigt). orchestrator weiterhin 0.
**2026-12-19 18:31 (Rotation kpt + jan-assistant):**
- **KPT 1079→1095 (+16).** Telethema: **fenix6-Groessenentscheidung wird zum strukturierten Engineering- + Entscheidungs-Thema** (gruppiert um offene Freigabe #1130 <131072 B). Neue Einsichten bzgl. Locale-Reduktion: **#1165 Locale-Reduktion senkt das fenix6-Speicherbudget NICHT (521.346 B konstant)**; **#1166 Annahme korrigieren — Locale-Reduktion behebt das Rez.Strings-Limit NICHT**; **#1152 P2-Korrektur: Locale-Reduktion wirkt nur ueber `resources-<lang>`-Verzeichnisse, nicht ueber `<iq:language>`**. **Regel:** Garmin-CIQ-Budget-Parameter sind unabhaengig (Speicher vs. Rez.Strings vs. Code) — eine Reduktion (z. B. Locales) verschiebt nicht zwangslaeufig die anderen Limits; jede Massnahme erst per Build-Messung belegen, Annahmen im Board explizit korrigieren statt fortzutragen.
- **#1171 P1: 825 `System.println`-Aufrufe entfernen = -72.091 B (-13,8 %, groesster gemessener Einzelhebel)** — neuer dominanter Hebel neben P0/P5/P6. **#1170 Review „fenix6 Groessenentscheidung”** buendelt Optionen A/B/C zu einem Entscheidungs-Brief fuer Jan, **#1172 Option C (eigenstaendige reduzierte f6-App als eigenes Produkt, 2–3 Mon.)** als Alternativ-Entscheidungsvorlage; **#1168 Entscheidung Jans** (Locales auf eng/deu/fre/ita, 5 Sprachen streichen). P-Serie komplett `todo_offen`.
- **Parallel dazu GTM-/Produktreifegrad-Themen in `todo_offen`:** #1157 Medizinprodukte-Gate KPT (**EU-MDR-Art.-2/Regel-11 + CH-MepV-Pruefung vor Launch**), #1158 PDF-Nachweis fuer den Sprechstunden-Bericht abschliessen, #1159 Preisentscheidungen (CHF Schweiz, Abo-Pause, Team-Lizenz), #1160 KI-Studio-Assets R17–R24 pruefen, #1161 Segment-Fokus B + Motif „Pacing ist Staerke” entscheiden.
- **Smoke-Infrastruktur:** #1162 „Review: KPT-UI-Smoke 2026-12-19” — **502-Serie + Funktions-Befunde nicht reproduzierbar, 0 Defekte, Root-500 behoben**; #1163 TODO: Smoke-Harness gegen transiente 502 haerten (Health-Preflight, 5xx-Lauf als Infrastruktur-Befund). **Regel:** transiente 5xx-Infrastrukturfehler im Smoke als Infrastruktur-Befund einordnen, nicht als Funktions-Defekt; der 12-18-Root-500 (#1129) ist damit endgueltig zu.
- P1-UI-Umsetzung laeuft weiter in `umsetzung`: #1060 (P1-5), #1061 (P1-6 Statuschips), #1063 (P1-8 A15 keine Alarm-Optik), #1044 (Review Brain-Fog-Modus app-weit) — die a11y-/Statuschip-Befundserie ist neben dem binary-Thema eigenstaendig aktiv.
- jan-assistant unveraendert (33 Eintraege, 30 erledigt). orchestrator weiterhin 0 ueber die API.
**2026-12-20 06:46 (Rotation kpt + jan-assistant):**
- **kpt 1121 Eintraege, +1 seit 00:39:** #1200 „Review: Abnahme Projektzeit-Korrekturen (t_d6f9f588)" `todo_offen` — **QA-Abnahme BESTANDEN**: Vollsuite 7167 passed / 131 failed, alle 131 vorbestehend, **kein Regressionstreffer auf Feature-Code**. Fuenf Korrekturfaelle (loeschen/teilen/zusammenfuehren/kappen/verschieben) gruen in `tests/test_project_time_integrity.py` (5/5): loeschen 600s->0s, verschieben 600s->500s, teilen->100s, zusammenfuehren 500s ohne Doppelzaehlung, kappen kapped<roh. UI-Nachweis 390px via Playwright-Harness (echte Templates, kein Overflow): `pz_projects_390.png`, `pz_project_detail_390.png`. Artefakt auf origin/dev: `docs/reviews/QA-Test-Reports/t_d6f9f588-abnahme-projektzeit-korrekturen-2026-12-19.md`, Commit `78826f57dcba9c1ac39b51708918a8e4ccaac1be`. **Regel:** bei Aggregat-/Summen-Korrekturen drei Nachweise kombinieren — (a) Feature-Test mit Vorher/Nachher-Summen, (b) expliziter Ausschluss, dass vorbestehende Baseline-Fails keine Regression sind, (c) echter Template-Render auf Mobilbreite; "Suite gruen" allein reicht bei Alt-Backlog mit 131 Alt-Fails nicht als Abnahme.
- jan-assistant 33 Eintraege, unveraendert (letzter Hub-Run-Eintrag #1127 vom 12-18). orchestrator weiterhin **0 Eintraege** ueber die Projekte-Hub-API (bekannte Luecke seit Okt.) — Board-Status nur ueber Repo.
- Marketing-/Launch-2027-Welle (#1174–#1199) unveraendert offen, kein neuer Phasenwechsel in diesem Fenster.

**2026-12-20 12:54 (Rotation kpt + jan-assistant):**
- **kpt 1121+10 (1201–1210), Vor-/Nachmittags-Welle.** Das S5-V4-Abnahme- und Datenschutz-Thema kumuliert in **einer Gesamtabnahme**: **#1202 „Review: S5-V4 Gesamtabnahme”** buendelt Wellness-Claims, Hosting/Tracking und CSV-Export — die Reifegrad-/Abnahme-Serie (#1200 Projektzeit-Korrekturen, dann S5-V4) erweitert sich damit von reinen Code-/QA-Abnahmen auf **Produkt-Claims (Wellness), Hosting-Konformitaet und Export-Pflichten** (Muster: Abnahmen pruefen jetzt App-Verhalten + Compliance/GTM gemeinsam, nicht nur Tests). Direkte Folge-Todos: **#1203 Hosting-Region CH/EU belegen**, **#1204 support.getharvest.com im Tracking-Pruefskript whitelisten**, **#1205 Risiken R-1..R-5 aus Hosting-/Tracking-Review abbauen**.
- **Datenschutzseite als Release-Blockierer mit Abhaengigkeits-Kette:** **#1206 Review Datenschutzseite (t_7fc64a01)** + **#1207 Inhaltsueberarbeitung nach prod releasen (Platzhalter noch live)** + **#1208 Hosting-Anbieter/OCI-Region/EU-CH-Betrieb von Jan bestaetigen** + **#1209 Stripe produktiv konfigurieren VOR Release der neuen Datenschutzseite**. **Regel:** Compliance-/Datenschutzseiten-Release haengt an der **Zahlungsanbieter-Prod-Konfiguration (Stripe)** und einer **Hosting-Region-Bestaetigung aus erster Hand** — die Datenschutzseite kann nicht vor Stripe-Prod und Jan-Bestaetigung live gehen; Reihenfolge: Stripe-Prod → Hosting-Region-Bele-g → Inhaltsrelease.
- **#1210 Symptoms-App Onboarding vereinfachen (ohne Credentials)** — neue UX-Richtung: Onboarding soll ohne Anmeldedaten funktionieren (Setzt G-Serie-App-Link-Flow-Thema fort; Widerspruch zur D1-Geräte-ID/PIN-Prüfung aus 12-18 abklaeren, wenn credentials-freies Onboarding die Verbindungspruefung umgeht).
- Smoke-Schleife bestaetigt sich erneut: **#1201 Review KPT-UI-Smoke 2026-12-20** — 502-Serie + Funktions-Befunde nicht reproduzierbar, **0 Defekte** (dritte Bestaetigung der Regel #1128/#1162: transiente 5xx = Infrastruktur-Befund, nicht Funktions-Defekt).
- jan-assistant 33 Eintraege, unveraendert; orchestrator weiterhin 0 ueber die API.

**2026-12-21 13:08 (Rotation kpt + jan-assistant):**
- **Security-Befund-Welle aus CI/Pipeline- & Backend-Audits feuert als `live`-Bugs:** #1137 (HIGH: checkout@v4 floating-major + langlebiges SUBMODULE_PAT), #1132 (Health-Daten Klartext at rest, keine Column-Level-Encryption), #1134 (keine Warnung/Notification bei Force-Reauth/Secret-Rotation), #1135 (keine Log-Redaction, entity_id unredacted). **Regel:** Die Audit-Schleife (ci-cd/security/privacy, 12/18) wird als konkreter `live`-Bug-Nachzug abgearbeitet; Secret-/Log-/At-Rest-Hygiene ist der aktive kpt-Backend-Fix-Strang.
- **fenix6-Verfahren und ein Geräte-Bug rücken in `umsetzung`:** #1130 (binary < 131072 B) und #1212 (monkey.jungle-Asset-Ausschluss) trotz offenem Entscheid (#1037 Datenschutz bleibt `freigabe`); #964 Uhr crasht beim Fasenwechsel. **Regel:** fenix6-Binary wandert vom Entscheidungs-Parkplatz in die mechanische Umsetzung.
- **Phasen-Bezeichnung vereinheitlicht: `vorschlag` → `idee`** (#1218–#1222 erscheinen nun als `idee`); jan-assistant: #725 KI-Hardware-/Laufkosten-Belege (Oracle+Anthropic) erledigt (Steuerkontext), 3 Voice-Notizen als unklare Aufträge archiviert (#1223–#1225).

**2026-12-21 07:03 (Rotation kpt):**
- **Geraete-Verknuepfung ohne Credentials ist belegt und wird als P-Serie umgesetzt (#1213–#1217):** Das Review „Garmin Android SDK – Geraete-Verknuepfung Symptoms App” (docs/reviews/garmin-device-linking/2026-12-20-android-sdk-device-linking.md) weist nach, dass das Koppeln Uhr↔Symptoms-App ohne manuelle Credentials machbar ist — und dass **Garmin-Auth-Tokens fuer Drittanbieter NICHT zugaenglich sind**: Health API ist serverseitig/nur im Business-Programm, Health Connect liefert nur Basisdaten einseitig → beide **bewusst aus dem Scope ausgelagert (#1217)**. Umsetzung als P0 Backend-Geraete-Link mit HMAC-Beweis (Phone-Registrierung + POST /devices/link mit nonce/signature, Server prueft die Uhr-Signatur ueber den Nonce, #1214), P1 MVP 6-stelliger Kurz-Code auf der Uhr (60–120 s, Rate-Limit, kein Garmin-Login, #1215), P2 Companion-SDK Auto-Erkennung (#1216). **Regel:** Damit ist der D1-Widerspruch aus 12-18 (credentials-freies Onboarding umgeht Verbindungspruefung) zugunsten eines HMAC/code-basierten Link-Beweises aufgeloest; die Garmin-Plattform erzwingt fuer Drittanbieter einen eigenen Link-Mechanismus, nicht die Health-API.
- **Zwei Entscheidungs-/Freigaben-Punkte buendeln sich:** **#1212 freigabe (NEEDS_USER_DECISION)** — fenix6-Ziel <131.072 B ist ohne Feature-Entfernung unerreichbar, Jans Genehmigung fuer `monkey.jungle`-Asset-Ausschluss faellig; **#1211 Datenschutz-Freigabe** (`todo_offen`) — wartet auf Jans Angaben zu Betreiber/Aufsichtsbehoerde/Hosting/LLM/AVV/Loeschfristen (Hub-Anker #1037), direkt verkettet mit dem Stripe-Prod-/Hosting-Release-Blocker (#1206–#1209).
- **Produkt wieder auf Patientenwert-Features, GTM-Welle tritt ab:** neue `vorschlag`-Welle #1218–#1222 (12-21 06:43–46) reiht sich in die ME/CFS-/Reizreduktions-Richtung ein — Kognitives Entlastungs-Dashboard (Reizreduktion bei Brain Fog), Energiebudget-Warnung vor geplanten Aktivitaeten (PEM-Prophylaxe), Status-Ampel fuer Angehoerige per privatem Link, Medikamenten-Vorratsanzeige + Nachbestell-Erinnerung, Ruhezeiten fuer Benachrichtigungen (Reminder-Hygiene gegen Reizflut). **Regel:** Nach der Launch-/Marketing-Review-Welle (12-20) pendelt das kpt-Board zu `vorschlag`-Feature-Vorschlaegen mit Patientenwert-Fokus zurueck — Features folgen dem Reizreduktions-/Pacing-Muster statt Compliance-Themen.

**2026-12-22 01:51 (Rotation kpt + jan-assistant):**
- **Backend-Security-/CI-Haertungssprint laeuft (#1132–#1139, #60/#408/#410/#440):** kpt-backend-Bugs in `live`/`umsetzung` beziehen sich auf interne Bugtracker-Nummern — Health-Daten unverschluesselt at rest (#60), str(e)-Leaks in HTTP-Fehlerantworten (#408), keine Warning/Notification bei Force-Reauth/Secret-Rotation (#410), keine Log-Redaction, entity_id unredacted (#440). Parallel CI-/Actions-Haertung aus #314: #1137 (live) checkout@v4 floating-major + SUBMODULE_PAT als langlebiges PAT, #1138/#1139 (erledigt) daily-apk permissions + fehlendes concurrency:/dependabot in Workflows. **Regel:** Nach der Security-Review-Runde (12-17/18 R/G-Serie) folgt jetzt die Implementation als intern nummerierte Bugserie — Missbrauch/Schwachstellen 1:1 in Aufgaben, nicht nur Befunddokumente.
- **fenix6-Groessenentscheidung wird als Entscheidungs-Memo fuer Jan verpackt:** #1226 (neu, `todo_offen`) „Review: fenix6 Groessenentscheidung — Entscheidungs-Memo für Jan" bereitet zu #1130 (Reduce binary <131.072 B) + Freigabegate #1212 auf; die Kette #1130→#1212→#1226 buendelt sich zu einem konkreten Jan-Entscheid.
- **Datenschutz-Pivot auf #1037:** „Entscheidung Jan: Datenschutzseite – 18 öffentliche Platzhalter füllen" ist jetzt `freigabe` (4.3h alt); parallel #1211 (Angaben Betreiber/Aufsicht/Hosting/LLM/AVV) weiter `todo_offen`. Zwei parallele Datenschutz-Entscheide warten auf Jan.
- **jan-assistant:** #725 erledigt — KI-Hardware-/Laufkosten-Belege (Oracle+Anthropic) fuer Steuerjahr 2025 abgeschlossen (Bezug Steuererklaerung). Drei Voice-Notizen #1223/#1224/#1225 als „unklar, kein ableitbarer Auftrag" archiviert.

**2026-12-22 08:00 (Rotation kpt + jan-assistant):**
- **KPT-Dashboard-UI-Welle (Darstellung-Fokus, interdisziplinaer):** Zwei neue Eintraege zu Dashboard-Darstellung: #1227 (`umsetzung`) Pacing-Darstellung korrupt/falsch gespalten, Text zu breit/ueberlagernd — Karte „Aktivitaetskosten" soll entfernt werden; #1228 (`todo_offen`) veraltete Metrik-Diagramm-Darstellung entfernen und durch neue Repraesentation ersetzen, Team wie bei Konzeptwelle (ME/CFS-Patient, Arzt, Psychologe, Grafiker, UI/UX-Designer). **Regel:** Wie die #1218–#1222- und #980-Konzeptwellen laeuft die Dashboard-Ueberarbeitung als Team-basiertes Redesign (Darstellung-Extraktion mit Fach-ROI) statt isoliertem Bugfix — UI-Defekte eskalieren zur Design-Welle mit expliziter Karten-/Diagramm-Entfernung.
- **Parallel laufende Implementierung (kpt `umsetzung`, heutige Updates):** #991 Schmerzblock/PEM-Farbsemantik/Hauptaktivitaet und #992 echtes HR-Loading + Persistenz gelernter Kontexte; #1039 Aktivitaetswechsel aus Gesundheitsdaten erkennen. Datenschutz-#1037 wieder in `freigabe` (02:40), fenix6-Binary-#1130 in `umsetzung` (07:00).

**2026-12-22 14:07 (Rotation kpt):**
- **Energieverlauf-Diagramm bekommt Konkretheit (#1229 `umsetzung`):** altes redundantes Energieverlauf-Diagramm entfernen, neues Diagramm bei grossen Bildschirmen groesser zeichnen (responsive Skalierung) und unter der 7-Tage-Minimum-Linie schwach rot, zwischen 7-Tage-Mittelwert- und 7-Tage-Minimum-Linie schwach orange einfärben — Min/Mittel/Max-Zonen machen den Ist-Zustand visuell greifbar; Darstellung moeglichst aus Bestands-Konzept uebernehmen. **Regel:** Nach der #1227/#1228-Entfernungswelle (Karte + Metrik-Diagramm) folgt #1229 als konkreter Ersatz-Entwurf fuer das Energieverlauf-Diagramm — die Dashboard-Welle ist also nicht nur Abbau, sondern Neugestaltung mit skalenorientierter Farbzonierung.
- **Aktivitaetskosten-Diagramm bekommt Zeitfenster-Auswahl (#1230 `idee`):** bisher nur „heute" (morgens leer); zusaetzlich `letzte 24h`, `Gestern` und `Letzte 7 Tage` anbieten, um leere Morgenansichten zu vermeiden. **Regel:** Leere Tagesansichten (kein Datenpunkt am Morgen) werden nicht als Bug behoben, sondern durch erweiterte Zeitfenster-Auswahl ergaenzt — Zeitfenster-Flexibilitaet statt Datenraum-Erweiterung.

**2026-12-23 02:28 (Rotation kpt):**
- **Datenschutz-F-Serie wechselt von Findings zu Umsetzung (Welle 2):** Innerhalb von ~6 h gingen #1107 (F-03 Normzitate Einwilligung/Widerruf/Meldung, hoch), #1108 (F-05 Hosting-Region/-Anbieter offen, hoch), #1109 (F-06 zugesagte automatische Loeschung nicht implementiert, hoch), #1118 (F-08 automatisierte Entscheidungsfindung/Profiling, mittel), #1119 (F-09 DSFA nicht erwaehnt, mittel), #1126 (F-16 Sprachversion weicht ab, niedrig) und #1102 (R-5 Prod-Dump-Zugriff, mittel) in `umsetzung`. **Regel:** Die zweite Welle bestaetigt die Zuordnung „F-01/F-02/F-03/F-16 = reine Text-/Normzitatkorrektur" gegen „F-05/F-06/F-08/F-09/R-5 = Code-/Betriebseingriff" — Datenschutz-Compliance laeuft weiter in zwei Tempo- und Kostenklassen parallel (Doku vs. Implementierung), nicht in einer.
- **Datenschutzseite und Repo-Realitaet driften auseinander (F-05):** der Review fand einen Widerspruch zwischen dem Hosting-Befund im Repo und dem Text der Datenschutzseite. **Regel:** Jede Aussage der Datenschutzseite zu Hosting-Region/-Anbieter gegen den tatsaechlichen Repo-/Deploy-Stand verifizieren, nicht gegen den Text selbst — Text-Fixes ohne Repo-Abgleich erzeugen gruene, aber falsche Aussagen.
- **DSFA und Profiling fehlen komplett (F-08/F-09):** weder automatische Entscheidungsfindung/Profiling noch eine Datenschutz-Folgenabschaetzung sind adressiert. **Regel:** Bei ME/CFS-Gesundheitsdaten (Verlaufs-/Prognosemodelle) ist eine DSFA-Pflichtfrage und ein Profiling-Hinweis Teil des Minimum-Datenschutzpakets, nicht der Schlussabschnitt.
- **Neue Risikoklasse: Prod-Daten in der Nicht-Prod-Umgebung (R-5):** `scripts/dump_prod.sh` kopiert alle vier Prod-Partitionen in die lokale Entwicklungs-DB; Gesundheitsdaten liegen damit ausserhalb des Prod-Systems in Kopie. Massnahme: Zugriff einschraenken, Aufbewahrungsfrist setzen, Loeschung nach Test-Ende; Betreiber-Checkliste in `PRIVACY.md` ergaenzt. **Regel:** Jeder Prod-Dump-Pfad braucht eine explizite Zugriffs-/Aufbewahrungsregel — sonst ist die Loeschzusage der Datenschutzseite (F-06) an der Quelle unterlaufen.
- **Nur noch ein Board aktiv (Rotation-Verengung):** kpt = 1148 Eintraege mit Aktivitaet bis 01:55; orchestrator weiterhin 0 Eintraege (3. Null in Folge); f3k 2 erledigt (letzte Aktivitaet 11-17), crypto-max 5 erledigt (letzte 12-13), jan-assistant 39 Eintraege mit 4 Voice-Notiz-Archivierungen (unklar, kein ableitbarer Auftrag) — Muster haelt an. **Regel:** Board-Rotation nur noch auf kpt (+ jan-assistant bei Voice-Meldungen); leere Boards nicht erneut pruefen.

**2026-12-23 08:51 (Rotation kpt):**
- **F-Serie Welle 3: zwei weitere Findings in `umsetzung` — F-13 als erste Mischklasse:** #1122 (F-12, Server-/IP-Logdaten fehlen in der Datenkategorie-Tabelle, mittel) ging 04:05, #1123 (F-13, Google Fonts als Drittanbieter-Skript nicht erwähnt, mittel) 05:45 in `umsetzung`. **Regel:** F-12 ist reine Textklasse (Zeile „Server-/Zugriffsprotokolle: IP, Zeitstempel, Pfad, User-Agent, Fehlercodes; keine Inhalte" ergänzen), F-13 dagegen eine *Mischklasse* mit zwei Lösungswegen — entweder `fonts.googleapis.com`/`fonts.gstatic.com` aus der produktiven CSP entfernen (Code-Eingriff) **oder** die Erklärung ergänzen (Text-Fix). Ein Finding mit Wahl zwischen Code- und Text-Fix braucht eine explizite Richtungs-Entscheidung, bevor Umsetzung beginnt; die bisherige Zwei-Klassen-These (Doku vs. Betrieb) ist damit um die Kategorie „beides möglich" erweitert.
- **#1212 (fenix6-Grössenentscheid) bleibt in `freigabe`, Update 08:40:** Jans Entscheidung zum `monkey.jungle`-Asset-Ausschluss ist weiterhin offen; das dazugehörige Entscheidungs-Memo #1226 (`todo_offen`) läuft parallel. **Regel:** Der fenix6-Entscheid (#1212) und das Datenschutz-#1037 sind die einzigen langlaufenden `freigabe`-Posten — sie warten nicht auf Code, sondern auf Jans Produkt-/Scope-Freigabe; kein erneutes Umsetzungs-Triaging solange beide in `freigabe` stehen.
- **Board-Rotation bestätigt Verengung:** kpt bleibt einziges aktives Produkt-Board (1148 Einträge; `umsetzung` 112, `live` 35, `freigabe` 3); jan-assistant bei 40 Einträgen (5 Voice-Archivierungen, weiterhin „unklar, kein ableitbarer Auftrag"); orchestrator 0 (4. Null in Folge), crypto-max 5, f3k 2, esp32-rc/kpt-app 0 — unverändert. Umsetzungslast konzentriert sich auf kpt (Datenschutz-F-Serie, Dashboard-UI-Welle, fenix6).

**2026-12-23 18:02 (Rotation kpt):**
- **Neuer CIQ-Bug-Cluster rund um „Früher starten" (kpt-app-ciq):** #1235 (bug, `umsetzung`, 15:05) — „Früher starten funktioniert nur bei erster Aktivität des Tages wenn keine Voraktivität da ist"; #1236 (todo_offen, 18:05) — nachgelagertes Review, Start-früher-Dialog soll nur bei Long Press verfügbar sein. Parallel wieder #944 (bug, `umsetzung`, Update 15:05) Aktivitätserfassung-Dashboard: falsche Zeiten, doppelte Zeiteingabefelder, Dauer nicht berechnet. Zeitgleichheit 15:05 deutet auf gebündelten CIQ-/Dashboard-Bug-Triage hin.
- **Schneller Bug→Review-Zyklus im CIQ-Strang:** Ein gemeldeter CIQ-Fehler (#1235) erzeugt innerhalb von 3 h bereits einen eigenen Review-Eintrag (#1236) zur UX-Entscheidung (Long-Press-Trigger). **Regel:** CIQ-Interaktions-Bugs werden nicht isoliert fixiert, sondern sofort um eine Trigger-/Gesten-Entscheidung (Long Press vs. Tap) erweitert — Interaktionsdesign ist beim CIQ-Formfaktor (kleines Display, Uhr) Teil der Bug-Auflösung.
- **Board unverändert aktiv (1150 Einträge, +2 ggü. 08:51);** Datenschutz-F-Serie (F-12/F-13 seit 08:51 keine neuen Phasenwechsel), fenix6-#1212 und #1037 weiter in `freigabe` auf Jan wartend. jan-assistant 40 Einträge (nur #962 offen), orchestrator weiterhin 0.

**2026-12-24 00:08 (Rotation kpt):**
**2026-12-24 19:36 (Rotation kpt):**
- **kpt 1152 Eintraege (unveraendert); einziger Phasenwechsel seit 13:30: #1235 (CIQ „Früher starten"-Bug) `umsetzung`→`freigabe` (17:05).** Der Dashboard/CIQ-Bug-Strang (#944 Aktivitaetserfassung weiter `umsetzung`, #1235) eskalierte damit in einen Jan-Entscheid — parallel zum Start-frueher-Review #1236 (Long-Press-Trigger). **Regel:** CIQ-Interaktions-Bugs mit UX-/Trigger-Entscheidung (Long Press vs. Tap) landen als `freigabe` bei Jan, nicht als isolierter Code-Fix; der zugehoerige Gesten-Review (#1236) bleibt als Umsetzungskontext offen.
- Freigabe-Parkplatz damit bei **vier Posten** (#1037 Datenschutz, #1212 fenix6, jetzt #1235 CIQ; #1211 Datenschutz-Angaben weiterhin `todo_offen`). jan-assistant unveraendert (40), orchestrator weiterhin 0 ueber die API.

**2026-12-24 13:30 (Rotation kpt):**
- **kpt 1152 Eintraege (+2 ggü. 1150 am 12-23 18:02).** Einziger neuer Eintrag: **#1238 „Review: KPT-Staging UI-Smoke 2026-12-22” (`todo_offen`, 12:40)** — naechster Lauf der taeglichen UI-Smoke-Review-Schleife (nach #1128/#1162/#1201/#1163); erwartungsgemaess wieder der Review-Kopf, kein neues Funktions-Thema. Parallel Update **#944 Aktivitaetserfassung-Dashboard (Nov-Altbestand) 09:55 zurück in `umsetzung`** — falsche Zeiten/doppelte Zeiteingabefelder/Dauer nicht berechnet, zusammen mit dem CIQ-„Früher starten\"-Bug (#1235) weiterhin der aktive CIQ-/Dashboard-Bug-Strang. Freigabe-Posten unveraendert (#1037 Datenschutz, #1212 fenix6). jan-assistant 40, orchestrator weiterhin 0, crypto-max 5 (dormant) — Rotation-Verengung auf kpt haelt an.
- **Regel bestaetigt (kein neues Muster):** Die taegliche UI-Smoke-Review-Schleife erzeugt seit 12-18 nur noch Review-Koepfe ohne neue Funktions-Findings; Dashboard-/CIQ-Bug-Altbestaende (#944/#1235) werden reaktiviert statt neu gemeldet — Smoke liefert keine neuen Insights, Board-Zuwachs kommt aus Re-Triaging von Altlasten.
- **Medikamenten-UX-Welle ist der aktive kpt-Arbeitsstrom (P1/P2-Serie + F3-F7, kumuliert in `umsetzung`):** Um 04:00–04:20 gingen einheitlich P1 (P1-2 PRN-Symptomzuordnung ohne Zusatzeingabe #1057, P1-3 Koppelungsverbot Nebenwirkung/Adherence #1058) und P2 (P2-1 Nebenwirkungs-Schweregrade neutral #1064, P2-2 Restmenge nur Text #1065, P2-3 Nebenwirkungen unter Beobachtungen #1066, P2-8 PRN-Formulierung #1071, P2-10 Du-Form ohne Imperativ #1073) sowie die Bedarf-/Nachfuell-Funktionen (F3 medication_needs #1030, F4 Nachfüllen #1031, F6 Erinnerung #1032, F7 1-Tap-Einnahmeweg #1034) in `umsetzung`. **Regel:** Medikamenten-Tracking wird als gebuendelte P-/F-Serie mit einer Review-Quelle (ME/CFS-Medikamenten-Spec `docs/spec/MEDIKAMENTE-2026-12.md`, Review-Kommentar 89219 auf t_8066cf49) umgesetzt; P1 = Datenmodell-Fixes, P2 = UX-/i18n-Sprachhandhabung, F3-F7 = neue Bedarf-/Nachfuell-Funktionen — Praeparat-Bedarf wird nicht mehr als isolierter Bug, sondern als Feature-Strang geliefert.
- **Tap-Budget und Nachfuell-Trigger folgen Pacing-/PEM-Regeln:** #1078 verlangt ein **Tages-Tap-Budget <= 60 s** statt Pro-Zeilen-Budget (5 Praeparate = 5+ Taps); #1077 verbietet proaktiven Nachfuell-CTA in S3 am Crash-Tag (Aktion nur in S4) — Medikamenten-UI wird gegen PEM getestet (keine Zweit-Aktionen unter Last). **Regel:** Medikamenten-Interaktionen werden wie Pacing-Features mit Energie-/Crash-Budget validiert (Tap-Limit/Tag, CTA nur in ruhigen Screens), nicht nur auf Vollstaendigkeit.
- **ME/CFS-Wirksamkeitsbelegung wird Studienreif (#1051 `umsetzung`):** FUNCAP-27 (Primaerendpunkt) + DSQ-PEM (NINDS-CDE-5) Beobachtungsstudien-Protokoll (S5-V3), n=66 auswertbar — geht mit der Medikamenten-Welle in Umsetzung.
- **Neue Ideeen-Welle Reizreduktion/Prediction (#1012/#1013/#1015 `recherche`):** Wetter-/Luftdruck als optionaler Symptom-Trigger, Notfall-/Besuchskarte (Medis/Diagnosen/Kontakte), Energiebudget-Rueckblick mit Wochenfazit — setzt das #1218–#1222 Pacing-/Reizreduktionsmuster fort, jetzt mit Trigger-/Kontext-Praediktion.
- **Freigabe-Posten unveraendert auf Jan wartend:** #1037 (Datenschutzseite, 18 Platzhalter) und #1212 (fenix6 <131.072 B) weiter `freigabe` — beide sind Entscheid-/Scope-Freigaben, kein Code-Triaging; S5-V4-Follow-ups (#1041 OCI-Region, #1042 Prognose-Texte, #1043 WeasyPrint) als Text-/Betriebs-Fixes in `umsetzung`. jan-assistant unveraendert (40 Eintraege, 0 seit 18:02), orchestrator weiterhin 0 ueber die API.
- **NEU 12-23 19:00: Pacing-Grenzwerte als Review/Entscheidungs-Doku (#1237 `todo_offen`):** Artefakt `docs/decisions/2026-12-pacing-grenzwerte.md` (kpt-doc) — Abgleich kpt-backend dev gegen `SPECS/FEAT-254_*`: 7 Festlegungen mit Quelle + Code-Stelle, Rechenbeispiele 40 J./RHR 55 (70 bpm) und 40 J./RHR 95 (108/99/90 bpm je Profil). **Sechs offene Punkte OP-1..6 an Jan** (100/120-%-Warnschwellen, 20-%-…). **Regel:** Pacing-/Grenzwert-Features werden als Review mit Source-Code-Stellen + Rechenbeispielen abgeliefert und landen mit einer OP-Liste expliziter Jan-Entscheidungen in `todo_offen` — die Zahlungs-/Grenzwert-Parameter brauchen Jans Festlegung, kein implizites Default.

**2026-12-25 01:43 (Rotation kpt):**
- **kpt 1152→1156 (+4).** Neuer **HrGuard-/fenix6-Paritäts-Cluster an 22:22** (gebündelt auf Review `todo_offen` #1239 t_2c350bf2): **#1240 `bug_gemeldet`** — HrGuard-Feature auf origin/dev **ohne dokumentierte Jan-Freigabe entfernt** (Prozess-Defekt); **#1241 `bug_gemeldet`** — `tests/test_hr_guard.py` referenziert geloeschte HrGuard-Dateien (roter Teststrang); **#1242 `todo_offen`** — fenix6-Groessenmessung auf aktuellem origin/dev-HEAD nachholen. **Regel:** Feature-Entfernungen und die dazugehoerige Binary-Groessenmessung muessen denselben Freigabe-/Review-Zyklus durchlaufen wie Neu-Features — wird eine Watch-App-Feature-Datei ohne Freigabedoku geloescht, entsteht ein doppelter Defekt (Feature-Wegfall + kaputte Tests) statt einer sauberen Scope-Reduktion.
- **Neue Dashboard-Entscheidungen wandern zu Jan (`freigabe`):** **#1227 (01:19)** — Pacing-Darstellung korrupt/falsch gespalten (Text zu breit/ueberlagernd), Karte „Aktivitaetskosten" entfernen; **#1235 (00:50)** — CIQ „Früher starten" funktioniert nur bei erster Aktivitaet des Tages, Funktions-Pruefung. Zwei parallele Dashboard-/CIQ-Freigaben ergaenzen die bestehenden (#1037 Datenschutz, #1212 fenix6).
- **Staging-Health:** #1019 (Record, `umsetzung`) — Staging page-sweep-fail `/pacing` 500 als transient eingestuft; #1238 Review KPT-Staging UI-Smoke 2026-12-22 (`todo_offen`) — weitere Bestaetigung der Smoke-Review-Kopf-Regel (keine neuen Funktions-Findings). Medikamenten-P1/P2/F3–F7-Welle weiter in `umsetzung` (kein Phasenwechsel in diesem Fenster). jan-assistant unveraendert (40), orchestrator weiterhin 0 ueber die API.

**2026-12-25 07:50 (Rotation kpt):**
- **kpt 1156→1162 (+6). Dashboard-/CIQ-Freigaben deployed:** **#1227** (Pacing-Darstellung korrupt, Karte „Aktivitaetskosten\" entfernen) und **#1235** (CIQ „Früher starten\" nur bei erster Aktivitaet) wanderten beide `freigabe` → **`live`** — der Jan-Entscheid-Loop der 01:43er-Runde ist geschlossen; parallel bleibt die REST-Groesse der Dash-/CIQ-Bug-Serie `umsetzung` (#944, #1235-Nachfolger).
- **NEU 12-25 05:28: QA-pytest-Suite-Befundcluster (t_56f7ed62) — 6 Eintraege gebuendelt:** **#1243** (`todo_offen`) Review der QA-pytest-Suite auf dev, **134 Fehler nach Ursache gruppiert**; dazu `bug_gemeldet`: **#1244** FEAT-671 Quick-Entry-Dialog fehlt, **#1245** i18n-Audit rot (47 Template-Keys fehlen in `en.json` + `checkin_history_*`/`pdf_gutachten_*`), **#1246** Icon-/Emoji-Guards (24 Tests ohne benoetigte Glyphen PEM/Calendar-Bucket/Microbreak), **#1247** Feedback-Metrik Plan-Limit `basic=1` blockiert Tests, **#1248** Template-Loader-Bug in Test `test_t_e722eec3`. **Regel:** Ist die pytest-Suite einmal rot, kommen die Einzel-Befunde wie die F-/R-Serie als gebuendelter, nach Ursache gruppierter Cluster (`bug_gemeldet` + ein Review-Kopf `todo_offen`), nicht einzeln — der Review-Kopf #1243 ist der Einstieg, der Cluster erste Hinweis auf die gemeinsame Wurzel (i18n-Keys, Icon-Glyphen, Plan-Limit, Template-Loader = 4 getrennte Defektgruppen).

**2026-12-22 20:18 (Rotation kpt + jan-assistant):** *(nur Updates, keine neuen Items)*
- **fenix6-Groessenentscheidung formal geschlossen (#1130 `erledigt`):** Status dokumentiert als „unerreichbar ohne Feature-Verlust" — die komplette Binary-Serie (P-Serie, <131.072 B) ist damit als Plattform-Grenze belegt und abgeschlossen; der verbleibende offene Punkt ist allein Jans Freigabe-Entscheid **#1212 (20:20)** fuer den `monkey.jungle`-Asset-Ausschluss. **Regel:** Ueberschreitet ein fenix6-Ziel eine harte Plattform-/Binary-Grenze, wird der technische Task mit dokumentiertem Infeasibility-Status geschlossen und die Entscheidung (Feature-Wegfall vs. Scope-Verlust) explizit an Jan eskaliert — kein erneutes opt-out an derselben Grenze.
- **G1/G2-Link-Flow in Umsetzung (#1093 `umsetzung` 16:40):** der in der 12-18er Review-Runde beanstandete mehrstufige Geraete-Verbindungsweg wird als ein Durchgang umgebaut — Session-Login **und** Code-Tausch entfallen komplett.
- **DSGVO-Normzitat-Korrekturen in Umsetzung (#1105 F-01 / #1106 F-02, `umsetzung`, hoch):** falsche nDSG-Abschnittsverweise in Rechtsgrundlage (Abschnitt 4) und Betroffenenrechten (Abschnitt 12) werden als reine Text-/Norm-Zitatkorrekturen behoben (kein Feature-Arbeit); beide hoch priorisiert.
- **Datenschutz-#1037 wieder `freigabe` (20:15):** bleibt neben #1212 der zweite parallele Jan-Entscheid (18 oeffentliche Platzhalter + Betreiber/Aufsicht/Hosting/LLM/AVV-Angaben).
- **jan-assistant:** drei weitere Voice-Notizen #1231/#1232/#1233 (15:39) als „unklar, kein ableitbarer Auftrag" archiviert — Muster haelt an.

**2026-12-20 00:39 (Rotation kpt + jan-assistant):**
- **Telethema wechselt auf Marketingkonzept Launch 2027 — Review-Runde 2 (#1173) wird zur nummerierten Muss/Sollte-Kritikserie #1174–#1191 plus Launch-Aufbau-Todos.** Die Fenix6-/Binary-P-Serie bleibt parallel `todo_offen`; die Daten/(F-nn)/Security-(R/G)-Audit-Schleife tritt ab. Neue Befundserie (Muster wie F-/R-Serie): Preisstufen↔Produkt-Tarife unklar (#1174, #1191 Praxis-39-EUR fehlt in allen Assets #1177, #1175 Team-Stufe im Konzept gesperrt/Asset sichtbar), CH-Sprachstrategie (drei Fassungen versprochen, null erstellt #1179), Sie/Du-Widerspruch zw. Länderplan AT und Assets (#1180), Budget-Summen/Wochenzahl inkonsistent (#1183), Segmentbezeichnungen weichen vom 30.09.-Konzept ab (#1184), gerätloser Einstiegspfad fehlt (#1186), Abgrenzung Selbstbeobachtung/Beratung + Mehrfachprofile (#1187), Zahlungsanbieter Stripe vs. LemonSqueezy (#1190). Dazu konkrete Vermarktungs-Aufbau-Todos: Play-Store-D0 (#1194), Landingpage/FAQ/Analytics/E-Mail-Kanal (#1195), Sprechstunden-PDF-Pfad verifizieren (#1196), Asset-Textkorrekturen vor Store (#1197); `freigabe`: optionaler Apple/Google-Konto-Verbindungsschritt im Watch-Onboarding (#1199). **Regel:** Wie DSGVO-F- und Security-R-Serien laufen Launch-/Marketing-Reviews als nummerierte Muss/Sollte-Befundserie und münden direkt in Aufbau-Todos (Store/Preis/Zahlung/Onboarding); Review-Runden 2+ produzieren v. a. Konsistenz-Findings zwischen Konzept und Assets, keine neuen Design-Fragen.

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
|**Main Repo: SYNCED** | KijanPersonalTracker-hermes | ✅ **SYNCED vs hermes** (0 divergence) — **⚠️ 327+ BEHIND vs origin/dev** (reduced from 747+) — **IMPROVING** |
|**kpt-backend: ON dev(5260991)** | kpt-backend | ⚠️ **ON dev — 327 behind origin/dev** — Was DETACHED — **BRANCH STATE FIXED** |
|**kpt-app-ciq: v0.90.5 — MASSIVE REDUCTION** | kpt-app-ciq | ⚠️ **378 total (was 1180, -802!)** — 680 files in .worktrees (NOT product code) — real source: 249 files — **POSSIBLE SUBMODULE RESET?** — **NEEDS INVESTIGATION** |
|**EdgeTxSync HEAD** | EdgeTxSync | ✅ | HEAD 3136f06 (ETX-01: Docker/windows build artifacts, PR #122 merged) — **STABLE** |
|**kpt-doc: DIVERGED(11,30)** | kpt-doc | ⚠️ **DIVERGED** — 11 local / 30 remote — **WARNING: Divergence WIDENING** (was 10/30) |
|**kpt-website-pre-release: 3 BEHIND** | kpt-website-pre-release | ⚠️ **3 commits behind origin/hermes** (was SYNCED) |
|**jan-assistant: LOW THROUGHPUT** | jan-assistant | ⚠️ **32 total ideas, 2 recent (7d)** — 1 erledigt + 1 umsetzung — project consolidating, low activity |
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


## Offene Befunde (Stand 2026-12-18)

Diese Punkte gelten, bis sie behoben oder ersetzt sind. Bei Änderung bitte den Abschnitt aktualisieren, nicht einen neuen anhängen.

- **Skill-Zuordnung auf dem KPT-Board:** 245 von 605 Einträgen zeigen auf Skills, die es nicht gibt (28 Namen). Einige Zuordnungen nennen Kategorien oder Profile statt Skills (`research`, `qa`, `devops`, `scrum-master`). Vor jeder Routing-Aussage gegen die Skill-Liste auf Platte prüfen.
- **Engpass Pipeline:** `testing` hat nur wenige Einträge, `freigabe` sammelt Bug-Findings und keine Release-Kandidaten. `freigabe` ist deshalb kein Zeichen für ein volles Board.
- **i18n-Key-Lücken sind still:** Ohne Pipeline-Eintrag für `check-i18n-keys.py` kommen Lücken lautlos zurück (Stand 12-09: beide Repos prüfen manuell, GitHub Actions sind aus). Roh-Key-Fallback maskiert Lücken zusätzlich — Fallback-Kette auf en/de ist die Ursache, nicht die Lösung.
- **Chromium-Container-Abstürze sind Umgebungs-, keine Inhalts-Bugs:** SIGABRT/Exit 134 bei CJK-Seiten kommt von fehlendem Fontconfig. Wer Chromium-Skripte neu schreibt, muss `LD_LIBRARY_PATH` **und** `FONTCONFIG_PATH` setzen, sonst diagnostiziert man den falschen Fehler.
- **Energie-Skalen-Design:** 1–10 ist für ME/CFS-Patient:innen zu fein; PEM fehlt in der Symptomliste — Symptomlisten immer gegen die Kern-Pathologie prüfen, nicht nur UI-politisch.
- **Wartet auf Eingabe:** Board jan-assistant, Eintrag #615 (ARD-Radiotext). Es fehlen vier Inhaltsparameter vom Nutzer. Kein automatischer Übergang.
- **KPT Altbestand wächst weiter:** Trotz hoher Erledigungsrate (255 erledigt / 7 Tage) wächst der Altbestand (>30 Tage) — die Beschleunigung erreicht ihn nicht. 109 neue Einträge in 10 Tagen übersteigen die Altbestand-Abarbeitung.
- **Submodule-Divergenz nicht mehr verifizierbar:** kpt-doc und kpt-website-pre-release Divergenz-Daten (11/30 bzw. 3 behind) können nicht gegen Remote geprüft werden (Repos nicht erreichbar). **NEU: regelmässige Remote-Prüfung einplanen, sonst veralten diese Daten.**
- **jan-assistant dormannt:** 32 Einträge, nur 2 in 7 Tagen aktiv. Projekt konsolidiert sich — ggf. aus Rotation entfernen wenn keine Aktivität.
- **NEU 12-18: CH/EU-Datenschutz- & Sicherheits-Compliance-Sweep (kpt, IDs 1097–1126):** Ein durchgehender Review hat Datenschutz-/Hosting- und Sicherheits-Risiken aufgedeckt, die als F-01…F-16 (Normzitate nDSG, Auftragsverarbeiter, DSFA, Drittland, Löschgarantien), R-1…R-5 (CDN-Skripte self-hosten, AdSense/Tailwind aus Marketing, LLM-Anbieter CH/EU, Klartext-DB-Passwort rotieren, Prod-Dumps Access) und Gx/Link-Flow-Themen auf dem Board liegen. Kern-Insight: Selbst der Review ("Datenschutzseite KPT") bemängelt die eigene Seite — Datenschutz-/Compliance-Themen sind ein laufender, regelhaft wiederkehrender Arbeitsstrom, kein einmaliger Fix. Vor jedem einreichenden Datenschutz-/Sicherheits-Artefakt die F-/R-Reihe gegenprüfen (Normzitate, Hosting-Region, Drittanbieter-Skripte, Passwort-Handling).
- **NEU 12-23: Die F-Serie läuft in zwei Tempo-/Kostenklassen parallel (kpt, IDs 1102–1126):** Text-/Normzitatkorrektur (F-01/F-02/F-03/F-16) vs. Code-/Betriebseingriff (F-05 Hosting-Region, F-06 automatische Löschung, F-08 Profiling, F-09 DSFA, R-5 Prod-Dumps in der Dev-Umgebung). Zwei neue offene Kernfragen: Datenschutzseite und Repo-Realität driften auseinander (Text-Fix ohne Repo-Abgleich = grün, aber falsch), und Prod-Daten liegen ausserhalb des Prod-Systems in der lokalen Dev-DB (`scripts/dump_prod.sh`) — jeder Prod-Dump-Pfad braucht Zugriffs-/Aufbewahrungs-/Löschregel, sonst wird F-06 an der Quelle unterlaufen.

