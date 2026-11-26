# Del II: Taksonomi for sikkerhet og robusthet

[PDF](pdf/2026_lectures_part_II%20Taxonomy-1.pdf)

**Kort fortalt:** Når noe virker, er det ikke nok. Vi vil også at det skal være sikkert, ivareta personvernet, være til å stole på, ikke skade noen og være raskt nok. Ulike fagmiljøer bruker ulike ord for dette, og ofte de samme ordene om ulike ting. Del II gir et felles språk: fem egenskaper, attributtene under hver av dem, og hvordan de blir til krav.

## Ikke-funksjonelle krav

Utover funksjonaliteten (hva systemet *gjør*) har et system en lang rekke **ikke-funksjonelle krav**: sikkerhet, personvern, pålitelighet, vedlikeholdbarhet, brukervennlighet, safety, ytelse, overlevelsesevne (survivability), motstandsdyktighet (resilience) og mer. De behandles gjerne ulikt av folk fra ulike fagfelt.

Emnet samler dem i fem egenskaper. **Security** og **privacy** gjør systemet *sikkert*; **dependability**, **safety** og **performance** gjør det *robust*.

| Egenskap | Kort definisjon | Formell definisjon |
|---|---|---|
| **Security** (sikkerhet) | Evne til å beskytte mot uønskede hendelser | Fravær av uautorisert tilgang til, eller håndtering av, systemets tilstand (Avizienis mfl.) |
| **Privacy** (personvern) | Evne til å beskytte mot uønsket tilgang til personopplysninger | Sikkerhet for at konfidensialiteten til, og tilgangen til, opplysninger om en enhet er beskyttet (NIST) |
| **Dependability** (pålitelighet) | Systemet kan med rette stoles på | Evnen til å levere en tjeneste som med rette kan stoles på (IFIP WG 10.4) |
| **Safety** (sikkerhet for liv og miljø) | Tjeneste uten katastrofale feil | Fravær av katastrofale konsekvenser for brukere og omgivelser (IFIP WG 10.4) |
| **Performance** (ytelse) | Systemet har ressursene som trengs | Evnen et nett har til å levere funksjonene for kommunikasjon mellom brukere (ITU E.800) |

Alt dette gjelder i emnet i sammenheng med IKT-systemer og -tjenester.

```mermaid
flowchart TB
  S["Sikkert og robust<br/>IKT-system"]
  S --> SEC["Security"] & PRI["Privacy"] & DEP["Dependability"] & SAF["Safety"] & PER["Performance"]
  SEC --> SEC1["Confidentiality<br/>Integrity<br/>Availability<br/>Authenticity<br/>Non-repudiation<br/>Accountability"]
  DEP --> DEP1["Availability<br/>Reliability<br/>Maintainability"]
  PER --> PER1["Capacity<br/>Throughput<br/>Delay"]
```

## Security

### Mange ord, nesten samme betydning

«Informasjonssikkerhet», «cybersikkerhet», «IKT-sikkerhet», «datasikkerhet», «nettverkssikkerhet» og «IT-sikkerhet» brukes ofte om hverandre, men de betyr ikke det samme:

| Begrep | Beskytter |
|---|---|
| **Datasikkerhet** | Rådata: bits og bytes uten sammenheng |
| **Informasjonssikkerhet** | Informasjon, uansett om den er lagret elektronisk eller ikke |
| **IKT-sikkerhet** | Informasjonen *og* programvaren, maskinvaren og nettet som lagrer, behandler og overfører den. Overlapper bare delvis med informasjonssikkerhet: den er verken en del av eller større enn den |
| **Cybersikkerhet** | Systemer, nett, enheter og programmer mot digitale angrep. Brukes ofte om alt som er sårbart gjennom IKT, og er derfor et videre begrep enn IKT-sikkerhet |

ISO/IEC 27032 gjør forskjellen tydelig. Informasjonssikkerhet er å bevare konfidensialitet, integritet og tilgjengelighet for informasjon. Cybersikkerhet er det samme, men *i cyberspace*.

!!! note "I dette emnet"
    *Security* betyr rett og slett **beskyttelse av IKT-infrastrukturen** (informasjonsinfrastrukturen, tjenestene og den fysiske infrastrukturen) **mot uønskede hendelser**.

### De seks sikkerhetsattributtene {#sikkerhetsattributter}

| Attributt | Definisjon (Stallings) | Et brudd er … | Gjelder mest |
|---|---|---|---|
| **Confidentiality** (konfidensialitet) | Bevare autoriserte begrensninger på tilgang til og utlevering av informasjon | Uautorisert utlevering av informasjon | Informasjon (personvern og forretningshemmeligheter) |
| **Integrity** (integritet) | Beskytte informasjon mot uautorisert endring eller sletting; informasjonen er korrekt, fullstendig og uforfalsket | Uautorisert endring eller sletting | Informasjon og tjenester |
| **Availability** (tilgjengelighet) | Beskytte informasjon og systemer mot uautorisert avbrudd; tilgang i tide og pålitelig | Avbrudd i tilgangen til eller bruken av informasjon eller systemer | Informasjon, tjenester og systemer |
| **Authenticity** (autentisitet) | Å være ekte og kunne verifiseres og stoles på; tillit til at en melding eller avsenderen er gyldig | Noen gir seg ut for å være en annen | |
| **Non-repudiation** (ikke-benekting) | Hindrer at avsender eller mottaker kan nekte for at en melding ble sendt. I videre forstand: en digital handling kan ikke benektes i ettertid | Noen kan nekte for noe de har gjort | |
| **Accountability** (sporbarhet) | Handlinger fra en enhet kan spores entydig tilbake til den | Ingen kan finne ut hvem som gjorde det | |

De tre første kalles **CIA**. Integritet omfatter også ikke-benekting og autentisitet.

