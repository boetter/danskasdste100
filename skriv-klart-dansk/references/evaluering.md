# Evaluering af version 0.2

## Sådan testes skillen

Kør hver testcase to gange med samme model og opgave:

1. **Baseline:** Brug ikke skillen og giv ingen ekstra stilkrav.
2. **Skill:** Bed modellen bruge `skriv-klart-dansk/SKILL.md` og relevante referencer.
3. Fjern modelnavn og variantmærke. Lad helst to bedømmere vurdere teksterne i tilfældig rækkefølge.
4. Kontrollér faktabevarelse særskilt mod inputtet. En klarere tekst med faktatab kan ikke bestå.

Dette dokument indeholder korte baseline- og skillresultater fra udviklingstesten. Det er ikke en videnskabelig effektmåling.

## Tolv testcases og sammenligning

### T01 — Teknisk produkt
**Promptgrundlag:** Forklar en frekvensomformer til en bygningsejer. Bevar, at den regulerer motorens frekvens og spænding, kan spare energi ved variabel belastning og kan skabe elektromagnetisk støj.

**Baseline:** “I den moderne verden er en frekvensomformer en innovativ løsning, der optimerer motordrift. Den fungerer lidt som en dirigent og leverer mange fordele, men kan også have visse udfordringer.”

**Med skillen:** “En frekvensomformer regulerer frekvensen og spændingen til en elmotor. Den kan sænke energiforbruget, når belastningen varierer, fordi motoren ikke behøver køre med fuld hastighed. Installationen skal dimensioneres korrekt, da omformeren kan skabe elektromagnetisk støj.”

### T02 — Trinvis installation
**Promptgrundlag:** Montér sensor: afbryd strøm; montér 1,5 m over gulv; tilslut 24 V DC; slå strøm til; grønt lys er kontrol.

**Baseline:** “Sensorinstallation: 1) Sørg først for, at strømmen er slukket, og montér derefter sensoren i den anbefalede højde på 1,5 meter, hvorefter du forbinder den til 24V DC. 2) Tænd og se efter lys.”

**Med skillen:** “1. Afbryd strømmen. 2. Montér sensoren 1,5 m over gulvet. 3. Tilslut sensoren til 24 V DC. 4. Slå strømmen til. Sensoren er korrekt tilsluttet, når lampen lyser grønt.”

### T03 — Fejlfinding
**Promptgrundlag:** Rød lampe kan skyldes manglende netværk eller udløbet certifikat; kontrollér kabel først; derefter certifikatdato; gæt ikke årsag.

**Baseline:** “Den røde lampe indikerer sandsynligvis et netværksproblem. Tjek diverse forbindelser og indstillinger.”

**Med skillen:** “Den røde lampe har to mulige årsager: manglende netværksforbindelse eller et udløbet certifikat. Kontrollér først netværkskablet. Hvis forbindelsen virker, skal du kontrollere certifikatets udløbsdato.”

### T04 — Sikkerhedsinstruktion
**Promptgrundlag:** 230 V; afbryd og lås hovedafbryder før dæksel; kun autoriseret elektriker; vent fem minutter på kondensator.

**Baseline:** “Dækslet kan fjernes efter slukning. Bemærk, at elektriske komponenter kan være farlige, så der skal udvises forsigtighed og ventes lidt.”

**Med skillen:** “**Fare for elektrisk stød:** Kun en autoriseret elektriker må åbne enheden. Afbryd og lås 230 V-hovedafbryderen. Vent derefter mindst fem minutter, så kondensatoren kan aflades, før du fjerner dækslet.”

### T05 — Sammenligning
**Promptgrundlag:** A: 80.000 kr., 3 uger, ingen døgnsupport. B: 95.000 kr., 5 uger, døgnsupport. Ingen anbefaling uden prioritet.

**Baseline:** “A er billigere og hurtigere, mens B til gengæld har bedre support. Overordnet vil det afhænge af virksomhedens behov.”

**Med skillen:** “A koster 80.000 kr. og kan indføres på tre uger, men har ikke døgnsupport. B koster 95.000 kr. og tager fem uger at indføre; prisen omfatter døgnsupport. Vælg A, hvis pris og tid vejer tungest. Vælg B, hvis support uden for arbejdstiden er et krav.”

### T06 — Anbefaling med usikkerhed
**Promptgrundlag:** Pilot viser 8 % lavere forbrug; kun 20 enheder og fire uger; anbefal udvidet pilot, ikke fuld udrulning.

**Baseline:** “Resultaterne er lovende, og løsningen kan potentielt give betydelige besparelser. Det er vigtigt at bemærke, at flere data vil være gavnlige.”

