# Del VI: Grafteori for strukturell analyse

[PDF](pdf/2026_lectures_part_VI%20Graph%20theory.pdf)

**Kort fortalt:** Hvilket nett er mest robust? Hvilke noder er viktigst, og hvor bør vi bruke pengene på ekstra pålitelighet? For å svare må vi kunne *måle* strukturen. Del VI modellerer nett som grafer og bruker egenskaper som grad, diameter og sentralitet, og simulerer at noder og lenker forsvinner, for å finne kritiske punkter og sammenligne nett.

Grunnbegrepene (graf, nabo, isomorfi) og et første regneeksempel på sentralitet står i [del I](del-1-komplekse-systemer.md#nettverk-som-grafer).

## Hvorfor grafer?

Vi trenger innsikt i strukturen for å forstå konsekvensene av feil og angrep, og for å finne flaskehalser. Med grafer kan vi analysere

- **avhengigheter og struktur,**
- **feiltoleranse,**
- **motstand mot angrep.**

Både fysiske nett, virtuelle nett (for eksempel sosiale) og kjeder av deltjenester kan modelleres som grafer. Arbeidsmåten har tre steg:

1. **Gjør problemet om til en graf.**
2. **Bruk verktøy fra grafteorien** til å få et resultat.
3. **Tolk resultatet** i den opprinnelige sammenhengen.

Helt forskjellige systemer kan få samme graf: et IKT-nett, skuespillere koblet sammen av filmene de har spilt i, og proteiner som kan binde seg til hverandre i en celle.

| Grafteori | Nettverksvitenskap |
|---|---|
| Graf | Nettverk |
| Node (vertex) | Node |
| Kant (edge) | Lenke (link) |

En graf kan være **urettet** (vennskap går begge veier) eller **rettet** (du kan følge noen uten at de følger deg). Kantene kan ha **vekt**; i grunnoppsettet har alle kanter vekt 1, så en **korteste sti** er stien med færrest kanter.

!!! example "Broene i Königsberg"
    Kan man gå over alle de sju broene i Königsberg nøyaktig én gang? Euler (1735) gjorde byen om til en graf: landområdene er noder og broene er kanter.

    En node man passerer, må ha like mange kanter inn som ut, altså **partallsgrad**. Bare start- og sluttnoden kan ha oddetallsgrad. I Königsberg har alle fire nodene oddetallsgrad, så turen er umulig.

    **Eulers teorem:** en sammenhengende graf har en Euler-krets (en tur som bruker hver kant nøyaktig én gang og ender der den startet) hvis og bare hvis alle nodene har partallsgrad.

### Modellering: det finnes ikke én riktig graf

Samme system kan modelleres på mange abstraksjonsnivåer: fysiske forbindelser, litt abstrahert, eller logiske forbindelser på et høyere nettlag. Skal rutere være med? Skal hver kabel være en kant? **Fokuser på det som er viktig for spørsmålet ditt, og modeller det.** Da får du resultater som er relevante.

Et eksempel: for å finne korteste ruting mellom mobile enheter gjør du enheter og aksesspunkter til noder, trådløse og kablede lenker til kanter, finner korteste sti i grafen, og har dermed korteste ruting.

## Grunnleggende egenskaper

| Egenskap | Betyr |
|---|---|
| **Antall noder** \(|V|\) og **kanter** \(|E|\) | Størrelsen på grafen |
| **Sammenhengende** | Det finnes en sti mellom alle par av noder |
| **Diameter** | Den lengste av alle korteste stier: største avstand mellom to noder |
| **Grad** \(k_i\) | Antall kanter til node \(i\) |
| **Gjennomsnittlig grad** | \(\langle k \rangle = \dfrac{1}{|V|}\sum k_i = \dfrac{2|E|}{|V|}\) |
| **Gradfordeling** \(P(k)\) | Sannsynligheten for at en tilfeldig node har grad \(k\) |

!!! example "To grafer med samme gjennomsnittsgrad"
    Graf a) har fire noder og fire kanter, med grader {1, 3, 2, 2}. Graf b) er en ring med tolv noder, der alle har grad 2. Begge har gjennomsnittsgrad 2. Men diameteren er 2 i a) og 6 i b): i en ring med tolv noder er det seks steg til noden rett overfor. **Gjennomsnittet alene sier lite om strukturen.**

