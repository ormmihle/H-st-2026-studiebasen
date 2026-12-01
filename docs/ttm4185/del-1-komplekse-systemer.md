# Del I: Komplekse IKT-systemer

[PDF del 1](pdf/2026_lectures_part_I%20Intro%20and%20complex%20systems-21-101-1.pdf) · [2](pdf/2026_lectures_part_I%20Intro%20and%20complex%20systems-21-101-2.pdf) · [3](pdf/2026_lectures_part_I%20Intro%20and%20complex%20systems-21-101-3.pdf) · [4](pdf/2026_lectures_part_I%20Intro%20and%20complex%20systems-21-101-4.pdf) · [5](pdf/2026_lectures_part_I%20Intro%20and%20complex%20systems-21-101-5.pdf)

**Kort fortalt:** Digitale tjenester hviler på et stort, sammenvevd system av nett, maskiner, informasjon, mennesker og organisasjoner, og det systemet henger igjen sammen med strøm, vann og transport. Del I handler om å forstå hva et slikt system består av, hvordan det kan beskrives (særlig som en graf), og hvorfor kompleksiteten gjør det sårbart, enten årsaken er uvær, en feil oppdatering eller et angrep.

## Hva emnet handler om

**Hovedmål:** forstå truslene og risikoen i komplekse IKT-systemer, og hvordan slike systemer kan vurderes og styres slik at de gir sikre og robuste tjenester.

Emnet har fem byggesteiner:

| Tema | Spørsmålet det svarer på |
|---|---|
| Komplekse IKT-systemer | Hva er systemet, og hvordan henger det sammen med annen kritisk infrastruktur? |
| Taksonomi | Hvilke ord bruker vi, så vi forstår hverandre? ([Del II](del-2-taksonomi.md)) |
| Trusler | Hva kan få systemet til ikke å virke som tenkt, eller ikke i det hele tatt? ([Del III](del-3-trusler.md)) |
| Tiltak | Hva kan vi gjøre med det: forberede, reagere, lære? ([Del IV](del-4-mottiltak.md), [Del V](del-5-risikostyring.md) og [Del VI](del-6-grafteori.md)) |
| Domenespesifikke utfordringer | Hva er spesielt i maritim sektor, luftfart, energi …? ([Gjesteforelesninger](gjesteforelesninger.md)) |

De to metodene emnet lærer bort, er **risikovurdering** og **grafteori**. Et poeng som går igjen: kvalitet (sikkerhet, pålitelighet, ytelse) må alltid veies mot kostnad (investering og drift, CAPEX/OPEX) og miljø (energibruk), og avtaler som brukervilkår, SLA-er og personvernerklæringer er der dette blir skrevet ned.

## Hvorfor bryr vi oss? Hendelser som viser sårbarheten

### Ekstremværet Hans (2023) {#ekstremvaeret-hans-2023}

Uvær ødelegger teknisk utstyr på mange måter: fiberkabler ryker når masser forskyves i ras, vann gir kortslutning i strømforsyningen, og master og installasjoner over bakken rammes av løse gjenstander eller blåser over ende. Alt dette planlegges det for, men å dimensjonere for de aller mest ekstreme tilfellene blir for dyrt. Bortfall av kommunikasjon har store samfunnskonsekvenser i tillegg til de direkte skadene. Mobiloperatørene har derfor krav om reservestrøm når strømforsyningen faller ut.

**Varsling** er et eget poeng. Sivilforsvarets sirener og «Viktig melding, lytt på radio» suppleres nå av varsler på mobilen. Under Hans ble varslingsområdet for stort, og folk i Trondheim fikk varsel om et vær som der bare var litt ruskete.

!!! example "Falsk positiv og falsk negativ"
    - **Falsk negativ:** det skjer noe farlig, men du blir ikke varslet.
    - **Falsk positiv:** du blir varslet, men det skjer ikke noe der du er.

    For mange falske positiver er farlig på sin egen måte. Folk slutter å ta varslene på alvor, som i eventyret om gutten som ropte «ulv, ulv».

Var Hans et cyberangrep? Nei. Men hendelsen rammet digitale tjenester like hardt som et angrep kunne gjort, og det er nettopp poenget.

### Facebook-utfallet (2021)

Facebook, Instagram og WhatsApp var nede i flere timer i oktober 2021. Det så ut som det kunne være et angrep, men årsaken var en **feil i drift og vedlikehold**: en konfigurasjonsendring i nettet deres. Uansett hvor store de samfunnsmessige konsekvensene var, var omdømmetapet tydelig.

### CrowdStrike (2024)

CrowdStrike-hendelsen er kanskje det beste eksemplet på hvorfor emnet finnes. Det var **ikke et angrep**, men en sikkerhetsoppdatering som gikk galt.

```mermaid
flowchart LR
  A["Ny trussel oppdages"] --> B["Patch til Falcon Sensor<br/>lages"]
  B -->|feil i implementasjonen| C["Feilaktig patch"]
  C --> D["Verifikasjonsverktøyet<br/>(med en ukjent feil)<br/>sier «OK»"]
  D --> E["Rulles ut til<br/>millioner av maskiner"]
  E --> F["Maskinene krasjer"]
  F --> G["Må rettes manuelt<br/>på hver maskin"]
```