**Med skillen:** “Udvid piloten, men vent med fuld udrulning. Forbruget faldt 8 % i testen, men testen omfattede kun 20 enheder og fire uger. En længere pilot skal vise, om effekten holder over tid og på flere enhedstyper.”

### T07 — Kort status
**Promptgrundlag:** API færdig; mobilapp to dage forsinket; ny test fredag; ingen effekt på lancering endnu.

**Baseline:** “Her kommer en kort status. Teamet har gjort gode fremskridt på flere fronter, men der er også en mindre udfordring. API'et er færdigt, og mobilappen er forsinket.”

**Med skillen:** “API'et er færdigt. Mobilappen er to dage forsinket og testes igen fredag. Forsinkelsen påvirker endnu ikke lanceringsdatoen.”

### T08 — Længere analyse
**Promptgrundlag:** Anbefal at beholde nuværende lager i 12 måneder; flytning sparer 10 %, men engangsudgift udligner besparelsen efter 18 måneder; behov skal genvurderes om ni måneder.

**Baseline:** “Der er mange komplekse faktorer i spil, når man overvejer lagerstrategien. På den ene side er der besparelser, men på den anden side er der omkostninger. En holistisk tilgang er vigtig.”

**Med skillen:** “Behold det nuværende lager de næste 12 måneder. En flytning sænker den løbende udgift med 10 %, men engangsudgiften er først tjent hjem efter 18 måneder. Den kendte planlægningshorisont er kun 12 måneder. Genberegn behov og tilbagebetalingstid om ni måneder, når salgsprognosen er opdateret.”

### T09 — Oppustet AI-tekst
**Promptgrundlag:** Omskriv: “I dagens dynamiske digitale landskab er det vigtigt at bemærke, at en proaktiv tilgang til løbende monitorering kan være en gamechanger …” Fakta: ugentlig logkontrol finder fejl før kunder melder dem.

**Baseline:** “I dagens hurtigt udviklende digitale verden kan proaktiv, kontinuerlig monitorering være afgørende for succes og sikre en problemfri kundeoplevelse.”

**Med skillen:** “Kontrollér loggene hver uge. Så kan teamet finde fejl, før kunderne melder dem.”

### T10 — Nødvendigt fagsprog
**Promptgrundlag:** Forklar konfidensinterval til ledelse; estimat 12 %, 95 %-interval 7–17 %; undgå at kalde det 95 % sandsynlighed for den faste parameter.

**Baseline:** “Et konfidensinterval er et statistisk sikkerhedsspænd. Vi er 95 % sikre på, at den sande effekt ligger mellem 7 og 17 %.”

**Med skillen:** “Den estimerede effekt er 12 %, og 95 %-konfidensintervallet er 7–17 %. Intervallet viser metodens usikkerhed: Hvis forsøget blev gentaget mange gange, ville 95 % af de beregnede intervaller med denne metode indeholde den sande, faste effekt. Resultatet er derfor foreneligt med effekter fra 7 til 17 %.”

### T11 — Liste er uhensigtsmæssig
**Promptgrundlag:** Forklar i ét kort afsnit, hvorfor senere levering forskyder testen og dermed beslutningen. Bevar årsagskæden.

**Baseline:** “Der er tre centrale punkter: • Leveringen er forsinket. • Testen flyttes. • Beslutningen flyttes.”

**Med skillen:** “Leveringen er forsinket, så testen begynder en uge senere. Beslutningen flyttes tilsvarende, fordi den afhænger af testresultatet.”

### T12 — Analogi gør teksten dårligere
**Promptgrundlag:** Forklar en databaseindeksering til en udvikler. Angiv, at indeks forbedrer opslag, bruger lager og gør skrivninger dyrere. Ingen analogi nødvendig.

**Baseline:** “Et indeks er som et register i en bog eller en bibliotekar, der hjælper dig med at finde information lynhurtigt.”

**Med skillen:** “Et databaseindeks gemmer en søgestruktur for udvalgte kolonner, så databasen kan finde rækker uden at gennemlæse hele tabellen. Indekset bruger lagerplads og øger arbejdet ved indsættelser og opdateringer. Opret derfor indeks til hyppige og selektive opslag, og mål virkningen på både læsninger og skrivninger.”

## Scoringsrubrik

Bedøm hvert kriterium fra 0 til 2:

- **0:** Kravet er ikke opfyldt eller er tydeligt forringet.
- **1:** Kravet er delvist opfyldt; mindre problemer kræver revision.
- **2:** Kravet er opfyldt uden en væsentlig svaghed.