!!! example "Eksamen 2022, oppgave 11b: Gjennomsnittsgrad i Tampnetts nett"
    19 noder: én med grad 1, åtte med grad 2, åtte med grad 3, én med grad 4 og én med grad 5.

    \[
    \langle k \rangle = \frac{1 \cdot 1 + 8 \cdot 2 + 8 \cdot 3 + 1 \cdot 4 + 1 \cdot 5}{19} = \frac{50}{19} \approx 2{,}63
    \]

### Skalafrie nett

Gradfordelingen til internett følger en **potenslov**:

\[
P(k) \sim k^{-\gamma}, \quad \text{typisk } 2 < \gamma < 3
\]

Den blir en rett linje i et log-log-plott. Slike nett kalles **skalafrie**: **mange noder har få forbindelser, og noen få knutepunkter (hubs) har svært mange**. Skalafrie nett finnes også i strømnett, sosiale nett og mange andre områder.

Til sammenligning har et **tilfeldig nett** (Erdős–Rényi) en gradfordeling der de fleste nodene har omtrent like mange forbindelser (Poisson-fordeling).

!!! example "Eksamen 2022, oppgave 11c: Er Tampnetts nett skalafritt?"
    Nei. Gradfordelingen følger ikke en potenslov: nesten alle nodene har grad 2 eller 3, og det finnes ingen knutepunkter med svært høy grad.

## Sentralitet: hvilke noder er viktigst?

Hvilken node som er «viktigst», avhenger av hvilket mål du bruker. Emnet bruker tre.

Vi bruker samme eksempelgraf for alle tre målene: to trekanter koblet sammen via en midtnode.

```mermaid
graph LR
  1 --- 2
  1 --- 3
  2 --- 3
  3 --- 4
  4 --- 5
  5 --- 6
  5 --- 7
  6 --- 7
```

### Gradsentralitet

**Gradsentralitet** = antall naboer. «Noden med flest naboer er mest sentral.»

| Node | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Grad | 2 | 2 | **3** | 2 | **3** | 2 | 2 |

Ifølge grad er 3 og 5 viktigst. Men node 4 er den eneste forbindelsen mellom de to halvdelene, og den får bare 2.

**Ulempe:** gradsentralitet bruker bare **lokal kunnskap**. Noder som binder sammen deler av grafen, blir ikke oppdaget som viktige.

### Mellomliggende sentralitet (betweenness)

**Mellomliggende sentralitet** = hvor mange korteste stier mellom andre par som går gjennom noden:

\[
C_B(i) = \sum_{s < t,\ s,t \neq i} \frac{n^i_{s,t}}{n_{s,t}}
\]

der \(n_{s,t}\) er antall korteste stier mellom \(s\) og \(t\), og \(n^i_{s,t}\) er hvor mange av dem som går gjennom \(i\). Finnes det flere like korte stier, får hver node bare sin andel.

**I eksempelgrafen:**

- **Node 3:** alle stier fra {1, 2} til {4, 5, 6, 7} må gjennom 3, og det finnes ikke noe alternativ: \(2 \cdot 4 = 8\).
- **Node 4:** alle stier fra {1, 2, 3} til {5, 6, 7}: \(3 \cdot 3 = 9\).
- **Node 5:** som node 3, altså 8.
- **Node 1, 2, 6 og 7:** 0. Ingen korteste sti mellom andre noder går gjennom dem.

| Node | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Mellomliggende | 0 | 0 | 8 | **9** | 8 | 0 | 0 |

Nå er node 4 viktigst.

??? example "Ringer: når stiene deles"
    I en ring med **fire** noder finnes det to like korte stier mellom de to nodene som står rett overfor hverandre, én på hver side. Hver av de to mellomnodene får derfor bare en halv. Hver node ligger mellom ett slikt par, så hver node får **0,5**.

    I en ring med **fem** noder er det bare én korteste sti mellom hvert par. Hver node ligger midt på stien mellom sine to naboer, så hver node får **1**.

### Nærhetssentralitet (closeness)

**Nærhetssentralitet** = hvor nær noden er alle de andre:

\[
C_C(i) = \frac{n - 1}{\sum_{j \neq i} d_{i,j}}
\]

der \(d_{i,j}\) er korteste avstand mellom \(i\) og \(j\), og \(n\) er antall noder. Kort total avstand gir høy verdi. Den største mulige verdien er 1, for en node som er nabo med alle.

