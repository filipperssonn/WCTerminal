# Betalningsflöde

## Målsättning

En tvätt får endast startas efter att systemet säkert har verifierat att betalningen är godkänd enligt Nets/Nexis dokumenterade betalningsflöde.

## Föreslaget normalflöde

1. Terminalen hämtar tillgängliga tvättprodukter för vald anläggning.
2. Kunden väljer program och tillval.
3. Backend validerar valet mot anläggningens aktiva produktkonfiguration och beräknar priset på serversidan.
4. Backend skapar en order med unik orderreferens och status `AWAITING_PAYMENT`.
5. Backend initierar betalning enligt den valda Nets/Nexi-produkten och terminalens officiella integrationsmodell.
6. Terminalen genomför kortbetalningen.
7. Backend tar emot dokumenterat svar/callback eller hämtar status via leverantörens auktoritativa metod.
8. Backend verifierar att betalningen tillhör rätt order, belopp, valuta och anläggning.
9. Ordern markeras `PAID` först när betalningen är verifierad.
10. Backend begär tvättstart via ISTOBAL-adaptern.
11. Kunden får bekräftelse när tvättstart har bekräftats enligt den dokumenterade maskinintegrationen.

## Fel- och timeoutfall

### Betalning får timeout
- Markera `PAYMENT_UNKNOWN`, inte automatiskt nekad.
- Skapa inte ett nytt betalningsförsök förrän status kontrollerats.
- Hämta betalningsstatus med dokumenterad metod.
- Undvik dubbeldebitering.

### Betalning nekas
- Markera `PAYMENT_DECLINED`.
- Skicka ingen tvättstart.
- Visa begripligt fel och låt kunden försöka igen enligt leverantörens regler.

### Betalning godkänd men tvättstart misslyckas
- Markera `WASH_START_FAILED` eller `WASH_START_UNKNOWN` beroende på vad som faktiskt är känt.
- Skicka inte om startkommandot blint.
- Kontrollera maskin-/orderstatus via dokumenterat gränssnitt.
- Följ en i förväg beslutad rutin för återförsök, manuell hantering eller återbetalning.
- Återbetalning får endast ske enligt Nets/Nexis officiella flöde och verksamhetens beslutade regler.

### Webhook/callback kommer flera gånger
- Verifiera signatur/autenticitet enligt dokumentationen.
- Deduplikera med leverantörens händelse-ID eller annan dokumenterad unik nyckel.
- Hantera händelser idempotent.

## Säkerhetsregler

- Vår applikation får inte ta emot kortnummer, CVC eller PIN.
- Belopp ska beräknas på serversidan.
- Belopp, valuta, orderreferens och betalningsreferens ska kontrolleras.
- Loggar ska maskera känsliga data.
- Betalningsstatus ska inte baseras enbart på vad webbläsaren/terminalens UI säger.
- Följ aktuell Nets/Nexi-dokumentation och avtal; detta dokument beskriver inte ett specifikt API.

## Öppna frågor till Nets/Nexi

- Exakt produktnamn och terminalmodell för obemannad användning?
- Vilken integrationsmodell rekommenderas: terminalstyrd, semi-integrerad eller annan?
- Vilken part initierar transaktionen?
- Hur får backend ett auktoritativt betalningsresultat?
- Finns webhook/callback? Hur verifieras den?
- Vilka idempotensmöjligheter finns?
- Hur görs statusfråga, annullering och återbetalning?
- Finns sandbox, testterminal och testkort?
- Vilka krav gäller för nätverk, certifiering, PCI och fysisk installation?