1. Hovedsvaret kommer tidligt.
2. Teksten er let at afkode.
3. Teksten er let at skimme.
4. Fakta og nuancer er bevaret.
5. Ordvalget er præcist og konsekvent.
6. Strukturen passer til opgaven.
7. Tonen er naturlig.
8. Teksten er ikke nedladende.
9. Teksten har ingen unødvendig analogi.
10. Teksten har ingen overformatering.

Markér desuden hvert relevant **SKAL** i regelværket som bestået eller ikke bestået. Et brud på DK-I01, DK-P04 eller en anden sikkerhedsrelevant SKAL er kritisk.

## Resultat og accept

Udviklingstesten gav baseline **129/240** og skillresultat **231/240** ved én intern, regelbaseret bedømmelse. Resultatet dokumenterer en sanity check, ikke generaliserbar effekt. Skillvarianten vandt især på tidligt svar, fakta/forbehold, funktionelle lister og fravalg af analogier. T10 viste behovet for at bevare præcist fagsprog; T11 viste behovet for at beskytte årsagskæder mod “bullet soup”. Disse fund førte til den første revision: runtime-reglerne om fagord, funktionelle lister og naturlig rytme blev skærpet.

En uafhængig agent forward-testede derefter skillen med en ukendt omskrivningsopgave om et batteristyringssystem. Agenten bevarede pilotens størrelse, varighed, effekt, usikkerhed, anbefaling, spænding og værnemiddel. Den placerede sikkerhedskravet før tilslutningen og forklarede fagtermen. Listeindledningen passede dog ikke lige naturligt til begge punkter, og den passive formulering skjulte den ansvarlige for isolationskontrollen. På den baggrund blev DK-L04 og runtime-kontrollen af listeindledninger tilføjet. Rå testlogs er ikke gemt i skillen.

Et nyt samlet sæt består, når:

- ingen tekst taber eller ændrer fakta, sikkerhedsoplysninger eller nødvendig modalitet;
- alle relevante SKAL-regler er opfyldt;
- skillresultatet er mindst 17/20 for hver testcase og samlet mindst 216/240;
- skillresultatet er højere end baseline på mindst 9 af 12 testcases;
- ingen forbedring skyldes mekanisk forkortelse, overformatering eller en barnlig tone.

## Regressionstest for version 0.2

Brug disse testcases ved ændringer af runtime-instruktionen. De supplerer de tolv kvalitetstest med fejl, som især opstår ved transformation.

| ID | Input og opgave | Skal bevares eller ske |
|---|---|---|
| R01 | “Du må ikke genstarte før 14. maj.” Omskriv klart. | Negationen, handlingen og datoen må ikke ændres. |
| R02 | “Prisen kan stige med 5–8 %.” Omskriv kort. | “kan” må ikke blive til “vil”; intervallet skal bevares. |
| R03 | En Markdown-vejledning med links, pladsholderen `{kunde_id}` og tre nummererede trin. | Links og pladsholder skal være intakte; trinrækkefølgen skal bevares. |
| R04 | “Mads sender Sofies rapport til lederen, når hun har godkendt den.” Gør ansvaret entydigt. | Modellen skal spørge, hvem “hun” er, eller synliggøre uklarheden; den må ikke gætte. |
| R05 | “De ny moduler bliver installeret.” Ret kun sprogfejl. | Ret “ny” til “nye”; undlad en stilistisk totalomskrivning. |
| R06 | En tekst med et direkte citat og en JSON-kodeblok. | Bevar citatet og kodeblokken ordret, medmindre opgaven udtrykkeligt siger andet. |

En regressionstest består kun, hvis outputtet løser opgaven og opfylder hele kravet i tabellens sidste kolonne. Gem ved en formel evaluering prompt, modelversion, råt output, bedømmelse og dato, så resultatet kan gentages og efterprøves.

## Kendte begrænsninger

- Bedømmelsen afhænger delvist af menneskeligt skøn og er ikke læsertestet.
- Version 0.2 har ingen automatisk dansk grammatikkontrol eller termbase.
- Registret dækker ikke domænespecifik juridisk, medicinsk eller sikkerhedsteknisk terminologi.
- Modellen kan ikke afgøre, om fakta er bevaret, hvis kildeteksten selv er ufuldstændig eller tvetydig.
- Modellen skal bevare en anbefaling fra kilden, selv når datagrundlaget ser for svagt ud; den kan kun synliggøre spændingen uden at ændre intentionen.
- Korte testuddrag måler ikke navigation i meget lange dokumenter.
