# Kravspecifikation

Statusetiketter:
- `CONFIRMED`: bekräftat av projektägaren eller officiell dokumentation.
- `PROPOSED`: föreslagen lösning, ännu inte beslutad.
- `OPEN`: måste utredas/bekräftas.
- `OUT_OF_SCOPE`: ingår inte i första versionen.

## 1. Kundterminal

| ID | Krav | Status |
|---|---|---|
| K-001 | All kundtext ska vara på svenska. | CONFIRMED |
| K-002 | Kunden ska kunna välja Engångstvätt. | CONFIRMED |
| K-003 | Programmen ska visas som Bra, Bättre och Bäst. | CONFIRMED |
| K-004 | Borstval ska endast visas för Bra och Bättre. | CONFIRMED |
| K-005 | Extra avfettning/insektsmedel ska kunna väljas före betalning. | CONFIRMED |
| K-006 | Endast kortbetalning i första versionen. | CONFIRMED |
| K-007 | Abonnemang ska kunna läggas till senare. | PROPOSED |
| K-008 | Terminalen ska tåla utomhusmiljö och svenskt klimat. | CONFIRMED |
| K-009 | Skärm/terminal får gärna vara kompakt. | CONFIRMED |
| K-010 | Terminalen ska kunna fjärrövervakas och administreras. | PROPOSED |

## 2. Betalning

| ID | Krav | Status |
|---|---|---|
| B-001 | Betalning ska ske genom godkänd obemannad terminal och avtalad betalningsleverantör. | PROPOSED |
| B-002 | Backend ska verifiera betalningsstatus innan tvättstart. | REQUIRED |
| B-003 | Systemet ska tåla timeout och okänt betalningsresultat utan dubbeldebitering. | REQUIRED |
| B-004 | Varje order/betalningsförsök ska ha unika referenser. | REQUIRED |
| B-005 | Webhooks/callbacks ska verifieras enligt leverantörens dokumentation. | OPEN |
| B-006 | Återbetalning/annullering ska följa Nets/Nexis dokumenterade flöde. | OPEN |
| B-007 | Kortuppgifter får inte lagras i vår applikation. | REQUIRED |

## 3. Tvättmaskin

| ID | Krav | Status |
|---|---|---|
| M-001 | Tvättstart ska ske via ISTOBAL-godkänt gränssnitt. | REQUIRED |
| M-002 | Systemet ska veta vilken av de tre anläggningarna ordern gäller. | REQUIRED |
| M-003 | Maskinstatus ska kontrolleras där gränssnittet stöder det. | OPEN |
| M-004 | Program och tillval ska mappas till faktiska maskinkoder efter verifiering. | OPEN |
| M-005 | Samma order får inte starta tvätten två gånger. | REQUIRED |
| M-006 | Fel, offline, upptagen och okänt startresultat ska hanteras. | REQUIRED |
| M-007 | Ingen direkt PLC-/relästyrning utan skriftligt godkännande. | REQUIRED |

## 4. Administration

- Visa de tre anläggningarna separat.
- Visa maskinens senast kända status om API:t tillhandahåller detta.
- Visa orderstatus, betalningsreferens och tvättstartstatus utan kortdata.
- Visa fel och korrelations-ID så support kan felsöka.
- Behörighetsstyr administratörsåtgärder.
- Logga vem som utförde administrativa åtgärder.
- Fjärrstart, fjärrstopp eller fjärrreset får inte byggas utan uttryckligt krav och skriftligt stöd från ISTOBAL.

## 5. Drift och tillförlitlighet

- Hantera tillfälligt nätverksbortfall.
- Ha tydlig status när systemet inte säkert kan avgöra om en betalning eller tvättstart lyckats.
- Återuppta inte automatiskt en osäker operation utan att först kontrollera auktoritativ status.
- Lagra tillräcklig händelsehistorik för felsökning.
- Övervaka backend, terminalanslutning och integrationsfel.

## 6. Öppna kravfrågor

1. Vilken exakt Nets/Nexi-produkt och terminalmodell används/planeras?
2. Är terminalen fristående eller integrerad med vår applikation?
3. Vilka API:er och betalningsflöden ingår i avtalet?
4. Är M'WASH3 PRO på alla tre platser Smartwash-kompatibla?
5. Krävs en Smartbox per maskin/anläggning?
6. Vilka Operation API-kommandon och parametrar stöds?
7. Kan API:t välja samtliga program och tillval?
8. Hur rapporteras maskinens upptagen-/felstatus?
9. Vilken licens och vilka integrationsavgifter gäller?
10. Finns sandbox, testkonto och testmaskin?
