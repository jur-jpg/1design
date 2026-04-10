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

`dashboard-web/` is een symlink naar `~/Projects/clearly-design-dashboard` — dat is een aparte Vercel-repo die `dashboard/data.json` visualiseert. Wijzigingen in `data.json` hier zijn de bron; de webapp leest die. Werk aan de webapp gebeurt in die andere repo, niet hier.

## Wat NIET in dit project hoort

- Productie-assets (Figma, Illustrator-bestanden) — die staan elders
- Code voor de dashboard-webapp — die staat in `clearly-design-dashboard`
- Dagelijkse to-do's — gebruik Notion daarvoor