Konsekvensene ble store av tre grunner samtidig:

1. **Mange enheter:** millioner av Windows-maskiner verden over.
2. **Kritiske funksjoner:** sykehus, apotek, finans og flyplasser stoppet opp.
3. **Lang retting:** hver maskin måtte konfigureres manuelt.

Feilen oppstod i selve beskyttelsessystemet. Et sikkerhetsprodukt skal stoppe angrep (som en brannmur stopper uautorisert tilgang), og det må oppdateres jevnlig etter hvert som nye trusler oppdages (*security patching*). Et system består dessuten av mange delsystemer, og både delene og helheten må beskyttes.

!!! tip "Lærdommen"
    Systemet som skal beskytte mot angrep, må selv være robust og pålitelig. Det er like farlig å bare tenke på tilfeldige feil («Hans») som å bare tenke på ondsinnede angrep. Fokuser på **konsekvensene**, tenk på alle mulige trusler, og husk at trusler kan avhenge av hverandre, følge etter hverandre eller skje samtidig.

### Hva tallene sier: ENISA 2019

ENISA samler rapporter om alvorlige hendelser i telekomtjenester i EU. I 2019 rapporterte 26 EU-land og 2 EFTA-land til sammen 153 alvorlige hendelser:

| Rotårsak | Andel | Typiske eksempler |
|---|---|---|
| **Systemfeil** | over halvparten | Maskinvarefeil og programvarefeil (bugs) |
| **Menneskelige feil** | omtrent en fjerdedel, økende | Kabelkutt ved graving, feil i programvareendringer og oppdateringer |
| **Naturfenomener** | 13 % | Storm, flom, snø |
| **Ondsinnede handlinger** | 5 % | Tjenestenektangrep (DoS), kabeltyveri, brannstiftelse |

I tillegg finnes kategorien **tredjepartsfeil**, som bare kan velges sammen med en av de andre: feilen skjer hos en leverandør (f.eks. et strømselskap) og rammer telekomoperatøren.

Om noen kategorier er underrapportert, vet vi ikke. Uansett er budskapet at de fleste hendelser *ikke* er angrep, men at alle typer trusler kan gi svært store konsekvenser.

### Trusselbildet fra NOU 2015:13

NOU 2015:13 *Digital sårbarhet – sikkert samfunn* lister et bredt spekter av trusler mot digitale tjenester:

| Utilsiktet | Tilsiktet |
|---|---|
| Naturkatastrofer | Skadevare (malware) |
| Værforhold | Løsepengevirus (ransomware) |
| Menneskelige feil | Hacktivister |
| Tekniske systemfeil | Cyberterrorister |
| Organisatorisk svikt | Kriminalitet som tjeneste (crime-as-a-service) |
| | Sosial manipulering (social hacking) |

Beskyttelsen må bygges ulikt for de ulike truslene. Det finnes ingen «one size fits all», og noen ganger er det sammenhengen mellom truslene som er det farligste.

## Hva er et IKT-system?

Et IKT-system består av **informasjon, tjenester, nett, programvare, maskinvare, databaser og komponenter**, inkludert en mengde terminaler (smarttelefoner, smarte strømmålere, sensorer og aktuatorer). Helheten kalles **IKT-infrastrukturen**, og den har tre lag:

| Lag | Inneholder | Eksempler |
|---|---|---|
| **Tjenester** | Det brukeren faktisk bruker | Navigasjon, chatbot, YouTube, Vipps |
| **Informasjonsinfrastruktur** | Data og informasjon | Kart, språkmodeller, relasjonsdatabaser, matrikkelen |
| **Fysisk infrastruktur** | Nett, regnekraft og lagring | 5G-kjernenett, Amazon og Azure (regnekraft), Dropbox og O365 (lagring) |

Emnet handler altså ikke bare om de fysiske komponentene som kan feile eller angripes, men også om innholdet og informasjonen som brukerne får som tjenester.

!!! example "Eksamen 2022, oppgave 1a: Hva inngår i et IKT-system?"
    Informasjon (informasjonsinfrastruktur), tjenester og fysiske komponenter (nett, regnekraft og lagring).

### Informasjon

Nesten alle organisasjoner er avhengige av informasjon, og den er nesten alltid en svært verdifull eiendel.

**Data vs. informasjon:** data er rådata, ubehandlede tall og tegn. Først når dataene settes i en sammenheng og tolkes, blir de informasjon. Tallet *1939* er data; «andre verdenskrig startet i 1939» er informasjon.

Hvilken informasjon må beskyttes? ISO/IEC 27005 nevner fire typer:

- **Livsviktig informasjon** for at organisasjonen skal kunne utføre oppdraget sitt.
- **Personopplysninger**, slik personvernlovgivningen definerer dem.
- **Strategisk informasjon** som trengs for å nå organisasjonens mål.
- **Kostbar informasjon** som tar lang tid eller koster mye å samle inn, lagre, behandle eller overføre.

