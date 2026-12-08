# Instruktioner för AI-agenter

Detta är projektets övergripande arbetsregler. Läs denna fil och relevanta dokument i `docs/` innan du ändrar kod. Om en lokal instruktion motsäger denna fil ska konflikten påtalas – lös den inte genom att gissa.

## 1. Arbetssätt

- Börja varje större uppgift med att sammanfatta vad du tänker ändra och vilka filer som berörs.
- Läs befintlig kod och dokumentation innan du föreslår en lösning.
- Gör små, avgränsade ändringar. Undvik stora omskrivningar utan uttryckligt godkännande.
- Bevara befintliga mönster om det inte finns ett tydligt skäl att ändra dem.
- Uppdatera dokumentation, tester och `tasks/TODO.md` när arbetet ändrar projektets beteende.
- Hitta inte på krav, leverantörsfunktioner, API-endpoints, fält, statuskoder eller säkerhetsgarantier.
- Om en avgörande uppgift saknas: skriv `OPEN / NEEDS CONFIRMATION`, förklara vad som saknas och fråga efter underlaget.
- Skilj alltid mellan verifierade fakta, antaganden och förslag.

## 2. Leverantörs-API:er – högsta prioritet

- Använd endast aktuell officiell dokumentation eller skriftlig bekräftelse från ISTOBAL respektive Nets/Nexi.
- Ange dokumentnamn, version/datum och källa för varje implementerad endpoint eller protokollfunktion.
- Skapa inte riktiga anrop utifrån exempel som inte uttryckligen gäller den aktuella produkten/avtalet.
- Om dokumentation saknas ska du bygga ett tydligt adaptergränssnitt och mock/testdubbel – inte ett påhittat API-anrop.
- Kontrollera HTTP-metod, URL, autentisering, headers, request-schema, response-schema, felkoder, timeout, retry-regler, signatur/webhook-verifiering och idempotens mot dokumentationen.
- Behandla externa svar som opålitlig indata och validera dem vid systemgränsen.
- Logga aldrig API-nycklar, tokens, fullständiga kortuppgifter eller andra hemligheter.

## 3. Betalningar

- Systemet får inte lagra, logga eller hantera kortnummer, CVC eller PIN-kod.
- Kortbetalning ska hanteras av godkänd/certifierad betalterminal och betalningsleverantör enligt deras instruktioner.
- Backend ska endast hantera de referenser och betalningsresultat som leverantörens godkända integration tillåter.
- En timeout betyder inte automatiskt att betalningen misslyckades.
- Kontrollera betalningsstatus via det dokumenterade, auktoritativa flödet innan tvättstart.
- Använd unika order-/transaktionsreferenser och dokumenterad idempotens för att förhindra dubbeldebitering och dubbel tvättstart.
- Hantera separat: betalning godkänd, betalning nekad, okänt resultat, återbetalning/annullering och tvättstart misslyckad.
- Implementera inte egen kortinmatning eller lagring av kortdata.

## 4. ISTOBAL och maskinstyrning

- Använd endast Smartwash/API eller annat gränssnitt som ISTOBAL skriftligen godkänt för aktuell maskin och installation.
- Anta inte att Operation API kan ange alla program, tillval eller parametrar. Verifiera exakt stöd.
- Anta inte att Ticket Management API startar maskinen eller behandlar betalning.
- Skicka aldrig odokumenterade kommandon till maskinen.
- Ändra inte PLC-program, reläkopplingar, säkerhetskretsar eller maskinens interna styrning utan skriftligt godkännande och behörig installatör.
- En tvättstart ska ha tydlig koppling till en betald order och rätt anläggning/maskin.
- Hantera maskinens upptagen-/fel-/offline-status och osäkert resultat efter timeout.
- Maskinens egna säkerhetsfunktioner ska alltid ha företräde framför vår applikation.

## 5. Säkerhet och drift

- Följ minsta behörighet: terminal, backend, administratör och teknisk support ska ha separata roller.
- Använd secrets manager eller säkra miljövariabler; aldrig hemligheter i källkod eller Git.
- Validera all extern indata.
- Använd TLS för kommunikation där det stöds/krävs.
- Skydda administrativa funktioner med stark autentisering och loggning.
- Lägg inte in fjärrstyrd strömavstängning eller omstart som en vanlig kundfunktion.
- En eventuell fjärrstyrd omstart måste vara separat, behörighetsstyrd, loggad och utformad så att den inte avbryter en pågående betalning eller tvätt.
- Följ leverantörernas och relevanta bransch-/myndighetskrav. Påstå inte att systemet är PCI DSS-, CE- eller annan certifierat utan verifierat underlag.

## 6. Kodkvalitet

- TypeScript `strict` ska vara aktiverat om TypeScript används.
- Föredra små funktioner och tydliga typer framför `any`.
- Håll leverantörsspecifik kod bakom separata adapters/clients.
- Håll domänlogik fristående från Next.js/UI och från specifika leverantörer.
- Använd strukturerad loggning med korrelations-ID.
- Hantera datum/tid med tydlig tidszon; lagra tidsstämplar konsekvent.
- Dokumentera nya miljövariabler i `.env.example` utan riktiga värden.

## 7. Tester – obligatoriska scenarier

För betalning/tvättstart ska tester åtminstone omfatta:
- godkänd betalning och lyckad tvättstart
- nekad betalning
- timeout med okänt betalningsresultat
- webhook dubbleras eller kommer i fel ordning
- samma startbegäran skickas två gånger
- betalning godkänd men maskinen offline/upptagen
- tvättstart får timeout och resultatet är okänt
- fel anläggning eller fel program skickas
- avbruten session och återhämtning efter omstart

Testa mot mocks först och därefter leverantörens sandbox/testmiljö. Kör aldrig destruktiva eller riktiga produktionsanrop utan uttryckligt godkännande.

## 8. AI:ns svar efter en kodändring

Rapportera alltid:
1. Vad som ändrats.
2. Vilka filer som ändrats.
3. Vilka tester som körts och resultatet.
4. Vad som inte har testats.
5. Nya antaganden eller öppna frågor.
6. Om ändringen kräver leverantörsbekräftelse eller manuell installation.

Säg aldrig att en integration fungerar om den endast har testats med mocks.
