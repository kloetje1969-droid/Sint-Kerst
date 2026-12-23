# CLAUDE.md — Familie Feest App (repository Sint-Kerst)

Dit bestand is voor Claude Code (en andere AI-hulpen). Lees het helemaal voordat je iets verandert.
Alles hieronder is nagekeken in de repository (stand 18-12-2026, app-versie v2.15).
Wat niet zeker is, staat onder "Open vragen".

## Wat is dit?

Een web-app voor het gezin rond Sinterklaas, Kerst en verjaardagen: de **Familie Feest App**.
De hele app staat in **één bestand: `index.html`** (HTML, CSS en JavaScript samen, ca. 2400 regels).
Er is geen bouwstap, geen `package.json` en geen tests. Je opent het bestand en het werkt.

De eigenaar is Robert. Hij werkt vaak vanaf de telefoon en heeft op de pc alleen GitHub Desktop.
De commitgeschiedenis bestaat uit veel kleine commits (4–7 december 2026), vermoedelijk via de GitHub-website.

## Hoe werkt het? (onderdelen in `index.html`)

- **Bovenaan (`<head>`)**: titel met versienummer, Firebase-scripts (versie 8.10.1 van gstatic.com) en de `<style>`-blok met alle opmaak.
- **Vijf tabbladen** (knoppen met `data-panel`):
  1. **Gezin** (`#family`): gezinsleden toevoegen/bewerken/verwijderen en "Wie ben jij?": je kiest je naam en zet die vast. Alleen Robert kan een vastgezette naam weer vrijgeven, met een pincode (functies `toggleHomeLock`, `verifyRobertPin`).
  2. **Kalender** (`#calendar`): een aftelkalender met deurtjes, per persoon bijgehouden (`renderCalendar`, `openDoor`).
  3. **Lootjes** (`#lootjes`): lootjes trekken, bekijken en wissen (`drawLootjes`, `revealLootje`, `wisLootjes`).
  4. **Gedicht** (`#poem`): de gedichtenmaker (blok `// GEDICHT GENERATOR v2.15`). Je kiest stijl en lengte, vult gegevens in en kiest per couplet uit rijmopties (`buildCoupletOptions`, `generatePoem`, `changePart`). Kopiëren en delen kan (`copyPoem`, `sharePoem`).
  5. **Cadeaus** (`#gifts`): cadeaulijst per persoon en gelegenheid (Sint, Kerst, verjaardag), met prijs, winkel, afstrepen en een foto. De foto kun je inzoomen en verschuiven in een vierkant (blok `// FOTO ZOOMEN & VERPLAATSEN IN VIERKANT`); hij wordt opgeslagen als JPEG-tekst (data-URL).
- **`renderAll()`** tekent alle tabbladen opnieuw na een wijziging.

## Waar worden gegevens bewaard?

Op twee plekken tegelijk:

1. **Lokaal in de browser (`localStorage`)**, sleutels beginnen met `ffa_`:
   `ffa_members`, `ffa_gifts`, `ffa_lootjes`, `ffa_doors_by_person`, `ffa_active_user`,
   `ffa_user_name_locked` (plus oudere sleutels `ffa_doors`, `ffa_cal_person`, `ffa_gift_buyer`,
   `ffa_cal_name_locked`, `ffa_gift_name_locked` die nog worden meegeschreven/gelezen). Functie: `saveLocalFallback()`.
2. **Online in Firebase Firestore**: één gedeeld document `appState/data`.
   `saveToFirebase()` schrijft alles weg; `onSnapshot` haalt wijzigingen van anderen binnen.
   Lukt Firebase niet, dan werkt de app alleen lokaal verder.

Let op: alle gezinsleden delen hetzelfde document. Een wijziging overschrijft het hele document.

## Versienummer verhogen

Het versienummer staat op **drie plekken** in `index.html`. Verander ze altijd alle drie tegelijk:

1. `<title>🎄 Familie Feest App • v2.15</title>` (regel 6)
2. `<span class="ver-badge">v2.15</span>` in de footer (rond regel 384)
3. de commentaarregel `// GEDICHT GENERATOR v2.15` (rond regel 1070)

Zoek bijvoorbeeld op `v2.15`. Gewoonte van de eigenaar: elke wijziging +0.01 (v2.15 → v2.16) en de versie in de commit-titel noemen.

## Hoe komt het online?

- De repository is openbaar en **GitHub Pages staat aan** (gecontroleerd via de GitHub-API: `has_pages: true`).
- Er zijn geen workflows (geen map `.github/`). Pages publiceert dus waarschijnlijk direct vanaf de branch `main`.
- Een wijziging staat pas online als hij **in `main`** zit. Dat samenvoegen doet de eigenaar zelf.

## Vaste afspraken met de eigenaar

- Schrijf in het **Nederlands**, in **eenvoudige taal**.
- **Leg eerst uit wat je gaat doen en hoe**, voordat je begint.
- **Vraag altijd** of `CLAUDE.md` en een **PDF** (uitleg voor de eigenaar) bijgewerkt of gemaakt moeten worden.
- Werk op een **eigen branch**. Maak **geen pull request** zonder een duidelijk "ja" van de eigenaar.
- **Voeg nooit zelf samen** met `main`. De eigenaar doet dat zelf.
- Zet **geen geheimen of persoonsgegevens** in commits, documentatie of berichten
  (geen pincodes, sleutels, namen of gegevens van gezinsleden). Neem ze ook niet over uit `index.html`.
- Houd alles in één `index.html`, tenzij de eigenaar iets anders vraagt.
- Verhoog het versienummer bij elke wijziging aan de app (zie hierboven).

## Testen

Er zijn geen automatische tests. Open `index.html` in een browser en klik alle vijf tabbladen door.
Let op: als Firebase bereikbaar is, schrijf je bij het testen in de **echte gezinsgegevens**.
Test daarom bij voorkeur zonder internet/Firebase, of vraag de eigenaar eerst.

## Open vragen (aan de eigenaar)

1. Wat is het precieze webadres van de app, en publiceert GitHub Pages vanaf `main` (hoofdmap)? Dat kon ik niet nakijken.
2. De pincode en de Firebase-instellingen staan als leesbare tekst in `index.html`, en de repository is openbaar.
   Iedereen kan ze dus zien. Is dat bewust, of wil je dit later anders?
3. Zijn de Firestore-regels (wie mag lezen en schrijven) ingesteld? Dat staat niet in deze repository.
4. Bestaat er al een PDF met uitleg voor deze app? Zo ja, waar staat die?
5. De opdracht noemde v2.13; in de repository staat inmiddels v2.15 (7 december 2026). Klopt v2.15 als huidige versie?
