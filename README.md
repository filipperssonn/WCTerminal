# Eget betal- och styrsystem för biltvätt

Det här repositoryt är startpunkten för ett eget system för kundbetalning och tvättstart på tre automatiska biltvättar.

**Målet:** på sikt ersätta Logos betalningslösning med ett eget kundgränssnitt och en egen backend, samtidigt som certifierad betalningsutrustning och ISTOBAL:s godkända gränssnitt används.

> **Viktigt:** Detta är ett projektunderlag, inte en färdig eller driftsgodkänd betalningslösning. Ingen riktig betalning eller tvättstart får aktiveras innan leverantörernas dokumentation, avtal, testmiljöer, säkerhetskrav och installation har verifierats.

## Börja här

1. Läs `AGENTS.md` innan du låter en AI ändra kod.
2. Läs `docs/PROJECT_OVERVIEW.md` och `docs/REQUIREMENTS.md`.
3. Följ arbetsordningen i `tasks/TODO.md`.
4. Lägg officiell och aktuell leverantörsdokumentation i `integrations/istobal/` respektive `integrations/nets/`.
5. Markera obekräftade uppgifter som `OPEN` – gissa aldrig.

## Föreslagen teknik (preliminär)

- TypeScript med strikt typkontroll.
- Next.js för webbgränssnitt och administrativa vyer.
- En separat backend-/domänlogik som inte är beroende av UI-komponenter.
- PostgreSQL som relationsdatabas; Supabase kan användas som drift-/utvecklingsplattform om kraven passar.
- Certifierad obemannad betalterminal och leverantörens godkända integrationsflöde.
- ISTOBAL Smartwash/API eller annat skriftligen godkänt gränssnitt.

Teknikvalen är förslag och ska bekräftas innan implementation. Se `docs/DECISIONS.md`.

## Mappstruktur

- `docs/` – krav, arkitektur, flöden, säkerhet och beslut.
- `integrations/` – leverantörsspecifik dokumentation och adapterkontrakt.
- `src/` – applikationskod (läggs till när implementationen börjar).
- `tests/` – automatiserade tester.
- `tasks/` – arbetsplan, buggar och ändringslogg.

## Miljövariabler

Kopiera `.env.example` till `.env.local` lokalt. Lägg aldrig riktiga hemligheter i GitHub. `.env.example` innehåller endast platshållare.

## Definition av klart

En funktion är inte klar bara för att den fungerar i en lyckad demo. Den ska också ha:
- validering och tydlig felhantering
- tester för normala fall och fel-/timeoutfall
- loggning utan känsliga betalningsuppgifter
- dokumentation av beroenden och antaganden
- granskning av säkerhet och återhämtning där det är relevant