!!! warning "Konfidensialitet kan ikke repareres"
    Et brudd på konfidensialitet kan nesten aldri gjøres om i den digitale verden. Er informasjonen først kopiert og spredd, får du den ikke tilbake.

**Hvorfor sporbarhet?** Helt sikre systemer finnes ikke, så vi må kunne spore et sikkerhetsbrudd tilbake til den ansvarlige. Systemet må føre logg over aktivitetene sine, slik at man kan gjøre en etterforskning (forensics) i ettertid eller avgjøre en tvist om en transaksjon. Sporbarhet må ikke forveksles med autentisitet og ikke-benekting.

??? example "Digital signatur: tre attributter på én gang"
    En digital signatur på et dokument gir

    - **autentisitet:** signaturen knyttes til en bestemt avsender, så vi vet hvem som signerte,
    - **integritet:** dokumentet er ikke endret etter at det ble signert,
    - **ikke-benekting:** den som signerte, kan ikke nekte for det.

### Eksempel: nettbank

Når du bruker nettbanken, settes det opp en sikker forbindelse der alle attributtene spiller inn:

| Attributt | I nettbanken |
|---|---|
| Autorisasjon | Banken har gitt deg tilgang, og sjekker det når du logger inn |
| Autentisitet | Du og banken autentiserer hverandre gjensidig |
| Tilgjengelighet | Informasjonen er der når du trenger den |
| Konfidensialitet | Bare du og banken vet hva som utveksles |
| Integritet | Informasjonen er korrekt; ingen «mann i midten» kan endre den |
| Ikke-benekting | Banken kan ikke nekte for det den har sendt deg, og omvendt |

Mangler noe av dette, kan en ondsinnet tredjepart sette opp en server som etterligner banken, stjele nøkkelen din og senere utgi seg for å være deg. Kontoen din er en **verdi** (asset) som står i fare.

### Mann-i-midten-angrep

I et **mann-i-midten-angrep** (man-in-the-middle, MITM) avskjærer angriperen kommunikasjonen og kan lese, endre, slette og legge til informasjon. Forelesningen viser en HTTP-sesjon mellom en kunde og en finanstjeneste: begge sesjonene termineres i en **proxy** (en mellomtjener) hos angriperen, uten at klient eller tjener vet om det. Angriperen ser alt, og kan utgi seg for å være en av partene for å lure til seg mer, for eksempel kortnummer og utløpsdato.

!!! example "Eksamen 2022, oppgave 3"
    - **Hvorfor er TCP/IP sårbart?** Nyttelasten har ingen kryptografisk beskyttelse, så angriperen kan endre innholdet uten å bli oppdaget.
    - **Hvilke CIA-attributter rammes?** Konfidensialitet (angriperen kan lese) og integritet (angriperen kan endre). Ikke tilgjengelighet, fordi angriperen *vil* at forbindelsen skal holdes i live.
    - **Beskyttelse:** HTTPS, som bruker TLS til å beskytte forbindelsen.

### Vit hva du skal beskytte

Det er nesten umulig, og nesten alltid for dyrt, å gjøre et system 100 % sikkert. Derfor starter vi med **verdiene** (assets): det som er verdifullt og må beskyttes. Først da kan vi velge riktige krav.

**Typer verdier:** informasjon, tjenester, programvare, maskinvare, nett, databaser, omdømme og kunnskap. Konkrete eksempler: en kundedatabase, en regnskapstjeneste, egenutviklet programvare, brukernavn og passord, konfigurasjons- og driftsdata, de ansattes kompetanse, etterlevelse av lover, og omdømmet. Å identifisere verdier er et av de første stegene i en risikovurdering.

??? example "Teams: verdier og krav"
    **Verdier for deg som bruker:** lyden (når du snakker), tekst (meldinger), video (kamera) og filer (skjermdeling).

    **Verdier for Microsoft:** brukernavn og passord, krypteringsnøkler, tjenester som brukersøk og fildeling, kildekoden, datasentrene, serverne, kundedatabasene og omdømmet.

    **Fra verdier til krav:**

    | Krav | Attributt |
    |---|---|
    | «Det skal ikke være mulig å avlytte samtaler» | Konfidensialitet |
    | «Chatmeldinger skal ikke kunne endres underveis» | Integritet |
    | «Brukere kan bare motta chatmeldinger fra brukere i kontaktlisten» | Autentisitet |
    | «Brukere kan ikke slette chatmeldinger de har sendt» | Ikke-benekting |
    | «Søkefunksjonen kan bare brukes av registrerte brukere» | Tilgjengelighet, autentisitet |

### Krav som kolliderer

Sikkerhetskrav kan motsi hverandre:

- **Need to know vs. need to share.** Sensitiv informasjon kan låses ned og deles med færrest mulig for å gi høy konfidensialitet. Men da blir tilgjengeligheten lav og arbeidet ineffektivt. Militære systemer koblet fra internett er vanskeligere å spionere på, men gjør det også vanskeligere å kommunisere med omverdenen. Noen ganger gjør *mangel* på informasjon større skade enn at den kommer på avveie.
- **Tradisjonelt fokus.** Sikkerhet handlet lenge mest om konfidensialitet. I dag er integritet og tilgjengelighet ofte like viktige.
- **Interessenter med ulike behov.** Microsoft kan ønske innsikt i hvem som snakker med hvem og når, mens brukerne vil ha personvern.

??? example "Need to know vs. need to share i praksis"
    **Flightradar24:** et fly fra det amerikanske luftforsvaret kan følges i sanntid inn i Afghanistan på vei mot Kabul. Informasjonen kan misbrukes, men den er åpen fordi flysikkerheten krever at fly sender ut posisjonen sin.

    **Eksamen 2022, oppgave 6c (israpporter til skip):** Kystverket sender ut ismeldinger til skip. Her er det viktigst at alle skip som trenger meldingene, får dem (*need to share*, tilgjengelighet først). Meldingene bør derfor ikke krypteres, fordi noen skip da kan mislykkes med å dekryptere dem. Integritet og autentisitet kan likevel sikres med digital signatur.

