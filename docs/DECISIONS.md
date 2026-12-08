# Beslutslogg (Architecture Decision Records)

Skriv nya beslut högst upp med datum, status, beslut, alternativ och konsekvenser. Ändra inte historiska beslut utan att dokumentera varför.

## D-001 – Betalningshantering

- Datum: 2026-12-08
- Status: PROPOSED
- Beslut: Använd certifierad obemannad betalterminal och etablerad betalningsleverantör. Bygg inte egen kortinlösen eller kortdatahantering.
- Skäl: Minska säkerhets-, certifierings- och driftrisk.
- Öppet: Exakt Nets/Nexi-produkt, terminalmodell och integrationsmodell.

## D-002 – Maskinintegration

- Datum: 2026-12-08
- Status: PROPOSED
- Beslut: Utred ISTOBAL Smartwash och skriftligen godkända API:er först. Bygg inte egen PLC-/relästyrning innan ISTOBAL bekräftat gränssnitt och ansvar.
- Skäl: Behålla maskinens godkända styrning och minska fysisk risk.
- Öppet: Kompatibilitet, API-behörighet, program-/tillvalsstöd, Smartbox-behov och kostnad.

## D-003 – Applikationsspråk och ramverk

- Datum: 2026-12-08
- Status: PROPOSED
- Beslut: TypeScript med strict mode. Next.js är förstahandsförslag för UI och administrativa vyer.
- Skäl: Passar webbaserad terminal-UI, admin och ett AI-assisterat arbetsflöde.
- Öppet: Separat backend/edge-komponent kan behövas beroende på drifts- och nätverkskrav.

## D-004 – Databas

- Datum: 2026-12-08
- Status: PROPOSED
- Beslut: PostgreSQL som relationsdatabas; Supabase är ett möjligt alternativ.
- Öppet: Tillgänglighetskrav, backup, nätverksisolering, dataplacering och kostnad.

## D-005 – Utrullning

- Datum: 2026-12-08
- Status: PROPOSED
- Beslut: Pilotera på en anläggning med Logos som reservlösning innan utrullning till övriga två.
- Skäl: Begränsa affärsrisk och ge möjlighet att jämföra beteende.
- Öppet: Hur parallell drift kan genomföras utan att två system kan starta samma tvätt.
