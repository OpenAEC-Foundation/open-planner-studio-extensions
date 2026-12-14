# Tutorials

Interactieve tutorials voor **Open Planner Studio** (extensie-API 1.4, permissies `help`, `ribbon`,
`events`). Eén doorlopend project, *Aanbouw woning* / *House extension*; nu beschikbaar:

1. *Je eerste planning* (`tut-1-eerste-planning`): project, fasen, taken, mijlpalen, Bereken.
2. *Relaties en het kritieke pad* (`tut-2-relaties-kritiek-pad`): relaties en lag, Bereken (F5), kritiek
   pad en speling lezen.
3. *De kalender en datumafspraken* (`tut-3-kalender`): de bouwvak in de projectkalender, een constraint
   en een deadline.
4. *Plannen in uren* (`tut-4-uren`): de betonstort en twee kraaninzetten in uren, en zien hoe de app dagen en uren door elkaar rekent.
5. *Resources en nivelleren* (`tut-5-resources`): vijf resources aanmaken en toewijzen, het taaktype van
   het stucwerk, het histogram, overbezetting en nivelleren.
6. *Voortgang en afwijking* (`tut-6-uitvoering`): baseline opslaan, statusdatum zetten, voortgang in de
   tabel invullen, rekenen en de afwijking lezen (Gantt en tabelkolom).
7. *Rapporteren en delen* (`tut-7-rapport`): de rapporten Variance en Voortgangsrapport, papier, PDF en
   *Bestand › Exporteren*.

## Wat doet hij?

- **Help › Tutorials**: de leesversie (nl + en) via `api.help.registerArticles`, met
  `project://`-links naar het startproject en het eindresultaat, en `docs://`-links naar de handleiding
  van de app (onder meer `howto-relaties-leggen`, `ref-tabelkolommen`, `ref-rekenopties-en-conventies`,
  `howto-feestdagen-genereren`, `howto-constraint-deadline-zetten`, `howto-taak-in-uren-plannen`,
  `howto-werkregel-kiezen`, `howto-overbezetting-oplossen`, `howto-voortgang-bijwerken`, `ref-rapporttypes`). Elk
  id bestaat als artikel in `public/docs/manifest.json` van de app, niet als alias.
- **Start › Tutorials › Tutorial 1 t/m 7**: start het begeleidingspaneel (`api.help.startGuide`).
  Een Help-artikel kan zelf geen begeleiding starten; daarom een lintknop per tutorial.
- Per stap een controle op de documenttoestand, een anker naar de juiste knop, **Toon mij**
  (cumulatief: zet ook ontbrekende eerdere stappen klaar) en waar de generator een tussenstand levert
  **Opnieuw**.
- Stappen die rekenen (Bereken, en de stappen van tutorial 3 en 4) herkennen een berekening van precies de
  huidige planning via `host:schedule-calculated` (permissie `events`); de vingerafdruk dekt taken
  (duur in dagen of uren, constraint, deadline, taaktype, nivelleervertraging), toewijzingen (resource en
  inzet), relaties (soort, lag) en kalender (werkdagen, vrije dagen).
- **Op verzoek van de app**: zegt de gebruiker na de eerste voltooide rondleiding "Ja" op de
  tutorialvraag, dan zendt de app `host:tutorial-requested` met
  `{ extensionId: 'tutorials', tutorialId: 'tut-1-eerste-planning' }` (pas als deze extensie actief
  is, ook direct na installeren). De extensie start dan tutorial 1, via dezelfde route als de
  lintknop — synchroon, want de app kijkt meteen daarna of er een begeleiding loopt. Een verzoek voor
  tutorial 2 t/m 7 werkt op dezelfde manier.

- **Beelden**: negentien schermafbeeldingen per taal (`img/nl/`, `img/en/`), gegenereerd uit de echte app; zie
  *Beelden* hieronder.

Leesversie en paneel komen uit dezelfde tekst in `main.js`. De extensielader kent één bestand
(`require()` geeft alleen `open-planner-studio`), dus `main.js` heeft duidelijke secties: het project en
de leesfuncties, tutorial 1, de logica van tutorial 2 en 3, die van tutorial 4 en 5, de teksten
`TEXT_1` t/m `TEXT_5`, de stappen van tutorial 1 t/m 5, één blok voor tutorial 6 en 7 (logica, `TEXT_6`,
`TEXT_7` en hun stappen) en `onLoad`.

## Hoe elke tutorial begint

Elke tutorial start vanuit de stand van de vorige (`project://`-link in het artikel en in de eerste
stap; **Toon mij** op die stap opent hem als het project niet klopt):

- tutorial 1: leeg project (`start-tut-1`, alleen een overslaan-link; stap 1 doet de lezer zelf);
- tutorial 2: `na-tut-1`;
- tutorial 3: `na-tut-2`;
- tutorial 4: `na-tut-3`;
- tutorial 5: `na-tut-4`;
- tutorial 6: `na-tut-5`;
- tutorial 7: `na-tut-6`.

**Opnieuw** staat alleen bij stappen waarvoor de generator een beginstand levert:
tutorial 1 stap *De fasen* (`start-tut-1`), tutorial 2 stap *De eerste relatie* (`na-tut-1`), tutorial 3
stap *De bouwvak in de kalender* (`na-tut-2`) en stap *Een constraint* (`tussen-tut-3-bouwvak`),
tutorial 4 stap *De betonstort: 6 uur* (`na-tut-3`) en tutorial 5 stap *Vijf resources aanmaken*
(`na-tut-4`), *De metselaar op vier taken* (`tussen-tut-5-resources`), *Het taaktype: Vast werk*
(`tussen-tut-5-toegewezen`) en *Nivelleren* (`tussen-tut-5-werkregel`), en tutorial 6 stap *Een baseline
opslaan* (`na-tut-5`), *De statusdatum* (`tussen-tut-6-baseline`), *De voorbereiding is klaar*
(`tussen-tut-6-statusdatum`), *Het ontgraven liep uit* (`tussen-tut-6-voorbereiding`), *De wapening, de keuring
en de stort* (`tussen-tut-6-ontgraven`) en *Het funderingsmetselwerk loopt* (`tussen-tut-6-fundering`).
Tutorial 7 heeft geen Opnieuw: het verandert het project niet.