### Hvorfor sikkerhet er vanskelig

**Mekanismene er mer komplekse enn kravene.** Kravet «bare registrerte brukere kan bruke tjenesten» virker enkelt. Men skal du bruke passord, må du bestemme

- om systemet lager passordene, eller om brukerne velger selv,
- hvor lenge de gjelder, og hva som skjer om brukeren ikke bytter,
- hva som skjer når brukeren glemmer passordet, eller både brukernavn og passord,
- hvordan de lagres: kryptert, eller hashet og saltet?

**Angriperen leter etter det svakeste punktet.** Et sterkt passord hjelper lite hvis brukeren gjenbruker det på flere tjenester: ett lekket passord gir da tilgang til alle.

**Sikkerhet hviler ofte på en hemmelighet**, typisk en nøkkel. Da må hemmeligheten lages, distribueres og beskyttes, og hvert av de stegene er et mulig svakt punkt.

**Brukervennlighet.** Er sikkerheten tungvint, finner brukerne snarveier. E-postkryptering med PGP (1991) er klassikeren: artikkelen «Why Johnny Can't Encrypt» (1999) viste at vanlige folk ikke klarte å bruke det, og «Why Johnny Still Can't Encrypt» (2015) viste at lite hadde endret seg. OpenPGP er i dag en av de mest brukte standardene, men fortsatt lite brukt av folk flest.

!!! info "Hva holder sikkerhetslederne våkne om natta?"
    En norsk undersøkelse blant sikkerhetsansvarlige: kunstig intelligens 51 %, tredjepartsrisiko 45 %, risikoforståelse 28 %, kompetanse og kapasitet 25 %, konsentrasjonsrisiko og suverenitet 20 %, OT og kritiske systemer 10 %.

## Privacy

### Hva er personvern?

Den opprinnelige definisjonen er **retten til å være i fred** («the right to be let alone»). I IKT-sammenheng er personvern **retten til å kontrollere hva som skjer med egne personopplysninger**: når, hvordan og i hvilken grad informasjon om deg deles med andre.

**Personopplysninger** er enhver opplysning om en identifisert eller identifiserbar fysisk person (GDPR art. 4). Personen kan identifiseres direkte eller indirekte, for eksempel ut fra navn, identifikasjonsnummer, lokasjonsdata, en nettidentifikator eller kjennetegn ved personens fysiske, genetiske, økonomiske, kulturelle eller sosiale identitet.

- **Opplagte eksempler:** navn, adresse, fødselsnummer, kortnummer, bilde.
- **Mindre opplagte:** metadata i dokumenter, loggfiler, systemkonfigurasjoner, IP-adresser.
- **Kombinasjoner:** opplysninger som hver for seg er ufarlige, men som sammen kan skille ut én person fra en gruppe.

**Særlige kategorier** har sterkere vern: etnisk opprinnelse, politisk oppfatning, religion eller livssyn, helse, seksuell legning og biometriske data brukt til å identifisere noen.

Nesten alle tjenester rettet mot privatpersoner samler inn personopplysninger: e-post og chat, sporing og logging, transaksjoner, besøkte nettsider og søk. De er derfor underlagt personvernlovgivningen. EUs regler er innført i norsk lov, og **Datatilsynet** passer på at de følges.

??? question "Hvilke av disse er personopplysninger?"
    Telefonnummer, kortnummer, studentnummer, kandidatnummer på eksamen, IP-adresse, bilskiltnummer, bilde av en ukjent person.

    **Svar:** alle sammen kan være det. Noen identifiserer deg direkte (telefonnummer, kortnummer). Andre identifiserer deg indirekte, fordi noen andre kan koble dem til deg: universitetet vet hvem som har hvilket studentnummer og kandidatnummer, internettleverandøren vet hvem som hadde IP-adressen, og Statens vegvesen vet hvem som eier bilen. Et bilde av en ukjent person er en personopplysning så lenge personen kan gjenkjennes.

### Roller

| Rolle | Norsk | Hvem |
|---|---|---|
| **Data subject** | Den registrerte | Personen opplysningene gjelder |
| **Data controller** | Behandlingsansvarlig | Bestemmer **formålet** med og **midlene** for behandlingen |
| **Data processor** | Databehandler | Samler inn eller bruker opplysningene **på vegne av** den behandlingsansvarlige |

Lagrer en bedrift dataene hos seg selv med full kontroll, er den både behandlingsansvarlig og databehandler. Ved **utkontraktering** (for eksempel til en skytjeneste) kan det være flere databehandlere i en kjede, og den behandlingsansvarlige har fortsatt ansvaret.

### De sju personvernprinsippene

| Prinsipp | Betyr |
|---|---|
| **Lovlighet, rettferdighet og åpenhet** | Det må finnes et rettslig grunnlag. Behandlingen må respektere de registrertes interesser og rimelige forventninger, og være oversiktlig og forutsigbar for dem |
| **Formålsbegrensning** | Opplysninger skal bare brukes til spesifikke, uttrykkelige og legitime formål, og ikke gjenbrukes til formål som er uforenlige med det opprinnelige |
| **Dataminimering** | Samle bare inn det som trengs for formålet |
| **Riktighet** | Opplysningene skal være korrekte og oppdateres ved behov |
| **Lagringsbegrensning** | Slett eller anonymiser opplysningene når de ikke lenger trengs |
| **Integritet og konfidensialitet** | Opplysningene skal beskyttes, altså sikkerhet |
| **Ansvarlighet** | Den behandlingsansvarlige har ansvaret for at reglene følges, og må kunne vise det |

