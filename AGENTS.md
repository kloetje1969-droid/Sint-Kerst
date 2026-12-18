# AGENTS.md — Familie Feest App (Sint-Kerst)

Voor ChatGPT/Codex en andere AI-agenten. **Lees eerst `CLAUDE.md`**: daar staat de volledige uitleg.

## Kort

- De hele app is één bestand: `index.html` (HTML, CSS en JavaScript). Geen bouwstap, geen tests.
- Gegevens: `localStorage` (sleutels `ffa_...`) en Firebase Firestore (document `appState/data`).
- Versienummer staat op drie plekken in `index.html` (`<title>`, footer `ver-badge`, commentaar `GEDICHT GENERATOR`). Verhoog ze samen, +0.01 per wijziging.
- Online via GitHub Pages: alleen wat in `main` staat.

## Werkregels

1. Schrijf in het Nederlands, in eenvoudige taal.
2. Leg eerst uit wat je gaat doen en hoe.
3. Vraag of `CLAUDE.md` en een PDF bijgewerkt of gemaakt moeten worden.
4. Werk op een eigen branch.
5. Geen pull request zonder "ja" van de eigenaar.
6. Nooit zelf samenvoegen met `main`; de eigenaar doet dat.
7. Geen geheimen of persoonsgegevens in commits, documentatie of berichten (ook niet overnemen uit `index.html`).
8. Testen met de echte Firebase verandert echte gezinsgegevens: vraag eerst.
