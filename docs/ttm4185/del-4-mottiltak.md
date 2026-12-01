# Del IV: Mottiltak

[PDF: pålitelighet](pdf/2026_lectures_part_IV%20Countermeasures.pdf) · [PDF: sikkerhetsmekanismer 1](pdf/2026_lectures_part_IV%20Countermeasures%20-%20L-1.pdf) · [2](pdf/2026_lectures_part_IV%20Countermeasures%20-%20L-2.pdf)

**Kort fortalt:** Del III handlet om hva som kan gå galt. Del IV handler om hva vi kan gjøre med det. Forelesningen er delt i to:

- **Pålitelighet og safety** (Heegaard): de fire midlene for å bygge pålitelige systemer, redundans, hvordan du *regner ut* hvor mye redundans som trengs, gjenoppretting og fail-safe.
- **Sikkerhetsmekanismer** (Tjerand Silde): trusselmodeller, og hvordan kryptografi gir konfidensialitet, integritet, autentisering og ikke-benekting. Gjennomgående eksempel er digital eksamen på NTNU.

Hvilke mottiltak du velger, og hvor sterke de skal være, avgjøres av konsekvensene av det som kan skje. Det er det [risikovurdering](del-5-risikostyring.md) og [grafanalyse](del-6-grafteori.md) skal hjelpe med.

## Del A: Pålitelighet og safety

### De fire midlene

