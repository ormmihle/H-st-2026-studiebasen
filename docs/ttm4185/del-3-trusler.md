# Del III: Trusler, sårbarheter og feil

[PDF del 1](pdf/2026_lectures_part_III%20Threats-1.pdf) · [2](pdf/2026_lectures_part_III%20Threats-2.pdf) · [3](pdf/2026_lectures_part_III%20Threats-3.pdf)

**Kort fortalt:** Hva kan gå galt i et IKT-system, og hvorfor? Pålitelighetsfolk beskriver det som en kjede fra feilårsak via feiltilstand til feilytring (fault → error → failure). Sikkerhetsfolk beskriver det som en trussel som utnytter en sårbarhet og gir en hendelse. Emnet bruker begge blikkene og ser på tre typer trusler samlet: tilfeldige, utilsiktede og tilsiktede. De alvorligste hendelsene er ofte kjeder der flere typer virker sammen.

**Hovedkilder:** PYSE-boka kap. 1 (fault–error–failure) og NOU 2015:13 kap. 7 (utilsiktede og tilsiktede IKT-hendelser). **Støttelitteratur:** EkomROS 2021 kap. 1–2, EkomROS 2025, rapporten *Robust elektronisk kommunikasjon* kap. 4, og Meld. St. 28 (2020–2021) *Vår felles digitale grunnmur*, særlig del III kap. 12–14.

## Regelverket: ekomloven

**Lov om elektronisk kommunikasjon** (ekomloven) er det viktigste verktøyet myndighetene har for å stille krav til bransjen. **Nkom** (Nasjonal kommunikasjonsmyndighet) fører tilsyn. Den nye ekomloven (LOV-2024-12-13-76) erstatter loven fra 2003. En slik lov skal være mest mulig **teknologinøytral**, fordi teknologien endrer seg raskere enn lovverket kan følge med.

Paragrafen om sikkerhet og beredskap (§ 2-10 i 2003-loven) sier i hovedsak:

| Krav | Innhold |
|---|---|
| **Forsvarlig sikkerhet** | Tilbydere skal levere nett og tjenester med forsvarlig sikkerhet for brukerne i **fred, krise og krig** |
| **Beredskap** | Tilbydere skal holde nødvendig beredskap og prioritere viktige samfunnsaktører ved behov |
| **Viktige meldinger** | Tilbydere skal formidle viktige meldinger fra myndighetene |
| **Kostnader** | Tilbyderen betaler for å oppfylle grunnkravene. Pålegger staten tiltak *utover* dette for nasjonale behov, kompenserer staten merkostnadene |
| **Markedsadgang** | En tilbyder kan nektes adgang til markedet av hensyn til offentlig sikkerhet |
| **Samarbeid** | Myndighetene kan pålegge samarbeid med andre nasjonale eller internasjonale virksomheter |