Forelesningen legger til en femte: informasjon som er **kritisk for nasjonen**.

### Tjenester

Alle bruker digitale tjenester: sosiale medier, dokumenthåndtering (O365, Google Drive), generativ KI (ChatGPT, Claude, Gemini), videomøter (Teams, Zoom), betaling og bank (nettbank, Vipps, Klarna), lagring (Dropbox, OneDrive), strømming (Netflix, NRK TV), søk (Google, Finn) og offentlige tjenester (Altinn, Kartverket, Helsenorge). Tjenester bruker, lager og leverer informasjon.

Hvilke tjenester må beskyttes? Ifølge ISO/IEC 27005 er det prosesser

- som gjør det umulig å utføre oppdraget hvis de faller bort eller svekkes,
- som inneholder hemmelige prosesser eller egenutviklet teknologi,
- som, hvis de endres, kan påvirke oppdraget sterkt,
- som trengs for å oppfylle kontrakter, lover eller forskrifter.

### MTO-perspektivet

**Menneske – Teknologi – Organisasjon.** Over de tre infrastrukturlagene står **brukerne** og **organisasjonene**. Menneskelige prestasjoner, tekniske systemer og organisatoriske forhold er alle en del av et sikkert og robust IKT-system.

Hvorfor? Fordi en stor del av hendelsene skyldes mennesker og organisering, ikke teknologien alene. Én av fire alvorlige telekomhendelser i 2019 var menneskelige feil, og Facebook-utfallet skyldtes en endring gjort av egne folk. En teknisk perfekt løsning hjelper lite hvis rutinene, kompetansen eller ansvarsfordelingen svikter.

### IKT i kritisk infrastruktur

Nesten alt digitaliseres. IKT er en **muliggjørende teknologi** (enabling technology) for energi, transport, vann, helse, logistikk og maritim sektor. Når digitaliseringen fører IT (informasjonsteknologi) og OT (operasjonell teknologi, altså styring av fysiske prosesser) sammen, kalles det **IT/OT-integrasjon**.

Et **resilient samfunn** (motstandsdyktig samfunn) er et samfunn som klarer å opprettholde de kritiske tjenestene selv under en krise, for eksempel en naturkatastrofe.

## Nettverk som grafer

### Hvem kommuniserer?

Partene i et nett er enten mennesker eller maskiner. Det gir tre kombinasjoner:

| Type | Hvem | Eksempler |
|---|---|---|
| **H2H** | menneske–menneske | Telefonsamtale, videomøte, chat |
| **H2M** | menneske–maskin | Surfe på nett, strømme film, spille |
| **M2M** | maskin–maskin | Overvåking og styring, sensorer, tingenes internett (IoT) |

Det ser enkelt ut fra brukerens side, men i virkeligheten er det mange parter, de bytter hele tiden, og de kan sitte rett ved siden av hverandre eller på andre siden av jorda. Ordet *telekommunikasjon* betyr nettopp kommunikasjon over avstand. Om alle parter kunne snakke direkte med alle, ville det dannet et **fullt nett** (full mesh). I praksis brukes mange av forbindelsene aldri, så det blir et **delvis nett** (partial mesh).

### Grafbegrepet

Et nettverk kan modelleres som en graf \( G = (V, E) \):

- \( V \) er mengden **noder** (vertices).
- \( E \) er mengden **kanter** (edges), hver gitt ved de to endepunktene sine: \( e = \{u, v\} \). Da sier vi at \( u \) og \( v \) er **naboer** (adjacent).

!!! example "Eksempel fra foilene"
    Fire noder og fem kanter:
    \( V = \{v_1, v_2, v_3, v_4\} \), \( E = \{\{v_1,v_2\}, \{v_1,v_4\}, \{v_1,v_3\}, \{v_2,v_3\}, \{v_3,v_4\}\} \).

    ```mermaid
    graph LR
      v1 --- v2
      v1 --- v4
      v1 --- v3
      v2 --- v3
      v3 --- v4
    ```

Nodene kan være mye forskjellig: rutere og basestasjoner i et fysisk nett, eller sluttbrukere, terminaler og innholdsservere i et logisk nett. Kartet over norske basestasjoner og kartet over strømnettet (linjer og trafostasjoner) er begge eksempler på kritisk infrastruktur som kan beskrives som grafer.

### Gjennomgått eksempel: trådløst nett i korridoren

Forelesningen bruker det trådløse nettet i 2. etasje i Elektro A og B: fem basestasjoner og ni mobilterminaler.

1. **Finn den faste strukturen.** Hvordan er basestasjonene koblet sammen? Her danner de en **ring**. Denne delen er ganske statisk.
2. **Legg til terminalene.** Hvilken basestasjon er hver terminal koblet til?
3. **Lag grafen.** Basestasjoner og terminaler blir noder. Kablene mellom basestasjonene og radiolinkene til terminalene blir kanter. Grafen beskriver den *fysiske* strukturen.
4. **Tegn grafen om.** Den omtegnede grafen ser annerledes ut, men har nøyaktig samme struktur.
5. **Se etter kritiske punkter.** Finnes det en flaskehals eller et *single point of failure*?

