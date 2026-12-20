---
name: ki-studio
description: "KI-Studio (ki-studio.kijan.ch): Marketing-Bilder per API erzeugen — Personas, Szenen, Render-Anfragen, geprüfte Assets abholen."
version: 1.0.0
author: kpt-marketing
metadata:
  team: kpt-marketing
---

# KI-Studio (Bildproduktion)

## Triggers
- Bildmaterial für Kampagnen, Website, Social, Store, Presse wird gebraucht
- Moodboard/Shotlist soll in echte Entwürfe umgesetzt werden

## Zugang
- Spezifikation: `kpt-marketing/api/ki-studio-marketing-api.md` (Quelle der Wahrheit, vor Nutzung lesen).
- Umgebungsvariablen (nur im Profil `marketing`): `KI_STUDIO_URL` (Basis, ohne Pfad), `MARKETING_USER`, `MARKETING_PASSWORD`. **Werte nie ausgeben, loggen, committen oder in Worklogs/Kommentare schreiben.**
- HTTP Basic, immer einen eigenen User-Agent senden (sonst 403 vom Filter vor dem Server):
  `curl -sS -A kpt-marketing/1.0 -u "$MARKETING_USER:$MARKETING_PASSWORD" "$KI_STUDIO_URL/api/mk/info"`
- Rolle `marketing`: nur `/marketing`, `/api/mk/*`, `/mk/datei/*`. Prüfung und Referenz setzen sind Admin (Jan) — nicht versuchen.

## Ablauf
1. `GET /api/mk/info` — Formate, Stil, Regeln, Persona-Felder, Szenentypen lesen.
2. Personas anlegen/wiederverwenden (`/personas`) — vielfältig, echte Alltagsmenschen, passend zum Briefing; vorhandene zuerst prüfen statt Dubletten.
3. Szenen (`/szenen`, `typ` pose|gespraech|situation|interaktion, `ort`, bis 3 weitere Personas mit `ref.png`). Presets nutzen: `gespraech_arzt`, `situation_ruhepause`, `interaktion_pause`, …
4. Render-Anfrage `POST /anfragen` (`persona`, `szenen[]`, `formate[]`, `anzahl` klein halten, `titel`, `notiz` mit Kampagnen-/Task-ID). Kein `callback_url` (Agent ist nicht erreichbar) — Ergebnis per Polling.
5. Polling `GET /api/mk/events?seit=<id>` sparsam (≥ 60 s Abstand). Sichtbar sind nur Assets mit Prüfung `ok`.
6. Feedback umsetzen: `GET /api/mk/feedback` (oder Events `typ: "feedback"`) lesen. Jans Hinweise pro Bild (was nicht passt / verbessern) in Folge-Anfragen einarbeiten (Szene/`notiz` anpassen, Bezug zum alten Asset in `notiz`). Feedback nie ignorieren; nicht umsetzbare Punkte im Task-Kommentar begründen.
7. Assets bewerten (`PATCH /assets/<pid>/<datei>`: titel, tags, notiz, status freigegeben/abgelehnt), Probleme melden (`/melden`).
8. In kpt-marketing nur **Verweise** ablegen (Asset-ID, Titel, Verwendungszweck) — Bilddateien > 5 MB nicht ins Repo.

## Regeln
- Briefing-Bildsprache: ruhig, würdevoll, Alltag; keine Fitness-/Leistungsmotive, Betroffene nicht leidend inszenieren.
- **KI-Kennzeichnung**: jedes verwendete Bild als KI-generiert kennzeichnen (Bildunterschrift/Alt-Text/Impressum).
- Nur Assets mit Prüfung `ok` verwenden. Keine Umgehung von Sperren oder Prüf-Gate.
- Keine echten Personen nachbilden, keine Marken-Logos prominent.
- **Sportuhr im Bild:** immer eine runde Garmin Fenix oder Epix mit dem KPT-Hauptscreen auf dem Display. Dafür `kpt-marketing/assets/geraet/kpt-hauptscreen-rund-454.png` als Inhalt hochladen und per `einblendung` Typ `screen` (`quad` = Displayecken, `ref: true`) einsetzen. Keine erfundenen Uhr-Oberflächen, keine eckigen Uhren.
- **Dokumente im Bild:** nur Dokumente mit Gesundheitskontext (Symptomtagebuch, KPT-Bericht, Arztbericht, Befund, Medikationsplan). Keine Rechnungen, Verträge oder Bürounterlagen. In Szenentext oder `notiz` ausdrücklich verlangen.
- Bilder, die gegen diese Regeln verstossen, nicht verwenden. Neu anfragen.
- Render-Last gering halten: erst 1–2 Testbilder je Szene, dann Varianten.
