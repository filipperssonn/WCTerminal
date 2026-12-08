# Systemarkitektur

## Princip

Separera kundgränssnitt, domänlogik och leverantörsintegrationer. UI ska aldrig själv prata direkt med betalterminalens hemliga API eller skicka maskinkommandon.

## Föreslagen logisk arkitektur

```text
Kundterminal / kiosk UI
        |
        v
Applikations-API / Backend
        |
        +---- Order- och sessionslogik
        |
        +---- Betalningsadapter
        |        |
        |        v
        |     Nets/Nexi + godkänd obemannad terminal
        |
        +---- Tvättadapter
        |        |
        |        v
        |     ISTOBAL Smartwash / godkänt lokalt gränssnitt
        |
        +---- Databas och händelselogg
                 |
                 v
          Adminpanel / övervakning
```

## Föreslagna moduler

- `terminal-ui`: kundens skärmflöde.
- `application-api`: autentiserade API:er för terminal och admin.
- `domain`: order, pris, program, tillval och tillståndsmaskiner.
- `payment-adapter`: leverantörsspecifik Nets/Nexi-kod.
- `wash-adapter`: leverantörsspecifik ISTOBAL-kod.
- `persistence`: databasåtkomst.
- `observability`: strukturerade loggar, mätvärden och larm.
- `admin-ui`: administration och rapportering.

## Viktiga domänobjekt

- `Site`: en fysisk tvättanläggning.
- `Machine`: maskinen på anläggningen.
- `WashProduct`: program och tillval som kunden kan köpa.
- `Order`: kundens val, pris och orderstatus.
- `PaymentAttempt`: ett betalningsförsök kopplat till ordern.
- `WashCommand`: begäran om tvättstart.
- `IntegrationEvent`: inkommande/utgående integrationshändelse.

## Förslag till ordertillstånd

`DRAFT -> AWAITING_PAYMENT -> PAYMENT_PENDING -> PAID -> WASH_START_PENDING -> WASH_STARTED -> COMPLETED`

Alternativa tillstånd:
- `PAYMENT_DECLINED`
- `PAYMENT_UNKNOWN`
- `PAYMENT_CANCELLED`
- `WASH_START_FAILED`
- `WASH_START_UNKNOWN`
- `REFUND_PENDING`
- `REFUNDED`
- `MANUAL_REVIEW`

Tillståndsövergångar ska vara explicita och validerade. En timeout får inte automatiskt flytta `PAYMENT_UNKNOWN` till `PAYMENT_DECLINED`.

## Viktiga arkitekturregler

1. Alla order ska kopplas till exakt en site och maskin.
2. Alla externa anrop ska gå via adapters.
3. Domänlogik får inte känna till leverantörernas interna JSON-format.
4. Leverantörssvar ska mappas till våra egna interna typer.
5. Idempotens ska användas där leverantören stöder det; intern deduplicering krävs också.
6. Långvariga flöden ska tåla att backend startas om.
7. Händelser ska kunna spåras med order-ID och korrelations-ID.
8. Kundterminalen får inte kunna välja eller ändra godtyckliga maskinkoder.
9. Systemet ska kunna köras i mockläge utan riktiga leverantörsanrop.

## Driftmodell – ännu ej beslutad

Utred om varje plats behöver en lokal edge-enhet för att hantera nätverksavbrott eller kommunikation med lokal utrustning. Bestäm inte detta innan ISTOBAL beskrivit Smartboxens funktion, nätverkskrav och tillgänglighet.

## Teknikförslag

Next.js + TypeScript kan användas för UI och backend-API. PostgreSQL är lämpligt för transaktionell data. Supabase är ett möjligt driftalternativ, men databas, autentisering, backup, nätverksåtkomst och tillgänglighetskrav ska bedömas innan produktionsval.
