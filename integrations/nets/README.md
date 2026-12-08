# Nets/Nexi-integration

## Mål

Använda en godkänd betalterminal för obemannad kortbetalning och ta emot verifierbart betalningsresultat i backend enligt avtalad Nets/Nexi-produkt.

## Innan kod skrivs

Begär:
1. Exakt produktnamn och terminalmodell som stöder obemannad drift.
2. Officiell integrationsguide för den aktuella produkten.
3. Beskrivning av terminal-/backendflöde och ansvar.
4. Sandbox, testterminal och testkort.
5. Statusfråga, callback/webhook och verifiering.
6. Idempotens, timeout och återhämtning.
7. Annullering, reversering och återbetalning.
8. Nätverkskrav, certifiering och installationskrav.
9. Produktionssättning, support och övervakning.

## Säkerhetsgräns

Vår applikation ska inte samla in kortnummer, CVC eller PIN. Följ leverantörens dokumenterade terminalintegration. Lägg inte in produktionsnycklar i repositoryt.