## Wat de extensie-API niet kan (en wat dat voor tutorial 5 betekent)

`api.data` kan taken en relaties schrijven, maar geen kalender, instellingen, resources, toewijzingen,
werkregels of nivellering. Gevolgen:

- **Tutorial 4** heeft dat probleem niet meer: een duur in uren is gewoon taakdata (`durationUnit: 'hours'`),
  die Toon mij met `updateTask` klaarzet. De app-instelling *Urenplanning* bestaat sinds app-commit fe0af6e28
  (23 oktober 2026) niet meer, en daarmee ook de stap die hem liet aanzetten.
- **Tutorial 5.** Resources, toewijzingen en `workRule` zijn te lezen (`getResources`, `getAssignments`,
  `task.workRule`) en dus te controleren, maar niet te schrijven. **Toon mij** opent daarom per stap, als
  het geopende project de stap nog niet heeft, een stand van de generator waarin hij gedaan is (als nieuw
  tabblad); staat de stap er al, dan laat Toon mij het project met rust:

  | Stap | Toon mij opent | Opnieuw laadt |
  |---|---|---|
  | 1 *Het startpunt* | `na-tut-4` | – |
  | 2 *Vijf resources aanmaken* | `tussen-tut-5-resources` | `na-tut-4` |
  | 3 *De metselaar op vier taken* | `tussen-tut-5-toegewezen` (alle twaalf) | `tussen-tut-5-resources` |
  | 4 *De timmerploeg en de kraan* | `tussen-tut-5-toegewezen` (alle twaalf) | – |
  | 5 *De stukadoor en het beton* | `tussen-tut-5-toegewezen` | – |
  | 6 *Het taaktype: Vast werk* | `tussen-tut-5-werkregel` (ook stap 7 en 8) | `tussen-tut-5-toegewezen` |
  | 7 *Een tweede stukadoor* | `tussen-tut-5-werkregel` (ook stap 8) | – |
  | 8 *Rekenen* | `tussen-tut-5-werkregel`, nivellering eruit, herberekenen | – |
  | 9 *Het histogram* | idem | – |
  | 10 *Overbezetting* | idem | – |
  | 11 *Nivelleren* | `na-tut-5`, herberekenen | `tussen-tut-5-werkregel` |

  Waarom zo:
  - De generator heeft geen stand per toewijsgroep. Stap 3–5 delen dus één stand, die met álle twaalf
    toewijzingen; de stap-tekst zegt dat Toon mij ook de volgende stap(pen) al doet. Liever één eerlijke
    stand dan een die de extensie half zou moeten nabouwen (dat kan ze niet).
  - Er is geen stand met Vast werk en nog één stukadoor. Toon mij op stap 6 opent daarom de stand met
    ook de tweede stukadoor, berekend; de tekst zegt het.
  - Opnieuw staat alleen waar de generator precies de beginstand van de stap levert, bij de eerste stap die
    vanuit die stand het document verandert. Niet bij stap 4, 5 en 7 (geen stand met een deel van de
    toewijzingen of met Vast werk en één stukadoor), niet bij *Rekenen* (de meegeleverde stand is al
    berekend, de stap zou meteen gedaan zijn) en niet bij histogram en overbezetting (die veranderen het
    document niet).
  - Stap 8–10 gebruikten eerst `na-tut-5` met de nivellering eruit (`levelingDelay: 0`, herberekenen). Dat
    levert dezelfde feiten op als `tussen-tut-5-werkregel` (nagerekend in de app-motor: datums, speling,
    kritiek pad, 46 werkdagen, toewijzingen en overbezette dagen, nl en en); de omweg is vervangen.
    Een nivellering in het eigen project (wie vanaf stap 11 terug gaat) haalt Toon mij er nog steeds uit.
  - De histogramstappen en de overbezettingsstap hebben geen controle (het histogram openen en een melding
    aanklikken laat niets achter in het document): *Klaar, volgende*.

## Tutorial 6 en 7: wat de API wel en niet kan

Gecontroleerd in de app-code (`src/extensions/extTypes.ts`, `extensionApi.ts`) en in de draaiende app:

- **Een baseline is niet te lezen en niet te schrijven.** `api.data` kent geen baselines, ook geen
  host-event. De stap *Een baseline opslaan* heeft dus geen controle (*Klaar, volgende*), en Toon mij opent
  daar ALTIJD `tussen-tut-6-baseline`: het paneel kan niet zien of de baseline er al is.
- **De statusdatum is te lezen** (`getProject().statusDate`) **maar niet te schrijven**: controle ja; Toon
  mij opent zo nodig `tussen-tut-6-statusdatum`.
- **Voortgang is te lezen** (`time.completion`, `time.actualStart`, `time.actualFinish`), dus elke
  invoerstap heeft een controle. Schrijven kan alleen met `updateTask`, de ruwe veldschrijfroute zonder de
  regels van de app (percentage ↔ werkelijke datums ↔ status, de startvraag, het weigeren van een datum
  na de statusdatum). Daarop bouwt Toon mij niet: hij opent een stand van de generator.
- **De app rekent een .ifc bij het openen altijd door** (`openExampleFromString` → herberekenen; de stand is
  dan niet *Verouderd*). De `tussen-tut-6-*`-standen zijn vóór Bereken vastgelegd, zoals de lezer ze heeft,
  maar na Toon mij of Opnieuw in stap 3–7 ziet de lezer een berekende planning, niet de oude berekening die de
  uitleg van die stap beschrijft. De tekst bij Toon mij en de intro zeggen dat, met de getallen hieronder. Bij
  Rekenen (stap 8) komt alles op `na-tut-6` uit.
