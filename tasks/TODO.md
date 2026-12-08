# Arbetsplan

Markera inte en uppgift som klar förrän resultatet är verifierat. Prioritet: `P0` blockerar säker integration, `P1` krävs för MVP, `P2` senare förbättring.

## Fas 1 – Förstudie och leverantörsbekräftelser

- [ ] P0 Samla modell-/serienummer och dokumentation för alla tre M'WASH3 PRO.
- [ ] P0 Fotografera och dokumentera befintlig Logos-terminal, Siemens PLC/HMI, nätverk och kablage (utan att öppna elutrustning själv).
- [ ] P0 Be ISTOBAL bekräfta Smartwash-kompatibilitet för alla tre installationer.
- [ ] P0 Begär ISTOBAL API-specifikation, licenser, sandbox och pris.
- [ ] P0 Be ISTOBAL bekräfta program- och tillvalsstöd via API.
- [ ] P0 Be Nets/Nexi specificera obemannad terminal, produkt, SDK/API och sandbox.
- [ ] P0 Bekräfta vem som äger betalningsstatus och hur okända transaktioner kontrolleras.
- [ ] P1 Bestäm terminalhårdvara efter leverantörernas svar.
- [ ] P1 Dokumentera nätverk, ström, kapslingsklass, temperaturintervall och serviceåtkomst för terminalplatsen.

## Fas 2 – Krav och design

- [ ] P1 Bekräfta priser, program och tillval för varje anläggning.
- [ ] P1 Skapa mappning mellan kundval och ISTOBAL-programkoder.
- [ ] P1 Rita tillståndsdiagram för order, betalning och tvättstart.
- [ ] P1 Bestäm databas, hosting, backup och övervakning.
- [ ] P1 Besluta om lokal edge-enhet behövs vid varje anläggning.
- [ ] P1 Gör riskanalys för timeout, nätverksbortfall och strömavbrott.

## Fas 3 – Utvecklingsgrund

- [ ] P1 Skapa TypeScript-projekt med strict mode och lint/test.
- [ ] P1 Skapa domänmodeller och validering.
- [ ] P1 Skapa adaptergränssnitt för betalning och tvättmaskin.
- [ ] P1 Skapa mocks för Nets/Nexi och ISTOBAL.
- [ ] P1 Skapa loggning med order-ID och korrelations-ID.
- [ ] P1 Skapa grundläggande adminvy för tre anläggningar.

## Fas 4 – Integration och verifiering

- [ ] P0 Implementera Nets/Nexi endast enligt aktuell officiell dokumentation.
- [ ] P0 Testa godkänd, nekad, timeout, dubblerad callback och okänt resultat.
- [ ] P0 Implementera ISTOBAL endast enligt godkänd API-specifikation.
- [ ] P0 Testa program/tillval och tvättstart mot sandbox/testmaskin.
- [ ] P0 Testa dubbelanrop och okänt startresultat.
- [ ] P0 Genomför säkerhetsgranskning och leverantörsgodkännande.

## Fas 5 – Pilot

- [ ] P0 Välj en anläggning för pilot.
- [ ] P0 Behåll en dokumenterad återgångsplan till Logos.
- [ ] P0 Säkerställ att två system inte kan starta samma tvätt.
- [ ] P0 Testa verkliga fel- och avbrottsscenarier med leverantör/installatör.
- [ ] P1 Följ upp drift, transaktioner, supportärenden och kundupplevelse.

## Fas 6 – Utrullning

- [ ] P1 Rulla ut till anläggning två efter godkänd pilot.
- [ ] P1 Rulla ut till anläggning tre.
- [ ] P2 Lägg till abonnemang om det prioriteras.
- [ ] P2 Lägg till förbättrad rapportering och fjärrövervakning.
