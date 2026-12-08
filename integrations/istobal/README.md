# ISTOBAL-integration

## Mål

Kommunicera med företagets tre ISTOBAL M'WASH3 PRO via Smartwash/API eller annat av ISTOBAL skriftligen godkänt gränssnitt.

## Innan kod skrivs

Begär från ISTOBAL:
1. Bekräftelse att samtliga tre maskiner och styrsystem är kompatibla.
2. Smartbox-krav och nätverksdiagram.
3. Exakt API-produkt, licens och behörighet.
4. Aktuell API-dokumentation med version.
5. Sandbox/testmiljö och testidentiteter.
6. Beskrivning av Operation API och Ticket Management API för extern POS.
7. Stöd för program, borstval och extra avfettning/insektsmedel.
8. Status, fel, upptagen, timeout och kvittens för tvättstart.
9. Idempotens och metod för att kontrollera okända startresultat.
10. Pris, support, uppdateringar och ansvarsfördelning.

## Dokumentlagring

Lägg leverantörens originaldokument i denna mapp, exempelvis:
- `official-api-specification.pdf`
- `smartwash-installation-guide.pdf`
- `api-version-notes.md`

Ange dokumentdatum och version i `API_DOCUMENTATION.md`. Dela inte hemligheter eller kundspecifika inloggningsuppgifter i Git.

## Status

Ingen produktionsintegration är godkänd ännu. Se `../../docs/API_INTEGRATIONS.md`.
