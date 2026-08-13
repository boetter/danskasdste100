# Designgrundlag 0.2

## Formål og afgrænsning

Skillen forenkler udtrykket, ikke indholdet. Den er et selvstændigt dansk, promptbaseret regelsæt til AI-genereret tekst. Den er inspireret af kontrolleret sprog og plain language, men er ikke en oversættelse eller implementering af ASD-STE100. Den er ikke godkendt af ASD, ISO, Dansk Standard, Dansk Sprognævn, SDU, Grundfos eller andre organisationer.

Den nævnte mail “Make it readable” var ikke tilgængelig som vedhæftet fil i arbejdsmiljøet. Designet bruger derfor kun brugerens gengivelse som en brugerobservation: tidligt svar, korte informative afsnit, funktionelle overskrifter og lister, normal tone og færre analogier. Observationen behandles ikke som forskning eller dokumentation for en bestemt læsergruppe.

## Kilder og udledte principper

### ASD-STE100 Issue 9

Kilde: [ASD-STE100, Issue 9 (2025)](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf).

Standarden har et kontrolleret engelsk ordforråd og regler for blandt andet entydigt ordvalg, flerordstermer, sætninger, procedurer, beskrivende tekst og tegnsætning. Herfra er kun overordnede ideer udledt: stabil terminologi, tydelige handlinger, håndterbare informationsenheder og særskilt behandling af procedurer. Danske regler, eksempler og ordvalg er formuleret fra bunden. Skillen kopierer ikke standardens regler, ordlyd eller ordbog og bruger ikke dens faste ordgrænser.

### ISO 24495-1:2023

Kilde: [ISO 24495-1 — Plain language, Part 1](https://www.iso.org/standard/78907.html).

ISO beskriver plain language gennem resultatet for læseren: at finde, forstå og bruge relevant information. Det ligger bag skillens fokus på læser, formål, navigation, forståelse og handling. ISO-siden er brugt på overordnet niveau; standardteksten er ikke gengivet.

### DS/EN IEC/IEEE 82079-1 og DS-håndbog 119.2:2023

Kilde: [Dansk Standards side om DS-håndbog 119.2:2023](https://www.ds.dk/da/haandboeger/ds-haandbog-119-2-2023).

82079-1 vedrører principper og generelle krav til brugsinformation. Det understøtter fokus på målgruppe, sikker brug, opgavestruktur og kvalitetskontrol i instruktioner. Den betalte standardtekst var ikke tilgængelig og er derfor hverken citeret eller brugt til detaljerede normative krav.

### SDU og Grundfos: kontrolleret dansk fagsprog

Kilde: Møller og Christoffersen, [*Kvalitetsanalyse af Grundfos-tekster og et første forslag til et kontrolleret fagsprog* (2006)](https://findresearcher.sdu.dk/ws/portalfiles/portal/73/Rapport_3_Kontrolleret_fagsprog_til_Grundfos_publ.pdf).

Rapportens analyse af danske virksomhedstekster peger blandt andet på terminologisk konsistens, sammensatte ord, fremmedord, passiv, flere informationer i samme sætning og forskellen mellem beskrivende tekst og instruktioner. Disse emner er omsat til kontekstfølsomme AI-regler. Skillen følger ikke rapportens foreløbige leksikon som en forbudsordbog.

### Retskrivningsordbogen

Kilde: [Retskrivningsordbogen, Dansk Sprognævn](https://ro.dsn.dk/).

Retskrivningsordbogen er normgrundlag for stavning og bøjning. Det begrunder kontrollen af sammensatte ord, særskrivning, bøjningsformer og gældende retskrivning. Skillen erstatter ikke opslag i ordbogen ved tvivl.

### Dansk Sprognævn: Klar kommunikation

Kilde: [Klar kommunikation, Dansk Sprognævn](https://dsn.dk/hjaelp-til-dansk/klar-kommunikation/).

Materialesamlingen viser klar kommunikation som en kombination af ordvalg, sætningsbygning, tekststruktur, modtager og situation. Det understøtter, at reglerne ikke må reduceres til korte sætninger eller en simpel positivordbog.

## Væsentlige designvalg

- **Fire arbejdsmåder:** Skriv leverer ny tekst, omskriv bevarer inputtets indhold, korrekturlæsning retter med mindst mulig indgriben, og revision viser regel-ID'er og forbedring.
- **Eksplicit transformationskontrol:** Ved omskrivning sammenholder modellen udkastet med aktører, tal, datoer, betingelser, negationer, modalitet og forbehold. Det mindsker risikoen for, at flydende sprog skjuler betydningsændringer.
- **Format som indhold:** Links, pladsholdere, kode og funktionel nummerering bevares, fordi ændringer kan bryde en arbejdsgang, selv når løbeteksten virker korrekt.
- **Krav før stil:** Faktabevarelse, sikkerhed, modalitet og entydighed er SKAL. Korthed og aktiv form har undtagelser, når de skader præcision eller naturlighed.
- **Ingen fast sætningsgrænse:** Længde bruges som signal sammen med antal pointer, indskud og referencer.
- **Dansk frem for oversættelse:** Reglerne omfatter sammensætninger, bestemthed, kongruens, modalverber, passivformer og engelsk påvirkning.
- **Kontekstfølsomt ordregister:** Poster anbefaler alternativer og angiver, hvornår det ellers frarådede ord er præcist.
- **Formatering med funktion:** Afsnit er standard for argumentation; lister er redskaber til parallelitet og rækkefølge.
- **Tavs kontrol:** Brugeren får slutteksten, ikke modellens proces, medmindre opgaven er revision eller forklaring.

## Versionsantagelser

Version 0.2 antager, at modellen kan udlede målgruppe og formål fra en normal opgavebeskrivelse. Ved manglende, men ikke afgørende, kontekst vælger modellen en rimelig professionel standard. Skillen udfører ikke faktatjek, juridisk kvalitetssikring eller medicinsk validering af sig selv.
