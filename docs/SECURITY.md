# Säkerhet, betalningar och drift

## Grundprinciper

Det här systemet påverkar betalning och fysisk maskinutrustning. Säkerhet, spårbarhet och återhämtning väger tyngre än snabb implementation.

## Betalningssäkerhet

- Låt godkänd betalterminal och betalningsleverantör hantera kortdata.
- Lagra inte PAN, CVC, PIN eller känsliga kortdata.
- Spara endast de betalningsreferenser och statusuppgifter som behövs och som leverantörens villkor tillåter.
- Följ betalningsleverantörens säkerhetskrav och tillämpliga PCI DSS-krav.
- Påstå inte att projektet är PCI-certifierat eller omfattas av en viss SAQ utan kvalificerad bedömning.

## Hemligheter

- Hemligheter får aldrig checkas in i Git.
- Använd separata sandbox- och produktionshemligheter.
- Begränsa åtkomst och rotera nycklar vid misstanke om exponering.
- Maskera hemligheter i loggar och felmeddelanden.

## Administratörsåtkomst

- Använd stark autentisering och rollbaserad behörighet.
- Separera läsrättigheter från åtgärder som kan påverka betalning eller maskin.
- Logga administratör, tidpunkt, åtgärd, mål och resultat.
- Skydda sessionscookies och API-åtkomst enligt aktuell plattforms dokumentation.

## Maskin- och fysisk säkerhet

- Maskinens säkerhetskretsar och ISTOBAL:s styrsystem har företräde.
- Ingen egen direktstyrning av PLC, reläer eller säkerhetskretsar utan skriftligt godkännande och behörig installatör.
- Fjärrreset/strömstyrning kräver separat riskbedömning, åtkomstkontroll, loggning och säker procedur.
- Gör aldrig omstart under pågående betalning eller osäker tvättstart.

## Loggning och personuppgifter

- Använd korrelations-ID, order-ID och site-ID för felsökning.
- Logga inte kortuppgifter, autentiseringstokens eller onödiga personuppgifter.
- Bestäm lagringstid och åtkomst för transaktions- och driftloggar.
- Utred GDPR-roller, rättslig grund, information och personuppgiftsbiträden om personuppgifter behandlas.

## Incidenter

Dokumentera rutin för:
- misstänkt läckta API-nycklar
- felaktiga eller dubbla debiteringar
- felaktig tvättstart
- maskin-/terminaloffline
- otillåten administratörsåtgärd
- förlorad kommunikation mellan backend och anläggning