To grafer med samme struktur kalles **isomorfe**. Formelt er en isomorfi mellom \( G \) og \( H \) en bijeksjon \( f \) mellom nodene slik at \( u \) og \( v \) er naboer i \( G \) hvis og bare hvis \( f(u) \) og \( f(v) \) er naboer i \( H \). Det er en strukturbevarende omdøping av nodene.

### Logiske nett oppå det fysiske

«Nettverk» finnes ikke bare på det fysiske laget. Mellom de samme terminalene kan vi lage helt andre grafer:

- **Sosialt nett:** brukere er koblet sammen hvis de står i hverandres kontaktlister.
- **Klient–tjener:** applikasjoner som bruker samme server.
- **Node-til-node (P2P):** terminalene er likeverdige parter.

I et slikt logisk nett ser man ofte at én node er mye bedre koblet enn de andre. Den er strukturelt viktig, eller **sentral**.

### Sentralitet

Sentralitet måler hvor viktig en node er for strukturen:

| Mål | Hva det måler | Høy verdi betyr |
|---|---|---|
| **Grad** (degree) | Antall naboer | Mange direkte forbindelser |
| **Nærhet** (closeness) | Summen av avstandene til alle andre noder | *Kort* total avstand = sentral |
| **Mellomliggende** (betweenness) | Hvor mange korteste stier mellom andre par som går gjennom noden | Mye trafikk må gjennom her |

!!! example "Regneeksempel"
    ```mermaid
    graph LR
      B --- A
      C --- A
      A --- D
      D --- E
    ```

    | Node | Grad | Sum avstander (nærhet) | Mellomliggende |
    |---|---|---|---|
    | A | 3 | 1+1+1+2 = **5** | **5** (B–C, B–D, B–E, C–D, C–E) |
    | D | 2 | 1+2+2+1 = 6 | 3 (E–A, E–B, E–C) |
    | B | 1 | 1+2+2+3 = 8 | 0 |
    | C | 1 | 8 | 0 |
    | E | 1 | 1+2+3+3 = 9 | 0 |

    A er mest sentral etter alle tre målene. Faller A ut, mister B og C kontakten med resten. A er altså et *single point of failure*.

En node med høy sentralitet er ofte et **single point of failure** eller en flaskehals, og samtidig et attraktivt mål for en angriper. Et kjent eksempel på avstand i en graf er **Bacon-tallet**: hvor mange filmer du er unna skuespilleren Kevin Bacon. Grafteorien kommer tilbake i [Del VI](del-6-grafteori.md), der nærhet også regnes som et normalisert tall, \((n-1)/\sum d\).

## Inn i «den magiske boksen»

For brukeren ser nettet ut som en magisk boks: du kobler deg til, og så når du alle andre. Inni boksen er det mye utstyr med maskinvare, programvare, avansert logikk, kapasitetsgrenser og feil. Oppkobling, nedkobling og trafikkstyring er krevende operasjoner, og alt må ha nok kapasitet, være sikkert og være tilgjengelig når det trengs. Kort sagt må det være **pålitelig** (trustworthy).

### Lagene i nettet

| Del | Topologi | Kjennetegn |
|---|---|---|
| **Aksess** | Trådløs eller kablet aksesslink til aksesspunkt, basestasjon eller aksessruter | Synlig for brukeren; utsatt for støy, kapasitetsmangel, ustabilitet og angrep |
| **Metro/aksessnett** | Ofte **ringer** | Færre lenker per node, lavere kapasitet |
| **Kjernenett** | **Mesh** | Mange lenker per node, høy kapasitet |

Hvorfor ulike topologier? I kjernen samles trafikk fra svært mange brukere, så et utfall rammer mange, og det lønner seg med mange alternative veier. Lenger ut er det færre brukere bak hver lenke, og en ring er en billig måte å få to uavhengige veier til hver node. Valget er en avveining mellom kostnad, kapasitet og hvor store konsekvensene av et utfall blir.

### Logisk og fysisk topologi

En forbindelse mellom to terminaler er **logisk**: TCP- og UDP-sesjonen vet ingenting om hvilken vei pakkene tar inne i nettet. Partene er koblet sammen uten å vite hvordan, og ofte uten å vite hvor den andre parten er.

Inne i nettet kan operatøren sette opp (halv-)permanente **VPN-forbindelser**, for eksempel med **MPLS**, typisk mellom kontorer som trenger garantert ytelse og pålitelighet. Å velge vei for en VPN er vanskelig:

- Valget må ta hensyn til last, kapasitet på lenker og noder, stabilitet, og alle andre VPN-er som er eller skal settes opp.
- Lasten endrer seg raskt, og noder og lenker feiler og repareres, noen ganger raskere enn det går an å flytte VPN-ene.
- Hvordan overbelastning, feil og angrep på en fysisk node slår ut, kan bare forstås hvis man vet hvilke logiske forbindelser som går gjennom den.
- Én operatør kan styre VPN-ene i sitt eget nett. Går forbindelsen gjennom flere operatørers domener, kan den oversikten være umulig å få.