### Godt og dårlig personvern

**Godt personvern** betyr at tjenesten

- informerer om innsamlingen og forklarer formålet,
- ber om samtykke,
- sier hvor lenge dataene lagres og hvem de deles med,
- lar brukeren slette det som er samlet inn,
- gir et reelt valg, ikke bare «ta det eller la det være».

!!! example "Forbrukerrådet om Google (dårlig personvern)"
    Når du oppretter en Google-konto eller tar i bruk en Android-telefon, dytter Google deg mot å dele mest mulig, gjennom **manipulerende design**, **uklart språk** og **villedende og skjulte valg**. Det krever ett klikk å godta overvåking, sporing på tvers av plattformer og bruk av dataene i markedsføring. Sier du nei, havner du i en personvernlabyrint. Forbrukerrådet mente dette bryter kravet om at personvern skal være innebygd og slått på som standard.

### Personvern er ikke det samme som sikkerhet

| Personvern | Sikkerhet |
|---|---|
| Beskytter **personopplysningene** til enkeltpersoner | Beskytter **all** data og informasjon, og alle andre verdier i IKT-infrastrukturen |

Personvern er avhengig av sikkerhetsmekanismer. Noen mekanismer hjelper begge (kryptering), men andre kan svekke personvernet: omfattende logging av hva brukerne gjør, kan avsløre sensitive opplysninger om dem.

## Dependability

### Hva er pålitelighet?

**Dependability** er hvor pålitelig et system er, slik at man med rette kan stole på tjenesten det leverer. Tre ord går igjen:

- **Tjeneste:** systemets oppførsel slik brukerne opplever den.
- **Bruker:** et annet system, menneskelig eller teknisk, som samhandler med systemet.
- **System:** et generisk begrep som kan være nesten hva som helst, fra en ruter eller en kabel til et stort IKT-system satt sammen av mange deler.

Eksempler: Dropbox (system) tilbyr fillagring (tjeneste) til bedrifter (brukere). TCP/IP (system) leverer datatransport (tjeneste) til applikasjoner (brukere).

### Pålitelighetstreet

Avizienis mfl. ordner dependability i et tre med tre greiner:

```mermaid
flowchart LR
  D["Dependability"] --> A["Attributter"]
  D --> T["Trusler"]
  D --> M["Midler"]
  A --> A1["Availability ★"]
  A --> A2["Reliability ★"]
  A --> A3["Safety"]
  A --> A4["Integrity"]
  A --> A5["Maintainability ★"]
  T --> T1["Faults"]
  T --> T2["Errors"]
  T --> T3["Failures"]
  M --> M1["Fault prevention"]
  M --> M2["Fault tolerance"]
  M --> M3["Fault removal"]
  M --> M4["Fault forecasting"]
```

