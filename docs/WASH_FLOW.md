# Tvättflöde och ISTOBAL

## Mål

Efter verifierad betalning ska rätt tvättprogram och tillval startas på rätt maskin via ett av ISTOBAL godkänt gränssnitt.

## Kundens val

- `Bra`
- `Bättre`
- `Bäst`
- Borstval: `Med borstar` / `Utan borstar` endast för `Bra` och `Bättre`.
- Tillval: `Extra avfettning/insektsmedel`.

Detta är kundvänliga namn. De får inte antas motsvara specifika maskinkoder eller API-parametrar.

## Mappning som måste bekräftas

| Kundval | ISTOBAL-produkt/programkod | Tillgänglig på site | API-stöd | Status |
|---|---|---|---|---|
| Bra | OPEN | OPEN | OPEN | Ej verifierat |
| Bättre | OPEN | OPEN | OPEN | Ej verifierat |
| Bäst | OPEN | OPEN | OPEN | Ej verifierat |
| Med borstar | OPEN | OPEN | OPEN | Ej verifierat |
| Utan borstar | OPEN | OPEN | OPEN | Ej verifierat |
| Extra avfettning/insektsmedel | OPEN | OPEN | OPEN | Ej verifierat |

Fyll i tabellen först efter att ISTOBAL bekräftat exakt produktkod, parametrar, kompatibilitet och tillåtna kombinationer.

## Föreslaget flöde

1. Kontrollera att vald site och maskin är rätt.
2. Kontrollera maskinstatus om API:t erbjuder en tillförlitlig status.
3. Kontrollera att kombinationen av program och tillval är tillåten.
4. Kontrollera att ordern har verifierad betalning.
5. Skapa ett unikt internt kommando-ID kopplat till ordern.
6. Skicka exakt dokumenterat kommando genom ISTOBAL-adaptern.
7. Tolka svaret enligt officiellt schema.
8. Kontrollera slutstatus via dokumenterad metod om svaret inte är slutgiltigt.
9. Spara request-/response-metadata på ett säkert sätt, utan hemligheter.
10. Visa kunden resultatet.

## Timeout vid tvättstart

Om anropet får timeout vet systemet inte nödvändigtvis om maskinen tog emot kommandot. Markera `WASH_START_UNKNOWN`, kontrollera status och skicka inte ett nytt kommando förrän det är säkert att det första inte startat tvätten.

## Frågor till ISTOBAL

- Är samtliga tre M'WASH3 PRO kompatibla med Smartwash/Smartbox?
- Behövs en Smartbox per maskin eller anläggning?
- Finns Operation API för dessa maskiner och licenser?
- Kan API starta tvätt från en extern kundterminal/POS?
- Kan API ange program, borstval och extra avfettning/insektsmedel?
- Hur mappas kundval till programkoder?
- Kan API kontrollera upptagen, fel, offline och pågående tvätt?
- Finns statusfråga eller händelser för att avgöra om ett startkommando genomförts?
- Hur fungerar idempotens/deduplicering?
- Krävs Ticket Management API för extern POS-integration?
- Finns API-dokumentation, sandbox och teknisk kontakt?
- Vilka licenser, avgifter och supportvillkor gäller?

## Viktig skillnad mellan API-familjer

Smartwash-materialet som projektägaren hittat nämner Accounting, Manager/Telemetry, Operation och Ticket Management. Beskrivningarna antyder olika användningsområden, men den faktiska funktionen, tillgängligheten och rättigheterna för denna installation måste bekräftas av ISTOBAL. Dra inte slutsatsen att Ticket Management utför betalning eller att Operation kan styra alla tillval.