??? example "Netflix: to logiske forbindelser, én felles svakhet"
    To brukere ser Netflix. Det de ikke vet, er at serveren de strømmer fra, er en **cache-server** (del av et innholdsleveringsnett, CDN) som står inne i nettet til deres egen internettleverandør (ISP). Netflix gjør dette for å avlaste sine sentrale servere og korte ned avstanden til kundene, som gir bedre kvalitet.

    Begge de logiske forbindelsene til cache-serveren realiseres som fysiske stier gjennom ISP-ens nett. Hvis stiene deler en lenke eller en node, vil én fysisk feil der ta ned begge.

    **Løsning:** legg forbindelsene på fysisk adskilte stier. Det koster mer kabel og utstyr, så det må vurderes mot hvor store konsekvensene av et felles utfall er.

## Det digitale økosystemet

### Nett av nett

Internett er ikke ett nett, men mange: et **nett av nett** drevet av ulike operatører (ISP-er) og **autonome systemer** (AS). Et autonomt system er en samling IP-adresseprefikser som styres av én administrativ enhet.

Internett ble bygget på **tillit**. Hver operatør betalte for sitt eget nett, alle brukte internettprotokollene for å koble seg sammen, og ingen tok betalt for at andre brukte nettet. Det fantes ingen felles plan for sikkerhet, ytelse eller pålitelighet. På slutten av 1990-tallet ble internett *den* kommunikasjonsløsningen for nesten alle tjenester, fra svært kritiske til ren underholdning, og sterke kommersielle interesser kom inn. Tilliten kan ikke lenger tas for gitt, og et helhetlig design trengs, men det er vanskelig å få til når det ikke ble gjort fra starten.

### Samarbeid og konkurranse samtidig

Operatører og tjenesteleverandører må samarbeide for å knytte sammen brukerne sine, men konkurrerer samtidig om de samme kundene. Derfor vil de ikke, eller får ikke lov til, dele informasjon om nettet sitt: kapasitet, struktur, drift, last, angrep og sårbarheter. Mye av denne informasjonen kan også være kritisk for samfunnet.

Koordineringen skjer i stedet gjennom **SLA-er** og, i IP-nett, gjennom **BGP-ruting** mellom domener, som har begrensede muligheter. Uten detaljert informasjon er det vanskelig eller umulig å optimalisere stabilitet, utnyttelse, vedlikehold og håndtering av angrep på tvers av aktører. All informasjon vil aldri bli delt, men å dele *noe* lønner seg. Hva og hvor mye, finnes det ikke noe klart svar på.

??? example "Reisebestilling gjennom økosystemet"
    ```mermaid
    flowchart LR
      Y["yr.no<br/>sjekk været"] --> F["finn.no<br/>finn hotell"]
      F --> B["booking.com"]
      B --> G["Google Maps<br/>vis beliggenhet"]
      B --> K["Banken<br/>garanti for betaling"]
      R["Reisebyrå"] --> A["Flyselskap"]
      R --> K
    ```

    Én tilsynelatende enkel handling går gjennom mange aktører, og hver av dem er avhengig av sine egne leverandører og nett. Som bruker bør du kjenne til truslene og hvilke verdier som står på spill, og ikke stole blindt på at noen andre har tatt seg av all risiko.

### Nettverk er ikke statiske

Tilstanden i nettet endrer seg hele tiden: lasten svinger, og noder og lenker går ned og kommer opp igjen. Derfor drives nettene i økende grad **delvis autonomt**: nettet tilpasser seg endringer etter faste regler uten manuell inngripen. Risikoen for feil i implementeringen eller konfigurasjonen av reglene er betydelig, og konsekvensene kan bli alvorlige.

Tre situasjoner fra forelesningen:

1. **Én lenke feiler.** Feilen må oppdages, stiene som bruker lenken, må rutes om (hvis det finnes alternativer), lenken må repareres, og opprinnelig ruting gjenopprettes.
2. **Flere noder feiler.** Jo flere elementer som rammes, desto større konsekvens. Flere feil med felles årsak, eller feil som tilfeldigvis inntreffer samtidig, er spesielt alvorlige.
3. **Noder angripes.** En angriper som både har tilgang til ressursene og kjenner strukturen, kan gjennomføre et koordinert angrep med enorme konsekvenser. Derfor kan selve informasjonen om nettets struktur være sensitiv.

Det trengs både **proaktive** og **reaktive** tiltak mot disse truslene.

??? example "Avlytting av en samtale"
    Avlytting betyr å ta en kopi av all informasjon som sendes mellom partene. For å gjøre det trenger man tilgang til de fysiske ressursene i nettet. Tidligere sendte Skype samtaledata direkte mellom partene (P2P). Nå går all lyd og video via en server i skyen, så den som vil avlytte, må få tilgang til trafikken mellom brukeren og skyen.

    Skype (og Teams) er en **OTT-tjeneste** (over the top): tjenesten eier ikke nettene trafikken går over, og kan ikke hindre at noen fysisk kopierer den. Derfor krypteres trafikken. Det beskytter ikke hvis noen kan dekryptere, lovlig eller ulovlig.

