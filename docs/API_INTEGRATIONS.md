# API-integrationsregister

Detta dokument är sanningskällan för vad som faktiskt är känt om externa integrationer.

## Statusregler

- `UNVERIFIED`: endast omnämnt eller antaget.
- `REQUESTED`: frågat leverantören, svar saknas.
- `DOCUMENTED`: officiell dokumentation mottagen och granskad.
- `SANDBOX_TESTED`: testad mot leverantörens sandbox.
- `PRODUCTION_APPROVED`: uttryckligen godkänd för produktion.
- `NOT_AVAILABLE`: leverantören har bekräftat att funktionen inte finns/inte ingår.

## ISTOBAL Smartwash

| Uppgift | Nuvarande status |
|---|---|
| Smartwash-plattform och Smartbox omnämnda i leverantörsmaterial | UNVERIFIED för våra installationer |
| API-familjer: Accounting, Manager/Telemetry, Operation, Ticket Management | UNVERIFIED för vårt avtal |
| Operation API kan starta tvätt på våra M'WASH3 PRO | OPEN |
| Program/tillval kan anges via API | OPEN |
| API-dokumentation och sandbox | OPEN |
| Licens och pris | OPEN |

Katalogen som hittats är bakgrundsmaterial, inte tillräckligt underlag för implementation. Spara original-PDF/katalog, datum och leverantörens kompletterande dokumentation i denna mapp när den finns.

## Nets/Nexi

| Uppgift | Nuvarande status |
|---|---|
| Nets/Nexi som önskad betalningsleverantör | PROPOSED / ska bekräftas |
| Exakt produkt och obemannad terminalmodell | OPEN |
| API-/SDK-dokumentation | OPEN |
| Sandbox och testterminal | OPEN |
| Betalningsstatus/callback/idempotens | OPEN |
| Annulering/återbetalning | OPEN |

## Krav på varje implementerad endpoint

Dokumentera för varje operation:
- Leverantör och produkt/version.
- Dokumentets namn, version/datum och URL eller mottagningsdatum.
- Miljö: sandbox eller produktion.
- HTTP-metod/protokoll och endpoint.
- Autentisering och behörigheter (inga hemliga värden här).
- Request- och response-schema.
- Felkoder och betydelse.
- Timeout och retry-policy.
- Idempotens och deduplicering.
- Rate limits.
- Webhook/callback-signatur och verifiering.
- Testfall och resultat.
- Begränsningar och kända problem.

## Kodprincip

Implementera adapters med interna typer. Exempel på kontrakt – inte ett leverantörs-API:

```ts
export interface PaymentProvider {
  createPayment(input: CreatePaymentInput): Promise<PaymentResult>;
  getPaymentStatus(reference: string): Promise<PaymentStatus>;
}

export interface WashMachineProvider {
  getMachineStatus(siteId: string): Promise<MachineStatus>;
  startWash(input: StartWashInput): Promise<WashStartResult>;
}
```

Fyll inte i implementationen förrän rätt leverantörsdokumentation finns. Metoderna ovan är interna exempel och garanterar inte att leverantörerna erbjuder motsvarande funktioner.
