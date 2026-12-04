# Demos – säljdemos (PUBLIKT repo, publiceras med GitHub Pages)

**Allt på main blir publikt.** Inga priser, leads, anteckningar, kunddata eller nycklar här. `_kit/private/` är
git-ignorerad och är enda stället för sådant. Commit och push bara efter Christians godkännande.

## Innehåll
- `_kit/`: Demo-kit. JSON per kund blir en snabb, mobilanpassad demosida med `noindex`, demobanner och ett formulär som aldrig skickar något. Instruktioner: `_kit/README.md`.
  - `node _kit/build.mjs new <kund>`: skapar `_kit/clients/<kund>.json` och en slumpad slug.
  - `node _kit/build.mjs _kit/clients/<kund>.json`: bygger. Stoppar om källa, alt-text eller kontrast saknas.
  - `node _kit/qa.mjs <slug>`: QA med Playwright och axe, skärmdumpar till `_kit/private/qa/`.
  - Mallar: `_kit/template/` (page.html, styles.css, script.js) och `_kit/templates/audit.md` (kundgranskning). Exempel: `_kit/examples/example.json`.
- `quote-followup/`: demo av offertuppföljning dag 2, 5 och 10. Simulerad, bara `localStorage`.
- `kadence-concept/`: WordPress/Kadence-koncept med ett påhittat företag.
- Mappar med slumpade namn (`0fdba7907c/` osv.) och `lejonkulan/`: byggda kunddemos. Ändra dem inte för hand.

## Regler
- Bara uppgifter som företaget själv publicerat får visas i en demo. Varje fakta ska ha en källa i granskningen.
- Demos ska ha `noindex`, demobanner och ett formulär som aldrig skickar något.
- Index över Vexaris system och priser finns i det privata valvet `../vexari-brain/00-INDEX.md`. Kopiera aldrig därifrån till det här repot.
