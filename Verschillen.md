# Vergelijking: Svelte, Enhance, Eleventy en React (Next.js)

Dezelfde HvANA-pagina (header, HvA-Meter en artikelkaarten) gebouwd in vier frameworks.

## Overzicht

| Onderdeel | Svelte (SvelteKit) | Enhance | Eleventy | React (Next.js) |
|---|---|---|---|---|
| **Soort** | Component-framework met compiler | Web-framework op basis van HTML en custom elements | Static site generator | Component-bibliotheek met framework eromheen |
| **Component maken** | `.svelte`-bestand | `.html` of `.mjs` in `app/elements/` | Include of macro (`.njk`) | Functie in `.js` |
| **Component gebruiken** | `<NavHeader />` na import | `<nav-header></nav-header>`, automatisch herkend | `{% include "nav-header.njk" %}` | `<NavHeader />` na import |
| **Props doorgeven** | `export let heading` | Attribuut, uitlezen via `state.attrs` | Macro-parameters | `{ heading }` in de functie |
| **Taal in je HTML** | HTML met `{}` | HTML, of JS met `html`-templates | Nunjucks (`{% %}` en `{{ }}`) | JSX (HTML in JavaScript) |
| **Class-attribuut** | `class` | `class` | `class` | `className` |
| **Styling** | Scoped in `<style>` per component | Eén globaal bestand (`public/style.css`) | Eén globaal bestand | Eén globaal bestand (`globals.css`) |
| **Pagina's** | Mappen in `src/routes` | Bestanden in `app/pages/` | Bestanden in `src/` | Mappen in `src/app/` |
| **Waar draait het** | Server en browser | Server (rendert per verzoek) | Alleen bij het bouwen | Server en browser |
| **Resultaat** | App of site | Server-gerenderde site | Losse HTML-bestanden | App of site |
| **Opstartcommando** | `npm run dev` | `npm start` | `npm start` | `npm run dev` |
| **Poort (standaard)** | 5173 (Vite) | 3333 | 8080 | 3000 |

> **Let op:** de Svelte-kolom is gebaseerd op twee bestanden (met `$lib`, dus waarschijnlijk SvelteKit). Poortnummers zijn standaardwaarden en kunnen afwijken.

## Belangrijkste verschillen

- **Svelte en React** lijken het meest op elkaar. Beide gebruiken componenten met props die je bovenaan importeert. Svelte schermt CSS per component af (*scoped*), in React gebruikten we één globaal bestand.
- **Enhance** ligt het dichtst bij gewone HTML. Componenten zijn eigen HTML-tags en je hebt geen import nodig. De bestandsnaam is de tagnaam.
- **Eleventy** is het simpelst, maar heeft geen echte componenten. Het bouwt de site één keer tot vaste HTML. Includes en macro's lijken op componenten.
- **Interactiviteit** (bijvoorbeeld een Stem-knop die de score bijwerkt) is eenvoudig in Svelte en React. Bij Enhance en Eleventy schrijf je daarvoor zelf JavaScript.

## Ervaringen in dit project

### Enhance
- Server herstarten bij nieuwe elementen.
- De bestandsnaam moet overeenkomen met de tagnaam.
- Paden beginnen met `/_public/`.

### Eleventy
- Een configuratiebestand is nodig om foto's en CSS mee te kopiëren.
- Macro's moet je importeren in elk bestand waar je ze gebruikt.

### Next.js
- De foto-optimizer is kritisch over bestanden (`unoptimized` als omweg).
- `className` in plaats van `class`.
- Foto's staan in een aparte map `public/`.