- **Een urentaak heeft kloktijden.** De stort (`Fundering storten`, 6 u) heeft in `na-tut-6` een werkelijke
  start `2027-06-21T07:00` en een werkelijk einde `2027-06-21T14:00`; de lezer typt `21-06-2027 07:00` en
  `21-06-2027 14:00` in de tabel. Alleen de datum geeft 07:00 en 16:00, het begin en einde van de
  werkdag (in de app nagelopen): een stort van 8 uur, en de controle eist 14:00 als einde.
- **`scheduleSignature` dekt geen voortgang.** Zonder tweede vingerafdruk (`progressSignature`: statusdatum,
  percentage en werkelijke datums van de bladtaken) zou een berekening van vóór de invoer (bijvoorbeeld de
  laatste van tutorial 5) de stap *Rekenen* al groen maken. `progressCalculated` eist beide.
- **De tabelkolommen, het gekozen rapport, het papier, de PDF en het exportvenster zijn niet te lezen** en
  laten niets achter in het document: *Klaar, volgende*. Overwogen en afgewezen: `localStorage['ops-reportSettings']`
  lezen voor de rapportkeuze. Een eerder bewaarde keuze zou de stap
  dan meteen groen maken.

Per stap (alle controles zijn in de doorloop op 1600×950 en 1366×768, nl en en, op het goede moment groen
geworden):

| Stap | Controle | Toon mij | Opnieuw | Anker |
|---|---|---|---|---|
| T6 1 *Het startpunt* | project na tutorial 5 | opent `na-tut-5` | – | – |
| T6 2 *Een baseline opslaan* | geen (niet leesbaar) | opent altijd `tussen-tut-6-baseline` | `na-tut-5` | `ribbon-group:planning:baselines` |
| T6 3 *De statusdatum* | `statusDate` = 2027-06-28 | `tussen-tut-6-statusdatum` | `tussen-tut-6-baseline` | `ribbon-group:planning:baselines` |
| T6 4 *De voorbereiding is klaar* | vier taken 100 % met de juiste datums | `tussen-tut-6-voorbereiding` | `tussen-tut-6-statusdatum` | `ribbon:table:tableColumns` |
| T6 5 *Het ontgraven liep uit* | ontgraven 11–15 jun, 100 % | `tussen-tut-6-ontgraven` | `tussen-tut-6-voorbereiding` | `ribbon-tab:table` |
| T6 6 *De wapening, de keuring en de stort* | drie taken, stort met kloktijd | `tussen-tut-6-fundering` | `tussen-tut-6-ontgraven` | `ribbon-tab:table` |
| T6 7 *Het funderingsmetselwerk loopt* | start 25 jun, 50 %, geen einde | `tussen-tut-6-metselwerk` (ook stap 8) | `tussen-tut-6-fundering` | `ribbon-tab:table` |
| T6 8 *Rekenen* | alles ingevuld én berekend na die invoer | `na-tut-6` of alleen berekenen | – | `ribbon:table:calc` |
| T6 9 *De afwijking in de Gantt* | geen | idem | – | `ribbon-tab:start` |
| T6 10 *De afwijking in cijfers* | geen | idem | – | `ribbon:table:tableColumns` |
| T7 1 *Het startpunt* | project na tutorial 6 | opent `na-tut-6`, berekent | – | – |
| T7 2 t/m 7 | geen | – | – | `ribbon-tab:report`, `report-panel` (4×), `ribbon-tab:file` |

Toon mij in stap 3–7 opent de stand alleen als het geopende project (na tutorial 5) de stap en alles daarvoor
nog niet heeft; anders laat hij het project met rust. Toon mij vanaf *Rekenen* opent `na-tut-6` alleen als het
geopende project de voortgang niet heeft; staat alles erin maar is het niet berekend, dan berekent Toon mij
alleen (nagelopen). Opnieuw staat niet bij *Rekenen*: de beginstand (`tussen-tut-6-metselwerk`) is na het
openen al gerekend.

De zes `tussen-tut-6-*`-standen komen uit de app-generator (PR OpenAEC-Foundation/open-planner-studio#280,
branch `claude/tutorial-tussenstanden-tut6`); de getallen staan hieronder bij *De getallen in de tekst*. In de
app nagelopen (nl en en, 1600×950 en 1366×768): Toon mij op elke stap, in keten en per stap vanaf een leeg nieuw
project; Opnieuw op stap 2–7 (de stap staat daarna weer open); en een doorloop met echte invoer, ook na Opnieuw
halverwege, die na Bereken exact op `na-tut-6` uitkomt. Ingevoegde tabelkolommen blijven staan als Toon mij of
Opnieuw een nieuw tabblad opent.

## Ankers en de plek van het begeleidingspaneel

