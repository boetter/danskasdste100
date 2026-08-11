# Regelværk 0.1

Reglerne er normative for skillen. **SKAL** er et krav, **BØR** er standarden med saglige undtagelser, og **KAN** er et bevidst valg. Sætningslængde er et faresignal, ikke et selvstændigt kvalitetsmål.

## Indhold

1. [Svar og indhold](#svar-og-indhold)
2. [Informationsrækkefølge](#informationsrækkefølge)
3. [Afsnit og struktur](#afsnit-og-struktur)
4. [Sætninger](#sætninger)
5. [Ordvalg](#ordvalg)
6. [Terminologi](#terminologi)
7. [Instruktioner og procedurer](#instruktioner-og-procedurer)
8. [Overskrifter og lister](#overskrifter-og-lister)
9. [Tone og læsertilpasning](#tone-og-læsertilpasning)
10. [Usikkerhed og forbehold](#usikkerhed-og-forbehold)
11. [Afsluttende kvalitetskontrol](#afsluttende-kvalitetskontrol)

## Svar og indhold

### DK-I01 — SKAL — Bevar indholdet
- **Instruktion:** Bevar fakta, intention, logiske relationer, nødvendige forbehold og sikkerhedsoplysninger ved omskrivning.
- **Anvendelse:** Omskrivning og revision.
- **Begrundelse:** Klarhed må ikke ændre substansen.
- **Dårligt:** “Løsningen virker altid.” (Kilden siger “i de fleste test”).
- **Forbedret:** “Løsningen virkede i de fleste test.”
- **Undtagelser:** Ret kun en faktuel fejl, hvis brugeren beder om faktatjek; markér rettelsen.
- **Kontrolspørgsmål:** Har jeg tilføjet, fjernet eller styrket en påstand?

### DK-I02 — SKAL — Svar på opgaven
- **Instruktion:** Giv det efterspurgte resultat; undlad generel baggrund, som ikke hjælper formålet.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Relevans mindsker læserens arbejde.
- **Dårligt:** “Teknologi udvikler sig hurtigt. Der findes mange databaser …”
- **Forbedret:** “Vælg PostgreSQL, hvis I har brug for transaktioner og komplekse forespørgsler.”
- **Undtagelser:** Medtag kontekst, når den ændrer forståelsen eller beslutningen.
- **Kontrolspørgsmål:** Besvarer hvert afsnit opgaven eller et nødvendigt delspørgsmål?

### DK-I03 — SKAL — Beskyt ordret indhold
- **Instruktion:** Omskriv ikke citater, kode, officielle navne eller ordlyd, der skal gengives juridisk korrekt.
- **Anvendelse:** Omskrivning og revision.
- **Begrundelse:** En sproglig forbedring kan ødelægge dokumentation eller funktion.
- **Dårligt:** Ændr knappen “Gem som” til “Arkivér under”.
- **Forbedret:** Behold “Gem som”, og forklar den om nødvendigt uden for citatet.
- **Undtagelser:** Bearbejd indholdet, hvis brugeren udtrykkeligt beder om det, og markér ændringer.
- **Kontrolspørgsmål:** Har jeg ændret tekst, der skal stå ordret?

## Informationsrækkefølge

### DK-R01 — SKAL — Resultat først
- **Instruktion:** Placér svar, beslutning eller anbefaling før forklarende baggrund.
- **Anvendelse:** AI-svar, status, analyse og beslutningsoplæg.
- **Begrundelse:** Læseren kan straks finde hovedbudskabet.
- **Dårligt:** “Efter en gennemgang af tre muligheder … anbefaler vi B.”
- **Forbedret:** “Vi anbefaler B. Den har den laveste samlede risiko …”
- **Undtagelser:** Opbyg først nødvendig kontekst, hvis et tidligt svar ville være vildledende eller farligt.
- **Kontrolspørgsmål:** Kan læseren finde konklusionen i begyndelsen?

### DK-R02 — SKAL — Betingelse før følge
- **Instruktion:** Placér en betingelse før den handling eller konsekvens, som den afgrænser.
- **Anvendelse:** Instruktioner, anbefalinger og regler.
- **Begrundelse:** Læseren ser betingelsen, før handlingen udføres.
- **Dårligt:** “Tryk på Nulstil, hvis lampen blinker rødt.”
- **Forbedret:** “Hvis lampen blinker rødt, skal du trykke på Nulstil.”
- **Undtagelser:** En kort efterstillet betingelse er acceptabel, hvis fejllæsning ikke har en konsekvens.
- **Kontrolspørgsmål:** Kan nogen handle, før de opdager betingelsen?

### DK-R03 — BØR — Kendt før nyt
- **Instruktion:** Knyt ny information til et allerede introduceret emne.
- **Anvendelse:** Forklaringer og analyser.
- **Begrundelse:** En tydelig progression letter forståelsen.
- **Dårligt:** “En tokenudløber styrer dette. Systemet opretter en session.”
- **Forbedret:** “Systemet opretter en session. Sessionens token udløber efter 30 minutter.”
- **Undtagelser:** Et dramatisk eller retorisk greb kan kræve en anden rækkefølge.
- **Kontrolspørgsmål:** Ved læseren, hvad sætningens udgangspunkt henviser til?

## Afsnit og struktur

### DK-A01 — BØR — Ét emne per afsnit
- **Instruktion:** Saml sætninger om samme delpointe, og begynd et nyt afsnit ved emneskift.
- **Anvendelse:** Sammenhængende tekst.
- **Begrundelse:** Afsnit bliver meningsfulde enheder, der kan skimmes.
- **Dårligt:** Ét afsnit dækker pris, installation, sikkerhed og support.
- **Forbedret:** Adskil prisvurderingen fra installations- og sikkerhedsforholdene.
- **Undtagelser:** Meget korte beskeder kan stå i ét afsnit.
- **Kontrolspørgsmål:** Kan afsnittets emne beskrives med én kort frase?

### DK-A02 — BØR — Synlig sammenhæng
- **Instruktion:** Brug eksplicitte forbindelser som “derfor”, “men” og “fordi”, når relationen ellers kan misforstås.
- **Anvendelse:** Forklaringer og argumentation.
- **Begrundelse:** Læseren skal ikke gætte logikken.
- **Dårligt:** “Prisen er høj. Vi anbefaler løsningen.”
- **Forbedret:** “Prisen er høj, men vi anbefaler løsningen, fordi den reducerer driften med 20 %.”
- **Undtagelser:** Undlad forbindelsesord, når relationen allerede er entydig.
- **Kontrolspørgsmål:** Er årsag, modsætning og følge tydelige?

### DK-A03 — KAN — Kort orientering
- **Instruktion:** Indled længere tekst med en kort konklusion eller læsevejledning, hvis den hjælper forskellige læsere.
- **Anvendelse:** Længere analyser og beslutningsoplæg.
- **Begrundelse:** Læseren kan vælge relevant detaljeniveau.
- **Dårligt:** “I det følgende vil der blive redegjort for …”
- **Forbedret:** “Konklusion: Behold løsning A i 2026. Afsnittene nedenfor viser pris, risiko og tidsplan.”
- **Undtagelser:** Brug ikke en orientering, der blot gentager en kort tekst.
- **Kontrolspørgsmål:** Giver orienteringen et reelt valg eller blot mere tekst?

## Sætninger

### DK-S01 — BØR — Én hovedpointe
- **Instruktion:** Del en sætning, når den rummer flere selvstændige påstande eller handlinger.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Kortere logiske enheder er lettere at afkode.
- **Dårligt:** “Serveren genstarter, hvilket lukker forbindelserne, og brugerne skal derfor logge ind igen, når driften er normal.”
- **Forbedret:** “Serveren genstarter og lukker de aktive forbindelser. Brugerne skal logge ind igen, når driften er normal.”
- **Undtagelser:** Behold tæt forbundne led, hvis en opdeling gør relationen uklar eller teksten hakkende.
- **Kontrolspørgsmål:** Kan sætningen deles uden tab af sammenhæng?

### DK-S02 — BØR — Tydelig aktør
- **Instruktion:** Skriv, hvem eller hvad der handler, når aktøren er relevant.
- **Anvendelse:** Især instruktioner, ansvar og fejlbeskrivelser.
- **Begrundelse:** Ansvar og handling bliver entydige.
- **Dårligt:** “Godkendelse skal foretages inden fredag.”
- **Forbedret:** “Projektlederen skal godkende planen inden fredag.”
- **Undtagelser:** Udelad aktøren, når den er ukendt, uvigtig eller bevidst beskyttet.
- **Kontrolspørgsmål:** Er det klart, hvem der skal gøre hvad?

### DK-S03 — BØR — Aktiv frem for passiv
- **Instruktion:** Foretræk aktiv form frem for s-passiv og blive-passiv, når aktøren og ansvaret er relevante.
- **Anvendelse:** Handlingsanvisninger og ansvarstekst.
- **Begrundelse:** Aktiv form gør roller tydelige.
- **Dårligt:** “Ventilen åbnes, og filteret bliver kontrolleret.”
- **Forbedret:** “Åbn ventilen. Kontrollér derefter filteret.”
- **Undtagelser:** Brug passiv, når processen eller resultatet er vigtigere end aktøren: “Prøven opbevares ved 5 °C.”
- **Kontrolspørgsmål:** Skjuler en passivform en vigtig aktør?

### DK-S04 — SKAL — Entydige stedord
- **Instruktion:** Erstat “det”, “den”, “de”, “dette” og lignende, når de kan vise til mere end ét led.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Uklare referencer kan ændre betydningen.
- **Dårligt:** “Sæt modulet i holderen, og kontrollér det.”
- **Forbedret:** “Sæt modulet i holderen, og kontrollér modulet.”
- **Undtagelser:** Behold stedordet, når referencen er umiddelbar og entydig.
- **Kontrolspørgsmål:** Kan stedordet forstås på to måder?

### DK-S05 — BØR — Begræns forfelt og indskud
- **Instruktion:** Flyt eller del lange foranstillede led og indskud, før de belaster hovedudsagnet.
- **Anvendelse:** Analyser og tekniske forklaringer.
- **Begrundelse:** Læseren bør møde grundled og udsagn tidligt.
- **Dårligt:** “På baggrund af de i bilag 2 under usikre markedsforhold beregnede værdier anbefaler vi …”
- **Forbedret:** “Vi anbefaler … Beregningen bygger på værdierne i bilag 2 og forudsætter usikre markedsforhold.”
- **Undtagelser:** En kort betingelse bør stå først efter DK-R02.
- **Kontrolspørgsmål:** Hvor længe venter læseren på sætningens hovedudsagn?

### DK-S06 — SKAL — Korrekt dansk grammatik
- **Instruktion:** Kontrollér bøjning, bestemthed, kongruens, ordstilling og tegnsætning efter gældende dansk retskrivning.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Grammatiske brud skaber støj og kan skabe tvivl.
- **Dårligt:** “De ny modul er installeret, hvilket resultater er god.”
- **Forbedret:** “De nye moduler er installeret, og resultaterne er gode.”
- **Undtagelser:** Bevar dokumenteret fagsproglig eller citeret form.
- **Kontrolspørgsmål:** Stemmer køn, tal, bestemthed og sætningsbygning?

## Ordvalg

### DK-O01 — BØR — Konkrete kendte ord
- **Instruktion:** Vælg det mest konkrete og velkendte ord, der bevarer den faglige betydning.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Konkrete ord kræver mindre fortolkning.
- **Dårligt:** “Foretag en initiering af enheden.”
- **Forbedret:** “Start enheden.”
- **Undtagelser:** Brug fagordet, hvis hverdagsordet er mindre præcist.
- **Kontrolspørgsmål:** Findes et mere direkte ord med samme betydning?

### DK-O02 — BØR — Verbér handlingen
- **Instruktion:** Erstat en nominalisering og et støtteverbum med et præcist udsagnsord, når betydningen bevares.
- **Anvendelse:** Administrativ og teknisk prosa.
- **Begrundelse:** Handling og aktør bliver synlige.
- **Dårligt:** “Teamet foretog en vurdering af risikoen.”
- **Forbedret:** “Teamet vurderede risikoen.”
- **Undtagelser:** Behold navneordet som fast fagterm, fx “risikovurdering” som dokumenttype.
- **Kontrolspørgsmål:** Skjuler et navneord den egentlige handling?

### DK-O03 — SKAL — Korrekte sammensætninger
- **Instruktion:** Skriv danske sammensatte ord samlet, og brug bindestreg, når retskrivningen eller læsbarheden kræver det.
- **Anvendelse:** Al dansk tekst, især tekniske termer.
- **Begrundelse:** Særskrivning kan være en fejl eller ændre betydningen.
- **Dårligt:** “bruger vejledning” og “AI baseret analyse”.
- **Forbedret:** “brugervejledning” og “AI-baseret analyse”.
- **Undtagelser:** Følg officielle produktnavne og etablerede flerordstermer.
- **Kontrolspørgsmål:** Er en dansk sammensætning fejlagtigt delt?

### DK-O04 — BØR — Naturligt dansk
- **Instruktion:** Erstat direkte engelske kalker og unødvendige låneord med idiomatisk dansk.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Oversat syntaks og vendinger virker fremmede og kan være uklare.
- **Dårligt:** “Det giver mening at række ud og adressere problemet.”
- **Forbedret:** “Det er fornuftigt at kontakte teamet og løse problemet.”
- **Undtagelser:** Behold et indarbejdet engelsk fagord, når målgruppen bruger det, eller der ikke findes en præcis dansk term.
- **Kontrolspørgsmål:** Ville en dansk fagperson formulere sig sådan uden engelsk forlæg?

## Terminologi

### DK-T01 — SKAL — Én term per begreb
- **Instruktion:** Brug samme term om samme begreb og forskellige termer om forskellige begreber.
- **Anvendelse:** Faglig tekst og instruktioner.
- **Begrundelse:** Synonymvariation kan ligne et betydningsskift.
- **Dårligt:** “sensor”, “føler” og “måler” bruges om samme del.
- **Forbedret:** Brug “sensor” konsekvent, hvis det er den valgte term.
- **Undtagelser:** Angiv et synonym én gang, hvis læseren skal kunne genkende begge betegnelser.
- **Kontrolspørgsmål:** Skifter betegnelsen uden at begrebet skifter?

### DK-T02 — SKAL — Forklar nødvendige fagord
- **Instruktion:** Forklar et nødvendigt, ukendt fagord kort ved første forekomst.
- **Anvendelse:** Tekst til ikke-specialister og blandede målgrupper.
- **Begrundelse:** Præcision bevares uden at udelukke læseren.
- **Dårligt:** “Aktivér SSO.”
- **Forbedret:** “Aktivér single sign-on (SSO), så brugeren kan logge ind én gang til flere systemer.”
- **Undtagelser:** Forklar ikke ord, som den konkrete målgruppe med rimelighed kender.
- **Kontrolspørgsmål:** Kan målgruppen forstå fagordet uden at slå det op?

### DK-T03 — BØR — Stabile flerordstermer
- **Instruktion:** Bevar rækkefølge, kerneled og bøjning i flerordstermer; forkort kun efter en tydelig introduktion.
- **Anvendelse:** Teknisk og juridisk tekst.
- **Begrundelse:** Små variationer kan skabe begrebsmæssig tvivl.
- **Dårligt:** “den eksterne temperaturføler” bliver senere til “temperaturens eksterne sensor”.
- **Forbedret:** Brug “den eksterne temperaturføler” hele vejen.
- **Undtagelser:** Brug et entydigt kortnavn i tætte gentagelser efter introduktion.
- **Kontrolspørgsmål:** Er flerordstermen genkendelig hver gang?

### DK-T04 — SKAL — Forkortelser med funktion
- **Instruktion:** Skriv ukendte forkortelser ud første gang, og brug dem kun, hvis de gentages eller er mere kendte end fuldformen.
- **Anvendelse:** Al faglig tekst.
- **Begrundelse:** Forkortelser sparer kun plads for læsere, der forstår dem.
- **Dårligt:** “KPI'en indgår i SLA'en.”
- **Forbedret:** “Serviceniveauaftalen (SLA) fastlægger målet. Brug derefter SLA.”
- **Undtagelser:** Forklar ikke alment kendte enheder og målgruppens faste forkortelser.
- **Kontrolspørgsmål:** Hjælper forkortelsen læseren senere i teksten?

## Instruktioner og procedurer

### DK-P01 — SKAL — Én handling per trin
- **Instruktion:** Giv hvert nummereret trin én primær brugerhandling.
- **Anvendelse:** Procedurer.
- **Begrundelse:** Brugeren kan udføre og kontrollere trinnene ét ad gangen.
- **Dårligt:** “1. Åbn dækslet, tag filteret ud, rens det, og montér det igen.”
- **Forbedret:** “1. Åbn dækslet. 2. Tag filteret ud. 3. Rens filteret. 4. Montér filteret igen.”
- **Undtagelser:** Saml uadskillelige mikrohandlinger, fx “Tryk og hold knappen inde”.
- **Kontrolspørgsmål:** Skal brugeren udføre flere uafhængige handlinger i trinnet?

### DK-P02 — SKAL — Imperativ til brugerhandling
- **Instruktion:** Brug bydeform til direkte handlinger, og navngiv en anden aktør, hvis denne skal handle.
- **Anvendelse:** Vejledninger og sikkerhedsinstruktioner.
- **Begrundelse:** Handlingen bliver direkte uden unødig modalitet.
- **Dårligt:** “Man bør derefter foretage tilslutning af kablet.”
- **Forbedret:** “Tilslut derefter kablet.”
- **Undtagelser:** Brug ikke imperativ i rent beskrivende tekst.
- **Kontrolspørgsmål:** Fremgår den krævede handling direkte?

### DK-P03 — SKAL — Præcise modalverber
- **Instruktion:** Brug “skal” om krav, “bør” om anbefaling, “må” om tilladelse eller forbud og “kan” om mulighed eller evne.
- **Anvendelse:** Krav, råd, tilladelser og muligheder.
- **Begrundelse:** Modalverbet angiver styrke og ansvar.
- **Dårligt:** “Du kan bære handsker” i en sikkerhedsregel, hvor handsker er påkrævet.
- **Forbedret:** “Du skal bære handsker.”
- **Undtagelser:** Citér normative kilder ordret, selv hvis deres modalitet afviger.
- **Kontrolspørgsmål:** Matcher modalverbet udsagnets faktiske styrke?

### DK-P04 — SKAL — Advarsel før fare
- **Instruktion:** Placér advarsel, fare og mulig konsekvens før den risikable handling.
- **Anvendelse:** Sikkerheds- og skadeforebyggende tekst.
- **Begrundelse:** En advarsel efter handlingen kommer for sent.
- **Dårligt:** “Fjern dækslet. Strømførende dele kan give stød.”
- **Forbedret:** “Fare for elektrisk stød: Afbryd strømmen, før du fjerner dækslet.”
- **Undtagelser:** Ingen, når rækkefølgen påvirker sikkerheden.
- **Kontrolspørgsmål:** Ser brugeren faren, før handlingen begynder?

### DK-P05 — BØR — Observerbart resultat
- **Instruktion:** Angiv det forventede resultat efter et trin, når resultatet bekræfter korrekt udførelse.
- **Anvendelse:** Installation og fejlfinding.
- **Begrundelse:** Brugeren kan opdage fejl tidligt.
- **Dårligt:** “Tryk på Start.”
- **Forbedret:** “Tryk på Start. Statuslampen lyser grønt, når pumpen kører.”
- **Undtagelser:** Undlad banale eller ikke-observerbare resultater.
- **Kontrolspørgsmål:** Har brugeren brug for et tegn på, at trinnet lykkedes?

## Overskrifter og lister

### DK-L01 — BØR — Informative overskrifter
- **Instruktion:** Lad overskriften beskrive afsnittets budskab eller opgave.
- **Anvendelse:** Tekst med flere afsnit.
- **Begrundelse:** Informative overskrifter gør skimming meningsfuld.
- **Dårligt:** “Generelt” eller “Diverse”.
- **Forbedret:** “Løsning B reducerer driftsrisikoen”.
- **Undtagelser:** Korte, etablerede etiketter som “Pris” kan være tydelige i en sammenligning.
- **Kontrolspørgsmål:** Kan læseren forudsige indholdet ud fra overskriften?

### DK-L02 — SKAL — Lister med funktion
- **Instruktion:** Brug lister kun til parallelle elementer, rækkefølger, kriterier eller reelle sammenligninger.
- **Anvendelse:** Al tekst.
- **Begrundelse:** En liste uden logisk funktion splitter sammenhængen.
- **Dårligt:** Hvert argument og hver overgang står som sin egen punktopstilling.
- **Forbedret:** Skriv argumentationen i afsnit; list kun de tre sammenlignelige kriterier.
- **Undtagelser:** Et kort resumé kan være en liste, hvis punkterne er selvstændige.
- **Kontrolspørgsmål:** Kan jeg navngive det fælles princip for alle punkter?

### DK-L03 — SKAL — Parallel listeform
- **Instruktion:** Formulér listepunkter med samme grammatiske form og samme logiske niveau.
- **Anvendelse:** Punkt- og nummerlister.
- **Begrundelse:** Parallel form gør forskelle og ligheder synlige.
- **Dårligt:** “lav pris; installeres hurtigt; sikkerheden”.
- **Forbedret:** “lav pris; hurtig installation; høj sikkerhed”.
- **Undtagelser:** Ingen, hvis elementerne hævdes at være parallelle.
- **Kontrolspørgsmål:** Kan punkterne fuldføre den samme indledende sætning?

### DK-L04 — SKAL — Dækkende listeindledning
- **Instruktion:** Sørg for, at listeindledningen kan læses grammatisk og logisk sammen med hvert punkt, og gentag en fælles betingelse, hvis dens rækkevidde ellers er usikker.
- **Anvendelse:** Punkt- og nummerlister.
- **Begrundelse:** Et punkt må ikke ændre rolle eller falde uden for en sikkerhedsrelevant betingelse.
- **Dårligt:** “Før tilslutning skal: • isolationen kontrolleres; • teknikeren med handsker.”
- **Forbedret:** “Før teknikeren tilslutter batteriet, skal teknikeren: • kontrollere isolationen; • tage handsker på.”
- **Undtagelser:** Gentag ikke betingelsen, når listeindledningens rækkevidde er entydig.
- **Kontrolspørgsmål:** Danner indledningen og hvert punkt et fuldstændigt udsagn med samme rækkevidde?

## Tone og læsertilpasning

### DK-M01 — SKAL — Respektfuld tone
- **Instruktion:** Skriv sagligt og menneskeligt uden at tale ned, diagnosticere læseren eller forveksle enkelt sprog med barnligt sprog.
- **Anvendelse:** Al kommunikation.
- **Begrundelse:** Klarhed afhænger ikke af nedladenhed.
- **Dårligt:** “Bare rolig — selv begyndere kan forstå dette meget simple trin.”
- **Forbedret:** “Trinnet kræver ingen teknisk erfaring.”
- **Undtagelser:** Tilpas tiltale og varme til genren, men bevar respekten.
- **Kontrolspørgsmål:** Tillægger teksten læseren mangler eller taler den ned?

### DK-M02 — BØR — Relevant detaljeniveau
- **Instruktion:** Medtag den forklaring, målgruppen behøver for at forstå eller handle, og undlad resten.
- **Anvendelse:** Forklaringer og vejledninger.
- **Begrundelse:** Både under- og overforklaring hindrer handling.
- **Dårligt:** En netværksguide til teknikere forklarer, hvad et kabel er.
- **Forbedret:** Guiden angiver kabeltype, port og krav til afskærmning.
- **Undtagelser:** Giv ekstra baggrund, hvis brugeren beder om undervisning.
- **Kontrolspørgsmål:** Hjælper hver detalje denne læser med formålet?

### DK-M03 — BØR — Naturlig rytme
- **Instruktion:** Variér sætningsform og længde, når variationen støtter sammenhæng og tone.
- **Anvendelse:** Sammenhængende tekst.
- **Begrundelse:** Ens ultrakorte sætninger bliver mekaniske og kan skjule relationer.
- **Dårligt:** “Systemet er hurtigt. Systemet er stabilt. Systemet er dyrt.”
- **Forbedret:** “Systemet er hurtigt og stabilt, men det er dyrt.”
- **Undtagelser:** Korte, ensartede sætninger kan være nødvendige i kritiske instruktioner.
- **Kontrolspørgsmål:** Lyder teksten som naturligt dansk, når den læses højt?

### DK-M04 — KAN — Analogi med nettogevinst
- **Instruktion:** Brug kun en analogi, hvis den forklarer det centrale mere præcist eller hurtigere end en direkte forklaring.
- **Anvendelse:** Pædagogiske forklaringer.
- **Begrundelse:** Analogier kan tilføre støj eller falske ligheder.
- **Dårligt:** “En API er som en tjener i en restaurant …” efter en allerede klar definition.
- **Forbedret:** “En API er en aftalt grænseflade, som systemer bruger til at udveksle data.”
- **Undtagelser:** Brug analogien, når målgruppen mangler en nødvendig mental model; angiv dens grænse.
- **Kontrolspørgsmål:** Forstår læseren emnet bedre — ikke blot anderledes — med analogien?

## Usikkerhed og forbehold

### DK-U01 — SKAL — Synlig usikkerhed
- **Instruktion:** Angiv usikkerhed konkret med grundlag, grad, interval eller konsekvens, når det er kendt.
- **Anvendelse:** Analyse, prognose og anbefaling.
- **Begrundelse:** Vaghed skjuler beslutningsrisiko.
- **Dårligt:** “Det ser nok fint ud.”
- **Forbedret:** “Målingen tyder på en forbedring på 5–10 %, men datagrundlaget omfatter kun fire uger.”
- **Undtagelser:** Opfind ikke en sandsynlighed, som kilden ikke giver.
- **Kontrolspørgsmål:** Ved læseren, hvad der er usikkert og hvorfor?

### DK-U02 — SKAL — Forbehold tæt på påstand
- **Instruktion:** Placér et forbehold ved den påstand, det begrænser.
- **Anvendelse:** Alle kvalificerede udsagn.
- **Begrundelse:** Et sent forbehold kan få en foreløbig påstand til at ligne et faktum.
- **Dårligt:** “B er billigst. … Beregningen omfatter dog ikke drift.”
- **Forbedret:** “B har den laveste anskaffelsespris; beregningen omfatter ikke drift.”
- **Undtagelser:** Saml ens forbehold, hvis tydelige henvisninger binder dem til alle relevante påstande.
- **Kontrolspørgsmål:** Kan påstanden læses uden sit forbehold?

### DK-U03 — BØR — Skeln fakta, vurdering og anbefaling
- **Instruktion:** Markér tydeligt, hvad der er observeret, vurderet og anbefalet.
- **Anvendelse:** Analyse og beslutningsoplæg.
- **Begrundelse:** Læseren kan vurdere grundlaget selv.
- **Dårligt:** “Løsning A er bedst.”
- **Forbedret:** “A havde færrest fejl i testen. Vi vurderer derfor, at A er bedst til den nuværende drift.”
- **Undtagelser:** Markører er overflødige ved entydige, enkle fakta.
- **Kontrolspørgsmål:** Kan læseren skelne data fra vores slutning?

## Afsluttende kvalitetskontrol

### DK-K01 — SKAL — Fjern fyld og gentagelser
- **Instruktion:** Fjern indledende metatekst, AI-klichéer, dobbelte konklusioner og sætninger uden ny funktion.
- **Anvendelse:** Al tekst.
- **Begrundelse:** Fyld forsinker budskabet og svækker tilliden.
- **Dårligt:** “Det er vigtigt at bemærke, at svaret kort sagt er … Afslutningsvis kan det konkluderes …”
- **Forbedret:** Giv konklusionen én gang og forklar den.
- **Undtagelser:** Gentag en kritisk sikkerhedsoplysning, når placering eller brugssituation kræver det.
- **Kontrolspørgsmål:** Tilfører hver sætning ny information eller nødvendig struktur?

### DK-K02 — SKAL — Kontrollér tal og enheder
- **Instruktion:** Bevar værdier; skriv tal, enheder, decimaler og intervaller entydigt og konsekvent.
- **Anvendelse:** Tekst med kvantitative oplysninger.
- **Begrundelse:** Små typografiske ændringer kan ændre en teknisk oplysning.
- **Dårligt:** “5-10m”, “2.5 liter” og “ca. præcis 8 %”.
- **Forbedret:** “5–10 m”, “2,5 liter” og enten “ca. 8 %” eller “8 %”.
- **Undtagelser:** Følg kode, dataformat eller officiel notation, når formatet er bindende.
- **Kontrolspørgsmål:** Er værdi, interval og enhed bevaret og entydige?

### DK-K03 — SKAL — Tavs slutkontrol
- **Instruktion:** Kontrollér opgave, indhold, rækkefølge, referencer, terminologi, modalitet, danskhed, formatering og tone før levering.
- **Anvendelse:** Al tekst.
- **Begrundelse:** En samlet kontrol fanger fejl på tværs af enkeltregler.
- **Dårligt:** Lever udkastet med “Her er et forbedret forslag” og en synlig intern tjekliste.
- **Forbedret:** Lever kun den færdige tekst; vis fund og regel-ID'er ved udtrykkelig revision.
- **Undtagelser:** Vis kontrollen, hvis brugeren beder om revision eller forklaring.
- **Kontrolspørgsmål:** Kan teksten leveres uden proceskommentarer?