## Bruker, tilbyder og SLA

En tjeneste tilbys alltid av en **tilbyder** (provider) og brukes av en **bruker** (user). Tjenesten beskrives av et sett **tjenesteprimitiver** (funksjonene), og kvaliteten (QoS) av et sett parametere. Avtalen mellom dem er en **SLA** (Service Level Agreement).

Én aktør kan ha begge rollene i ulike relasjoner, og har da flere SLA-er. YouTube er tilbyder for deg når du ser en video, men bruker av internettleverandøren som kobler YouTube til nettet.

```mermaid
flowchart LR
  U["Du<br/>(bruker)"] -->|SLA| N["Netflix<br/>(tilbyder og bruker)"]
  N -->|SLA| I["ISP-en din<br/>(tilbyder)"]
  U -->|SLA| I
```

Slik oppstår lange **tillitskjeder** der hver leverandør selv er kunde hos underleverandører. **Digital forsyningskjedesikkerhet** i cyberfysisk infrastruktur er derfor et hett tema: du er aldri sikrere enn det svakeste leddet i kjeden.

## System, komponenter, struktur og tjeneste

Emnet bruker en fast modell (fra PYSE-boka kap. 1). Et **system** består av:

- **Komponenter:** informasjon (tekst, lyd, video, data på disk, data som behandles eller overføres), tjenesteinnhold, programvare og teknisk utstyr som nettelementer, lagring og regnekraft. En komponent kan selv være et system, så modellen gjentar seg rekursivt.
- **Struktur:** hvordan komponentene henger sammen: fysisk og logisk infrastruktur, topologi, hierarki, protokollag og sammensatte bruker–tilbyder-relasjoner.
- **Tjeneste:** funksjonene (tjenesteprimitivene) som tilbys over grensesnittet mellom bruker og tilbyder.

Utviklingen går i samme retning for alle tre:

| Del | Trend |
|---|---|
| Komponenter | Fysisk mindre, større kapasitet, billigere, flere |
| Tjenester | Mer avansert funksjonalitet, allestedsnærværende, mer allsidige |
| Struktur | Mer sammenkoblet, mer innebygd, mer dynamisk, mer kompleks, mer autonom |

## Verdier, hendelser, konsekvenser og trusler

Vi stoler på at tjenestene vi er avhengige av, virker når og der vi trenger dem, og at informasjonen vår håndteres trygt. For å sikre det må vi forstå fire ting:

```mermaid
flowchart LR
  T["Trusler og sårbarheter<br/>(angrep, feil, overlast)"] --> H["Uønskede hendelser"]
  H --> K["Konsekvenser<br/>(utilgjengelig tjeneste, slettet,<br/>ødelagt eller forfalsket informasjon)"]
  K --> V["Verdier<br/>(personvern, etterretning,<br/>immaterielle rettigheter,<br/>innhold, fysiske ressurser)"]
```

Angrep, feil og overlast som inntreffer *samtidig*, gjør driften mye mer krevende enn hver av dem alene.

??? example "Netflix gjennom hele modellen"
    | | Netflix-eksemplet |
    |---|---|
    | **System** | Verdikjeden for levering av Netflix-video |
    | **Komponenter** | Videoinnhold, cache-server, aksessruter, kjerneruter, brukerterminaler, brukerdata |
    | **Struktur** | Nettverkstopologi, videoarkiv merket med metadata (f.eks. brukerpreferanser) |
    | **Tjeneste** | Videostrømming (og innholdscaching, ruting, koding) |
    | **Verdier** | Personvern, høy videokvalitet, videoinnhold, cache-serveren |
    | **Uønskede hendelser** | Ingen forbindelse, forstyrret avspilling, uautorisert kontotilgang, ødelagt innhold |
    | **Konsekvenser** | Video leveres ikke eller er forvrengt, brukere forlater tjenesten, tapte penger, misbruk av profiler |
    | **Trusler** | Angrep, feil, overlast |

### Risiko: sannsynlighet og konsekvens

Risiko har to akser, og hver av dem har sine spørsmål (fra NOU 2015:13):

| Konsekvens | Sannsynlighet |
|---|---|
| Hva er verdien av det som står på spill? | Hvilke trusler og sårbarheter finnes? |
| Hva kan feile, og hva blir virkningen? | Hvor ofte skjer det? |
| Hvor lenge blir noe utilgjengelig? | Hvor sannsynlig er det, selv om det ikke har skjedd ennå? |
| Hvor stor verdi går tapt? | |

Sårbarheter finnes både i selve IKT-systemene (svakheter i design og implementasjon, feilkonfigurasjon) og i samfunnstjenestene som rammes når IKT-systemet svikter. En eksisterende sårbarhet er enten

- **kjent og akseptert:** tiltakene koster mer enn det de beskytter, vurdert mot konsekvens, trussel og verdi, eller
- **ukjent eller feilvurdert:** helt ukjent, undervurdert, misforstått eller dårlig kommunisert.