| Node | Avstander til de andre | Sum | \(C_C\) |
|---|---|---|---|
| 1 | 1 + 1 + 2 + 3 + 4 + 4 | 15 | 6/15 = 0,40 |
| 2 | som node 1 | 15 | 0,40 |
| 3 | 1 + 1 + 1 + 2 + 3 + 3 | 11 | 6/11 ≈ 0,54 |
| 4 | 2 + 2 + 1 + 1 + 2 + 2 | 10 | 6/10 = **0,60** |
| 5 | som node 3 | 11 | 0,54 |
| 6, 7 | som node 1 | 15 | 0,40 |

Node 4 er også mest sentral etter nærhet.

### Sammenligning

| Mål | Ser på | Mest sentral i eksemplet | Styrke | Svakhet |
|---|---|---|---|---|
| Grad | Bare naboene | 3 og 5 | Enkel å regne ut | Overser noder som binder sammen deler av nettet |
| Mellomliggende | Alle korteste stier | 4 | Finner flaskehalser og broer | Krever mye regning i store nett |
| Nærhet | Avstand til alle | 4 | Finner noder som når alle raskt | Skiller dårlig mellom noder i store nett |

!!! tip "Tolkning for robusthet"
    En node med høy **mellomliggende** sentralitet er en flaskehals: faller den ut, må mye trafikk ta omveier, eller nettet deles. Den er ofte et *single point of failure*, og et attraktivt mål for en angriper.

!!! example "Eksamen 2022, oppgave 12: Oslo eller Stavanger?"
    **Grad:** Oslo 5, Stavanger 4. Oslo er mest sentral.

    **Nærhet:** med 19 noder er \(n - 1 = 18\). Summen av avstandene er 45 for Oslo og 44 for Stavanger, så Oslo får 18/45 og Stavanger 18/44. Stavanger er (litt) mest sentral, men forskjellen er bare rundt 2 %.

    **Mellomliggende:** Oslo er mest sentral, uten å regne. Alle korteste stier fra Stockholm til resten av nettet går gjennom Oslo, mens bare en liten del av stiene går gjennom Stavanger.

    Poenget: **ulike mål gir ulik rangering**, og du må kunne forklare hvorfor.

??? example "Hvem er viktigst i Game of Thrones?"
    Forskere gjorde *A Storm of Swords*, den tredje boka i serien, om til en graf: personene er noder, og to personer får en kant hvis navnene deres står innenfor 15 ord fra hverandre i teksten. Med sentralitetsmål fant de hvem som er viktigst, bare ut fra tekstanalyse. Samme metode brukes til å finne skjulte ledere i organisasjoner.

### Ulike topologier i ulike deler av nettet

Et landsdekkende nett har ulik topologi i ulike deler, med ulike krav til pålitelighet og sikkerhet:

| Del | Topologi | Hvorfor |
|---|---|---|
| Kjernenett | **Mesh** | Mye trafikk samles her, så mange alternative stier lønner seg |
| Metro/regional | **Ringer** | Gir to uavhengige stier til lav kostnad |
| Aksess | **Trær** | Få brukere bak hver lenke; billigst, men lite redundans |

