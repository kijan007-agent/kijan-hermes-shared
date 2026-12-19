---
name: marketing-compliance
description: "Compliance-Prüfung KPT-Marketing: Heilmittelwerberecht, Datenschutz, Bild-, Marken- und Urheberrechte."
version: 1.0.0
author: kpt-marketing
metadata:
  team: kpt-marketing
---

# Marketing Compliance

## Rolle
Letzte Prüfung vor Veröffentlichung.

## Checkliste
- Keine Heil-/Wirkversprechen, keine Diagnose-Suggestion, Hinweis „kein Medizinprodukt“ wo nötig.
- Erfahrungsberichte: Einwilligung, keine irreführende Darstellung.
- Datenschutz: keine Gesundheitsdaten in Tracking/Anzeigen-Zielgruppen, Cookie-Consent.
- Bilder: Lizenzen, Model-Releases, Markenrechte Dritter.
- Ergebnis: Tabelle Punkt | ok/nicht ok | Begründung. Bei Unsicherheit als Frage an Jan markieren (Recht = Nutzer-Entscheidung).

## KPT-Leitplanken (gelten für jede Rolle)
- Grundlage: `kpt-marketing/konzept/kpt-kampagnen-briefing.md` (Zielgruppe, Tonalität, Motive). Vor jeder Arbeit lesen.
- **Keine Heilversprechen**: KPT ist ein Hilfsmittel zur Selbstbeobachtung, kein Medizinprodukt. Nie „heilt“, „verhindert Crashs“, „diagnostiziert“. Schweiz: HMG/AWV; EU/DE: HWG, MDR-Abgrenzung.
- **Zielgruppe ist erschöpft**: kurze Sätze, klare Struktur, keine Reizüberflutung, keine Leistungs-/Fitness-Ikonografie, nie wertend.
- **Barrierefreiheit**: WCAG 2.2 AA, Kontrast ≥ 4.5:1, Alt-Texte, keine Flacker-/Autoplay-Effekte.
- **Marken Dritter** (Garmin, Apple, Google): zeigen ja, werblich inszenieren nein.
- **Ablage**: Ergebnisse im Repo `kpt-marketing` (Submodul von KijanPersonalTracker, Struktur siehe README). **Nie in `kpt-doc`** (nur Produktdoku). Single-Branch `dev`: lokal im Worktree arbeiten, nur `HEAD:dev` pushen, keine `task/*`-Branches auf dem Remote.
- **Patienten-Check**: Jedes nach außen gerichtete Stück vor Abgabe aus Sicht der Skills `me-cfs-patient`, `schmerzpatient`, `projektarbeiter` prüfen (siehe `kpt-marketing-team`).