Mer om dette i [Del V: Risikostyring](del-5-risikostyring.md).

### Hvordan trendene øker risikoen

| Trend | Påvirker |
|---|---|
| Sentralisering, integrasjon | **Konsekvensen** blir større når mye samles på ett sted |
| Kompleksitet, flere systemer, manglende innsikt, manglende styring | **Sannsynligheten** for uønskede hendelser øker |

### Risikokurven: når IKT-støtte gjør det verre

Hendelser med høy sannsynlighet har gjerne små konsekvenser (hverdagsfeil), mens de sjeldne har store konsekvenser. Ny IKT-støtte til drift (bedre overvåking, raskere diagnose, automatisk selvreparasjon) er laget for å redusere **hverdagshendelsene**: de blir sjeldnere og kortere, og det trengs færre folk i den daglige driften.

Men støttesystemet er nok et IKT-system. Det øker kompleksiteten og gjensidige avhengigheter, gir nye feiltyper og kan gjøre systemet **skjørere i kritiske situasjoner**. De sjeldne, store hendelsene kan derfor bli mer sannsynlige, mer omfattende og mer langvarige, fordi

- ingen forstår feilen («vi har ikke sett denne feilen før»), eller
- ingen vet hvem som har ansvaret på tvers av aktører («hvem skal gjøre hva?»).

!!! tip "Konsekvens for bemanning"
    Mindre innsats trengs på hverdagshendelsene, men mer på de kritiske: flytt folk dit, og øk kompetansen til driftspersonellet, slik at de kan forberede seg på det ukjente.

## Kritisk infrastruktur og avhengigheter

### Strømnett og ekomnett: gjensidig avhengige

Tenk deg at strømnettet overvåkes og styres fra en sentral, via det samme kommunikasjonsnettet som før. Styringen av strømnettet er avhengig av at kommunikasjonsnettet virker, og kommunikasjonsnettet er avhengig av strøm. Slike gjensidige avhengigheter blir stadig vanligere, og de gir flere utfordringer:

- **Ulike verdener:** systemene har ulik teknologi, driftstradisjon, regulering, markedsmekanismer og tidshorisont for investeringer.
- **Gjensidig avhengighet:** feil kan gå begge veier.
- **Ukoordinert drift:** samme problem som mellom operatører i økosystemet.
- **Lite informasjonsdeling:** stort behov, men lav evne og vilje til å utveksle detaljer.

(I dag fjernstyres bare en liten del av lavspentnettet nær kundene. Med smarte strømnett, *Smart Grid*, skal dette økes. Det er temaet i øving 1 og 2.)

### Typer avhengigheter

| Type | Betyr | Eksempel |
|---|---|---|
| **Fysisk** | Én infrastruktur trenger en fysisk leveranse fra en annen | Ruteren trenger strøm |
| **Cyber / logisk** | Tilstanden avhenger av informasjon sendt gjennom informasjonsinfrastrukturen | SCADA-systemer som styrer strømnettet; feil i overvåkingsdata gir feil styring |
| **Geografisk** | Elementer ligger fysisk nær hverandre, uten å påvirke hverandre i normal drift | Strømkabel og fiberkabel under samme bro: skade på broen rammer vei, strøm og ekom samtidig |

**SCADA** (Supervisory Control And Data Acquisition) er overvåkings- og styringssystemer i prosessindustri og forsyning. Cyberavhengigheter er relativt nye og er et resultat av datastyringen av infrastrukturene de siste tiårene.

Figuren i foilene (fra IEEE Control Systems Magazine) viser gjensidige avhengigheter mellom sju sektorer. Poenget er at **IKT er vital for alle de andre, og avhengig av alle de andre**.

### Typer feilutvikling

| Feiltype | Hva skjer |
|---|---|
| **Eskalerende feil** | En feil avslører andre, sovende feil som burde vært rettet, og konsekvensene blir større |
| **Kaskadefeil** | En feil i ett system gir feil i et annet, integrert system gjennom en avhengighet |
| **Feilforplantning** | En feil i ett delsystem sprer seg til andre delsystemer |
| **Common mode-feil** | Én årsak gir feil i mange delsystemer samtidig |

### Samfunnskritiske funksjoner

DSB bruker begrepet **samfunnskritiske funksjoner** (noen ganger «kritisk infrastruktur»): det samfunnet må klare å opprettholde til enhver tid. Andre funksjoner er avhengige av disse, så svikt sprer seg. Svikt i strømforsyningen kan for eksempel føre til bortfall av vann og avløp, finansielle tjenester og elektronisk kommunikasjon, og gi store utfordringer for helse og omsorg og for den sentrale krisehåndteringen.

### Ekom i Norge

**Ekom** (elektronisk kommunikasjon) er i ekomloven definert som kommunikasjon som overfører lyd, tekst, bilder eller andre data med elektromagnetiske signaler, i fritt rom eller i kabel. Det finnes flere mer eller mindre uavhengige ekomnett, men de er i større eller mindre grad integrert med hverandre.

