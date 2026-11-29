# AGENTS.md — Ordjakten

> Instruktioner för alla agenter och utvecklare i detta **publika** repository. Läs [README.md](README.md), [produktprinciperna](docs/PRODUCT.md), [arkitekturen](docs/ARCHITECTURE.md) och aktuell innehållsdokumentation innan du ändrar spel, frågebank eller bedömning.

## Uppdrag och arkitektur

Ordjakten är ett lekfullt svenskt ordspel för barn, för närvarande en
**statisk GitHub Pages-app** som fungerar utan konto eller backend. Spelet ska
vara begripligt, tryggt, tillgängligt och locka till läsning och förståelse
snarare än snabb gissning. Ordjaktens befintliga `learning-engine/` och
webbläsarspegel behålls som **versionsbunden kompatibilitetskod för det
publika legacy-spelet**. En separat, publicerad GitHub-källkod för den nya
bankneutrala motorn finns i
[Hugloss/learning-engine](https://github.com/Hugloss/learning-engine).
Nya fristående motorkontrakt ägs där, inte av två konkurrerande källor i
Ordjakten; ändringar som även påverkar den befintliga Pages-utgåvan kräver
uttrycklig kompatibilitetsgranskning och tester.

Den [kanoniska målarkitekturen](docs/ARCHITECTURE.md) skiljer mellan **kunskapsbank**, **bedömning**, **spelform**, **presentation**, **rekommendation** och **lagring**. Den beskriver också sådant som ännu inte är implementerat. Skapa inte en andra arkitekturbeskrivning som konkurrerar med den.

| Ägare / plats | Får bestämma | Ska inte ansvara för |
| --- | --- | --- |
| `public/`, `public/js/`, `public/assets/` | Spel, SVG-världar, kartor, interaktion, uppläsning och webbläsargränssnitt | Hemlig serverdata, privata poängalgoritmer, annan ämnesbanks facit |
| Befintligt svenskt innehåll (`content/` och nuvarande redigerbara källor enligt `docs/CONTENT.md`) | Svenska ord, uttryck, skrivna vardagssituationer och deras kontrollerade facit | Generisk session/assessment-engine eller publiceringspolicy |
| `learning-engine/` (befintlig legacykod) | Ordjaktens versionsbundna inbyggda motor och dess aktuella kompatibilitetstester | Nya fristående motorkontrakt, separat paketversionering och privata facit |
| [fristående Learning Engine](https://github.com/Hugloss/learning-engine) | Portabla, bankneutrala frågor/bedömning/evidens och skyddad utlämningsport | Ordjaktens svenska författarfrågor, spelvärldar eller privata policies |
| `scripts/`, `tests/` | Synkning/validering, enkel lokal server, verifiering av kontrakt och riktiga användarflöden | Ändra facit under test eller automatiskt skapa en ny privat databas |
| `docs/` | Pedagogik, produktsäkerhet, utvecklingsplan och *en* kanonisk målarkitektur | Falska påståenden om redan driftsatt backend eller bevisad inlärning |
| Framtida separat skyddad backend/bank | Autentisering, sekretess, privat facit, transaktionsskydd, kvoter, ämnespolicy | Skickas inte som JavaScript/data till den publika klienten |

## Förståelse och pedagogik före spelbelöning

- **Träna:** text och betydelse ska vara läsbara *före* svaren när ett läsflöde finns. Barnet ska förstå vad som ska läsas och frivilligt kunna se exempel, lyssna och prova igen.
- **Testa dig:** fråga och facit hålls åtskilda; inga förklaringar, rätta svar eller efterfrågor får läcka under ett pågående låst prov. Varken nästa-knapp eller snabbhet får kringgå provregeln.
- **Aha-frågor:** en ny situation prövar överföring, inte en upprepning av samma formulering. Ett rätt klick är inte bevis för full begreppsförståelse. Hjälp/stjärna/repetition/provresultat måste behålla sina olika betydelser.
- **Tvetydighet:** rimliga alternativa rätta svar är ett innehållsfel. Skriv vardagliga svenska ord och uttryck med granskade motexempel, rätt stavning, naturliga situationer och lämpligt språk för barn.
- **Anpassad träning:** prioritera det barnet behöver öva, utan att tyst ändra tidigare provpoäng eller behandla ett försök med visat facit som självständigt kunnande.
- **Äventyr och mysterier:** låt barnet stanna kvar, undersöka spår, kombinera villkor och välja frivillig hjälp. Skilj sakletarfynd, ordstjärnor, facit och verkligt läst innehåll från yttre dekor. Undvik hastighetsdrivna belöningar.
- **Tillgänglighet:** kontrollera tangentbord, skärmläsare, uppläsning, 320 px mobil, reducerad rörelse, ljust/mörkt och hög kontrast, stora läsbara texter samt färger som inte ensamma uttrycker rätt/fel.
- **Barnprovspelning:** automatiska tester visar att funktioner körs, inte att barn förstår texten. Följ [provspelning](docs/CHILD-PLAYTESTING.md) och notera observerade problem utan att samla in namn, ordagranna privata citat eller inspelningar.

## Lagring, integritet och verifierad bedömning

- Nuvarande resultat- och repetitionshistorik lagras **lokalt i webbläsaren**, utan konto. Inför inte serverinsamling, analys-ID, spårning eller hemliga profilfält utan ett uttryckligt beslut och egen säkerhetsgranskning.
- Bedömningens utfall och bedömningsnivå är **olika begrepp**. Ett avbrutet, ogiltigt, ogradat eller granskningskrävande försök får inte omvandlas till fel eller nivå 0.
- Versionera bank, frågereferens, policy, bedömare, eventuell rubric och försöksinstans. Förbjud dubbelt registrerade försök; behåll hjälpstatus separat från självständiga resultat.
- Ordjaktens **nuvarande legacy-bygge** använder
  `learning-engine/src/assessment-v1.js` och en härledd webbläsarspegel;
  kontrollera befintlig spegel med `npm run check:learning-engine`.
  För **ny fristående motorutveckling** är
  [Hugloss/learning-engine](https://github.com/Hugloss/learning-engine)
  rätt ägare. Ändra inte två redigerbara motorversioner oberoende; ett
  kompatibilitetsuppdaterat legacy-bygge kräver en egen versionsgranskad
  adapter/synkning.
- En saknad eller otillräckligt testad mastery-kalibrering är **unknown/insufficient**, inte `proficient` och inte ett IQ-/betygspåstående. LLM-baserade bedömare är framtida separata kvalificerade plugin-idéer, inte befintlig säker rättning.
- Håll skolans ämnesbanker separata. Kunskap om matematik och kemi får inte föras in som svenska ordfrågor bara för att ett spel kan presentera båda.

## VIKTIGT: publik frågebank är inte en privat frågebank

Detta repository och dess GitHub Pages-utgåva är **publika**. Alla frågor och facit som redan funnits i `public/data`, `public/js` eller Git-historik kan läsas av vem som helst. Obfuskering, cache/Service Worker eller att flytta samma fil till ett privat repo gör inte historiska facit hemliga.

En [serverbaserad prototyp för skyddad frågeutlämning](docs/LEARNING-QUESTION-LEAK-THREAT-MODEL.md) finns för **framtida** skyddade banker. **Ingen privat backend är driftsatt i Ordjakten.** Testade in-memory-vägar är inte automatiskt tillåtna i produktion.

- Nya hemliga frågor, korrekta svar, privata kunskapsmatriser, tokens, privat policy eller legitimationsuppgifter får **aldrig** committas till publik källkod eller skickas som komplett frågelista till klienten.
- En riktig skyddad backend måste autentisera varje anrop, äga kontots kvoter och svarsvalidering, använda transaktioner mellan workers, serverklocka och minimala säkra mediereferenser. Den publika klientens timer är endast UX.
- Ingen scraper-begränsning kan garantera att en behörig människa inte dokumenterar visade frågor. Beskriv skyddet som *begränsning av bulkinsamling*, inte ogenomtränglig sekretess.
- Respektera copyright och attribuering för ikon- och bildresurser; lägg aldrig till okända bilder/uppgifter utan kontrollerat ursprung och rättigheter.

## Kvalitetssäkring: innehåll och spel är olika saker

För varje ändrad fråga/uttryck: verifiera unik beständig identitet, entydigt facit, rubrik/betydelse, meningsfullt felalternativ, rimlig åldersnivå, kontrast, källa och befintligt bank-kontrakt. Lägg till **riktigt granskat** innehåll framför stora mängder automatiskt genererade varianter.

För varje ändrad spelform: verifiera rätt mängd frågor, svårighetsgrad, avslut, återkoppling, möjlighet att försöka igen, isolerad stjärnlogik, att provfacit hålls dolt samt att lokal historik överlever omladdning. Testa framåt- och bakåtkompatibilitet med befintliga `localStorage`-nycklar.

**Skydd mot framtida koddrift:** återanvänd den befintliga bedömningskärnan och bankadaptrar i stället för att skapa dubbla slump-/urvals-/facit-beslut i varje spelform. En genererad cache eller sökindex är aldrig en ny redigerbar facitbank.

## Lokal utveckling utan onödiga CI-minuter

Projektet använder Node.js **20+**, ingen extern npm-installation för kärnspelet, och serveras statiskt.

```sh
npm start
npm run check
npm run check:learning-engine
npm run check:leaks
npm run check:pages
```

`npm run check` kör innehållskontroller, Node-test och Learning Engine-/läckage-/Pages-kontroller. Välj riktade tester under utveckling; kör full check innan en stor innehålls- eller publiceringsändring. Playwright-/Chromium-prov är valfria extra kontroller i lokalt installerad testmiljö. Påstå inte att en grön Node-svit bevisar barns förståelse.

GitHub Pages publicerar `public/` från `main` när de etablerade kontrollerna passerar. En release eller PR får inte flytta privata banker eller råa barnsvar till Pages, frontend-bundle, loggar eller hosted Actions-artifakter. Skapa inga nya schemalagda molnkörningar eller tunga beroenden utan uppdrag.

## Checklista innan PR/merge

- Har jag läst [arkitekturen](docs/ARCHITECTURE.md), [produktprinciperna](docs/PRODUCT.md) och den aktuella pedagogikdokumentationen?
- Ändrar jag **rätt** källa (bank, bedömning, spel, presentation eller härledd spegel), utan parallell facit-/schemaägare?
- Har proven faktiskt entydiga rätta svar, tillgänglig text och ingen förtidig facitläcka? Är tidigare poäng och lärarobservationer intakta?
- Har jag bevarat barns integritet, ingen spårning och inget privat innehåll i ett publikt repo?
- Är de körda testerna och eventuell manuell barnprovning korrekt redovisade, utan obefogade inlärningspåståenden?
- Är alla publika länkar, licenser och GitHub Pages-effekter avsiktliga? Har jag undvikit onödiga Actions-minuter?


## Dokumentations-PR och CI-budget

En **ren dokumentationsändring** (enbart Markdown utan byggd kod, testschema, frågor eller facit) ska kontrolleras med lokal länk- och innehållsgranskning. Det är tillåtet att ange `[skip ci]` i commitmeddelandet när hela ändringen säkert är begränsad till dokumentation och inga nödvändiga publicerings-/säkerhetskontroller påverkas. Gör **aldrig** detta för frågebanksdata, spelkod, bedömningskontrakt, byggskript, tester eller GitHub Pages-arbetsflöden. En överhoppad körning är inte ett godkänt test.