Loven gir altså både **forventninger og krav** og **regulering og straff**. Nkoms egen rolle er beskrevet i [gjesteforelesningen fra Nkom](gjesteforelesninger.md#nkom-sikre-og-robuste-ekomnett-3108).

## Hva kan gå galt?

Når du skal finne ut hva som kan gå galt i et system, går du i tre steg:

1. **Finn verdiene:** hvilken informasjon, hvilke tjenester og hvilke fysiske komponenter må beskyttes?
2. **Finn sårbarhetene:** hvordan er systemet sårbart?
3. **Finn truslene:** hvilke trusler kan utnytte sårbarhetene?

Du må vurdere et **bredt spekter** av trusler, både tilfeldige feil og tilsiktede angrep. Det er den samme rekkefølgen som i en risikovurdering ([del V](del-5-risikostyring.md)).

## Uønskede hendelser i ekom {#uonskede-hendelser-i-ekom}

Ekomtilbyderne **plikter å varsle Nkom** om hendelser som vesentlig kan redusere, eller har redusert, tilgjengeligheten til nett og tjenester. Nkom sammenstiller dette i de årlige risikovurderingene **EkomROS**.

### Kategoriene

| Kategori | Forklaring (EkomROS 2020) |
|---|---|
| **Fiberbrudd** | Brudd på fiberkabler på land eller i sjø, for eksempel ved gravearbeid eller slitasje |
| **Maskinvarefeil** | Fysiske feil i kritiske komponenter, som et nettverkskort, eller fysiske skader og feilkoblinger ved planlagt arbeid |
| **Programvarefeil** | Logiske feil i kritisk programvare: feil i brannmurer, feil ved programvareoppdateringer, endringer i databaser og andre former for feilkonfigurasjon |
| **Ekstern kraft** | Svikt i den eksterne strømforsyningen, for eksempel til basestasjoner |
| **Intern kraftfeil** | Feil i egen kraftforsyning, som batteribanker, aggregater eller tavler |
| **Frekvensforstyrrelser** | Forstyrrelser av trådløs kommunikasjon, for eksempel satellittnavigasjon eller maritim VHF |
| **Annet** | Alt som ikke passer i kategoriene over |

### Hvilke er vanligst?

| Kategori | 2020 | 2023 |
|---|---|---|
| Fiberbrudd / transmisjonsbrudd | **50 %** | **48,8 %** |
| Strømbrudd | 16 % | 20,9 % |
| Programvarefeil | 10 % | 17,8 % |
| Frekvensforstyrrelser | 12 % | (regnet med i transmisjonsbrudd) |
| Maskinvarefeil | 8 % | 3,9 % |
| Feil i hjelpeteknisk utstyr | 2 % | 0,8 % |
| Cyberangrep | | 0,8 % |
| Annet | 2 % | 7,0 % |

- **Fiberbrudd og strømbrudd dominerer.** De to er svaret på eksamen 2022, oppgave 14c.
- **Uvær og ekstremvær** er ofte den underliggende årsaken til både fiberbrudd og strømbrudd. **Graving og anleggsarbeid** er en annen vanlig årsak til fiberbrudd.
- **Cyberangrep** er en svært liten andel av de rapporterte hendelsene, på samme måte som i ENISA-tallene fra [del I](del-1-komplekse-systemer.md#hva-tallene-sier-enisa-2019).
- I 2020 og første halvår 2021 var det få store utfall, og bare tre uvær ble definert som ekstremvær. Målinger av de norske mobilnettene viste en tilgjengelighet på over 99,99 % på 60–80 % av 147 målepunkter.

### EkomROS 2024: endret trusselbilde

| Funn | Hva det betyr |
|---|---|
| **Endret trusselbilde** | Den sikkerhetspolitiske situasjonen gjør ekomtilbydere og datasentre mer utsatt. Selskapene er svært ulikt forberedt på kriser i det øvre krisespekteret |
| **Cybertrusler** | Cyberhendelser kan gjøre stor skade, og beredskapen varierer mye mellom selskapene |
| **Sabotasje på land og i sjø** | Risikoen for sabotasje mot kritisk infrastruktur har økt. I 2024 ble det observert sabotasje mot fiber i Norge: et fiberbrudd oppdaget under Jammetesten på Andøya var trolig villet, og det samme gjaldt trolig et fiberbrudd ved Forsvarets flystasjon på Evenes |
| **Offentlig sektor** | Samfunnskritiske tjenester det offentlige har ansvar for, er ikke godt nok sikret mot bortfall av mobil og internett. Et dobbelt fiberbrudd lammet flytrafikken i Nord-Norge |
| **Innsidetrusler** | Økende fare for at innsidere planter skadevare eller deler sensitiv informasjon. Ekomtilbydere og datasentre regnes som sannsynlige mål |
| **GNSS-forstyrrelser i Finnmark** | Mer eller mindre konstante forstyrrelser av GPS, som særlig rammer flytrafikken |

EkomROS 2025 følger opp med anbefalte tiltak, og Nkoms ROS-analyse fra 2025 peker på avhengigheter og konsentrasjon i verdikjedene, cyberangrep, ekstremvær, feil ved planlagt arbeid, innsidetrusler, sabotasje og sjøkabler.

## Pålitelighetsblikket: fault → error → failure

Pålitelighetsfolk ser systemet fra brukerens side: tjenesten leveres over et grensesnitt fra en tilbyder til en bruker. Systemet har **feilet** når tjenesten ikke leveres, eller leveres med redusert innhold, kvalitet eller tidsriktighet. Prosessen fram dit har tre ledd:

```mermaid
flowchart LR
  F["Fault<br/>feilårsak"] -->|aktiveres| E["Error<br/>feiltilstand"]
  E -->|når tjenesten| X["Failure<br/>feilytring"]
  X -.->|blir fault i neste system| F2["Fault i systemet<br/>som bruker tjenesten"]
```

| Begrep | Norsk | Definisjon | Eksempler |
|---|---|---|---|
| **Fault** | feilårsak | Den antatte årsaken til en error; noe vi vil unngå eller tolerere. Kan selv være en failure i et annet system | Programvarefeil (bug), tilfeldig maskinvarefeil, minnebit som har «satt seg fast», bortfall av meldinger under overføring |
| **Error** | feiltilstand | Den delen av systemtilstanden som kan føre til en failure; det synlige uttrykket for en fault | En variabel får feil verdi |
| **Failure** | feilytring | Tjenesten avviker fra spesifikasjonen; overgangen fra riktig til feil tjenesteleveranse | Brukeren får feil svar eller ikke noe svar |

### Hvilende og latente feil

```mermaid
flowchart LR
  A["Fault oppstår"] -->|"fault dormancy"| B["Error oppstår"]
  B -->|"error latency"| C["Failure"]
```

- **Fault dormancy:** tiden fra en fault oppstår til den gir en error. En programvarefeil er usynlig helt til koden der den ligger, faktisk kjøres. For programvare kan denne tiden være svært lang, fra feilen ble gjort under kodingen til den aktiveres.
- **Error latency:** tiden fra en error oppstår til den gir en failure.

??? example "Eksempel: en bug i en løkke"
    En funksjon skal telle hvor mange nuller som finnes i en tabell, og begynner å lete på indeks 1 i stedet for 0:

    ```java
    for (int i = 1; i < arr.length; i++)   // fault: skulle vært i = 0
        if (arr[i] == 0) count++;
    ```

    - **Fault:** `i = 1` i koden.
    - **Error:** når koden kjøres, blir element 0 aldri lest. Tilstanden er feil.
    - **Failure:** svaret blir feil, men *bare* når tabellen ikke er tom og `arr[0]` er 0. I alle andre tilfeller gir funksjonen riktig svar, og feilen forblir skjult.

!!! example "Eksamen 2022, oppgave 4: Hvorfor er TCP feiltolerant?"
    En IP-pakke går tapt underveis (**fault**). Når meldingen settes sammen hos mottakeren, mangler noe av innholdet (**error**). Hvis en ufullstendig melding ble levert til brukeren, eller ikke levert i det hele tatt, ville det vært en **failure**. TCP oppdager tapet og sender pakken på nytt, så feilen rettes før den når brukeren. Det er det som gjør TCP feiltolerant.

### Typer fault

| Type | Kjennetegn | Eksempel |
|---|---|---|
| **Fysiske** | Komponenten er defekt | Harddisken eller strømforsyningen er ødelagt |
| **Transiente** | Opptrer én gang og forsvinner | En bitfeil på grunn av elektromagnetisk støy |
| **Intermitterende** | Kommer og går | En løs kontakt |
| **Designfeil** | Feil i konstruksjonen, typisk programvarefeil | Se Bohrbugs og Heisenbugs under |
| **Interaksjons- og driftsfeil** | Oppstår i samspillet med mennesker eller andre systemer | Feilkonfigurering, feil kommando |
| **Miljøfeil** | Utløst av omgivelsene | Lyn, flom, varme |

Programvarefeil deles i to:

- **Bohrbugs** er **reproduserbare**: samme input gir samme feil hver gang. De er lette å finne under testing.
- **Heisenbugs og Mandelbugs** er **ikke reproduserbare**: de avhenger av timing, tilstand eller samspill og forsvinner gjerne når du prøver å undersøke dem.

### Kjeder av feil

En **failure i ett system er en fault for systemet som bruker tjenesten**. Slik bygger det seg opp kjeder. En failure kan også oppstå etter at flere errors har forplantet seg.

??? example "Fra misforståelse til feil i en oljeplattform"
    En programvareutvikler har en misforståelse om hvordan programmet skal virke (**error** hos utvikleren). Det fører til at han skriver feil kode (**failure**). Den feilaktige koden er en **fault** som ligger i programvaren. Når programvaren brukes, aktiveres feilen og gir en feil verdi i en variabel (**error**). Verdien brukes i senere beregninger, og brukeren får feil resultat (**failure**).

    Brukes programvaren i et dataassistert konstruksjonssystem (CAD) for oljeplattformer, blir det feilaktige resultatet en **fault** i plattformen. Og så videre.

??? example "Fra defekt kabel til melding som ikke kommer fram"
    ```mermaid
    flowchart LR
      A["Defekt kabel<br/>(fault)"] --> B["Bitfeil<br/>(error)"]
      B --> C["Ødelagt datapakke<br/>(failure på linknivå =<br/>fault på nivået over)"]
      C --> D["Ufullstendig melding<br/>(error)"]
      D --> E["Meldingen leveres ikke<br/>(failure for brukeren)"]
    ```

Fordi feil forplanter seg gjennom et **system av systemer**, må tiltakene settes inn «overalt», ikke bare ytterst mot brukeren. Tilfeldige feil henger vanligvis sammen med maskinvare, og siden alle fysiske komponenter kan feile, vil enhver IKT-infrastruktur oppleve tilfeldige feil. Feil oppdages vanligvis av kontrollprogramvare, og systemer kan ofte bygges slik at de tolererer eller retter errors. Mer om dette i [del IV](del-4-mottiltak.md).

## Sikkerhetsblikket: threat → vulnerability → incident

Sikkerhetsfolk snakker om **trusler**, **sårbarheter** og **hendelser**. Forskjellen fra pålitelighetsblikket er at det her finnes en **trusselkilde**, typisk et menneske, ofte med en hensikt. Trusselen «bare skjer» ikke.

```mermaid
flowchart LR
  K["Trusselkilde<br/>(menneske, ofte med hensikt)"] --> T["Trussel"]
  T -->|utnytter| S["Sårbarhet"]
  S --> H["Hendelse<br/>(incident)"]
```

Også her finnes **dormancy** og **latency**: en sårbarhet kan ligge i systemet lenge før noen utnytter den, og det kan gå tid fra den utnyttes til hendelsen merkes.

!!! example "Eksempel"
    Et virus (**trussel**) infiserer en PC som mangler sikkerhetsoppdateringer (**sårbarhet**), og PC-en blir ubrukelig for eieren (**hendelse**).

| Pålitelighetsblikket | Sikkerhetsblikket |
|---|---|
| Fault → error → failure | Threat → vulnerability → incident |
| Ingen bestemt kilde, feilene «skjer» | Trusselkilde, ofte med hensikt |
| Tilfeldige og utilsiktede feil | Angrep |
| Analyse med feiltrær, Markov-modeller | Analyse med angrepstrær, misbrukstilfeller |

## Tre typer trusler

Emnet ser på alle tre samlet. Utgangspunktet er sikkerhetsblikket (en trusselkilde som med eller uten hensikt setter i gang noe), men tilfeldige systemfeil tas også med.

| Type | Kilde | Eksempler |
|---|---|---|
| **Tilfeldige** | Ingen: naturen eller tekniske feil | Systemsvikt, naturhendelser |
| **Utilsiktede** | Mennesker uten vond hensikt | Feilkonfigurering, gravd over fiberkabel |
| **Tilsiktede** | Mennesker med vond hensikt | Skadevare, tjenestenektangrep, sabotasje |

!!! warning "Kjeder av trusler"
    De alvorligste hendelsene skyldes ofte **kjeder** av tilsiktede, utilsiktede og tilfeldige trusler. Ser du bare på én type, overser du kombinasjonene.

??? example "Skadevare som slår ut sikkerhetssystemet på en plattform"
    1. En ansatt surfer på nettet, og PC-en blir infisert med skadevare (**tilsiktet** trussel fra angriperen, **utilsiktet** handling fra den ansatte).
    2. Senere kobles den samme PC-en til systemene som styrer prosessene offshore. Nå er også de infisert.
    3. Skadevaren sprer seg til andre komponenter. Trafikken i nettet øker, og den økte lasten gjør noen komponenter ustabile, blant dem det **sikkerhetsinstrumenterte systemet** (SIS), som skal stenge ned prosesser trygt.
    4. En kritisk situasjon oppstår på en av plattformene, og SIS må stenge ned noen prosesser. Men på grunn av infeksjonen er SIS utilgjengelig, og nødavstengningen virker ikke.

    Eksemplet er laget for oljebransjen, men gjelder like mye for annen kritisk infrastruktur med samme typer styringssystemer. Noe lignende skjedde i 2015: arbeidere på en flyttbar borerigg i Mexicogolfen fikk ved et uhell skadevare inn i riggens datasystem. Skadevaren slo ut signalene til thrusterne som holdt riggen i posisjon, riggen drev av brønnen, og brønnen måtte stenges midlertidig.

### Tilfeldige trusler

**Systemsvikt:** komponenter bryter sammen, ofte på grunn av overbelastning.

- kortslutning i elektronikk, eller elektronikk som tar fyr
- harddisker som slutter å virke
- logiske feil i programkode
- produksjonsfeil i maskinvare

Systemsvikt kan **åpne for andre typer trusler**. Når sikkerhetsmekanismene mangler eller ikke følges opp, kan hendelsene spre seg raskt til avhengige og nærliggende systemer.

!!! example "Ålesund 2014"
    Et strømutfall i en ekomsentral i Ålesund førte til store tjenesteavbrudd. Det ble verre av to grunner: alarmhåndteringen var mangelfull, og adgangen til sentralen var elektrisk styrt, så den var vanskelig å komme inn i når strømmen var borte.

**Naturhendelser:** storm, flom, skred, brann og solstorm. Se også ekstremværet Hans i [del I](del-1-komplekse-systemer.md#ekstremvaeret-hans-2023).

### Utilsiktede trusler

**Menneskelig svikt:** mennesker gjør feil, selv med de beste intensjoner.

- et dokument sendes til feil mottaker
- filer slettes ved et uhell
- feil data tastes inn i et system
- tjenester og systemer feilkonfigureres
- systemoppgraderinger feiler
- noen mister en minnepinne, søler kaffe på serveren eller graver over en fiberkabel

«**Mennesket er det svakeste leddet**», heter det. Men menneskelige feil er ofte en **konsekvens av organisatorisk svikt**. NOU 2015:13 peker på dårlig brukervennlighet i sikkerhetstiltak, manglende kunnskap og kompliserte rutiner som folk ikke forstår begrunnelsen for. Rutinene kan også være vanskelige å følge i praksis: ansatte får beskjed om å være forsiktige med lenker og vedlegg i e-post, samtidig som det å åpne vedlegg er en naturlig og nødvendig del av jobben.

!!! example "Telenor 2011: en reparasjon som tok ned nettet"
    Folk har lett for å fokusere på truslene de er mest redde for. Men små, utilsiktede feil kan få store og uforutsigbare konsekvenser i et komplekst system. Telenors rapport til tilsynet viste at selskapets **eget forsøk på å rette** et problem i mobildatanettet slo ut nesten hele mobilnettet, både tale og SMS, i rundt 12 timer. Se [del II](del-2-taksonomi.md#nierne-og-nedetid) for hele historien.

### Tilsiktede trusler (angrep)

Tilsiktede trusler er forårsaket av **mennesker med vond hensikt**. Eksempler: skadevare, mann-i-midten, avlytting, rootkits, injeksjonsangrep, buffer overflow, passordangrep, tjenestenekt (DoS og DDoS), sosial manipulering (phishing), tyveri, spionasje, utpressing, sabotasje, hærverk og terror.

Angrep kan deles på to måter (fra [gjesteforelesningen til Telenor Cyberdefence](gjesteforelesninger.md#telenor-cyberdefence-trusler-og-trender-innen-it-sikkerhet-0809)):

| | **Teknisk** | **Sosial manipulering** |
|---|---|---|
| **Målrettet** | Utnytter feilkonfigurasjoner, svak autentisering eller sjeldne nulldagssårbarheter hos et bestemt mål | Spear phishing: skreddersydd e-post til bestemte personer |
| **Opportunistisk** | Automatiske skannere leter etter hvem som helst med kjente sårbarheter | Masseutsendt phishing |

#### Mann-i-midten

I et **mann-i-midten-angrep** (MitM) fanger angriperen opp og videresender meldingene mellom to parter som tror de snakker direkte med hverandre. Angriperen kontrollerer hele samtalen og kan lese, sette inn og endre trafikken i sanntid. Det kalles også *session hijacking*.

```mermaid
flowchart LR
  A["Klient"] <-->|"«Hei!»"| M["Angriper<br/>(mann i midten)"]
  M <-->|"«Hallo!»"| B["Tjener"]
```

**Slik gjøres det:**

- **Skadevare i nettleseren** som sender brukeren til en falsk side som ligner den ekte. Angriperen kobler seg til den ekte siden og fungerer som en mellomtjener (proxy).
- **Ondsinnet trådløst tilgangspunkt** («evil twin») på en kafé eller et hotell, eller svakt sikrede rutere med standardpassord.
- **Forfalskning i nettprotokollene:** ARP-spoofing, DNS-spoofing, DHCP-spoofing og ICMP-omdirigering.

**Mottiltak:** de fleste kryptografiske protokoller autentiserer endepunktene. TLS kan kreve at én eller begge parter beviser identiteten sin med sertifikater fra en sertifikatutsteder begge stoler på. Det hjelper bare hvis brukeren tar **advarsler om mistenkelige sertifikater** på alvor. Nettbanker og nettbutikker er typiske mål, fordi angriperen er ute etter innloggingsinformasjon. Se også eksamen 2022, oppgave 3, i [del II](del-2-taksonomi.md#mann-i-midten-angrep).

#### Buffer overflow

En **buffer** er et sammenhengende minneområde av fast størrelse. En **buffer overflow** oppstår når programmet skriver mer data inn i bufferen enn den har plass til, slik at minnet ved siden av blir overskrevet.

```c
char buff[10];      // plass 0–9
buff[10] = 'A';     // skriver utenfor bufferen
```

Som regel krasjer programmet. Men en angriper kan lage dataene slik at de overskriver noe som styrer hvor programmet fortsetter (for eksempel returadressen på stakken), og dermed få programmet til å **kjøre angriperens egen kode**. Da kan angriperen ta kontroll over maskinen.

Språk som C, C++, Fortran og assembly er utsatt, fordi de ikke sjekker grensene automatisk. Kode i for eksempel Perl og JavaScript er i liten grad utsatt. Klassikeren om hvordan angrepet bygges opp, er «Smashing The Stack For Fun And Profit» (Aleph One, 1998).

#### SQL-injeksjon

I et **SQL-injeksjonsangrep** får angriperen en webapplikasjon til å kjøre en SQL-kommando mot databasen bak. Det er mulig når applikasjonen setter brukerens input rett inn i en spørring **uten validering eller koding**.

```sql
-- Normal innlogging: input settes inn mellom fnuttene
select * from users where user_id='ola' and password='hemmelig'

-- Angriperen skriver  ' OR 1=1; /*  som brukernavn og  */--  som passord:
select * from users where user_id='' OR 1=1; /*' and password='*/--'
```

`OR 1=1` er alltid sant, og `/* … */` og `--` gjør resten av spørringen til kommentarer, så passordsjekken forsvinner. Spørringen returnerer alle brukere, og angriperen kommer inn. Med SQL-injeksjon kan en angriper lese, endre og slette data, ofte sensitive opplysninger som kortnumre. Mottiltaket er å aldri lime input rett inn i spørringer, men bruke parametriserte spørringer og validere input. Injeksjon stod i mange år øverst på OWASP Top 10.

#### Tjenestenekt (DoS og DDoS)

Et **tjenestenektangrep** (Denial of Service, DoS) overbelaster en tjeneste med forespørsler, slik at vanlige brukere ikke slipper til. I et **distribuert** angrep (DDoS) kommer trafikken fra mange maskiner samtidig, gjerne et nett av kaprede maskiner (botnett). Angrepet rammer **tilgjengeligheten**. DDoS er et vanlig virkemiddel for hacktivister: prorussiske grupper har tatt på seg flere DDoS-angrep mot Norge.

#### Sosial manipulering

**Sosial manipulering** (social engineering) utnytter mennesker i stedet for teknologi. Angriperen fremstår som troverdig, for eksempel som en ny ansatt, en reparatør eller en forsker, og stiller spørsmål som til sammen gir nok informasjon til å bryte seg inn. Får angriperen ikke nok fra én person, bruker han det han har fått vite, til å virke mer troverdig overfor neste. **Phishing** er det vanligste eksemplet.

!!! example "Minnepinner på parkeringsplassen"
    I TV-serien *Mr. Robot* legger en av hackerne igjen minnepinner på parkeringsplassen utenfor et fengsel, i håp om at noen plukker opp en og setter den i en datamaskin på innsiden. Det er en vanlig taktikk både i penetrasjonstesting og i ekte angrep.

#### GNSS-forstyrrelser

Satellittnavigasjon (GNSS, som GPS) kan forstyrres med vilje på tre måter (fra [Nkoms gjesteforelesning](gjesteforelesninger.md#nkom-sikre-og-robuste-ekomnett-3108)):

| Angrep | Type | Hva skjer |
|---|---|---|
| **Jamming** | Tjenestenekt | Støy overdøver signalet, så mottakeren ikke finner posisjonen |
| **Spoofing** | Bedrag | Falske signaler får mottakeren til å beregne feil posisjon |
| **Meaconing** | Bedrag | Ekte signaler tas opp og sendes ut igjen med forsinkelse |

### Truslene i NOU 2015:13

NOU-en deler truslene mot ekomnettet langs to akser:

| | **Logiske feil** | **Fysiske feil** |
|---|---|---|
| **Tilsiktede** | Elektroniske angrep på nettelementer, drifts- og støttesystemer | Fysiske angrep på infrastruktur |
| **Utilsiktede** | Tekniske feil, menneskelig svikt, overbelastning, strømbrudd | Tekniske feil, naturhendelser (ras, storm, is, flom), gravearbeid |

### Verktøy trusselaktørene bruker

Trusselaktører utnytter gjerne verktøy som opprinnelig ble laget for å beskytte personvernet: **anonymiseringstjenester** (Tor), **kryptering** og **virtuell valuta** (bitcoin). Teknikkene skjuler hvem som kommuniserer og hva som blir sagt, og gjør det vanskelig å spore pengestrømmer. Europol har uttrykt bekymring for utviklingen.

Hvem trusselaktørene er (innsidere, «thrill seekers», hacktivister, cyberkriminelle og statlige aktører), og hvordan sårbarheter kjøpes og selges, står i [gjesteforelesningen til Telenor Cyberdefence](gjesteforelesninger.md#telenor-cyberdefence-trusler-og-trender-innen-it-sikkerhet-0809).

## Sårbarheter

En **sårbarhet** er en **svakhet i et system som lar en trussel føre til en hendelse**. Sårbarhetene er grunnen til at truslene kan slå til.

| Kjente sårbarheter | Ukjente sårbarheter |
|---|---|
| Vi vet om dem, men **aksepterer** dem fordi tiltaket koster mer enn skaden det hindrer, eller mer enn verdien som står på spill | Ikke håndtert fordi vi **ikke vet om dem**, har **feilvurdert alvoret**, eller fordi de som vet om dem, ikke har nådd fram til de rette personene |

Ifølge Cisco er den enkleste sårbarheten å utnytte, internasjonalt sett, **utdatert programvare som ikke er sikkerhetsoppdatert**. Mange sårbarheter er dessuten ikke tekniske, men knyttet til mennesker og organisasjoner (jf. MTO i [del I](del-1-komplekse-systemer.md#mto-perspektivet)).

### Typiske sårbarheter

| Tekniske systemer | Menneskelige prestasjoner | Organisatoriske forhold |
|---|---|---|
| Ingen brannmur | Lav sikkerhetsbevissthet | Ingen sikkerhetsopplæring |
| Standardpassord i bruk | Svake passord | Svak sikkerhetskultur |
| Dårlig nettdesign | | Mangelfull passordpolicy |
| Usikre protokoller slått på | | Ingen rutiner for sikkerhetsoppdateringer |
| Usikker kommunikasjon, ukryptert konfidensiell informasjon | | Ingen sikkerhetskrav i SLA-en |
| Manglende fysisk sikring | | |

Sårbarhetene kan også ordnes etter **lag**:

| Lag | Eksempler |
|---|---|
| Brukere | Lav sikkerhetsbevissthet, svakt passord, tofaktorautentisering slått av |
| Applikasjoner | Sårbar for buffer overflow, bruker et sårbart kryptobibliotek |
| Operativsystem | Ikke oppdatert |
| Maskinvare | Fastvaren (firmware) er ikke oppdatert |

Og i **nettet**: ingen kontroll over hvor dataene rutes, ingen kryptering, aksessnettet er et *single point of failure*, usikret trådløst nett, ingen eller svak brukerautentisering.

!!! note "Vær konkret"
    Listene over er generelle. Analyserer du et bestemt system, for eksempel i øvingen, må sårbarhetene være spesifikke for det systemet.

### Kjente lister over programvaresårbarheter

- **OWASP Top 10:** de ti mest kritiske sikkerhetsrisikoene for webapplikasjoner. Egentlig et dokument for å øke bevisstheten, men brukt som de facto bransjestandard siden 2003. Eksempler: **injeksjon** (SQL, NoSQL, OS-kommandoer: upålitelige data sendes til en tolk som del av en kommando) og **feil i autentisering** (passord, nøkler eller sesjonsnøkler kan kompromitteres, slik at angriperen kan utgi seg for å være andre brukere).
- **MITRE CWE Top 25:** de farligste programvaresvakhetene.
- **NIST National Vulnerability Database (NVD).**
- **CVE** (Common Vulnerabilities and Exposures) gir hver kjente sårbarhet et nummer, for eksempel CVE-2017-0144 (EternalBlue), og **CVSS** gir den en teknisk alvorlighetsgrad fra 0 til 10. Teknisk alvorlighet er ikke det samme som risiko, som også avhenger av verdien til systemet og sannsynligheten for utnyttelse. Mer i [gjesteforelesningen til Telenor Cyberdefence](gjesteforelesninger.md#telenor-cyberdefence-trusler-og-trender-innen-it-sikkerhet-0809).

### Mennesket som svakeste ledd

Sikkerhetsmiljøet kaller ofte mennesket «det svakeste leddet». Grunnene:

- folk har for lite sikkerhetskunnskap og forstår ikke konsekvensene av å bryte rutinene
- de ansatte får ikke opplæring: bare **40 %** av norske virksomheter gir nyansatte sikkerhetsopplæring
- dårlig sikkerhetskultur: retningslinjene finnes, men følges ikke
- konflikt mellom å bli ferdig i tide og å følge sikkerhetsrutinene
- dårlig brukervennlighet i sikkerhetsmekanismene (jf. PGP-eksemplet i [del II](del-2-taksonomi.md#hvorfor-sikkerhet-er-vanskelig))
- mennesker gjør feil

### Sårbarheter i norsk ekom

Telenors kjernenett er ryggraden i den nasjonale infrastrukturen, fordi så mye trafikk må gjennom det. NOU 2015:13 og *Robust elektronisk kommunikasjon* peker på:

| Sårbarhet | Forklaring |
|---|---|
| **Mange aktører** | Tjenester kjøpes, selges og settes ut i mange ledd, så det er vanskelig å vite om noe faktisk er redundant |
| **Mer sentralisering** | Mindre lokal autonomi |
| **Ikke dimensjonert for topper** | Aksessnettene og mobilnettene er bygget for normal trafikk; under en krise kan viktige tjenester bli utilgjengelige |
| **For lite redundans** | Særlig i aksessnettene |
| **Felles traséer** | Kabler fra ulike operatører ligger ofte i samme grøft, og antenner sitter i samme mast |
| **Geografi** | Nettet er mindre robust utenfor de store byene |
| **Strøm** | Alt trenger strøm. Kjernenoder har som regel reservestrøm, aksessnettet mye mindre. Nye tjenester er ofte mer sårbare for lokale strømbrudd |

### Hvorfor er så mange IKT-systemer sårbare?

| Årsak | Forklaring |
|---|---|
| **Internetts historie** | Internett var opprinnelig et amerikansk forsvarsprosjekt, bygget for å være robust mot tilfeldige feil, men uten innebygd sikkerhet: alle ble antatt å være til å stole på. Nettet skulle bare transportere pakker, med minimal intelligens i selve nettet |
| **Kompleksitet** | Sammenkoblet teknologi pluss lange verdikjeder med ulik teknologi og mange aktører gir høy kompleksitet og stor sårbarhet (NSM) |
| **Åpne nett** | Hvem som helst kan sende pakker til hvem som helst |
| **Drevet av mennesker** | Mennesker gjør feil |
| **Motstridende krav** | Sikkerhet mot brukervennlighet, kostnad og ytelse |
| **Begrensede ressurser** | Penger, tid og kompetanse |
| **Ny teknologi hele tiden** | Nye systemer gir nye sårbarheter før de gamle er tettet |
| **Lange leverandørkjeder** | Tjenesteutsetting i mange ledd |
| **Villig til å ta risikoen** | Virksomheter aksepterer bevisst noen sårbarheter |

Tim Berners-Lee, som laget verdensveven, beskrev friheten på internett slik: så lenge du følger reglene for å sende pakker, kan du sende hva som helst til hvor som helst. Den åpenheten er en styrke, men mangelen på sikkerhet fra starten har formet hvordan nettet ser ut i dag, både teknisk og i hvordan mange tenker om «det åpne internett».

### Trender som øker sårbarheten

**Fra fysiske til logiske nett.** Med **programvaredefinerte nett** (SDN) skilles styringen av nettet fra selve videresendingen av pakker, slik at nettet kan programmeres direkte. Sammen med **virtualisering** betyr det at funksjoner som før lå i spesialisert maskinvare fra én leverandør, nå er konfigurerbar programvare frikoblet fra den fysiske infrastrukturen. IP-nettet er i ferd med å bli en felles produksjonsplattform for nesten alle ekomtjenester.

| Fordeler | Ulemper |
|---|---|
| Mer effektivt og fleksibelt | Høy kompleksitet i programvare, integrasjon og konfigurasjon |
| Lavere kostnader | Avhengighet av underleverandører |
| | Nye sårbarheter: programvare- og konfigurasjonsfeil, og IKT-angrep |
| | Sentralisering gir større skadepotensial |

**Tjenesteutsetting og lange verdikjeder.** Tjenesteleverandører kjøper tjenester av andre leverandører, som igjen kjøper av andre. Det gjør tjenestene mer sårbare:

- **Ansvaret flyttes** fra kunden til leverandøren. Det er ikke nødvendigvis dårlig, for store leverandører har ofte mer kompetanse og større sikkerhetsbudsjett.
- **Nedetid kunden ikke styrer:** skytjenester kan ha planlagt og uplanlagt nedetid.
- **Kompetansen forsvinner:** over tid mister kunden kunnskap om egne systemer og følelsen av eierskap.
- **Vanskelig å oppdage hendelser:** det er ikke engang sikkert at leverandøren sier fra om et sikkerhetsbrudd.

!!! example "Eksamen 2022, oppgave 7a: Trusler ved å lagre sensordata i en ekstern skytjeneste"
    Eksempler fra løsningsforslaget: dataene lagres i en annen del av verden med annet lovverk, eller der ekstremvær er vanlig. Utstyrsleverandøren vet ikke hvem hos skyleverandøren som har tilgang til dataene. Leverandøren sier kanskje ikke fra om et sikkerhetsbrudd. Skyleverandøren kan selv bruke underleverandører.

## Eksempel: trusler og sårbarheter i AMS

Øving 1 og 2 handler om smarte strømmålere (AMS). [Aidons gjesteforelesning](gjesteforelesninger.md#aidon-sikkerhet-i-ams-0609) gir et godt eksempel på hvordan begrepene brukes:

| | AMS |
|---|---|
| **Verdier** | Forbruksdata, styringen av målerne, kryptonøklene, innsamlingssystemet (HES), strømforsyningen til kundene |
| **Tilsiktede trusler** | **Masseutkobling:** målerne har en fjernstyrt bryter, så den som tar kontroll over sentralsystemet, kan i teorien koble ut store deler av kundene. **Manipulering** av forbruksdata for å få billigere strøm eller påvirke markedet. **Datatyveri** for utpressing. **Spionasje og sabotasje:** fiendtlige stater kartlegger kritiske knutepunkter |
| **Angrepspunkter** | Kundens nett (HAN), radionettet mellom målerne (NAN), mobilnettet (WAN) og nettselskapets eget nett (LAN). Konsekvensene blir større jo høyere opp i kjeden angriperen kommer |
| **Sårbarheter som må tettes** | Fysisk tilgang til måleren, ukryptert lokal datastrøm (HAN), delte nøkler, åpne tilganger fra internett, kontornett koblet til driftsnettet |

## Modellering og analyse

Ulike fagfelt har ulike metoder for å finne ut hva som kan gå galt:

| | Sikkerhetsanalyse | Pålitelighetsanalyse |
|---|---|---|
| **Ser etter** | Trusler mot sikkerheten («angrep») og konsekvensene | Trusler mot påliteligheten («feil») og konsekvensene |
| **Strukturelle modeller** | Angrepstrær, misbrukstilfeller (misuse cases) | Pålitelighetsblokkdiagram, feiltrær, cut sets og path sets |
| **Dynamiske modeller** | | Markov-modeller, Petri-nett |

Lignende metoder brukes også i safety- og ytelsesanalyse.

??? example "Angrepstre: hvordan åpne en safe? (Schneier)"
    Roten er angriperens mål. Hver gren er en måte å nå det på. Grenene er «eller» med mindre noe annet er sagt.

    ```mermaid
    flowchart TB
      R["Åpne safen"] --> A["Dirke opp låsen"]
      R --> B["Finne koden"]
      R --> C["Skjære opp safen"]
      R --> D["Utnytte feil montering"]
      B --> B1["Finne koden<br/>skrevet ned"]
      B --> B2["Få koden<br/>fra eieren"]
      B2 --> B3["True"]
      B2 --> B4["Bestikke"]
      B2 --> B5["Avlytte"]
    ```

    Hver løvnode kan få en kostnad, en sannsynlighet eller en vurdering av om den er mulig. Da ser man hvilke angrep som er billigst, og hvor tiltakene gir mest effekt.

??? example "Feiltre: når feiler en webtjener?"
    Feiltreet starter med den uønskede hendelsen øverst og bryter den ned i årsaker med logiske porter. Webtjenersystemet i foilene feiler hvis nettverksdelen, bussen **eller** lagringsdelen feiler. Nettverksdelen feiler bare hvis begge nettverkstjenerne feiler (**og**).

    ```mermaid
    flowchart TB
      T["Webtjener-systemet feiler"] --> OR(("ELLER"))
      OR --> N["Nettverksdelen feiler"]
      OR --> B["Bussen feiler"]
      OR --> S["Lagringsdelen feiler"]
      N --> AND(("OG"))
      AND --> N1["Nettverkstjener 1 feiler"]
      AND --> N2["Nettverkstjener 2 feiler"]
    ```

    Et **minimalt cut set** er en minste kombinasjon av hendelser som sammen gir toppfeilen. «Nettverkstjener 1 og nettverkstjener 2» er ett cut set. Et cut set med bare én hendelse er et *single point of failure*.

## Repetisjonsspørsmål

1. Hva krever ekomloven av tilbyderne når det gjelder sikkerhet og beredskap?

    ??? success "Fasit"
        Forsvarlig sikkerhet for brukerne i fred, krise og krig, nødvendig beredskap, prioritering av viktige samfunnsaktører og formidling av viktige meldinger fra myndighetene. Tilbyderen betaler selv for dette; tiltak ut over det for nasjonale behov kompenseres av staten.

2. Hvilke to typer uønskede hendelser er vanligst i norske ekomnett, og hva er ofte den underliggende årsaken?

    ??? success "Fasit"
        Fiberbrudd og strømbrudd. Uvær og ekstremvær ligger ofte bak begge, og graving og anleggsarbeid er en vanlig årsak til fiberbrudd.

3. Definer fault, error og failure.

    ??? success "Fasit"
        Fault (feilårsak): den antatte årsaken til en error, for eksempel en bug eller en defekt komponent. Error (feiltilstand): den delen av systemtilstanden som kan føre til en failure. Failure (feilytring): tjenesten avviker fra spesifikasjonen.

4. Hva er fault dormancy og error latency, og hvorfor kan fault dormancy bli lang for programvare?

    ??? success "Fasit"
        Fault dormancy er tiden fra en fault oppstår til den gir en error. Error latency er tiden fra error til failure. En programvarefeil er usynlig til koden der den ligger, faktisk kjøres, og det kan ta lang tid.

5. Forklar med fault–error–failure hvorfor TCP er feiltolerant.

    ??? success "Fasit"
        En tapt pakke er en fault. At meldingen mangler innhold når den settes sammen, er en error. TCP oppdager tapet og sender pakken på nytt, så det oppstår aldri en failure som brukeren ser.

6. Hva er forskjellen på en Bohrbug og en Heisenbug?

    ??? success "Fasit"
        En Bohrbug er reproduserbar: samme input gir samme feil. En Heisenbug (eller Mandelbug) er ikke reproduserbar, fordi den avhenger av timing eller tilstand.

7. Hvordan kan en failure i ett system bli en fault i et annet?

    ??? success "Fasit"
        Når et system leverer feil tjeneste til et annet system, er den feilaktige tjenesten en feilårsak for systemet som bruker den. Slik oppstår kjeder av feil gjennom et system av systemer.

8. Hva er forskjellen på pålitelighetsblikket og sikkerhetsblikket på hva som går galt?

    ??? success "Fasit"
        Pålitelighetsblikket beskriver fault → error → failure, uten noen bestemt kilde. Sikkerhetsblikket beskriver threat → vulnerability → incident, der det finnes en trusselkilde, typisk et menneske, ofte med en hensikt.

9. Hva er de tre typene trusler emnet bruker? Gi et eksempel på hver.

    ??? success "Fasit"
        Tilfeldige (en harddisk som dør, storm), utilsiktede (feilkonfigurering, en fiberkabel som graves over) og tilsiktede (skadevare, DDoS, sabotasje).

10. Hvorfor er menneskelige feil ofte et tegn på organisatorisk svikt?

    ??? success "Fasit"
        Fordi feilene ofte skyldes dårlig brukervennlighet i sikkerhetstiltakene, manglende opplæring, kompliserte rutiner og dårlig sikkerhetskultur. Det er forhold organisasjonen har ansvaret for.

11. Forklar hvordan et mann-i-midten-angrep virker, og hva som beskytter mot det.

    ??? success "Fasit"
        Angriperen står mellom to parter, videresender meldingene og kan lese og endre dem, mens partene tror de snakker direkte. Beskyttelsen er autentisering av endepunktene med kryptografi, for eksempel TLS med sertifikater, og at brukerne tar sertifikatadvarsler på alvor.

12. Hvorfor virker SQL-injeksjonen `' OR 1=1; /*` i et innloggingsskjema, og hva er mottiltaket?

    ??? success "Fasit"
        Input settes rett inn i spørringen. `OR 1=1` er alltid sant, og kommentartegnene fjerner passordsjekken, så spørringen returnerer alle brukere. Mottiltaket er parametriserte spørringer og validering av input.

13. Hva er en buffer overflow, og hvorfor kan den gi en angriper kontroll over maskinen?

    ??? success "Fasit"
        Programmet skriver mer data i en buffer enn den har plass til og overskriver minnet ved siden av. Angriperen kan overskrive det som bestemmer hvor programmet fortsetter, og få det til å kjøre angriperens egen kode.

14. Hva er forskjellen på jamming, spoofing og meaconing av GNSS?

    ??? success "Fasit"
        Jamming er tjenestenekt: støy overdøver signalet. Spoofing er bedrag med falske signaler. Meaconing er bedrag ved at ekte signaler tas opp og sendes ut igjen med forsinkelse.

15. Hva er forskjellen på kjente og ukjente sårbarheter, og hvorfor aksepteres noen kjente?

    ??? success "Fasit"
        Kjente sårbarheter vet vi om. Noen aksepteres fordi tiltaket koster mer enn skaden det hindrer, eller mer enn verdien som står på spill. Ukjente sårbarheter er ikke håndtert fordi vi ikke vet om dem, har feilvurdert dem eller ikke har fått kommunisert dem.

16. Nevn fire sårbarheter i den norske ekominfrastrukturen.

    ??? success "Fasit"
        For eksempel: mange aktører gjør det vanskelig å vite om noe er redundant; mer sentralisering; ikke dimensjonert for trafikktopper under kriser; lite redundans i aksessnettet; kabler fra ulike operatører i samme grøft; aksessnettet har lite reservestrøm.

17. Hvorfor er så mange IKT-systemer sårbare? Nevn minst fire grunner.

    ??? success "Fasit"
        Internett ble bygget uten sikkerhet, høy kompleksitet, åpne nett, drevet av mennesker, motstridende krav, begrensede ressurser, ny teknologi hele tiden, lange leverandørkjeder, og at virksomheter aksepterer risiko.

18. Hvilke nye sårbarheter gir programvaredefinerte og virtualiserte nett?

    ??? success "Fasit"
        Høy kompleksitet i programvare, integrasjon og konfigurasjon, avhengighet av underleverandører, nye programvare- og konfigurasjonsfeil og IKT-angrep, og sentralisering som gir større skadepotensial.

19. Nevn tre risikoer ved å sette ut en IKT-tjeneste til en skyleverandør.

    ??? success "Fasit"
        For eksempel: dataene kan lagres under et annet lovverk; kunden vet ikke hvem som har tilgang; kunden får kanskje ikke vite om et sikkerhetsbrudd; nedetid kunden ikke kan styre; tap av egen kompetanse over tid.

20. Hva er forskjellen på et angrepstre og et feiltre?

    ??? success "Fasit"
        Begge bryter en uønsket topphendelse ned i årsaker. Et angrepstre brukes i sikkerhetsanalyse og har angriperens mål på toppen og måter å nå det på som greiner. Et feiltre brukes i pålitelighetsanalyse og har en systemfeil på toppen, brutt ned med OG- og ELLER-porter i komponentfeil.