| Del | Rolle |
|---|---|
| **Kjernenett** | Trafikk mellom større byer og regioner |
| **Regionalnett** | Trafikk innad i større byer og regioner |
| **Aksessnett** | Kobler utstyret hos brukeren til regionalnettet |
| **Tjenestenett** | Leverer tjenestene |
| **Drifts- og støttesystemer** | IKT-systemer som overvåker og styrer ekomnett og tjenestenett |

**Transportnettet** er kjernenett + regionalnett. Drifts- og støttesystemene er en kritisk del av infrastrukturen og ofte felles for flere funksjoner. Trenden er at funksjonene sentraliseres og styres gjennom ekom, så mange komponenter trenger at nettet virker for selv å virke.

!!! example "DSBs scenario"
    I DSBs analyse angripes sentrale noder i det landsdekkende transportnettet for ekom, slik at transportnettet er ute av drift i **fem dager**. Scenarioet viser hvor mye av samfunnet som henger på noen få sentrale noder.

## Repetisjonsspørsmål

1. Hva inngår i et IKT-system, og hva er de tre lagene i IKT-infrastrukturen?

    ??? success "Fasit"
        Informasjon, tjenester, nett, programvare, maskinvare, databaser og komponenter. Lagene er tjenester, informasjonsinfrastruktur og fysisk infrastruktur (nett, regnekraft og lagring).

2. Hva var årsaken til CrowdStrike-hendelsen, og hvorfor ble konsekvensene så store?

    ??? success "Fasit"
        En feilaktig sikkerhetsoppdatering slapp gjennom fordi verifikasjonsverktøyet hadde en ukjent feil. Den ble rullet ut til millioner av maskiner som leverte kritiske tjenester, og måtte rettes manuelt på hver maskin. Det var ikke et angrep.

3. Hvilken rotårsak dominerte telekomhendelsene i EU i 2019, og hvor stor andel var ondsinnede handlinger?

    ??? success "Fasit"
        Systemfeil (maskinvare- og programvarefeil) stod for over halvparten. Ondsinnede handlinger var bare 5 %.

4. Hva betyr MTO, og hvorfor er perspektivet viktig?

    ??? success "Fasit"
        Menneske–Teknologi–Organisasjon. Sikkerhet og robusthet avhenger av alle tre. Mange hendelser skyldes menneskelige feil eller svikt i organisering, ikke teknologien alene.

5. Hva er forskjellen på grad-, nærhets- og mellomliggende sentralitet?

    ??? success "Fasit"
        Grad er antall naboer. Nærhet er den totale avstanden til alle andre noder (kort avstand = sentral). Mellomliggende er hvor mange korteste stier mellom andre par som går gjennom noden.

6. Hvorfor brukes mesh i kjernenettet og ringer i aksess- og metronettet?

    ??? success "Fasit"
        Kjernen bærer trafikk fra svært mange brukere, så et utfall er alvorlig og mange alternative veier lønner seg. Lenger ut er det færre brukere per lenke, og en ring gir to uavhengige veier til lavere kostnad.

7. Hvilken fysisk feil kan ta ned to logiske forbindelser samtidig, og hva koster det å unngå det?

    ??? success "Fasit"
        En lenke eller node som begge forbindelsenes fysiske stier går gjennom. Løsningen er fysisk adskilte stier, men det krever mer kabel og utstyr, så kostnaden må veies mot konsekvensen.

8. Hvorfor er det vanskelig å drive det digitale økosystemet på en optimal måte?

    ??? success "Fasit"
        Mange aktører må samarbeide og konkurrerer samtidig. De deler lite informasjon om nett, last og sårbarheter, og koordineringen skjer bare gjennom SLA-er og BGP-ruting, som har begrensede muligheter.

9. Forklar rollene bruker og tilbyder med Netflix som eksempel.

    ??? success "Fasit"
        Du er bruker og Netflix er tilbyder av strømmetjenesten. Netflix er samtidig bruker av ISP-en din, som tilbyr nettforbindelsen. Hver relasjon har sin SLA, og til sammen danner de en tillitskjede.

10. Hvorfor kan mer automatisering gi større risiko for de alvorligste hendelsene?

    ??? success "Fasit"
        Støttesystemet reduserer hverdagsfeilene, men øker kompleksiteten og avhengighetene. Sjeldne feil kan da bli større og vanskeligere å forstå og rette, særlig når ingen har sett feilen før eller ansvaret er uklart.

11. Nevn de tre typene avhengigheter mellom infrastrukturer, med et eksempel på hver.

    ??? success "Fasit"
        Fysisk (ruteren trenger strøm), cyber/logisk (SCADA-styring av strømnettet trenger data gjennom ekomnettet) og geografisk (strøm- og fiberkabel under samme bro).

12. Hva er forskjellen på en kaskadefeil og en common mode-feil?

    ??? success "Fasit"
        En kaskadefeil sprer seg fra ett system til et annet gjennom en avhengighet. En common mode-feil er én felles årsak som gir feil i mange delsystemer samtidig.