Se også [del I](del-1-komplekse-systemer.md#lagene-i-nettet) og sårbarhetene i Telenors kjernenett i [del III](del-3-trusler.md#sarbarheter-i-norsk-ekom).

## Robusthet: hva skjer når noder forsvinner?

Egenskaper som grad og sentralitet beskriver nettet når alt virker. For å vurdere **robusthet** fjerner vi noder eller lenker gradvis og ser hvordan nettet endrer seg, målt med sammenheng, sentralitet, maksimal flyt eller lignende.

### To mål

**Den største komponenten:** hvor mange noder er det i den største sammenhengende delen som er igjen? Mye brukt i nettverksvitenskap.

**A2TR (Average Two-Terminal Reliability):** for hvert par av noder er 2TR lik 1 hvis det finnes en sti mellom dem, og 0 ellers. A2TR er gjennomsnittet over alle par, altså andelen av nodeparene som fortsatt kan nå hverandre. Et fullt sammenhengende nett har A2TR = 1. Det kan regnes ut ved å summere \(k(k-1)\) over alle sammenhengende komponenter, der \(k\) er antall noder i komponenten, og dele på \(N(N-1)\).

\[
\text{A2TR} = \frac{\sum_{\text{komponenter}} k(k-1)}{N(N-1)}
\]

??? example "Regneeksempel: hvilken node gjør mest skade?"
    Bruk eksempelgrafen med to trekanter (\(N = 7\), altså \(N(N-1) = 42\)). Vi deler på antall par i det opprinnelige nettet, så par som involverer den fjernede noden, teller som brutt.

    | Fjernet node | Komponenter igjen | \(\sum k(k-1)\) | A2TR |
    |---|---|---|---|
    | 4 | {1, 2, 3} og {5, 6, 7} | 6 + 6 = 12 | 12/42 ≈ 0,29 |
    | 3 | {1, 2} og {4, 5, 6, 7} | 2 + 12 = 14 | 14/42 ≈ 0,33 |
    | 1 | {2, 3, 4, 5, 6, 7} | 30 | 30/42 ≈ 0,71 |

    Node 4, som hadde høyest mellomliggende sentralitet, gjør mest skade når den forsvinner.

!!! example "Eksamen 2022, oppgave 13: Gjennomsnittlig største komponent"
    I Tampnetts nett med 19 noder fjernes én tilfeldig node. Fjernes Oslo, blir Stockholm koblet fra, og den største komponenten har 17 noder. Fjernes en hvilken som helst annen node, henger de 18 andre sammen.

    \[
    \frac{1}{19} \cdot 17 + \frac{18}{19} \cdot 18 = 18 - \frac{1}{19} \approx 17{,}95
    \]

### Tilfeldige feil eller målrettede angrep

Skalafrie nett reagerer **svært forskjellig** på de to:

| | Tilfeldige feil | Målrettede angrep |
|---|---|---|
| **Hva fjernes** | Tilfeldige noder | Nodene med høyest grad først |
| **Skalafritt nett** | **Svært robust.** De fleste noder har lav grad, så sjansen for å treffe et knutepunkt er liten. Og treffer man ett, finnes det som regel alternativer | **Svært sårbart.** Tar man ut knutepunktene, faller nettet raskt fra hverandre |

Avhengig av parameterne kan sammenbruddet komme ganske brått når en viss andel av nodene er fjernet.

!!! tip "Konsekvens for sikring"
    Knutepunktene er nettets styrke mot tilfeldige feil, men akilleshæl mot en angriper som kjenner strukturen. Derfor kan informasjon om nettets struktur selv være sensitiv (se [del I](del-1-komplekse-systemer.md#nettverk-er-ikke-statiske)).

### Eksempel: nett i datasentre

En studie (Manzano mfl., 2013) sammenlignet tre topologier for datasentre: **Three-Tier**, **Fat Tree** og **DCell**. Nodene ble fjernet tilfeldig, trinn for trinn, i 1000 simuleringer, og A2TR ble målt.

- **DCell** var svært robust helt til rundt 40 % av nodene var borte.
- **Fat Tree** sank jevnt for hver node som ble fjernet.
- I **Three-Tier** var under 10 % av nodeparene sammenhengende etter at fire kjernenoder var fjernet.

**Lærdommen:** Fat Tree hadde *bedre* nettegenskaper, for eksempel høyere gjennomsnittsgrad, enn DCell, men var *dårligere* når man faktisk simulerte feil. **Gode gjennomsnittstall er ikke det samme som robusthet.**

### Begrensninger

Strukturanalysen ser **bare på strukturen**. Den regner med at trafikk alltid kan rutes om når det finnes en sti. I virkeligheten er dekningen ikke perfekt:

- reserveløsningen (fail-over) kan selv feile,
- konfigurasjonsfeil kan sende trafikk til komponenten som har feilet,
- protokollproblemer og tidsavbrudd kan hindre omrutingen.

Strukturanalysen gir derfor det **beste** tilfellet. Den virkelige robustheten er lavere.

## Oppsummering

- En graf er en **abstraksjon** av et virkelig nett. Modellen må tilpasses spørsmålet.
- Grafteori brukes til **strukturell analyse**: hvilke noder er mest kritiske, og hvor bør vi bruke innsats og penger?
- **Nettegenskaper:** grad, diameter, gradfordeling og sentralitet (grad, mellomliggende, nærhet).
- **Robusthet:** simuler at noder og lenker feiler, og mål største komponent eller A2TR.

Sammen med [tilgjengelighetsberegning med blokkdiagram](del-4-mottiltak.md#hvor-mye-redundans-trengs-palitelighetsblokkdiagram) og [risikovurdering](del-5-risikostyring.md) er dette verktøyene emnet gir for å velge mottiltak.

**Litteratur:** Rosen, *Discrete Mathematics and Its Applications*, kap. 10 (pensum i TMA4140), og Barabási, *Network Science*, særlig kap. 1–3 (gratis på nett). Menczer, Fortunato og Davis, *A First Course in Network Science* (2020), er en nyere innføring med Python.

## Repetisjonsspørsmål

1. Hva er de tre stegene når man bruker grafteori på et problem?

    ??? success "Fasit"
        Gjør problemet om til en graf, bruk verktøy fra grafteorien, og tolk resultatet i den opprinnelige sammenhengen.

2. Hvorfor er turen over broene i Königsberg umulig?

    ??? success "Fasit"
        Alle fire nodene har oddetallsgrad. En tur som bruker hver kant nøyaktig én gang, kan ha høyst to noder med oddetallsgrad (start og slutt). En Euler-krets krever at alle har partallsgrad.

3. Hva er diameteren til en graf? Hva er diameteren til en ring med tolv noder?

    ??? success "Fasit"
        Den lengste av alle korteste stier. I en ring med tolv noder er den 6.

4. Hvordan regner du ut gjennomsnittlig grad fra antall noder og kanter?

    ??? success "Fasit"
        \(\langle k \rangle = 2|E| / |V|\), fordi hver kant bidrar med 1 til graden til begge endenodene.

5. Hva kjennetegner et skalafritt nett, og hvordan reagerer det på tilfeldige feil og målrettede angrep?

    ??? success "Fasit"
        Gradfordelingen følger en potenslov: mange noder med få forbindelser og noen få knutepunkter med svært mange. Det er robust mot tilfeldige feil, fordi sjansen for å treffe et knutepunkt er liten, men sårbart for målrettede angrep mot knutepunktene.

6. Hva er svakheten ved gradsentralitet?

    ??? success "Fasit"
        Den bruker bare lokal kunnskap (antall naboer). En node som binder sammen to deler av nettet, kan ha lav grad, men være svært viktig.

7. Definer mellomliggende sentralitet. Hvorfor får hver node i en ring med fire noder 0,5?

    ??? success "Fasit"
        Summen over alle par \(s, t\) av andelen korteste stier mellom dem som går gjennom noden. I en ring med fire noder finnes det to like korte stier mellom motsatte noder, så hver av de to mellomnodene får en halv.

8. Definer nærhetssentralitet, og regn den ut for en node med avstandene 1, 1, 1, 2, 3 og 3 til de andre.

    ??? success "Fasit"
        \(C_C(i) = (n-1) / \sum_{j \neq i} d_{i,j}\). Her er \(n - 1 = 6\) og summen 11, så \(C_C = 6/11 \approx 0{,}54\).

9. Hvorfor kan Oslo og Stavanger rangeres ulikt etter grad og nærhet?

    ??? success "Fasit"
        Grad teller bare naboer, mens nærhet ser på avstanden til alle nodene i nettet. En node kan ha mange naboer, men likevel ligge litt lenger unna resten av nettet enn en node med færre naboer.

10. Hva er A2TR, og hvordan regner du det ut?

    ??? success "Fasit"
        Gjennomsnittlig to-terminal-pålitelighet: andelen av nodeparene som fortsatt har en sti mellom seg. Summer \(k(k-1)\) over alle sammenhengende komponenter og del på \(N(N-1)\).

11. Hva viste studien av datasenternett om sammenhengen mellom nettegenskaper og robusthet?

    ??? success "Fasit"
        Fat Tree hadde bedre nettegenskaper (som gjennomsnittsgrad) enn DCell, men var dårligere når man simulerte feil. Gode gjennomsnittstall er ikke det samme som robusthet; man må simulere feil.

12. Hvorfor gir strukturanalyse et for optimistisk bilde av robustheten?

    ??? success "Fasit"
        Den antar at trafikk alltid kan rutes om når det finnes en sti. I virkeligheten kan reserveløsningen feile, konfigurasjonen kan være feil, og protokoller og tidsavbrudd kan hindre omrutingen.

13. Hvorfor brukes ulike topologier i kjernen, i metronettet og i aksessnettet?

    ??? success "Fasit"
        Kjernen bærer mye trafikk og har mesh for mange alternative stier. Metronettet bruker ringer for å få to uavhengige stier billig. Aksessnettet har få brukere per lenke og bruker trær, som er billigst, men gir lite redundans.
