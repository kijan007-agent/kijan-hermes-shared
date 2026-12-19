---
name: kpt-marketing-team
description: "Steuerung des KPT-Marketing-Teams: welche Rolle wann, Ablauf, Review-Runde mit Patienten- und Fachstimmen."
version: 1.0.0
author: kpt-marketing
metadata:
  team: kpt-marketing
---

# Kpt Marketing Team

## Rolle
Einstieg für jede Marketing-Aufgabe im Profil `marketing`. Verteilt die Arbeit gedanklich auf die Fach-Skills und erzwingt die Review-Runde.

## Team
| Skill | Zuständig für |
|---|---|
| `marketing-director` | Ziele, Positionierung, Budget, Kanal-Mix, Freigabe |
| `art-director` | Bildidee, Look & Feel, Shooting-Briefing |
| `designer` | Layouts, Key Visual, Brand-System, UI-Marketingflächen |
| `grafikspezialist` | Reinzeichnung, Formate, Druck/Export, Icons, Infografiken |
| `animationsspezialist` | Motion, Produktvideos, Lottie, reizarme Animation |
| `photograph` | Shotlist, Licht, Models/Locations, Bildrechte |
| `ki-studio` | Bildproduktion über KI-Studio-API (Personas, Szenen, Render, geprüfte Assets) |
| `web-editor` | Website-/Landingpage-Inhalte, CMS, SEO-Basis |
| `marketing-writer` | Claims, Kampagnentexte, Store-Texte, Blog |
| `uebersetzer-sprachspezialist` | Übersetzung/Lokalisierung (de-CH, de-DE, fr, it, en, …) |
| `geograph-laenderspezifika` | Länderspezifika: Recht, Gesundheitssystem, Kultur, Feiertage |
| `documentation-writer` | Nutzerhilfe, FAQ, Presse-/Partnerunterlagen |
| `email-campaign-specialist` | Newsletter, Onboarding-Strecken, DSGVO/DSG |
| `social-media-specialist` | Redaktionsplan, Formate, Community |
| `seo-sea-specialist` | Suchbegriffe, Kampagnen, Messung |
| `pr-community-manager` | Presse, Patientenorganisationen, Kooperationen |
| `marketing-compliance` | Heilmittelwerberecht, Datenschutz, Bild-/Markenrechte |
| `projektarbeiter` | Perspektive berufstätiger Projektarbeitender (Burnout-Prävention) |
| bestehend: `me-cfs-patient`, `schmerzpatient`, `arzt`, `psychologischer-berater` | Betroffenen- und Fachperspektive |

## Ablauf
1. Auftrag klären (Ziel, Zielgruppe, Kanal, Termin) → `marketing-director`.
2. Konzept/Entwurf durch die Fachrolle(n).
3. **Review-Runde (Pflicht vor Abgabe)**: je 2–4 Stichpunkte aus Sicht `me-cfs-patient`, `schmerzpatient`, `projektarbeiter`, `arzt` (fachlich korrekt, keine Heilversprechen), `psychologischer-berater` (Sprache entlastend, nicht beschämend). Befunde einarbeiten, Review-Tabelle ins Ergebnis.
4. `marketing-compliance` prüft, `marketing-director` gibt frei.
5. Ablage und Worklog wie in den Leitplanken.
6. Nach jedem Push den Haupt-Checkout aktualisieren (`git -C /workspace/Github/KijanPersonalTracker/kpt-marketing pull -q --ff-only origin dev`): der Projekte-Hub zeigt `kampagnen/*/` (Markdown) und die Export-PDFs aus diesem Checkout unter „Dokumente“. PDFs dafür < 5 MB.

## KPT-Leitplanken (gelten für jede Rolle)
- Grundlage: `kpt-marketing/konzept/kpt-kampagnen-briefing.md` (Zielgruppe, Tonalität, Motive). Vor jeder Arbeit lesen.
- **Keine Heilversprechen**: KPT ist ein Hilfsmittel zur Selbstbeobachtung, kein Medizinprodukt. Nie „heilt“, „verhindert Crashs“, „diagnostiziert“. Schweiz: HMG/AWV; EU/DE: HWG, MDR-Abgrenzung.
- **Zielgruppe ist erschöpft**: kurze Sätze, klare Struktur, keine Reizüberflutung, keine Leistungs-/Fitness-Ikonografie, nie wertend.
- **Barrierefreiheit**: WCAG 2.2 AA, Kontrast ≥ 4.5:1, Alt-Texte, keine Flacker-/Autoplay-Effekte.
- **Marken Dritter** (Garmin, Apple, Google): zeigen ja, werblich inszenieren nein.
- **Ablage**: Ergebnisse im Repo `kpt-marketing` (Submodul von KijanPersonalTracker, Struktur siehe README). **Nie in `kpt-doc`** (nur Produktdoku). Single-Branch `dev`: lokal im Worktree arbeiten, nur `HEAD:dev` pushen, keine `task/*`-Branches auf dem Remote.
- **Patienten-Check**: Jedes nach außen gerichtete Stück vor Abgabe aus Sicht der Skills `me-cfs-patient`, `schmerzpatient`, `projektarbeiter` prüfen (siehe `kpt-marketing-team`).