Het begeleidingspaneel staat rechtsonder en is hoog zodra de uitleg zichtbaar is. Het wijkt uit voor het anker
en voor een open venster, keert terug zodra de weg vrij is, en klapt vanzelf in tot een knopje als het naast
een venster nergens past (Kalenders op 1280×1050 of 1366×768); de gebruiker kan het ook zelf inklappen. Dat
gedrag zit in de app (app-PR #289); oudere app-builds legden het paneel over de knop Toepassen. Gecontroleerd
op 1600×950, 1280×1050 en 1366×768:

- Stappen in Eigenschappen hebben geen anker (het paneel zou naar links uitwijken over de takenlijst), behalve
  waar je links niets aanklikt: tutorial 3 *deadline-krap* en tutorial 5 *tweede-stukadoor* (blok
  Toewijzingen onderaan Eigenschappen) wijzen `properties-panel` aan.
- Tutorial 2 *uitloop* wijst `ribbon-tab:table` aan en niet `properties-panel`: op 1366×768 bedekt het paneel
  links dan de tabelrij en de kolom Duur waar je in klikt.
- Voor lintitems die een eigen component renderen (de keuzelijst *Toewijzen*, de indicator *Overallocatie*)
  wijst tutorial 5 de lintgroep aan (`ribbon-group:resources:resourceAssignment`,
  `ribbon-group:resources:overallocationIndicator`). Het item-anker raakte kwijt na een bezoek aan het tabblad
  Bestand (zoals bij het installeren van deze ZIP) gevolgd door een andere taakselectie; dat is opgelost in de
  app (app-PR #289), maar de groep blijft een goed anker.
- Tutorial 5 *overbezetting* wijst `rail:warnings` aan, het paneel Waarschuwingen waarin je de regel van de
  Metselaar aanklikt: dat paneel staat onderaan de rechterrail, precies onder het begeleidingspaneel, en het
  begeleidingspaneel wijkt alleen uit voor een anker. Het paneel Waarschuwingen opent pas na de klik op de
  statusbalk; tot dan is er geen markering.
- Tutorial 5 *histogram*: vanaf *tweede-stukadoor* (anker `properties-panel`) staat het paneel links, en op
  1366×768 bedekt het dan de resourcelijst onder de Gantt. Bovendien toont het histogram bij een geselecteerde
  taak alleen de resources van die taak, en het Stucwerk is na stap 6–7 nog geselecteerd. De tekst zegt daarom:
  eerst Esc, dan *Mobiele kraan* in de lijst of via *Resources › Histogram › Volgende* (in de app nagelopen:
  Esc heft de selectie op, drie keer Volgende geeft de kraan). Sinds app-PR #289 keert het paneel na
  *tweede-stukadoor* terug naar rechts, zodat de resourcelijst weer vrij ligt.

## De getallen in de tekst

Alle getallen komen uit de gegenereerde standen (en zijn in de draaiende app nagelopen). Wijzigt de
motor ze, dan wordt `tests/planning/check-tutorial-project.ts` in de app rood; pas dan hier de tekst aan.

- **`na-tut-1`**: zonder relaties begint alles op ma 7 juni 2027; laatste einde ma 14 juni
  (*Buitenspouwblad metselen*, 6 werkdagen, de enige kritieke taak). Oplevering staat op 7 juni.
- **`na-tut-2`**: 24 relaties, twee met lag (storten → funderingsmetselwerk +3, dekvloer → tegelwerk
  +5). Oplevering vr 6 aug 2027; statusbalk *Kritiek pad: 21 taken, 45 werkdagen*. Buitenspouwblad heeft
  2 werkdagen speling, Schilderwerk 6. Met 9 werkdagen metselen: oplevering ma 9 aug, *19 taken, 46
  werkdagen*; het binnenspouwblad, de dakelementen en de dakbedekking krijgen 1 werkdag speling.
- **`tussen-tut-3-bouwvak`**: `na-tut-2` + bouwvak Midden (ma 2 t/m vr 20 aug 2027). Oplevering vr 27
  aug, *21 taken, 45 werkdagen* (de bouwvak telt niet als werkdag); Tegelwerk begint di 24 aug (was 3
  aug), omdat de vijfde wachtdag van de dekvloer in de bouwvak valt. De kalender heeft de feestdagen
  van de generator (*24 feestdagen, 2026–2028*). Met `5ed` op die lag begint het
  tegelwerk ma 23 aug.
- **`na-tut-3`**: `tussen-tut-3-bouwvak` + SNET 14 jul op *Kozijnen plaatsen* (was vr 9 jul) +
  deadline vr 10 sep op de oplevering. Oplevering wo 1 sep, *8 taken, 48 werkdagen*; Start bouw t/m
  Dakbedekking 3 werkdagen speling, Buitenspouwblad 5. Deadline 10 sep: gehaald met 7 werkdagen marge.
  Wat-als deadline vr 27 aug: *1 deadline(s) overschreden*, *21 taken*, oplevering blijft 1 sep,
  totale speling −3 dagen.
- **`na-tut-4`**: `na-tut-3` + drie taken in uren (gepind in `check-tutorial-project.ts`). Fundering storten (6 u)
  vr 18 jun 07:00–14:00, Kanaalplaatvloer leggen (5 u) vr 25 jun 14:00 – ma 28 jun 10:00, Dakelementen plaatsen (6 u)
  ma 5 jul 10:00 – di 6 jul 08:00 (werkdag 07:00–12:00 en 13:00–16:00, 8 netto-uren). Een dagtaak na een urentaak
  begint op het eindmoment van die taak, ook midden op de dag: Funderingsmetselwerk wo 23 jun 14:00 – vr 25 jun 14:00
  (na 3 dagen lag), Binnenspouwblad ma 28 jun 10:00 – ma 5 jul 10:00, Dakbedekking di 6 jul 08:00 – do 8 jul 08:00.
  Oplevering blijft wo 1 sep, *8 taken, 48 werkdagen*. Totale speling van Start bouw t/m Dakbedekking 3,875 dagen (de
  tabel toont 3,88d; na `na-tut-3` 3): de drie urentaken zijn samen 7 uur (2 + 3 + 2) korter dan hele dagen, 0,875 dag.
  Buitenspouwblad 5,625 (5,63d). Wat-als dakelementen 12 u: ma 5 jul 10:00 t/m di 6 jul 15:00, Dakbedekking di 6 jul
  15:00 – do 8 jul 15:00, speling dakelementen, binnenspouwblad en dakbedekking 3,125 dagen (3,13d); oplevering en
  *8 taken, 48 werkdagen* blijven.
- **`tussen-tut-5-resources`**: `na-tut-4` + de vijf resources (Timmerploeg Ploeg 1, Metselaar Arbeid 1,
  Mobiele kraan Materieel 1, Stukadoor Onderaannemer 2, Beton Materiaal 50 m³), geen toewijzingen. Planning
  gelijk aan `na-tut-4`: oplevering wo 1 sep, *8 taken, 48 werkdagen*.
- **`tussen-tut-5-toegewezen`**: + de twaalf toewijzingen (beton 8 m³/dag op de stort), berekend. Oplevering
  nog wo 1 sep, *8 taken, 48 werkdagen*; Stucwerk 4 werkdagen (vr 23 – wo 28 jul) met 1 stukadoor; de
  metselaar al 6 dagen overbezet (ma 28 jun – ma 5 jul), omdat binnen- en buitenspouwblad allebei ma 28 jun
  10:00 beginnen, direct na de kanaalplaatvloer (vr 25 jun 14:00 – ma 28 jun 10:00).
- **`tussen-tut-5-werkregel`**: + Stucwerk op Vast werk met twee stukadoors, berekend: Stucwerk 16u, vr 23 – ma
  26 jul (2 werkdagen), oplevering ma 30 aug, *8 taken, 46 werkdagen*, de metselaar 6 dagen overbezet (28 jun
  – 5 jul). Dit is de stand vóór het nivelleren.
- **`na-tut-5`**: `na-tut-4` + vijf resources, twaalf toewijzingen, Stucwerk op Vast werk met twee
  stukadoors (32u → 16u, 4 → 2 werkdagen, vr 23 – ma 26 jul) en genivelleerd. Vóór het nivelleren: oplevering
  ma 30 aug, *8 taken, 46 werkdagen*, de metselaar 6 dagen overbezet (28 jun – 5 jul: 2 eenheden op 29 jun –
  2 jul, 1,25 op 28 jun en 1,375 op 5 jul); binnenspouwblad ma 28 jun 10:00 – ma 5 jul 10:00 met 3,88 dagen
  speling, buitenspouwblad ma 28 jun 10:00 – di 6 jul 10:00 met 5,63. In het histogram staat de kraan op 25
  jun, 28 jun, 5 jul en 6 jul voor 0,25, 0,375, 0,625 en 0,125 eenheid (2, 3, 5 en 1 van de 8 uur:
  kanaalplaatvloer vr 25 jun 14:00 – ma 28 jun 10:00, dakelementen ma 5 jul 10:00 – di 6 jul 08:00) en het
  beton op 18 jun voor 6 m³. Nivelleren stelt voor: buitenspouwblad 28-06-2027 10:00 → 05-07-2027 10:00, *5 d*,
  projecteinde ongewijzigd. Na het nivelleren: buitenspouwblad ma 5 jul 10:00 – di 13 jul 10:00
  (nivelleervertraging 5), speling 0,63 dag (5 uur) voor het buitenspouwblad en voor Start bouw t/m de
  kanaalplaatvloer (was 3,88), niemand overbezet, oplevering ma 30 aug, *8 taken, 46 werkdagen*.
- **`tussen-tut-6-*`** (vóór Bereken vastgelegd; in het bestand nog de planning van `na-tut-5`, einde 30 aug):
  `-baseline` = `na-tut-5` + baseline *Basisplanning* (`Baseline` in de en-variant), `-statusdatum` + statusdatum
  28 jun, `-voorbereiding`, `-ontgraven`, `-fundering` en `-metselwerk` + de voortgang tot en met die stap
  (dezelfde datums als `na-tut-6`). Zo geopend (de app rekent dan) geeft de statusbalk:
  `-baseline` *Einde: 30-08-2027*, *8 taken, 46 werkdagen*; `-statusdatum` *Einde: 20-09-2027 10:00*, *22 taken, 46
  werkdagen*, *1 deadline(s) overschreden* (alles op of na 28 jun, Start bouw 28 jun); `-voorbereiding` *Einde:
  14-09-2027 10:00*, *15 taken, 57 werkdagen*, deadline overschreden, Voorbereiding 100 %; `-ontgraven` *Einde:
  10-09-2027 10:00*, *14 taken, 55 werkdagen*, geen deadline overschreden, wapening op 28 jun, Fundering 23,9 %;
  `-fundering` *Einde: 01-09-2027 12:00*, *11 taken, 48 werkdagen*, funderingsmetselwerk 28–29 jun, Fundering 68,7 %;
  `-metselwerk` gelijk aan `na-tut-6`. Het einde staat met kloktijd in de statusbalk zodra het niet op het einde van
  een werkdag valt. Gepind in `check-tutorial-project.ts` van de app (nl en en).
- **`na-tut-6`**: `na-tut-5` + baseline *Basisplanning* (`Baseline` in de en-variant; oplevering ma 30 aug 16:00),
  statusdatum ma 28 jun 2027 en voortgang: Start bouw 7 jun, Bouwplaats 7–8 jun, Tuin 9 jun, Uitzetten 10 jun,
  Funderingssleuf ontgraven 11–15 jun (3 in plaats van 2 werkdagen), Wapening 16–18 jun, Inspectie 18 jun,
  Fundering storten ma 21 jun 07:00–14:00, Funderingsmetselwerk gestart vr 25 jun op 50 %. In `na-tut-5` heeft het
  ontgraven 0,63 dag (5 uur) speling tot de SNET van Kozijnen plaatsen (14 jul); het is daar niet kritiek. Statusbalk
  *Kritiek pad: 11 taken, 47 werkdagen*, *Einde: 31-08-2027 12:00*: oplevering di 31 aug 12:00, 5 werkuren na de
  baseline. Kritiek: Funderingsmetselwerk, Kanaalplaatvloer, Buitenspouwblad, Kozijnen, Achtergevel doorbreken,
  Installaties, Stucwerk, Dekvloer, Tegelwerk, Opleverpunten, Oplevering; de acht voltooide taken zijn niet kritiek.
  Fase Voorbereiding 100 %, Fundering 80,6 % (6,75 van 8,375 werkdagen gewicht; het gewicht per taak is exact: stort 0,75,
  kanaalplaatvloer 0,625). Funderingsmetselwerk 25–28 jun (restwerk 1 werkdag op de
  statusdatum), Kanaalplaatvloer di 29 jun 07:00–12:00 (baseline vr 25 jun 14:00 – ma 28 jun 10:00). Zonder
  voortgang, alleen met statusdatum en Bereken: alles wat niet begonnen is schuift naar 28 jun, oplevering 20
  sep 10:00, *1 deadline(s) overschreden*.
  Variance (alle bladtaken): 19 *Later*, 0 *Eerder*, 4 *Op schema*, *Projecteinde: +0,6 werkdagen*. De kolommen Δ
  start en Δ einde tellen werkuren op de projectkalender, getoond als werkdagen met één decimaal: ontgraven 0 / +1;
  wapening, inspectie en stort +1 / +1; funderingsmetselwerk t/m dakbedekking +1,3 / +1,3 (10 werkuren); kozijnen t/m
  Oplevering +0,6 / +0,6 (5 werkuren). De tabelkolom Eindafwijking toont 0d, 1d, 1,3d en 0,6d. Voortgangsrapport:
  statusdatum 28-06-2027, periode 29-05-2027 – 28-06-2027, vooruitblik t/m 29-07-2027, baseline-einde 30-08-2027,
  prognose-einde 31-08-2027, Δ einde +0,6, gepland 30,1 % (13 van 43,125 werkdagen, waarvan 5 van de 40 werkuren van
  het binnenspouwblad, dat volgens de baseline op 28 jun om 10:00 begon), werkelijk 24,9 % (10,75), 8 / 23 voltooid, 1 in uitvoering, 14 niet gestart, 11 kritiek. PDF (A4 liggend):
  `<project>-voortgang.pdf` (en `-progress.pdf`) en `<project>-afwijkingen.pdf` (en `-variance.pdf`). Een export
  meldt in een browser zonder opslagvenster *Opgeslagen als download*; Chromium toont een opslagvenster.
- **`na-tut-7`**: gelijk aan `na-tut-6` (een rapport is geen projectdata); bestand byte-gelijk.

## `minAppVersion`: 2026.10.0

`minAppVersion` staat op `2026.10.0`, de eerste app-release met extensiecontract 1.4 (besluit eigenaar,
2026-10-07; release v2026.9.0 heeft contract 1.0.0). Pas na die release een catalogusentry maken.

## Beelden

`img/<taal>/tut-<n>-<onderwerp>.webp` zijn **gegenereerd**, niet met de hand gemaakt. In een checkout van de app:

```bash
npm run gen:docs-screenshots -- --out <pad naar extensions/tutorials>
# alleen een paar tutorials: -- --out <map> --only tut-3-kalender,tut-4-uren
```

Dat draait per tutorial het stapscript van de app (`tests/browser/tutorials/tut-<n>.ts`): dezelfde stappen,
knopnamen en invoer als de tekst hier, met echte klikken en toetsen vanaf de stand van de generator, een
controle na elke stap en aan het eind een vergelijking met de eindstand (`na-tut-<n>`). Pas als alles groen is,
vervangt het `img/<taal>/tut-*.webp`. Alleen licht thema, venster 1280×1050 (de tabel van tutorial 6 tijdelijk
1440 breed, de rapporten van tutorial 7 1000), WebP-kwaliteit 0,9. Dezelfde stapscripts draaien in de CI van de
app zonder beelden: wordt een knop hernoemd of verandert een uitkomst, dan wordt de tutorial daar rood.

Welke beelden, en waar (`STEP_IMAGES` in `main.js`, met alt-tekst in nl en en):

- alleen waar het beeld iets toevoegt: een venster dat je moet invullen (Nieuw project, Type relatie,
  Feestdagen genereren, Instellingen › Planning) en wat je na een stap ziet als dat in woorden lastig is (de
  Gantt na Bereken, het histogram, de afwijking, de rapporten). Eén tot vijf per tutorial;
- `at: 'task'` onder de opdracht (het venster tijdens de stap), `at: 'explain'` in *Wat je nu ziet, en
  waarom*, na de eerste alinea (die zegt wat je ziet);
- in het artikel staan ze allemaal; in het paneel alleen `panel: true`: de twee kleine uitsneden uit de
  rechterrail (Waarschuwingen in tutorial 3, Taaktype in tutorial 5), ±300 px breed en dus leesbaar in het
  paneel, en precies waar het paneel overheen kan liggen. De grote beelden zouden in het paneel (296 px)
  onleesbaar klein worden.

Tutorial 1, 4 en 5 zeggen *dubbelklik* in de velden **Duur**, **Max. eenheden**, **Inzet** en **Eenh./dag**:
dat selecteert de waarde, ook als het veld al de focus heeft. Sinds app-commit `039d1be97` (21 oktober 2026)
selecteert één klik in een veld dat nog geen focus had de waarde ook; de tekst zegt niet meer dat één klik de cursor
achter de oude waarde zet (in de app nagelopen op `514f3059c`: één klik en `3` typen geeft 3).

## Projectbestanden

`projects/<taal>/start-tut-1.ifc`, `na-tut-1.ifc`, `na-tut-2.ifc`, `tussen-tut-3-bouwvak.ifc`,
`na-tut-3.ifc`, `na-tut-4.ifc`, `tussen-tut-5-resources.ifc`, `tussen-tut-5-toegewezen.ifc`,
`tussen-tut-5-werkregel.ifc`, `na-tut-5.ifc`, `tussen-tut-6-baseline.ifc`, `tussen-tut-6-statusdatum.ifc`,
`tussen-tut-6-voorbereiding.ifc`, `tussen-tut-6-ontgraven.ifc`, `tussen-tut-6-fundering.ifc`,
`tussen-tut-6-metselwerk.ifc`, `na-tut-6.ifc` en `na-tut-7.ifc` zijn **gegenereerd**, niet met de hand gemaakt. Alle
standen komen uit de generator van de app. In een checkout van de app:

```bash
npm run gen:tutorial-project -- --out <map>
# kopieer daarna <map>/<taal>/start-tut-1.ifc, na-tut-1.ifc, na-tut-2.ifc, tussen-tut-3-bouwvak.ifc,
# na-tut-3.ifc, na-tut-4.ifc, tussen-tut-5-resources.ifc, tussen-tut-5-toegewezen.ifc,
# tussen-tut-5-werkregel.ifc, na-tut-5.ifc, de zes tussen-tut-6-*.ifc, na-tut-6.ifc en na-tut-7.ifc
# naar projects/<taal>/
```

`tussen-tut-3-bouwvak` is `na-tut-2` plus de bouwvak in de kalender. De extensie-API kan de kalender
niet wijzigen, dus **Toon mij** op de bouwvakstap opent dit project (als nieuw tabblad) in plaats van de
kalender aan te passen; **Opnieuw** op de constraintstap laadt hem als beginstand van die stap.

De drie `tussen-tut-5-*`-standen (app-generator, PR OpenAEC-Foundation/open-planner-studio#279, branch `claude/tutorial-tussenstanden-tut5`) zijn er
om dezelfde reden: de API kan geen resources, toewijzingen of werkregels schrijven. De zes `tussen-tut-6-*`-standen
(app-generator, branch `claude/tutorial-tussenstanden-tut6`) idem: de API kan geen baseline, statusdatum of (via
de regels van de app) voortgang schrijven.

Alle 36 bestanden zijn op 11 december 2026 opnieuw gegenereerd voor versie 1.3.1 (app-PR
OpenAEC-Foundation/open-planner-studio#1680: de voortgang van een fase weegt taken met hun exacte duur en wordt
onafgerond bewaard). Alleen `na-tut-6` en `na-tut-7` veranderen inhoudelijk: Fundering 0.8059701492537313 (6,75 van
8,375) in plaats van 0,81; de andere bestanden krijgen alleen nieuwe GUID's en tijdstempels. Op 7 december 2026 (app op `main` `514f3059c`, versie 1.3.0) waren ze ook al
opnieuw gegenereerd. De
vorige bestanden kwamen van vóór het minutenmodel: zonder `TimeModel`, schema `IFC4X3` in plaats van
`IFC4X3_ADD2`, en vanaf `tussen-tut-3-bouwvak` met de oude feestdagenreeks (41 perioden; de generator van nu
geeft *24 feestdagen, 2026–2028*). Hun einddatums stonden in de oude datumvorm (07:00 van de laatste dag). De app
van nu rekent zulke bestanden bij het openen om: `na-tut-1`, `na-tut-4`, `na-tut-5` en `na-tut-6` openden met de
melding over die omrekening en stonden meteen op *Niet opgeslagen* (in de app nagelopen; `na-tut-2`, `na-tut-3` en
`tussen-tut-3-bouwvak` openden schoon). De nieuwe bestanden openen schoon, zonder melding, in de stand die de
tekst beschrijft; alle zeven tutorials eindigen in nl en en op de meegeleverde eindstand.

## ZIP maken en leveren via CI

De tutorials worden uitsluitend in GitHub CI gepakt. Het bestaande inhoudsrecept blijft:
`manifest.json main.js projects/nl/*.ifc projects/en/*.ifc img/nl/*.webp img/en/*.webp`.
De vaste lijst staat in [tutorial-package-files.txt](../../scripts/tutorial-package-files.txt):
2 bronbestanden, 18 IFC-bestanden per taal en 19 WebP-afbeeldingen per taal, samen **exact 76 entries**.
Een ontbrekend of extra bestand onder `projects/` of `img/`, een afwijkende ZIP-entry, een dubbel pad,
een symlink of afwijkende bron-/assetbytes maakt de controle rood. De appgrenzen blijven 24 MiB per
bestand en 48 MiB samen.

### Versie en bestaande installaties

De bron levert versie **1.3.3**: een fase toont haar duur in de standaardmaat van het project, ook als haar taken
in uren lopen (OpenAEC-Foundation/open-planner-studio#1703, alleen de weergave). In de aanbouw staat het project in
dagen, dus Fundering toont 11,38d en later 12,63d en Ruwbouw 15,63d in plaats van 91u, 101u en 125u. Datums, speling
en de projectbestanden veranderen niet; de beelden `tut-4-kloktijden`, `tut-5-overbezetting`, `tut-6-voortgang` en
`tut-6-afwijking-gantt` komen opnieuw uit de app. 1.3.2: tutorial 6 noemt de voortgang van de fase Fundering zoals de app haar toont, 80,6 %
(6,75 van 8,375 werkdagen), in plaats van 81 %. 1.3.1: de app weegt de voortgang van fasen en rapporten met de exacte duur van een taak,
niet meer afgerond op een tiende werkdag; *Gepland* telt de werktijd binnen de dag; de afwijking tegen de baseline
telt werkuren en toont werkdagen met één decimaal (OpenAEC-Foundation/open-planner-studio#1680). Tutorial 6 en 7
rekenen daarom met 0,75 en 0,625 werkdagen voor de taken in uren, het voortgangsrapport toont *Gepland* 30,1 % en
*Werkelijk* 24,9 % in plaats van 31 % en 25 %, de afwijking van de oplevering is +0,6 in plaats van +1, en de beelden
`tut-7-variance` en `tut-7-voortgangsrapport` en de bestanden `na-tut-6`/`na-tut-7` zijn
bijgewerkt. 1.2.2 tot en met 1.2.4 zetten tutorial 5 gelijk met de app (issue
OpenAEC-Foundation/open-planner-studio#1616). 1.3.0 loopt alle zeven tutorials na tegen de app op `main`, nl en en:
tutorial 4 verliest de stap *Urenplanning aanzetten* (de instelling bestaat niet meer) en volgt de kloktijden van
nu; tutorial 2, 3, 6 en 7 krijgen de huidige labels, getallen en gidslinks; tutorial 5 een controle die het
stucwerk in uren herkent; tutorial 1 legt uit waarom een losse startmijlpaal aan het einde van de dag staat; de
zinnen dat één klik de cursor achter de oude waarde zet zijn weg; alle beelden en alle 36 projectbestanden komen
opnieuw uit de app. De bestaande ZIP's 1.2.0 tot en
met 1.3.2 blijven intact; de nieuwe URL wordt
`https://raw.githubusercontent.com/OpenAEC-Foundation/open-planner-studio-extensions/main/extensions/tutorials/tutorials-1.3.3.zip`.
Dat geeft de nieuwe bytes een eigen versie en download-URL. De catalogus en het ZIP-manifest moeten
exact hetzelfde id en versienummer hebben: de app weigert een verschil. `minAppVersion` blijft `2026.10.0`.

Een versie-bump werkt bestaande installaties niet automatisch bij: de app markeert een catalogusitem
als geïnstalleerd op basis van het id. Een gebruiker kan de nieuwe ZIP lokaal installeren (vervangt
hetzelfde id na toestemming), of de oude extensie verwijderen en opnieuw via de catalogus installeren.
De catalogus heeft een app-cache van 30 minuten. Dit PR verandert die app-routes niet.

### Workflow en artefact

[De workflow](../../.github/workflows/tutorials-package.yml) draait op PR’s naar `main` en pushes op `main`.
Hij checkt de PR-**head**, niet de tijdelijke mergecommit, en gebruikt alleen leesrechten.
Er is geen dispatch, tag/release, automatische writeback of publicatiestap.

1. Node 22 controleert `main.js` met `--check` (syntax, geen tutorialuitvoering).
2. De contracttests bewaken onder meer ontbrekende/extra/dubbele paden, gewijzigde bron-/assetbytes,
   reproduceerbaarheid en weigering van een oud pakket of verkeerde catalogusmetadata.
3. De builder maakt en herleest de ZIP; alle 76 entries moeten bytegelijk zijn aan de bronbestanden.
4. CI bewaart het artefact **`tutorials-<versie>-<headsha>-<poging>`** gedurende 14 dagen, met:
   - `tutorials-<versie>.zip` en `tutorials-<versie>.zip.sha256`;
   - `package-inputs.json`: head, versie, entryaantal en grootte/SHA-256 van elk bronbestand;
   - `catalog-entry.json`: uitsluitend het voorstel voor de tutorials-entry, met de werkelijk gebouwde hash.
5. **Na de upload** volgt de strikte leveringspoort: de gecommitteerde ZIP moet exact dezelfde bytes
   hebben als de herbouw uit de actuele bron. Ook catalogusversie, `minAppVersion`, raw-URL, SHA-256 en
   de geldigheid van `lastUpdated` worden gecontroleerd. Geen tijdelijke uitzondering of foutonderdrukking.

Tijdens de voorbereidingscommit zijn het nieuwe CI-artefact en de latere leveringscommit twee aparte
stappen: de bestaande ZIP/catalogus leveren nog de vorige versie. De laatste CI-stap blijft daarom rood tot de
juiste ZIP van de nieuwe versie en catalogusmetadata zijn gecommit. Een beschikbare ZIP betekent nog geen groene leveringspoort.

### Reproduceerbaarheid en afronden

Dezelfde 76 bestanden krijgen een vaste lexicografische volgorde, ZIP-tijd `1980-01-01 00:00:00`,
reguliere bestandsmodus 0644, geen extra velden/commentaar en compressiemethode **STORE**. Daarmee hangt
de ZIP niet af van bestandstijden, tijdzone of zlib-versie. Dit is het bestaande `zip -X`-inhoudsrecept
met genormaliseerde metadata; circa 2,7 MB blijft ruim binnen de appgrenzen. De app ondersteunt STORE.
Head en catalogusdatum zitten buiten de ZIP, zodat alleen een catalogus-/documentatiecommit dezelfde
ZIP reproduceert. Wijzigt een van de 76 bronbestanden, dan moet een nieuw CI-artefact worden gebruikt.

De reviewer/ouder rondt het concrete pakket als volgt af:

1. Download het artefact van de bedoelde head en run met `gh run download <run-id> --repo
   OpenAEC-Foundation/open-planner-studio-extensions --name tutorials-<versie>-<headsha>-<poging> --dir <artefactmap>`.
   Controleer de head in `package-inputs.json`, de ZIP-digest en de 76 bron-/assetbytes. De `.sha256`
   hoort bij de binnenste tutorials-ZIP; de Actions-artefactdigest hoort bij de transportcontainer.
2. Kopieer de ongewijzigde CI-ZIP naar `extensions/tutorials/tutorials-<versie>.zip` en voeg die met
   `git add -f` toe. Neem de tutorials-entry uit `catalog-entry.json` over en zet `lastUpdated` op de
   werkelijke leveringsdatum. Andere catalogusentries en het oude pakket blijven gelijk.
3. Commit en push volgens de gewone reviewafspraken (agents: hooks uit). Die push bouwt opnieuw uit
   de definitieve head en controleert bron, ZIP en catalogus; wacht op groene CI en onafhankelijke review.
4. Een gewone merge naar `main` levert de raw-bestanden. Controleer daarna de werkelijk geleverde ZIP,
   catalogushash en gecorrigeerde `main.js`.
   Een tag of GitHub Release is niet nodig.

De actions zijn op volledige commits gepind volgens de
[officiële beveiligingsrichtlijn](https://docs.github.com/en/actions/reference/security/secure-use).
De gebruikte inputs volgen [checkout](https://github.com/actions/checkout),
[setup-node](https://github.com/actions/setup-node) en [upload-artifact](https://github.com/actions/upload-artifact).
De ZIP-metadata en STORE volgen de [Python-documentatie](https://docs.python.org/3.12/library/zipfile.html).