★ = de tre kjerneattributtene i TTM4185. Safety og security regnes noen ganger som attributter under dependability, men i emnet behandles de hver for seg. Truslene (fault → error → failure) og midlene behandles i [Del III](del-3-trusler.md#palitelighetsblikket-fault-error-failure).

!!! note "Det store skillet"
    I motsetning til sikkerhetsattributtene konfidensialitet og integritet kan pålitelighetsattributtene **måles og forutsies**: vi kan tallfeste hvor pålitelig et system er, eller vil bli.

### Et operasjonelt begrep

Pålitelighet handler om hvordan systemet oppfører seg **i drift**. Systemet er enten

- **oppe** (working, up): leverer tjenesten etter spesifikasjonen, eller
- **nede** (failed, down): tjenesten leveres ikke, eller med redusert innhold, kvalitet eller tidsriktighet.

Dette er en forenkling som passer best for fysiske komponenter. Tilstanden beskrives med en funksjon \(I(t)\), der \(I(t) = 1\) når systemet er oppe og \(I(t) = 0\) når det er nede.

!!! example "Eksamen 2022, oppgave 8: Hva betyr det at pålitelighet er et operasjonelt begrep?"
    Pålitelighet handler om hvorvidt brukeren kan stole på tjenesten. Sett fra pålitelighetsblikket har et system i drift bare to tilstander: oppe (leverer tjenesten) eller nede (leverer den ikke), og tilstanden varierer over tid.

### Systemtider

Ved \(t = 0\) er systemet nytt (eller like godt som nytt).

| Symbol | Navn | Betyr |
|---|---|---|
| \(T_{FF}\) | Time to First Failure | Tid til første feil |
| \(T_{CF}\) | Time to first Catastrophic Failure | Tid til første katastrofale feil |
| \(T_{BF}\) | Time Between Failures | Tid mellom to feil |
| \(T_U\) | Up Time | Oppetid |
| \(T_D\) | Down Time | Nedetid |
| \(T_F\) | Time to Failure | Tid til feil |

Tidene er **tilfeldige variabler**. Vanlige mål er **MUT** (Mean Up Time, gjennomsnittlig oppetid), som brukes for tilgjengelighet, og **MTTF** (Mean Time To Failure, forventet tid til feil når systemet er i stabil drift), som brukes for pålitelighet.

### De tre kjerneattributtene

| Attributt | Evne til … | Stikkord | Måles som |
|---|---|---|---|
| **Availability** (tilgjengelighet) | å levere tjenesten på et tidspunkt eller i et tidsintervall | readiness | Sannsynlighet for at tjenesten leveres på et tidspunkt eller i et intervall |
| **Reliability** (pålitelighet) | å levere tjenesten uten avbrudd | continuity | Sannsynlighet for at tjenesten leveres uten avbrudd i et intervall |
| **Maintainability** (vedlikeholdbarhet) | å bli gjenopprettet til en tilstand der den kan levere tjenesten | repairability, recoverability | Tid det tar å få tjenesten tilbake |

**Reliability** kan defineres ut fra tiden til første feil (for nye systemer) eller tiden til feil (for systemer i stabil drift).

**Maintainability** modelleres gjerne som summen av fasene i vedlikeholdet: diagnose, reparasjon, inspeksjon og rapportering. Hver fase har en minstetid, så den totale tiden kan aldri bli kortere enn summen av dem.

??? question "Når er reliability viktigere enn availability, og omvendt?"
    **Reliability viktigst:** når selv et kort avbrudd ødelegger, for eksempel en stor filopplasting til Dropbox som må starte på nytt, eller en digitalt styrt operasjon. Høy tilgjengelighet hjelper lite hvis tjenesten avbrytes underveis.

    **Availability viktigst:** når korte avbrudd er greit så lenge tjenesten stort sett er der, for eksempel nettsurfing eller e-post, der du bare prøver igjen.

    **Hva om tilgjengeligheten er høy, men påliteligheten lav?** Da er tjenesten oppe nesten hele tiden, men går ofte ned i korte perioder. Prosenttallet ser bra ut, men alt som tar lang tid, blir stadig avbrutt.

### Tre måter å måle tilgjengelighet

| Mål | Definisjon |
|---|---|
| **Asymptotisk** | Sannsynligheten for å finne systemet oppe på et tilfeldig valgt tidspunkt, når det har nådd stabil drift (steady state). **Mest brukt** |
| **Momentan (punktvis)** | Sannsynligheten for at systemet er oppe akkurat på et gitt tidspunkt |
| **Intervall (gjennomsnittlig)** | Gjennomsnittlig tilgjengelighet over en gitt periode |

Legg merke til ordene *sannsynlighet* og *gjennomsnitt* i definisjonene.

| Situasjon | Mest relevant mål | Hvorfor |
|---|---|---|
| Svare på spørsmål på Teams under en hjemmeeksamen | Intervall | Du trenger tjenesten gjennom hele eksamensperioden |
| Kjøpe konsertbilletter som slippes kl. 09.00 og er utsolgt etter 5–10 minutter | Momentan | Bare akkurat det tidspunktet betyr noe |
| Kunne ringe når som helst i løpet av året | Asymptotisk | Det er langtidsandelen som teller |

!!! example "Eksamen 2022, oppgave 10"
    **Forskjellen:** asymptotisk tilgjengelighet er sannsynligheten for at systemet er oppe på et tilfeldig tidspunkt i stabil drift. Momentan er sannsynligheten for at det er oppe på ett bestemt tidspunkt.

    **Mest brukt:** asymptotisk, fordi den er mye enklere å forutsi med modellene vi har.

    **Når er momentan viktigst?** Når du vet at bruken vil ha en topp på et bestemt tidspunkt, for eksempel en billettjeneste når billettene til en populær konsert slippes.

### Nierne og nedetid

| Tilgjengelighet | Nedetid per år |
|---|---|
| 90 % (én nier) | 36,5 døgn |
| 99 % (to niere) | 3,65 døgn |
| 99,9 % (tre niere) | 8,76 timer |
| 99,99 % (fire niere) | 52,6 minutter |
| 99,999 % (fem niere) | 5,26 minutter |

Regel: nedetid per år \(= (1 - A) \cdot 8760\) timer. Se [Formler og tall](formler.md#nedetid) for flere tall.

- **Fem niere** er kravet til «carrier grade»-utstyr. Det stammer fra 1960-tallets telefonsentraler, der kravet var maks 2 timer nedetid på 40 år (ca. 99,9994 %).
- **99,8 %** høres høyt ut, men gir \(8760 \cdot 0{,}002 \approx 17{,}5\) timer nedetid i året.
- **99,5 %** (eksamen 2022, 7c) gir \(8760 \cdot 0{,}005 = 43{,}8\) timer i året.

!!! warning "Problemer med nierne"
    - **Fordelingen er skjult.** Én lang stans og mange korte kan gi samme prosent, men svært ulik opplevelse.
    - **Garanti eller avtale?** Tallet står gjerne i en SLA. Brytes den, får kunden kompensasjon, men dekker den det reelle tapet?
    - **Planlagt nedetid** (oppgraderinger) er ofte ikke med.
    - **Bare tilgjengelighet:** tallet sier ingenting om hvor lenge hver stans varer, og gir ingen garanti for pålitelighet eller vedlikeholdbarhet.

??? example "Telenor-utfallet i juni 2011"
    En fredag formiddag hadde Telenor problemer med trafikken på mobilt bredbånd og startet om deler av nettet. Av ukjent årsak førte det til at kundene ikke kunne ringe, sende SMS eller bruke mobildata. Rundt 3 millioner kunder ble rammet, inkludert kunder hos operatører som leide plass i nettet. Det tok **11 timer** å finne feilen (en server i Oslo, fordi «det var vanskelig å se logikken i feilsituasjonen») og **18 timer** før nettet var normalt igjen. Feilen gjorde det vanskelig å nå nødnumrene, og kom samtidig med flom og ras i store deler av landet.

    Kobling til del I: en tiltenkt reparasjon utløste en større feil, ingen hadde sett feilsituasjonen før, og den rammet samtidig med en naturhendelse.

### Pålitelighetsklasser

| Klasse | Systemtype | Tilgjengelighet | Nedetid per år | Eksempel |
|---|---|---|---|---|
| 1 | Uforvaltet (unmanaged) | \(1 - 10^{-1}\) | 52 600 min | Hjemme-PC |
| 2 | Forvaltet (managed) | \(1 - 10^{-2}\) | 5 260 min | |
| 3 | Godt forvaltet | \(1 - 10^{-3}\) | 526 min | |
| 4 | Feiltolerant | \(1 - 10^{-4}\) | 53 min | |
| 5 | Høy tilgjengelighet | \(1 - 10^{-5}\) | 5 min | Telefonsentral |
| 6 | Svært høy tilgjengelighet | \(1 - 10^{-6}\) | 0,5 min | |
| 7 | Ekstremt høy tilgjengelighet | \(1 - 10^{-7}\) | 0,05 min | |

Til sammenligning: «carrier grade» er 99,999 %, skytjenester ligger typisk rundt 99,95 % (mellom klasse 3 og 4), og nett generelt rundt 99,9 %. Klassenummeret er antall niere.

### Eksempel: Teams og SLA-en

Microsofts SLA for nettjenester definerer **nedetid** for Teams som enhver periode der brukerne ikke kan se tilstedeværelsesstatus, chatte eller starte nettmøter. Oppetiden beregnes **per måned**, og kundene får **tjenestekreditt** hvis den blir lavere enn 99,9 %. 99,9 % av en måned på 31 dager (44 640 minutter) gir rundt 45 minutter nedetid i måneden.

Microsoft publiserer også målt oppetid for perioder som har vært. Et slikt tall er en **intervalltilgjengelighet**: gjennomsnittet over en bestemt periode.

```mermaid
flowchart LR
  U["Du<br/>(bruker)"] -->|SLA: kvalitet og ansvar| P["Microsoft<br/>(tilbyder)"]
  P --> S["Teams<br/>(system av systemer)"]
  P -->|egne SLA-er| L["Underleverandører"]
```

Teams er et **system av systemer**. Du bryr deg bare om at helheten virker, men Microsoft må kjenne kvaliteten til hver del, og har derfor egne SLA-er med leverandørene. Påliteligheten til et IKT-system er en kombinasjon av påliteligheten til alle delene. Man modellerer gjerne hver del for seg og regner seg så fram til helheten (se [serie og parallell](formler.md#tilgjengelighet-i-serie-og-parallell)). Protokollstakken er et eksempel: nettverkslaget er et system som leverer en tjeneste til transportlaget.

### Security- og dependability-blikket på tilgjengelighet

| Sikkerhetseksperten | Pålitelighetseksperten |
|---|---|
| Tilgjengelighet er *beskyttelse mot uautorisert avbrudd* | Tilgjengelighet er *evnen til å levere tjenesten på et tidspunkt eller i et intervall* |
| Tenker på angrep | Tenker på tilfeldige feil |
| Et brudd er et angrep som lykkes | Måles som en sannsynlighet |

Fagmiljøene ser også verden fra hver sin kant. Pålitelighetsfolk ser ofte på security som et underpunkt under dependability. Sikkerhetsfolk er ofte bare interessert i *tilgjengelighets*-attributtet fra dependability. Ser du bare med ett blikk, overser du enten angrepene eller de tilfeldige feilene, og CrowdStrike viste at begge må med.

## Safety

### Hva er safety?

**Safety** er fravær av katastrofale konsekvenser for brukerne og omgivelsene. Det blir særlig viktig når kritisk infrastruktur som transport, strøm, petroleum og vann og avløp styres av IKT, fordi feil i IKT-systemet da kan gi katastrofale følger i den fysiske verden. Safety gjelder også IKT-utstyret selv: fysiske komponenter skal ikke kunne skade oss.

Med **IT/OT-integrasjon** blir IKT selv en del av **sikkerhetsbarrierene** (safety barriers). Da må barrierene også sikres mot angrep: *security of safety barriers*. Et sikkerhetsoperasjonssenter (SOC) som overvåker et anlegg, er et eksempel på hvordan disse fagene møtes.

### Safety vs. dependability

| Et **pålitelig** system … | Et **trygt** system … |
|---|---|
| slutter sjelden å virke | gir sjelden katastrofale følger |
| Feil = tjenesten virker ikke | Tap av safety er mer dramatisk og rammer omgivelsene |

Et jernbanesignal som går i stå, er et pålitelighetsproblem. Et signal som viser grønt når det skulle vist rødt, er et safety-problem. Et typisk safety-krav er derfor at signalet skal gå til rødt (stopp) hvis det oppstår en feil.

### Barrierer og fail-safe

Et robust og trygt system har **barrierer** (mekanismer og prosedyrer) som

1. **hindrer** at en feil (fault) utvikler seg til en ulykke,
2. **tolererer** en feil som har oppstått, for eksempel med redundans, slik at den blir harmløs (benign failure),
3. **stenger systemet ned** til en trygg tilstand (**fail-safe**) når tilstanden er ukjent, eller når en feil med mulig katastrofal følge er oppdaget.

### Safety vs. security

På engelsk er skillet klart. På norsk heter begge «sikkerhet», noe som skaper forvirring selv i store virksomheter (Teknisk Ukeblad: «Statoil forstår ikke forskjellen på safety og security»).

| Safety | Security |
|---|---|
| Beskyttelse mot **utilsiktede** hendelser | Beskyttelse mot **tilsiktede** hendelser |
| Tilfeldige feil, ulykker | Angrep, ondsinnede handlinger |

\[
\textbf{Safe} = \text{safety} + \text{security}
\]

!!! example "Er det trygt å fly?"
    Moderne fly er svært komplekse digitale systemer. Flysikkerhet oppnås gjennom **sertifisering**, som omfatter en grundig vurdering av all programvaren. Lenge var luftfarten bare opptatt av tilfeldige feil og ulykker; cybertrusler ble ikke ansett som relevante.

    Problemet er antakelsene bak sertifiseringen. Et sertifisert fly regnes som trygt så lenge arkitektur, design og drift ikke endres. Men trusselbildet for security endrer seg hele tiden, så en sikkerhetsanalyse går fort ut på dato: trusler som er relevante i dag, kan være irrelevante i morgen, og nye kan dukke opp. Safety-analyser ser derimot bare på utilsiktede feil og overser ofte ondsinnet påvirkning, selv om den kan få safety-konsekvenser. **Trygg luftfart krever både safety og security.**

    Eksamen 2021 (ADS-B) bygget på akkurat dette: ADS-B-meldingene har en CRC som beskytter mot tilfeldige bitfeil, så med safety-blikket er de «integritetsbeskyttet». Med security-blikket er de det ikke, fordi en angriper kan endre meldingen og regne ut en ny, gyldig CRC.

## Performance

**Ytelse** er systemets evne til å skaffe ressursene som trengs for å levere tjenesten. Den avhenger altså av hvor mye ressurser systemet har, og hvor mye av dem som brukes.

| Attributt | Definisjon | Merk |
|---|---|---|
| **Capacity** (kapasitet) | Maks last systemet kan håndtere per tidsenhet | En egenskap ved *systemet*, ikke ved tjenesten |
| **Throughput** (gjennomstrømning) | Andelen av kapasiteten brukerne faktisk bruker | Viktig kvalitetsmål for forbindelsesløs kommunikasjon, der brukerne ikke kan reservere ressurser |
| **Delay** (forsinkelse) | Tiden det tar å fullføre tjenesten | Ende-til-ende-forsinkelse = tid i alle noder underveis + tiden signalet bruker gjennom mediet (propagation delay). Avgjørende for sanntidstjenester |

Andre ytelsesmål, som datatap, overbelastning og tjenestetid, finnes i PYSE-boka kap. 1, men er ikke sentrale i emnet.

### Pålitelighet og ytelse henger sammen

- **Treg er nede.** Et system som aldri feiler, men som ikke har nok ressurser til å møte ytelseskravene, regnes ikke som oppe.
- **Mange pålitelighetskrav er ytelseskrav.** En «best effort»-tjeneste som det tradisjonelle internett er «tilgjengelig» så lenge gjennomstrømningen er større enn null. For en forsinkelsessensitiv tjeneste, som et onlinespill, holder det ikke at det finnes en forbindelse: forsinkelsen må være under en grense.
- **Feil som degraderer.** Når en feil inntreffer, faller tjenestenivået, gjerne ned mot et garantert minstenivå, før det gjenopprettes. Målet er å redusere konsekvensene (holde nivået høyt) og korte ned gjenopprettingstiden.

### Tjenestekvalitet (QoS)

ITU definerer **QoS** som «et sett kvalitetskrav til den samlede oppførselen til ett eller flere objekter». Ende-til-ende-kvaliteten (ITU-T E.800) er summen av bidragene fra

- **terminalutstyret** i begge ender,
- **aksessnettet** (avhenger av medium og teknologi: trådløst, kabel, DSL …),
- **kjernenettet**, som kan være én operatør eller flere i kjede.

## Funksjonelle og ikke-funksjonelle krav

| Funksjonelt krav | Ikke-funksjonelt krav |
|---|---|
| Hva systemet skal **gjøre** | Hvordan systemet skal **oppføre seg** (kvalitetsegenskaper) |
| «Legg til ny kunde», «Oppdater kontaktinformasjon», «Lag avtale», «Skriv ut faktura» (eksempler fra et kundesystem, CRM) | Ytelse, skalerbarhet, kapasitet, tilgjengelighet, pålitelighet, gjenopprettbarhet, vedlikeholdbarhet, sikkerhet, regeletterlevelse, brukervennlighet, samvirke … |

Emnet handler om de ikke-funksjonelle kravene. Ulike deler av et komplekst system (informasjonen, de fysiske komponentene, tjenestene) har gjerne ulike slike krav.

### Gode krav

**Relevante krav** bygger på verdiene: hva er viktig for brukeren, og hva er viktig for tilbyderen?

**Målbare egenskaper skal ha tall:**

| Målbare | Ikke målbare |
|---|---|
| Availability, reliability, maintainability, safety, capacity, throughput, delay | Confidentiality, integrity, privacy |

«Teams skal ha høy tilgjengelighet» er derfor et dårlig krav. «Teams skal ha minst 99,9 % oppetid per måned» kan testes.

!!! example "Eksamen 2022, oppgave 5: Regler for gode krav"
    Et krav bør være **entydig**, **kort**, **gjennomførbart**, **prioritert**, **testbart** og **konsistent** (ikke motsi andre krav), og bør ikke inneholde «og» eller «eller» (da er det egentlig flere krav).

??? question "Er «Brukere kan ikke slette chatmeldinger de har sendt» et godt krav?"
    Det er tvilsomt. Det er ikke tydelig knyttet til en verdi (hvem trenger dette, og hvorfor?), det kan komme i konflikt med personvernet (retten til sletting og lagringsbegrensning), og det sier ikke hvor lenge eller for hvem det skal gjelde. Et godt krav er begrunnet i verdiene, entydig og testbart.

### Tidlig, ikke etterpå

Sikkerhet, personvern, pålitelighet og ytelse blir altfor ofte en ettertanke. Ikke-funksjonelle krav må samles inn tidlig i designprosessen, fordi det nesten alltid er vanskeligere, mer komplisert og dyrere å fikse dem etterpå (eksamen 2022, oppgave 1b).

## Repetisjonsspørsmål

1. Nevn de fem egenskapene emnet bruker for et sikkert og robust system, og hvilke som gjør systemet *sikkert* og hvilke som gjør det *robust*.

    ??? success "Fasit"
        Security, privacy, dependability, safety og performance. Security og privacy gjør systemet sikkert; dependability, safety og performance gjør det robust.

2. Hva er forskjellen på informasjonssikkerhet, IKT-sikkerhet og cybersikkerhet?

    ??? success "Fasit"
        Informasjonssikkerhet beskytter informasjon, digital eller ikke. IKT-sikkerhet beskytter også programvaren, maskinvaren og nettet som behandler informasjonen, og overlapper bare delvis med informasjonssikkerhet. Cybersikkerhet beskytter mot digitale angrep og brukes om alt som er sårbart gjennom IKT, så den er videre.

3. Forklar de tre CIA-attributtene, og hva et brudd på hver av dem er.

    ??? success "Fasit"
        Konfidensialitet: bare autoriserte får tilgang; brudd er uautorisert utlevering. Integritet: beskyttet mot uautorisert endring eller sletting; brudd er at informasjon endres eller slettes. Tilgjengelighet: beskyttet mot uautorisert avbrudd; brudd er at tilgangen avbrytes.

4. Hvilke attributter gir en digital signatur, og hva er forskjellen på ikke-benekting og sporbarhet?

    ??? success "Fasit"
        Autentisitet, integritet og ikke-benekting. Ikke-benekting betyr at ingen kan nekte for å ha sendt eller signert noe. Sporbarhet betyr at handlinger kan spores entydig til den som gjorde dem, typisk gjennom logging, slik at brudd kan etterforskes.

5. Hvilke CIA-attributter rammes av et mann-i-midten-angrep, og hvorfor ikke tilgjengelighet?

    ??? success "Fasit"
        Konfidensialitet (angriperen kan lese) og integritet (angriperen kan endre). Tilgjengelighet rammes ikke, fordi angriperen vil holde forbindelsen i live for å fortsette å lytte og manipulere.

6. Hva betyr «need to know» og «need to share», og hvilket attributt prioriterer hver av dem?

    ??? success "Fasit"
        Need to know: bare de som er autorisert, får tilgang (konfidensialitet først). Need to share: det viktigste er at de som trenger informasjonen, får den (tilgjengelighet først).

7. Hvem er den registrerte, den behandlingsansvarlige og databehandleren?

    ??? success "Fasit"
        Den registrerte er personen opplysningene gjelder. Den behandlingsansvarlige bestemmer formål og midler for behandlingen. Databehandleren behandler opplysningene på vegne av den behandlingsansvarlige.

8. Gi et eksempel på et sikkerhetstiltak som svekker personvernet.

    ??? success "Fasit"
        Omfattende logging av hva brukerne gjør. Den hjelper med sporbarhet og etterforskning, men kan avsløre sensitive opplysninger om brukerne.

9. Hva betyr det at pålitelighet er et operasjonelt begrep?

    ??? success "Fasit"
        At det beskriver systemets oppførsel i drift, der det veksler mellom å være oppe (leverer etter spesifikasjon) og nede. Tidene mellom overgangene er tilfeldige størrelser som kan måles og forutsies.

10. Hva er de tre kjerneattributtene for pålitelighet i emnet? Forklar hvert med én setning.

    ??? success "Fasit"
        Availability: evnen til å levere tjenesten på et tidspunkt eller i et intervall. Reliability: evnen til å levere tjenesten uten avbrudd. Maintainability: evnen til å bli gjenopprettet til en tilstand der tjenesten kan leveres.

11. Hva er forskjellen på asymptotisk, momentan og intervall-tilgjengelighet? Gi et eksempel der momentan er viktigst.

    ??? success "Fasit"
        Asymptotisk: sannsynligheten for at systemet er oppe på et tilfeldig tidspunkt i stabil drift. Momentan: sannsynligheten for at det er oppe på ett bestemt tidspunkt. Intervall: gjennomsnittlig tilgjengelighet over en periode. Momentan er viktigst ved et billettslipp kl. 09.00.

12. En skytjeneste lover 99,5 % oppetid. Hvor mange timer nedetid i året tilsvarer det?

    ??? success "Fasit"
        \(8760 \cdot 0{,}005 = 43{,}8\) timer.

13. Hvorfor sier nierne alene lite om hvordan brukerne opplever en tjeneste?

    ??? success "Fasit"
        De sier ikke hvordan nedetiden fordeler seg (én lang stans eller mange korte), unntar ofte planlagt nedetid, og sier ingenting om pålitelighet eller hvor lang tid det tar å reparere.

14. Hva er forskjellen på et pålitelig og et trygt system, og hva betyr fail-safe?

    ??? success "Fasit"
        Et pålitelig system slutter sjelden å virke. Et trygt system gir sjelden katastrofale følger. Fail-safe betyr at systemet går til en trygg tilstand, for eksempel stenger ned eller viser rødt signal, når en farlig feil oppdages eller tilstanden er ukjent.

15. Hvorfor holder ikke en safety-sertifisering for å gjøre et fly trygt mot cyberangrep?

    ??? success "Fasit"
        Sertifiseringen antar at systemet ikke endres og ser bare på utilsiktede feil. Trusselbildet for security endrer seg hele tiden, så en sikkerhetsanalyse går fort ut på dato, og ondsinnet påvirkning kan få safety-konsekvenser. Safe = safety + security.

16. Hva er forskjellen på kapasitet og gjennomstrømning, og hvorfor regnes en tjeneste med for høy forsinkelse ofte som nede?

    ??? success "Fasit"
        Kapasitet er maks last systemet kan håndtere per tidsenhet; gjennomstrømning er andelen av kapasiteten som faktisk brukes. For forsinkelsessensitive tjenester er tjenesten ubrukelig selv om forbindelsen finnes, så den regnes ikke som oppe.

17. Hvilke attributter kan måles, og hvorfor er «Teams skal ha høy tilgjengelighet» et dårlig krav?

    ??? success "Fasit"
        Availability, reliability, maintainability, safety, capacity, throughput og delay kan måles; confidentiality, integrity og privacy kan ikke. Tilgjengelighet kan måles, så kravet bør ha et konkret tall, for eksempel 99,9 % oppetid per måned.

18. Hvorfor må ikke-funksjonelle krav komme tidlig i utviklingen?

    ??? success "Fasit"
        Det er nesten alltid vanskeligere, mer komplisert og dyrere å fikse dem i ettertid.
