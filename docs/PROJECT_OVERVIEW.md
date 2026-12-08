# Projektöversikt

## Syfte

Bygga ett eget betalnings- och kundflödessystem för företagets tre automatiska biltvättar. Målet är att på sikt ersätta nuvarande Logos-betalningslösning, inte att ersätta ISTOBAL-maskinernas säkerhets- eller grundstyrning.

## Känd nulägesbild

Följande är uppgifter från projektägaren och ska verifieras mot anläggningarnas faktiska dokumentation:
- Företaget driver tre automatiska biltvättar på tre platser.
- Anläggningarna uppges vara likadana.
- Tvättmaskin: ISTOBAL M'WASH3 PRO.
- Befintliga betalterminaler: Logos PaySys 700, ungefär sju år gamla.
- Nuvarande betalningsflöde använder Nets som betalningsleverantör enligt projektägarens uppgift/önskemål.
- ISTOBAL ansvarar för maskinens ordinarie styrning.
- Befintlig tvättkonfiguration uppges normalt skickas via reläer.
- Siemens PLC/HMI har observerats i installationen; exakt funktion och gränssnitt måste dokumenteras.
- ISTOBAL Smartwash-broschyr har identifierats med Smartbox, Manager, Remote och API-familjerna Accounting, Manager/Telemetry, Operation och Ticket Management. Exakt åtkomst och funktion för dessa tre installationer är ännu inte bekräftad.

## Målbild

1. Kunden använder en egen, enkel svensk terminalupplevelse.
2. Kunden väljer tvätt och eventuella tillval.
3. Betalning sker via godkänd obemannad kortterminal och Nets/Nexi eller annan avtalad leverantör.
4. Backend verifierar betalningsresultatet.
5. Backend begär tvättstart via ISTOBAL-godkänt gränssnitt.
6. Kunden får tydlig bekräftelse och instruktioner.
7. Ägaren kan administrera tre anläggningar, se status, transaktioner och fel samt hantera drift på ett säkert sätt.

## Kundflöde – nuvarande önskemål

- Startskärm med `Engångstvätt` centrerad.
- Liten knapp för `Abonnemang` i nedre vänstra hörnet (abonnemang kan byggas i senare fas).
- Tvättprogram: `Bra`, `Bättre`, `Bäst`.
- Val av `Med borstar` eller `Utan borstar` endast för `Bra` och `Bättre`.
- Val av `Extra avfettning/insektsmedel` innan betalning.
- Endast kort som betalmetod i första versionen.
- All kundtext på svenska.
- Ingen snabbspårsfunktion.

Program och tillval måste verifieras mot de verkliga maskinernas konfiguration och ISTOBAL:s API-stöd innan de aktiveras.

## Framgångskriterier

- Ingen dubbeldebitering vid upprepade klick, nätverksfel eller omstart.
- Ingen tvättstart utan verifierad betalning.
- Ingen dubbel tvättstart för samma order.
- Tydlig återhämtning om betalning eller tvättstart får okänt resultat.
- Alla tre anläggningar kan identifieras och konfigureras separat.
- Administratören kan se aktuell status och felsöka utan att exponera betalningshemligheter.
- Systemet kan testas utan fysisk tvättmaskin eller riktig betalning.

## Utanför första versionen

- Egen kortinlösen eller egen kortläsare.
- Lagring eller hantering av kortnummer/CVC/PIN.
- Egen PLC-/relästyrning utan skriftligt godkännande från ISTOBAL.
- Kundkonto/abonnemang, om det inte prioriteras separat.
- Automatisk fjärrströmcykling av terminal eller maskin.
