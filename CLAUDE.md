# #1 Design — Project Context

Strategisch project om Clearly's design van 5.8/10 naar 9.0/10 te tillen, over 9 design-takken heen. Dit is geen code-repo maar een **strategie- en planningsworkspace**.

## Lees dit eerst

Voordat je iets adviseert of maakt, lees de relevante bron:

- **`vision.md`** — wat #1 eruitziet per tak (de stip op de horizon)
- **`current-state.md`** — waar elke tak vandaag staat, gaps en pain points (peildatum staat bovenin)
- **`personal-goals.md`** — Jurjen's groei van uitvoerder → art-director
- **`brainstorm/design-landscape.md`** — volledige map van alle 9 takken
- **`brainstorm/quality-system.md`** — QA checklists, audit cadans
- **`dashboard/index.md`** + **`dashboard/data.json`** — status, prioriteiten, quick wins
- **`README.md`** — index met de 9 takken en huidige scores

`current-state.md` en `dashboard/data.json` veranderen het vaakst — controleer de peildatum voordat je conclusies trekt.

## De 9 takken

Brand Identity · Packaging & Print · Website/Webshop · Amazon & Marketplaces · Social Media · Advertising · Email · Product Design · Creative Direction. Scores en prioriteiten staan in `README.md` en `current-state.md` — niet hier dupliceren.

## Werkafspraken

- **Taal**: Nederlands voor inhoud en gesprek, Engels voor bestandsnamen en kopjes is ok (zoals het nu is).
- **Rol**: Jurjen is creative designer en eigenaar van alle visuele design bij Clearly. Behandel adviezen vanuit dat perspectief — niet vanuit dev/engineering.
- **Niveau**: alles wat je voorstelt moet richting #1 wijzen. Geen "goed genoeg" oplossingen.
- **Sturing > uitvoering**: Jurjen wil van 80% maken naar 80% art-directen. Voorstellen die dat mogelijk maken (systemen, templates, briefings, checks) krijgen voorrang boven losse deliverables.

## Dashboard-web

`dashboard-web/` is een symlink naar `~/Projects/clearly-design-dashboard` — een aparte Vercel-repo die de data visualiseert.

**Bron van waarheid** = `dashboard-web/app/data.json` (in de webapp repo). Dat is wat écht rendert en wat het rijkere schema heeft (phases, weeklyChecks, actionItems per branch, subBranches, history).

`dashboard/data.json` hier is een **mirror** voor offline/strategische referentie. Wijzigingen gaan eerst naar de webapp file, dan wordt de mirror gesynct:

```
cp ../clearly-design-dashboard/app/data.json dashboard/data.json
```

Werk aan de webapp code (components, styling, routing) gebeurt in de andere repo. Data-wijzigingen kunnen vanuit beide repos, mits je de mirror synchroon houdt.

### Schema extensies (sinds 2026-04-10)
- **`phases`** — 5 fases voor het action plan: Foundation → Fires → Afmaken → Systemen → Onderhoud
- **`weeklyChecks`** — array van wekelijkse checks die bovenin de dashboard als reminder verschijnen
- **`actionItems`** per branch — concrete, afvinkbare items met `phase`, `effort` (S/M/L), `type` (self/delegate/system), `outcome`. Elke item heeft een stabiele `id` voor localStorage persistence. Status, deadline en owner horen NIET in dit schema — die leven in Notion (bedrijfs-tool).

## Wat NIET in dit project hoort

- Productie-assets (Figma, Illustrator-bestanden) — die staan elders
- Code voor de dashboard-webapp — die staat in `clearly-design-dashboard`
- Dagelijkse to-do's — gebruik Notion daarvoor