Pålitelighetstreet fra [del II](del-2-taksonomi.md#palitelighetstreet) har en gren med **midler** (means) for å oppnå pålitelighet:

| Middel | Mål | Når |
|---|---|---|
| **Fault prevention / avoidance** (feilunngåelse) | Hindre at feil kommer inn i systemet. Målet er et feilfritt system | Under design og produksjon, og ved skjerming i drift |
| **Fault removal** (feilfjerning) | Redusere antall feil som finnes | Under utvikling og i drift |
| **Fault tolerance** (feiltoleranse) | Feil får skje og gi errors, men ikke failures som brukeren ser | I drift |
| **Fault forecasting** (feilprediksjon) | Anslå hvor mange feil som finnes, og hva de vil føre til | Under hele livsløpet |

Feilunngåelse og feiltoleranse har samme mål: å levere tjenesten selv om det finnes feil i systemet. Et feiltolerant system kan godt gå med redusert ytelse når deler av det har feilet, for eksempel lavere gjennomstrømning eller lengre responstid, men tjenesten virker.

```mermaid
flowchart LR
  F["Fault"] -->|"feilunngåelse:<br/>hindre at den oppstår"| E["Error"]
  E -->|"feiltoleranse:<br/>hindre at den når brukeren"| X["Failure"]
```

Typene fault (fysiske, transiente, intermitterende, designfeil, interaksjonsfeil og miljøfeil) er beskrevet i [del III](del-3-trusler.md#typer-fault).

### Feilunngåelse

- Ingen feil introduseres under design og implementasjon.
- Systemet **skjermes** i drift, slik at elektromagnetisk støy, støv og fuktighet ikke kan forstyrre det.
- Bruk **velprøvde design og komponenter**, nøye produksjon og *derating* (å bruke komponenter godt under maksimal belastning).
- Alle operasjoner styres av strenge **kvalitetssikringsprosesser**.
- **Programvarediversitet** (N-versjonsprogrammering): flere team lager samme funksjon uavhengig av hverandre.

Likevel slipper feil gjennom. CrowdStrike-hendelsen fra [del I](del-1-komplekse-systemer.md#crowdstrike-2024) er et eksempel. Foilene viser også en liten funksjon som regner ut vekslepenger, men ganger svaret med 1,01. Koden kompilerer, kjører og gir et svar som ser riktig ut. Slike feil i *spesifikasjonen* eller *logikken* er vanskelige å fange med testing.

!!! example "Eksamen 2021, oppgave 20: Feilunngåelse og feiltoleranse i ADS-B"
    **Feilunngåelse:** korte meldinger (112 bit) for å unngå forstyrrelser med eksisterende protokoller, strenge krav til all programvare i luftfart (for eksempel ED-12-standarden for transponderprogramvare), og fysisk beskyttelse fordi transponderne står i cockpit.

    **Feiltoleranse:** meldingene har en CRC som oppdager bitfeil. Meldingene sendes dessuten så ofte at det ikke gjør noe om én forsvinner.

### Feilfjerning

| Fase | Steg |
|---|---|
| **Under utvikling** | **Verifikasjon** (oppfyller systemet kravene?), så **diagnose** (hvilken feil hindrer det?) og **retting** |
| **I drift** | **Korrigerende vedlikehold:** etter at feilen har skjedd, for å få systemet raskt i drift igjen. **Forebyggende vedlikehold:** deler byttes eller justeres *før* de feiler, for å hindre slitasjefeil |

!!! warning "Flere fjernede feil gir ikke nødvendigvis tilsvarende bedre pålitelighet"
    Fjerner du X % av feilene, blir ikke påliteligheten X % bedre. Mange feil ligger i kode som sjelden kjøres og som brukerne aldri treffer. Å fjerne dem endrer ikke hvor pålitelig systemet *oppleves*.

### Feiltoleranse og redundans

Feiltoleranse oppnås med **redundans**: ressurser ut over det som trengs i normal drift. Det finnes fire typer, og de kan kombineres:

| Redundans i … | Hva legges til | Eksempel |
|---|---|---|
| **Maskinvare** | Ekstra utstyr | Ekstra rutere, doble kabler |
| **Programvare** | Ekstra programvare som oppdager og håndterer feil | Feilhåndterings- og driftsprogramvare |
| **Informasjon** | Ekstra informasjon | Feiloppdagende og feilrettende koder (CRC) |
| **Tid** | Ekstra tid | Sende pakker på nytt (TCP), sammenligne parallelle resultater |

**Redundans i nett** kan være:

- **Node- og lenkeredundans:** flere rutere, svitsjer og lenker. Kjernenettet har mest, fordi mest trafikk og mest kritiske tjenester går der.
- **Stiredundans:** flere ende-til-ende-stier som ikke deler noder eller lenker (node- eller lenkedisjunkte).
- **Protokollredundans:** ekstra programvare, informasjon eller tid, som TCP og feilrettende koder.
- **Replikert lagring:** for eksempel RAID-disker.
- **Replikerte programvareinstanser:** virtualisering, med eller uten at kopiene står på forskjellig fysisk maskinvare.
- **Leverandørdiversitet:** utstyr fra flere leverandører, av hensyn til geopolitikk (suverenitet), kostnad og kvalitet.

**Konfigurasjoner:**

| Notasjon | Betyr |
|---|---|
| **N+1** | Hver komponent har én uavhengig reserve |
| **1+1** | To aktive komponenter deler lasten, men hver er dimensjonert til å bære all last alene |
| **1:1** | Én komponent er aktiv, den andre står i reserve (standby) |

### Modulær redundans og standby-redundans

**Modulær redundans:** systemet kopieres til flere identiske, samtidig aktive delsystemer. Alle får samme forespørsel og leverer samme tjeneste, og det er ikke bestemt på forhånd hvem som leverer svaret.

Det vanligste er **TMR** (Triple Modular Redundancy): tre moduler regner ut svaret, og en **flertallsvelger** (voter) velger svaret flest moduler er enige om.

```mermaid
flowchart LR
  I["Input"] --> M1["Modul 1"] & M2["Modul 2"] & M3["Modul 3"]
  M1 & M2 & M3 --> V{"Flertalls-<br/>velger"}
  V --> R["Resultat"]
```

| Moduler som feiler | Resultat |
|---|---|
| Ingen | Riktig |
| Én | Fortsatt riktig: de to andre er enige og overstemmer den feile |
| To | Feil: flertallet er feil |

??? question "Hvorfor trengs tre moduler? Hvorfor holder ikke to?"
    Med to moduler oppdager du at de er uenige, men du vet ikke *hvem* som har rett. To moduler gir altså feildeteksjon, men ikke feilmaskering. Med tre kan flertallet avgjøre. Flykontrolldatamaskinen i Boeing 777 bruker en tre ganger tredoblet arkitektur.

**Standby-redundans** («backup»-redundans): to eller flere kopier, men bare én er aktiv om gangen. De andre overtar hvis den aktive feiler.

| Variant | Har reservekopien systemtilstanden? | Overtakelse |
|---|---|---|
| **Kald og lunken standby** | Nei | Treg: må starte og bygge opp tilstanden |
| **Synkron og varm standby** (hot) | Ja, oppdatert eller nesten oppdatert | Rask |
| **Lastdeling** | Delvis: kopiene deler deler av tilstanden | Rask, men hver kopi har mer å gjøre |

### Problemer med redundans

- **Det er dyrt**, og det er vanskelig å vite hvor grensen skal gå. Det er som en forsikring.
- **Mer kompleksitet:** mer redundans og automatisering gir flere ting som kan feile, og større sjanse for menneskelige feil.
- **Er feilene virkelig uavhengige?** Kabler i samme grøft, fiber i samme kabel og tordenvær som rammer flere komponenter samtidig gjør redundansen mindre verdt enn regnestykket sier.
- **Finnes det virkelig ikke noe single point of failure igjen?**

### Hvor mye redundans trengs? Pålitelighetsblokkdiagram

For å sammenligne løsninger må vi **regne**. Et **pålitelighetsblokkdiagram** (RBD) viser hvordan komponentene må virke for at systemet skal virke. Hver blokk er en komponent med en tilgjengelighet \(A_i\).

**Litt sannsynlighet først (terningeksempel):**

- Sannsynligheten for å få en sekser er \(P(x) = 1/6\). Sannsynligheten for at det *ikke* skjer, er \(1 - P(x) = 5/6\).
- For to uavhengige hendelser er sannsynligheten for at *begge* skjer, produktet: \(P(x)P(y)\).
- Sannsynligheten for at x og y *ikke begge* skjer, er \(1 - P(x)P(y)\). En vanlig feil er å regne \((1-P(x))(1-P(y))\), men det er sannsynligheten for at *ingen* av dem skjer.

| Struktur | Krav | Formel |
|---|---|---|
| **Serie** | Alle må virke | \(A = \prod_{i=1}^{n} A_i\) |
| **Parallell** | Minst én må virke | \(A = 1 - \prod_{i=1}^{n} (1 - A_i)\) |

Utilgjengeligheten til en parallellstruktur er sannsynligheten for at *alle* har feilet: \(U = \prod U_i\), der \(U_i = 1 - A_i\).

!!! warning "Tre forutsetninger som må holde"
    1. Hver komponent **feiler uavhengig** av de andre.
    2. Hver komponent **repareres uavhengig** av de andre (for eksempel nok reparatører).
    3. Systemet **oppfører seg som forventet**: feil forplanter seg ikke fra én komponent til en annen.

    I virkeligheten brytes de ofte, for eksempel av kabler i samme grøft. Da gir regnestykket et for optimistisk tall.

### Regneeksempel: hvilket nett velger vi?

Hver ruter har \(A_r = 0{,}99\), og hver lenke har \(A_l = 0{,}995\). Kravet er at forbindelsen mellom to maskiner skal ha tilgjengelighet minst 0,99.

**Nett A:** lenke – ruter – lenke i serie.

\[
A_A = 0{,}995 \cdot 0{,}99 \cdot 0{,}995 \approx 0{,}98012
\]

Under kravet.

**Nett B:** to kopier av nett A i parallell.

\[
A_B = 1 - (1 - A_A)^2 = 1 - (1 - 0{,}98012)^2 \approx 0{,}999605
\]

Over kravet.

**Nett C:** to stier i parallell. Den ene går via én ruter og to lenker. Den andre går via to rutere og tre lenker.

\[
A_C = 1 - (1 - A_l^2 A_r)(1 - A_l^3 A_r^2) \approx 1 - (1 - 0{,}9801)(1 - 0{,}9655) \approx 0{,}999314
\]

Over kravet, men litt dårligere enn B, fordi den ene stien er lengre og har flere komponenter i serie.

```mermaid
flowchart LR
  subgraph C["Nett C"]
    direction LR
    PC1["PC"] --- R1["Ruter"] --- PC2["PC"]
    PC1 --- R2["Ruter"] --- R3["Ruter"] --- PC2
  end
```

### Hvor mye gir hver ekstra lenke?

Én lenke med \(A_l = 0{,}995\):

| Antall lenker i parallell | Tilgjengelighet | Nedetid per år |
|---|---|---|
| 1 | 0,995 | ca. 44 timer |
| 2 | \(1 - 0{,}005^2 = 0{,}999975\) | ca. 13 minutter |
| 3 | \(1 - 0{,}005^3 = 0{,}999999875\) | ca. 4 sekunder |

Hver ekstra lenke gir mindre og mindre. Og tallene gjelder **bare** hvis lenkene feiler og repareres uavhengig. Ligger de i samme grøft, er de ikke uavhengige.

!!! example "Eksamen 2022, oppgave 14: Tampnetts nett"
    Rutere har \(A = 0{,}99\), kabler \(A = 0{,}999\). Forbindelsen Stavanger–Stockholm består av tre parallelle stier mellom Stavanger og Oslo, i serie med ruterne i Stavanger, Oslo og Stockholm og kabelen mellom Oslo og Stockholm:

    \[
    A = 0{,}99^3 \cdot 0{,}999 \cdot \big[1 - (1 - 0{,}999^4 \cdot 0{,}99^3)(1 - 0{,}999)(1 - 0{,}999^3 \cdot 0{,}99^2)\big] \approx 0{,}969
    \]

    **Single points of failure:** komponentene som ligger i serie med alle stiene, altså de tre ruterne (Stavanger, Oslo og Stockholm) og kabelen mellom Oslo og Stockholm. Se også [formelsiden](formler.md#tilgjengelighet-i-serie-og-parallell).

Mer komplekse nett, der stiene deler komponenter, kan ikke regnes ut med bare serie og parallell. Det kommer ikke på eksamen i dette emnet, men læres i TTM4110.

### Gjenoppretting etter feil

Feiltoleranse hindrer at feil når brukeren. Men noen feil kommer gjennom likevel, og da trengs **beredskaps- og katastrofeplaner** (contingency and disaster recovery). Gjenoppretting har fire faser:

```mermaid
flowchart LR
  D["1 Deteksjon<br/>Hvordan får vi vite<br/>at noe er galt?"] --> L["2 Lokalisering<br/>Hvor er feilen?"]
  L --> I["3 Isolering<br/>Hindre mer skade"]
  I --> R["4 Reparasjon og<br/>gjenoppretting"]
```

Ikke alle fasene trengs i alle situasjoner. I strømnettet kalles dette **FLISR** (Fault Location, Isolation and Service Restoration).

To mål styrer valget av strategi:

| Mål | Betyr |
|---|---|
| **RTO** (Recovery Time Objective) | Hvor lang **nedetid** tåler vi? |
| **RPO** (Recovery Point Objective) | Hvor mye **datatap** tåler vi, målt i tid tilbake? |

??? example "Database: kontinuerlig replikering eller nattlig backup?"
    En bedrift tåler 15 minutter nedetid (RTO) og 10 minutters datatap (RPO). Skal den

    1. replikere databasen kontinuerlig til en annen maskin, eller
    2. ta backup hver natt og kopiere transaksjonsloggene til en annen maskin?

    Nattlig backup alene ville gitt opptil et døgns datatap. Med transaksjonslogger kan dataene gjenopprettes, men det tar tid å laste inn backup og spille av loggene, så det kan bli vanskelig å holde 15 minutter. Kontinuerlig replikering gir rask overtakelse og lite datatap. Svaret avhenger av om målet er sjeldnere stans (høyere MTBF) eller raskere gjenoppretting.

### Fail-safe: når safety er målet

For safety er det viktigste ikke at tjenesten alltid virker, men at feil ikke blir **katastrofale**. En **fail-safe**-design sørger for at feil blir harmløse (*benign failures*).

| System | Fail-safe-oppførsel |
|---|---|
| Jernbanesignal | Alle tog stopper når en feil oppdages |
| Trafikklys | En overvåkingsenhet oppdager motstridende signaler og går over til blinkende gult |
| Prosessor | Slår av maskinen hvis kjølingen svikter og temperaturen blir kritisk |

Fly er motsatt av tog: et fly kan ikke bare stoppe, så der finnes det ingen trygg tilstand å falle tilbake til. Derfor brukes massiv feiltoleranse i stedet. Se også [del II](del-2-taksonomi.md#barrierer-og-fail-safe).

## Del B: Sikkerhetsmekanismer

### Trusselmodellen kommer først

**Sikkerhet** er beskyttelse av verdier mot skade fra **bevisste handlinger** fra motstandere. Safety beskytter mot utilsiktet skade. Sikkerhet er aldri absolutt: den er relativ til en **trusselmodell**, og den koster.

En trusselmodell svarer på hvem vi beskytter oss mot og hva de kan gjøre. Den er også et økonomisk spørsmål: ikke betal for beskyttelse mot angripere du ikke har, og ikke spar på beskyttelsen mot dem du har.

??? example "SecureDrop sin trusselmodell"
    SecureDrop lar varslere dele dokumenter anonymt med journalister. Trusselmodellen svarer på seks spørsmål:

    1. **Brukere:** hvem bruker systemet, og hva får de gjøre?
    2. **Motstandere:** stater, politi og etterretning, store selskaper og internettleverandører, alle som tar serverne fysisk, og en global passiv angriper som ser all trafikk.
    3. **Komponenter:** hva består systemet av?
    4. **Antakelser:** kilden handler i god tro, journalistens maskin er ikke infisert, Tor og Tails virker som de skal, og journalistens tofaktorenhet er ikke kompromittert.
    5. **Kompromittering:** hva skjer hvis én del blir kompromittert?
    6. **Konsekvens:** hvilken skade kan de ulike angriperne gjøre?

    Sikkerheten holder bare så langt antakelsene holder. Trusselmodellen gjør antakelsene synlige.

**Gjennomgående eksempel: digital eksamen.** Studentene skriver på egne maskiner, svarene lagres i Inspera, og mange parter er involvert: studenter, eksamensvakter, sensorer, eksamenskontoret og leverandøren. Det står mye på spill: karakterer, vitnemål og personopplysninger for tusenvis av studenter samtidig.

| Begrep | Betyr | Digital eksamen |
|---|---|---|
| **Verdi** | Noe som har verdi | Oppgaver, besvarelser, karakterer |
| **Trussel** | Mulig årsak til skade | En student som vil jukse, løsepengevirus |
| **Sårbarhet** | En svakhet som kan utnyttes | Oppgavene ligger på en åpen delt disk |
| **Angrep** | Å utnytte en sårbarhet | Kopiere oppgavene på forhånd |
| **Sikkerhetsmekanisme** | Reduserer risikoen | Kryptering, tilgangskontroll, backup |
| **Risiko** | Sannsynlighet × konsekvens | Høy hvis mange kan nå disken |

### Tre typer mottiltak

| Administrative | Fysiske | Tekniske |
|---|---|---|
| Sikkerhetspolicyer | Låste dører | Brannmurer |
| Opplæring i sikkerhetsbevissthet | Gjerder | Antivirus |
| Firøyneprinsippet | Kameraer | Kryptografi |
| Oversikt over enheter og programvare | Alarmer | Backup |
| Få administratorkontoer | Vakter | Segmenterte nett |
| Hendelseshåndtering | | Inntrengingsdeteksjon |
| Nøye rekruttering | | Spamfiltre |

**Standarder:** ISO/IEC 27002 gir organisatoriske, menneskelige, fysiske og teknologiske kontroller. **NSMs grunnprinsipper for IKT-sikkerhet** har fire kategorier:

1. Identifisere og kartlegge
2. Beskytte og opprettholde
3. Oppdage
4. Håndtere og gjenopprette

### Egenskapene kan komme i konflikt

- **Konfidensialitet mot tilgjengelighet:** kryptert data er utilgjengelig hvis nøkkelen mangler. Israpporter til skip skal heller være tilgjengelige enn hemmelige (eksamen 2022, oppgave 6).
- **Ikke-benekting mot anonymitet:** noen ganger er det viktigere at en melding *ikke* kan knyttes til en person, for eksempel for kilder og varslere.
- **På digital eksamen:** sensor skal ikke vite hvem som skrev besvarelsen (anonym sensur med kandidatnummer), men systemet må kunne bevise hvem som leverte hva og når.

### Kryptografi: verktøyet vårt

**Kryptografi** er læren om teknikker for sikker kommunikasjon når det finnes motstandere. Moderne kryptografi er mye mer enn kryptering: nøkkelutveksling, nullkunnskapsbevis, homomorf kryptering (regne på kryptert data) og flerpartsberegning.

??? info "Kort historikk"
    | År | Hendelse |
    |---|---|
    | 600–500 f.Kr. | Atbash (A↔Z, B↔Y …) og skytale (strimmel viklet rundt en stav) |
    | 800-tallet | Al-Kindi beskriver frekvensanalyse, det første kjente kryptoanalyseverktøyet |
    | 1883 | Kerckhoffs' prinsipp |
    | 1917 | Vernam kombinerer melding og nøkkel med XOR: engangsnøkkelen (one-time pad) |
    | 1932–1945 | Enigma knekkes, først av polske kryptologer, så ved Bletchley Park (Turing og Welchman) |
    | 1949 | Shannon viser at engangsnøkkelen gir perfekt hemmelighold, men bare med nøkkel minst like lang som meldingen |
    | 1976–77 | Diffie–Hellman (nøkkelutveksling) og RSA |
    | 1980-tallet | Bevisbar sikkerhet |

### Fire byggeklosser

```mermaid
flowchart TB
  subgraph S["Symmetrisk: én delt nøkkel k"]
    direction LR
    A1["Alice: ct = Enc(k, m)"] -->|ct| B1["Bob: m = Dec(k, ct)"]
  end
  subgraph AS["Asymmetrisk: nøkkelpar"]
    direction LR
    A2["Alice: ct = Enc(pk_B, m)"] -->|ct| B2["Bob: m = Dec(sk_B, ct)"]
  end
```

| Mekanisme | Avsender bruker | Mottaker bruker | Gir |
|---|---|---|---|
| **Symmetrisk kryptering** | Delt nøkkel \(k\) | Delt nøkkel \(k\) | Konfidensialitet |
| **Asymmetrisk kryptering** | Mottakerens **offentlige** nøkkel | Egen **hemmelige** nøkkel | Konfidensialitet |
| **Digital signatur** | Egen **hemmelige** nøkkel | Avsenderens **offentlige** nøkkel | Integritet, autentisitet, ikke-benekting |
| **MAC** (meldingsautentiseringskode) | Delt nøkkel \(k\) | Delt nøkkel \(k\) | Integritet, autentisitet |

!!! tip "Huskeregel"
    Begge de asymmetriske verktøyene bruker et nøkkelpar, men rollene er snudd: for å **kryptere** bruker avsenderen den **offentlige** nøkkelen, for å **signere** bruker avsenderen den **hemmelige**.

### Konfidensialitet

**Konfidensialitet** er å bevare autoriserte begrensninger på tilgang og utlevering. Det handler ikke om å holde informasjon hemmelig for alle, men om å dele den med de riktige. Den vanligste løsningen er kryptering.

| | Symmetrisk (f.eks. AES) | Asymmetrisk (f.eks. RSA, Diffie–Hellman) |
|---|---|---|
| **Sikkerhet** | Svært godt studert, høy tillit | Bygger på at matematiske problemer er vanskelige (faktorisering, diskret logaritme). Det kan ikke bevises, bare testes med kryptoanalyse |
| **Fart og størrelse** | Rask, små nøkler (128 eller 256 bit), chiffertekst nesten like stor som meldingen. Passer for små enheter | Tregere, større nøkler og chiffertekster |
| **Nøkkelutveksling** | Vanskelig: nøkkelen må overføres sikkert, og en lekket nøkkel er vanskelig å trekke tilbake | Enkelt: slå opp mottakerens offentlige nøkkel |
| **Skalerbarhet** | Dårlig: hvert par trenger egen nøkkel, \(\binom{n}{2} = \frac{n(n-1)}{2}\) nøkler. 100 brukere trenger 4950 nøkler | God: ett nøkkelpar per deltaker. 100 brukere trenger 100 nøkkelpar |
| **Brukes til** | Mange meldinger, få parter, fart er viktig: trådløse nett, strømming, diskkryptering | Når nøkler ikke kan utveksles på forhånd, mange parter |

**Hybrid kryptering** gir det beste fra begge: asymmetrisk kryptografi brukes til å bli enige om en hemmelig nøkkel \(k\), og så brukes rask symmetrisk kryptering til selve kommunikasjonen. TLS, PGP og Signal virker alle slik.

### Kvantedatamaskiner

- En stor nok kvantedatamaskin kan faktorisere og løse diskrete logaritmer effektivt (**Shors algoritme**). Da blir **RSA og Diffie–Hellman usikre**.
- **Symmetrisk kryptering rammes mye mindre.** Grovers algoritme gir bare en kvadratrot-forbedring, så AES med 256-bits nøkler er fortsatt sikker.
- **Harvest now, decrypt later:** en angriper kan lagre kryptert trafikk i dag og dekryptere den når kvantedatamaskinen finnes. Data som må være hemmelige i mange år, er altså i fare allerede nå.
- **Overgangen har startet:** NIST standardiserte de første kvantesikre algoritmene i 2024 (ML-KEM for nøkkelutveksling, ML-DSA og SLH-DSA for signaturer). EUs veikart: oversikt innen 2026, høyrisikosystemer over innen 2030, mest mulig innen 2035.

### Kryptering gir ikke integritet

Med en engangsnøkkel eller et strømchiffer (XOR med en pseudotilfeldig nøkkelstrøm) vil det å snu en bit i chifferteksten snu den samme biten i klarteksten, uten at mottakeren merker det. Kryptering alene gir altså **ikke** integritet eller autentisering.

**Autentisert kryptering** (AEAD), for eksempel AES-GCM og ChaCha20-Poly1305, gir konfidensialitet, integritet og autentisering i én operasjon, og er standardvalget i moderne protokoller.

### Kerckhoffs' prinsipp og nøkkelreglene

> Et kryptosystem skal være sikkert selv om alt om det, unntatt nøkkelen, er kjent. (Kerckhoffs, 1883)

Offentlige algoritmer blir gransket av mange. Hemmelige algoritmer knekkes ofte når de lekker. All hemmeligheten skal ligge i nøkkelen.

**De fem gylne reglene for nøkler:**

1. Hold den hemmelige nøkkelen hemmelig.
2. Beskytt nøkkelen mot endring.
3. Bruk riktig nøkkellengde for algoritmen.
4. Lag nøkkelen med en god kilde til tilfeldighet.
5. Distribuer nøkkelen sikkert.

Eksamen 2021, oppgave 12, spurte hvilke av reglene artikkelen om ADS-B dekket. Svaret var «hold nøkkelen hemmelig» og «distribuer nøkkelen sikkert».

### Integritet

**Integritet** er beskyttelse mot uautorisert endring eller sletting. Vi kan sjelden hindre at noen endrer bits på vei gjennom nettet. Målet er å **oppdage eller rette** endringene.

| Hvordan integritet går tapt | Mottiltak |
|---|---|
| Serveren som lagrer dataene, krasjer | Backup |
| Feil ved lagring, sending eller henting | Feilrettende koder |
| Dataene endres med vilje | MAC og digitale signaturer |
| Dataene slettes med vilje | Backup |

**Feilrettende koder** legger til redundans, slik at riktig melding kan gjenskapes selv om noen bits endres. Eksempel: send hver bit fem ganger (00000 eller 11111) og ta flertallet. Da tåles to feil: 01001 → 0, 11010 → 1. Brukes overalt: mobilnett, Wi-Fi, harddisker, QR-koder og romkommunikasjon.

!!! warning "Tre advarsler om feilrettende koder"
    1. De beskytter **bare mot tilfeldige feil**. En angriper kan endre meldingen og kode den på nytt. Det er nøyaktig ADS-B-paradokset med CRC fra eksamen 2021.
    2. De er **ikke kryptering**: alle som kjenner koden, kan dekode.
    3. Integriteten er **ikke garantert**: endres tre av fem bits, dekodes meldingen feil.

**Hashfunksjoner** (for eksempel SHA-256) lager et kort, fast «fingeravtrykk» av en melding av vilkårlig lengde. En liten endring i meldingen gir et helt annet fingeravtrykk.

| Egenskap | Betyr |
|---|---|
| **Preimage resistance** (enveis) | Gitt \(h\), vanskelig å finne \(m\) slik at \(H(m) = h\) |
| **Second-preimage resistance** | Gitt \(m\), vanskelig å finne en annen \(m'\) med samme hash |
| **Kollisjonsresistens** | Vanskelig å finne *noe som helst* par \(m \neq m'\) med samme hash |

Kollisjoner finnes alltid (uendelig mange meldinger, endelig mange hashverdier), men de skal være umulige å finne i praksis. Det er funnet kollisjoner for MD5 og SHA-1, så bruk SHA-2 eller SHA-3.

!!! warning "Hash alene beskytter ikke mot en angriper"
    En hash bruker ingen nøkkel, så **alle kan regne den ut**. En aktiv angriper kan bytte ut både meldingen og hashen. Hash gir derfor integritet bare hvis hashen kommer gjennom en kanal vi stoler på. Hash er heller ikke kryptering, men små meldingsrom (fødselsnumre, svake passord) kan gjettes.

??? question "Sjekksummen på en nedlastingsside: hva beskytter den mot?"
    Den oppdager feil under nedlastingen og en ødelagt kopi på et speil. Den beskytter **ikke** mot en angriper som kontrollerer serveren, for da kan han bytte både filen og sjekksummen. Signerte filer løser det.

**MAC** (Message Authentication Code) tar en hemmelig nøkkel i tillegg til meldingen: \(t = \text{MAC}(k, m)\). Bare den som har \(k\), kan lage en gyldig \(t\), så MAC-en autentiserer også avsenderen. Eksempler: HMAC-SHA256 og Poly1305.

- En MAC **skjuler ikke** meldingen, så den gir ikke konfidensialitet.
- Både avsender og mottaker har nøkkelen, så den gir **ikke ikke-benekting**: mottakeren kunne selv ha laget MAC-en.

For å få konfidensialitet, integritet og autentisering sammen er **encrypt-then-MAC** anbefalt (krypter, og lag MAC av chifferteksten). MAC-then-encrypt har gitt mange angrep i praksis, blant annet på eldre TLS. I dag foretrekkes AEAD.

### Tilgjengelighet

I sikkerhet betyr tilgjengelighet beskyttelse mot **uautorisert avbrudd**, altså angrep, ikke tilfeldige feil (se [del II](del-2-taksonomi.md#security-og-dependability-blikket-pa-tilgjengelighet)).

| Angrep | Hva skjer |
|---|---|
| **Tjenestenekt** (DoS, DDoS) | Systemet overbelastes med kunstig trafikk, i DDoS fra tusenvis av kaprede maskiner |
| **Løsepengevirus** (ransomware) | Angriperen krypterer dataene og krever løsepenger for nøkkelen. Ofte stjeles dataene også, med trussel om publisering |

**Eksempler fra Norge:**

- **Norsk Hydro, mars 2019:** løsepengeviruset LockerGoga tok ned store deler av IT-systemene. Hydro betalte ikke, gikk over til manuell drift flere steder og gjenopprettet fra backup.
- **Østre Toten kommune, januar 2021:** løsepengevirus tok ned kommunens IT-systemer, og data om innbyggere og ansatte ble senere publisert. Datatilsynet ga kommunen 4 millioner kroner i bot for mangelfull sikkerhet.
- **Juni 2022:** tjenestenektangrep tok ned nettsidene til flere offentlige og private virksomheter. NSM pekte på en prorussisk kriminell gruppe.

| Mot tjenestenekt | Mot løsepengevirus |
|---|---|
| Brannmurer og filtrering av mistenkelig trafikk | Backup som angriperen **ikke kan nå** |
| Redundans: flere servere og datasentre | Segmenterte nett |
| DDoS-beskyttelsestjenester og begrensning av trafikk (rate limiting) | Øvde gjenopprettingsplaner |

I motsetning til konfidensialitet og integritet finnes det ingen ferdig standardløsning for tilgjengelighet, slik kryptering og MAC er for de andre.

??? question "Løsepengevirus midt i eksamensperioden: hva ville begrenset skaden?"
    Etter NSMs fire kategorier: **identifisere** (oversikt over systemer og avhengigheter), **beskytte** (segmentering, oppdateringer, flerfaktorautentisering), **oppdage** (overvåking av uvanlig aktivitet), **håndtere og gjenopprette** (frakoblet backup, øvde planer, og en reserveløsning som papireksamen).

### Autentisering

**Identifisering** er å si hvem du er. **Autentisering** er å bevise det.

| Faktor | Eksempler |
|---|---|
| Noe du **vet** | Passord, PIN, avtalt kodeord |
| Noe du **har** | Kodebrikke, SIM-kort, telefon |
| Noe du **er** | Fingeravtrykk, iris, ansikt |

**Flerfaktorautentisering** krever faktorer fra minst **to forskjellige kategorier**. BankID og Feide kombinerer noe du har (app eller telefon) med noe du vet (passord). To passord er *ikke* flerfaktor, og heller ikke passord og PIN: begge er noe du vet.

**Passord** er det vanligste, men folk velger lette passord, skriver dem ned og gjenbruker dem. God praksis:

- Lagre en **saltet hash** med en treg passordhash (Argon2, scrypt, bcrypt), aldri klartekst og aldri kryptert slik at det kan gjenskapes.
- Avvis vanlige og lekkede passord, og krev lange passord.
- Anbefal passordbehandler og unike passord.
- Bytt kompromitterte passord raskt, og begrens antall innloggingsforsøk.

**Biometri** er vanskeligere å stjele, knyttet til personen og ingenting å huske. Men det kan kopieres (bilder i høy oppløsning kan lure irisskannere, fingeravtrykk kan hentes fra bilder), og det kan **ikke byttes** når det er kompromittert.

**Passnøkler** (passkeys, FIDO2/WebAuthn) er innlogging uten passord:

```mermaid
sequenceDiagram
  participant D as Deg (enhet med sk)
  participant W as Nettstedet (har pk)
  W->>D: 1. Tilfeldig utfordring c
  Note over D: 2. Lås opp med fingeravtrykk eller PIN
  D->>W: 3. σ = Sign(sk, c ∥ nettstedsadresse)
  Note over W: 4. Verifiser σ med pk
```

Nettstedet lagrer bare den offentlige nøkkelen, og den hemmelige forlater aldri enheten. Fordi signaturen er knyttet til **den ekte adressen**, virker ikke phishing: på en falsk Feide-side kan du taste inn passord og SMS-kode, som angriperen sender videre, men en passnøkkel lager ingen gyldig signatur for den falske adressen.

### Offentlig nøkkelinfrastruktur (PKI)

Bare den som har signeringsnøkkelen, kan lage en gyldig signatur. Men hvordan vet vi at en offentlig nøkkel virkelig tilhører den personen? Nøkkelservere for PGP lar hvem som helst laste opp en nøkkel i ditt navn. Løsningen er en **PKI** med **sertifikatutstedere** (CA):

```mermaid
sequenceDiagram
  participant A as Alice
  participant CA as Sertifikatutsteder
  participant K as Nøkkelkatalog
  participant B as Bob
  A->>CA: 1. pk_A
  Note over CA: 2. Sjekker at Alice er Alice
  CA->>A: 3. cert_A (signert av CA)
  A->>K: 4. Publiser pk_A og cert_A
  B->>K: 5. Last ned pk_A og cert_A
  Note over B: 6. Verifiser cert_A med pk_CA
  B->>A: 7. Krypterte meldinger til Alice
```

Hele systemet bygger på **tillit til CA-en**.

**X.509-sertifikater** (brukt i TLS) inneholder: hvem nøkkelen tilhører (subject), hvem som utstedte sertifikatet (issuer), gyldighetsperiode, den offentlige nøkkelen, signaturalgoritmen og CA-ens signatur.

**Nøkkelhåndtering i praksis:**

- Hemmelige nøkler hos CA-er, banker og skyleverandører ligger i **HSM-er** (hardware security modules) som aldri slipper dem ut.
- **Roter nøkler** jevnlig, så en lekket nøkkel gjør mindre skade.
- **Trekk tilbake** sertifikater for lekkede nøkler (CRL eller OCSP).
- **Kortere levetid:** maksimal levetid for TLS-sertifikater har gått fra 398 til 200 dager (mars 2026), og skal ned til 100 dager (2027) og 47 dager (2029). Det krever automatisering.

### Ikke-benekting

**Ikke-benekting** hindrer at avsender eller mottaker kan nekte for en melding. Det krever integritet og autentisering av avsender **på en måte som kan bevises overfor en tredjepart**. Eksempel: en signert leveringskvittering beviser at du leverte eksamen, hva du leverte og når.

Bare **asymmetriske signaturer** gir ikke-benekting. Med en MAC har mottakeren samme nøkkel og kunne selv ha laget den. I praksis signerer man en hash av meldingen, som er raskere og likevel beskytter hele meldingen. En signatur krypterer ikke, så den gir ikke konfidensialitet.

### Hva gir hva?

| Mekanisme | Konfidensialitet | Integritet | Autentisitet | Ikke-benekting |
|---|---|---|---|---|
| Symmetrisk kryptering | ✓ | ✗ | ✗ | ✗ |
| Asymmetrisk kryptering | ✓ | ✗ | ✗ | ✗ |
| AEAD (AES-GCM) | ✓ | ✓ | ✓ | ✗ |
| Feilrettende kode / CRC | ✗ | Bare mot tilfeldige feil | ✗ | ✗ |
| Hash | ✗ | Bare via kanal vi stoler på | ✗ | ✗ |
| MAC | ✗ | ✓ | ✓ | ✗ |
| Digital signatur | ✗ | ✓ | ✓ | ✓ |

Det er nøyaktig dette eksamen 2021, oppgave 10, testet (symmetrisk kryptering og MAC for ADS-B).

### Nettverkssikkerhet

Da internett ble designet, var ikke sikkerhet en prioritet. Nå må sikkerhet bygges oppå den eksisterende infrastrukturen, og resultatet er en rekke lapper. **Sikkerhet bør være med fra starten.**

TCP, UDP og IP er ikke sikkerhetsprotokoller. Sikkerhetsprotokoller er lagt til på ulike lag:

| Lag | Vanlige protokoller | Sikkerhetsprotokoll |
|---|---|---|
| Applikasjon | HTTP, SMTP | Signal, PGP, SSH |
| Mellom transport og applikasjon | | **TLS** |
| Transport | TCP, UDP | |
| Internett | IP | **IPsec** |
| Link | Ethernet, Wi-Fi | WPA2/WPA3 |

- **IPsec** beskytter all trafikk mellom to enheter. AH gir integritet og autentisering uten kryptering; ESP gir kryptering og autentisering. Brukes mest til VPN.
- **TLS** beskytter én forbindelse til én tjeneste og gir konfidensialitet, integritet og autentisering. Vanligvis autentiseres **bare tjeneren** med et X.509-sertifikat; brukeren logger inn inne i forbindelsen. HTTPS, e-post, IP-telefoni.
- **Applikasjonslaget:** Signal (også i WhatsApp), PGP og SSH. Signal og PGP gir **ende-til-ende-kryptering**: ikke engang tjenesteleverandøren kan lese innholdet.

### Digital eksamen: alt samlet

| Egenskap | Trussel | Mekanisme |
|---|---|---|
| Konfidensialitet | Oppgavene lekker før eksamen; andre leser svarene dine | TLS, kryptert lagring, tilgangskontroll |
| Integritet | Svar eller karakterer endres i ettertid | MAC eller AEAD, signerte kvitteringer, revisjonslogger |
| Tilgjengelighet | Systemet overbelastes eller krypteres under eksamen | Redundans, backup, lokal lagring, papir som reserve |
| Autentisering | Noen andre logger inn eller tar eksamen for deg | Flerfaktorinnlogging, passnøkler, ID-kontroll |
| Ikke-benekting | Uenighet om hva som ble levert og når | Signerte og tidsstemplede kvitteringer |

## Fra krav til mottiltak

Når et system utvikles, spesifiseres de ikke-funksjonelle kravene (sikkerhet, personvern, pålitelighet, ytelse og safety) sammen med de funksjonelle. Kravene avgjør hvilke mottiltak som skal inn, og hvor sterke de skal være.

Foilene bruker AMS som eksempel: måleren (for eksempel fra Aidon) sender data via HAN og modem til Elhub, strømleverandørene og kundeapper som Tibber, og kan styre utstyr som en ovn. Hver del har ulike krav til sikkerhet, personvern, pålitelighet, ytelse og safety. Se [Aidons gjesteforelesning](gjesteforelesninger.md#aidon-sikkerhet-i-ams-0609).

To verktøy hjelper med å velge:

- **Risikoanalyse** vurderer konsekvensene av hendelser som kan skje ([del V](del-5-risikostyring.md)).
- **Grafanalyse** modellerer konsekvensene av at noder og lenker i et nett feiler ([del VI](del-6-grafteori.md)).

I praksis er valget en avveining mellom hva systemet koster, hva hendelser og feil koster, og hva mottiltakene koster.

## Repetisjonsspørsmål

1. Hva er de fire midlene for å bygge pålitelige systemer?

    ??? success "Fasit"
        Feilunngåelse (hindre at feil oppstår), feilfjerning (fjerne feil som finnes), feiltoleranse (hindre at errors blir failures) og feilprediksjon (anslå antall feil og konsekvensene).

2. Hva er forskjellen på feilunngåelse og feiltoleranse?

    ??? success "Fasit"
        Feilunngåelse prøver å lage et feilfritt system, så feil aldri introduseres. Feiltoleranse aksepterer at feil oppstår og gir errors, men hindrer at de blir failures som brukeren ser.

3. Hvorfor gir ikke det å fjerne 50 % av feilene 50 % bedre pålitelighet?

    ??? success "Fasit"
        Mange feil ligger i kode som sjelden eller aldri kjøres. Å fjerne dem endrer ikke hvor pålitelig systemet oppleves av brukerne.

4. Hvilke fire typer redundans finnes? Gi et eksempel på hver.

    ??? success "Fasit"
        Maskinvare (ekstra rutere), programvare (feilhåndteringsprogramvare), informasjon (feilrettende koder, CRC) og tid (TCP sender pakker på nytt).

5. Hva er forskjellen på 1+1, 1:1 og N+1?

    ??? success "Fasit"
        1+1: to aktive komponenter deler lasten, men hver kan bære alt alene. 1:1: én aktiv og én i reserve. N+1: hver komponent har én uavhengig reserve.

6. Hvorfor trengs tre moduler i TMR?

    ??? success "Fasit"
        Med to moduler ser du at de er uenige, men ikke hvem som har rett. Med tre kan flertallsvelgeren maskere én feil. Feiler to, blir resultatet feil.

7. Hva er forskjellen på kald, varm standby og lastdeling?

    ??? success "Fasit"
        Kald (og lunken) standby har ikke systemtilstanden og bruker tid på å overta. Varm standby har oppdatert tilstand og overtar raskt. Ved lastdeling deler kopiene deler av tilstanden og arbeidet.

8. Nevn tre problemer med redundans.

    ??? success "Fasit"
        Det er dyrt, det øker kompleksiteten (og dermed sjansen for nye feil og menneskelige feil), og komponentene feiler ofte ikke uavhengig (kabler i samme grøft). Det kan også finnes single points of failure igjen.

9. Skriv formlene for tilgjengelighet i serie og i parallell, og de tre forutsetningene.

    ??? success "Fasit"
        Serie: \(A = \prod A_i\). Parallell: \(A = 1 - \prod (1 - A_i)\). Forutsetninger: komponentene feiler uavhengig, repareres uavhengig, og feil forplanter seg ikke mellom dem.

10. En ruter har \(A = 0{,}99\) og hver av to lenker \(A = 0{,}995\). Hva er tilgjengeligheten med lenke–ruter–lenke i serie, og med to slike stier i parallell?

    ??? success "Fasit"
        Serie: \(0{,}995 \cdot 0{,}99 \cdot 0{,}995 \approx 0{,}980\). Parallell: \(1 - (1 - 0{,}980)^2 \approx 0{,}9996\).

11. Hva er de fire fasene i gjenoppretting, og hva betyr RTO og RPO?

    ??? success "Fasit"
        Deteksjon, lokalisering, isolering og reparasjon/gjenoppretting. RTO er hvor lang nedetid man tåler; RPO er hvor mye datatap man tåler, målt i tid.

12. Gi to eksempler på fail-safe-design.

    ??? success "Fasit"
        Jernbanesignaler som stopper alle tog ved feil, trafikklys som går over til blinkende gult, og prosessorer som slår av maskinen ved overoppheting.

13. Hva er en trusselmodell, og hvorfor er den også et økonomisk spørsmål?

    ??? success "Fasit"
        En beskrivelse av hvem vi beskytter oss mot, hva de kan gjøre, og hvilke antakelser vi gjør. Den er økonomisk fordi vi ikke bør betale for beskyttelse mot angripere vi ikke har, eller spare på beskyttelsen mot dem vi har.

14. Hvilken nøkkel bruker avsenderen for å kryptere asymmetrisk, og hvilken for å signere?

    ??? success "Fasit"
        For å kryptere: mottakerens offentlige nøkkel. For å signere: sin egen hemmelige nøkkel.

15. Hvor mange nøkler trengs for at 10 brukere skal kunne kommunisere parvis med symmetrisk kryptering? Og med asymmetrisk?

    ??? success "Fasit"
        Symmetrisk: \(10 \cdot 9 / 2 = 45\) nøkler. Asymmetrisk: 10 nøkkelpar.

16. Hva er hybrid kryptering, og hvorfor brukes den?

    ??? success "Fasit"
        Asymmetrisk kryptografi brukes til å bli enige om en symmetrisk nøkkel, som så brukes til selve kommunikasjonen. Det gir enkel nøkkelutveksling fra asymmetrisk og fart fra symmetrisk. TLS, PGP og Signal virker slik.

17. Hvorfor er «harvest now, decrypt later» et problem allerede i dag, og hvorfor rammes AES mindre enn RSA?

    ??? success "Fasit"
        En angriper kan lagre kryptert trafikk nå og dekryptere den når kvantedatamaskiner finnes, så data som må være hemmelige lenge, er allerede i fare. Shors algoritme knekker RSA og Diffie–Hellman, mens Grovers algoritme bare gir en kvadratrot-forbedring mot AES, så AES-256 forblir sikker.

18. Hvorfor gir ikke kryptering alene integritet?

    ??? success "Fasit"
        Med et strømchiffer eller en engangsnøkkel snur en endret bit i chifferteksten den samme biten i klarteksten, uten at mottakeren merker det. Integritet krever MAC, signatur eller AEAD.

19. Hva er Kerckhoffs' prinsipp?

    ??? success "Fasit"
        Et kryptosystem skal være sikkert selv om alt unntatt nøkkelen er kjent. All hemmeligheten skal ligge i nøkkelen, ikke i algoritmen.

20. Hvorfor beskytter ikke en CRC eller en hash sendt sammen med meldingen mot en aktiv angriper?

    ??? success "Fasit"
        Ingen av dem bruker en nøkkel. Angriperen kan endre meldingen og regne ut en ny, gyldig CRC eller hash.

21. Hva gir en MAC, og hva gir den ikke?

    ??? success "Fasit"
        Integritet og autentisitet. Ikke konfidensialitet (meldingen sendes i klartekst) og ikke ikke-benekting (mottakeren har samme nøkkel og kunne laget MAC-en selv).

22. Hvordan bør passord lagres?

    ??? success "Fasit"
        Som en saltet hash med en treg passordhashfunksjon (Argon2, scrypt eller bcrypt), aldri i klartekst og aldri kryptert slik at de kan gjenskapes.

23. Er passord pluss PIN flerfaktorautentisering? Hvorfor ikke?

    ??? success "Fasit"
        Nei. Begge er noe du vet. Flerfaktor krever minst to forskjellige kategorier (vet, har, er).

24. Hvorfor stopper passnøkler phishing, mens passord pluss SMS-kode ikke gjør det?

    ??? success "Fasit"
        Passord og SMS-kode kan tastes inn på en falsk side og sendes videre. Passnøkkelens signatur er knyttet til den ekte nettstedsadressen, så den er ugyldig for den falske siden.

25. Hva gjør en sertifikatutsteder (CA)?

    ??? success "Fasit"
        Den sjekker at en person eller tjeneste er den den sier, og signerer et sertifikat som binder den offentlige nøkkelen til identiteten. Andre kan verifisere sertifikatet med CA-ens offentlige nøkkel. Systemet bygger på tillit til CA-en.

26. Hvorfor gir bare digitale signaturer ikke-benekting?

    ??? success "Fasit"
        Bare avsenderen har den hemmelige signeringsnøkkelen, så signaturen kan bevises overfor en tredjepart. Med en MAC har mottakeren samme nøkkel.

27. Hva er forskjellen på IPsec og TLS?

    ??? success "Fasit"
        IPsec virker på internettlaget og beskytter all trafikk mellom to enheter, typisk i VPN. TLS ligger mellom transport- og applikasjonslaget og beskytter én forbindelse til én tjeneste, vanligvis med bare tjeneren autentisert.

28. Hvilke mottiltak beskytter mot løsepengevirus?

    ??? success "Fasit"
        Backup som angriperen ikke kan nå eller slette, segmenterte nett, oppdateringer og flerfaktorautentisering, overvåking og øvde gjenopprettingsplaner.
