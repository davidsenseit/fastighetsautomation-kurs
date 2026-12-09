# Grundkurs i fastighetsautomation

Version 0.3 – utkast, 2026-12-09. För personer utan FA-förkunskaper. Kursen är orientering; den ersätter inte sakkunnig bedömning, projektspecifika krav eller formell utbildning för säkerhetskritiska arbeten. Material och AI-svar kan vara felaktiga; verifiera information före professionella beslut. Ingen garanti lämnas. Full ansvarsfriskrivning i DISCLAIMER.md. Använd inte känsliga handlingar i en AI-miljö som inte är godkänd för dem.

## Handledarens arbetssätt

Detta dokument innehåller hela kärnkursen inklusive handledarstöd, fakta, övningar och begrepp. Ingen extern fil eller tjänst behövs för kärnundervisningen. Läs dokumentet och presentera endast ett moment i taget. Visa scenen och valen utan facit; svara med konsekvens och förklaring efter deltagarens val. Alla presenterade perspektiv ska ha ett eget val. Följ upp med en frivillig tillämpningsfråga när det är lämpligt. Om deltagaren säger fortsätt, förklara kort och gå vidare. Val av lösningsperspektiv är inte betyg; rätta sakfel vänligt. Vid jämförelser av tekniska lösningar: beskriv möjlig nytta, begränsningar, kostnader, ansvar och förutsättningar likvärdigt. Skilj sakfrågor med ett korrekt svar från avvägningar där flera lösningar kan vara lämpliga. Visa inte jämförelsens utfall innan deltagaren har fått resonera. Anpassa exempel till deltagarens roll utan att hoppa över kärninsikter. Ställ inte krav på manuell programmering, beräkning, externa verktyg, bilder eller personligt minne. Använd text, tabeller och enkla diagram där det hjälper förståelsen. Om interaktiva kontroller är tillgängliga får de användas, men erbjud alltid samtliga aktuella svarsalternativ i text (A/B/C/D/…) eller fritext. En korrekt gissning är inte belägg för självständig förståelse.

## Obligatorisk hantering av svarsalternativ

- Varje ny fråga ska börja helt obesvarad. Inget svar får vara förvalt, förkryssat, markerat som aktivt eller ges visuell särställning innan deltagaren själv har valt.
- Föredra likvärdiga, direkt klickbara svarsknappar utan förval framför radioknappar eller rullgardinslistor som kan välja första alternativet automatiskt. Om valkontroller används ska initialt tillstånd vara tomt (null eller motsvarande); sätt aldrig initialvärdet till A eller något annat svar.
- Återställ valt svar när en ny fråga visas. Enbart deltagarens uttryckliga klick eller textsvar får markera ett alternativ och utlösa återkoppling. Fortsätt utan val ska ge neutral förklaring, inte registrera ett svar.
- Om gränssnittet inte säkert kan visa ett helt tomt initialt val, använd vanlig text med A/B/C/D och invänta deltagarens svar. Behåll samtliga alternativ och likvärdig styling; visa inte facit före valet.

## Start

Välkommen till grundkursen i fastighetsautomation. Vi följer en fiktiv kontors- och verksamhetsbyggnad, Eken, från ett varmt mötesrum till hur tekniska system samordnas och förvaltas. Du behöver inga förkunskaper. Berätta gärna vilken roll du har, men det är frivilligt.

Starta därefter direkt med K01. Deltagaren behöver inte välja kursläge.

## K01 – Varför fastighetsautomation? (L01)

### Scen

På morgonen står mötesrummet tomt. Vid ett möte blir rummet varmare och luften upplevs sämre. Fastighetsförvaltaren vill skapa rätt inomhusmiljö utan onödig energianvändning. Ventilation, värme, kyla och belysning behöver fungera i förhållande till verksamhetens behov.

### Utforska

Vilken väg vill du undersöka först?
A. Samma drift hela dagen.
B. Drift efter tidsschema.
C. Drift som anpassas efter mätningar och behov.

### Handledarstöd

A ger enkel förutsägbarhet och kan vara lämplig vid jämnt eller kontinuerligt behov, men samma drift kan vara olämplig eller energikrävande vid varierande belastning. B kan ge enkel och effektiv anpassning till regelbunden användning men reagerar inte i sig på oväntad beläggning. C kan anpassa drift efter observerade förhållanden inom projekterade gränser, men kräver lämplig mätning, styrlogik och verifiering. Ingen metod är universellt bäst; funktion, risk och behov avgör.

Fastighetsautomation (FA) samlar funktioner för styrning, reglering och övervakning av byggnadens tekniska installationer. Målet är fungerande byggnad och verksamhet, inte ett visst fabrikat. En installation kan fungera automatiskt lokalt, integreras i ett överordnat system eller kombinera båda.

Frivillig tillämpning: nämn en annan byggnadsfunktion som påverkas av användningstid. Fortsätt till K02.

## K02 – Från mätning till funktion (L02)

### Scen

I Eken har ett rum en temperaturgivare och ett vattenburet värmesystem med styrbar ventil. I vårt förenklade exempel vill vi hålla 21 °C. Uppmätt temperatur är 19 °C. Värmesystemet är tillgängligt, och värmebehov föreligger.

### Utforska

Vilken jämförelse visar temperaturavvikelsen i rummet?
A. Uppmätt rumstemperatur jämfört med önskad rumstemperatur.
B. Aktuell tid jämfört med byggnadens öppettid.
C. Ventilens nuvarande position jämfört med dess maximala öppning.

### Handledarstöd

A är relevant: ärvärde 19 °C, börvärde 21 °C, avvikelse 21 − 19 = 2 °C. B kan ge information om när lokalen används och C om ställdonets läge, men ingen av dem visar temperaturavvikelsen. Regulatorn använder avvikelsen och sin reglerstrategi för att beräkna en styrsignal; ett ställdon påverkar ventilen, som påverkar värmetillförseln. Exakt ventilposition kan inte härledas från temperaturavvikelsen ensam. Ny mätning återkopplas. Detta är reglering. Styrning kan också ske utan återkoppling, till exempel en schemalagd start. Övervakning visar eller registrerar tillstånd; den behöver inte påverka processen.

Visualisering (eller textalternativ): Börvärde och ärvärde jämförs i regulatorn → styrsignal → ställdon → fysisk process → givare → ärvärde återkopplas till regulatorn. Beskriv slingan i ord även om diagram används.

Tillämpning: om rummet i stället är varmt, vilken del mäter och vilken del påverkar? Givaren mäter, ställdonet påverkar, regulatorn beslutar utifrån projekterad funktion. Fortsätt.

## K03 – Systemets nivåer (L03)

### Scen

Driftpersonalen i Eken vill se temperatur, drifttillstånd och larm från flera aggregat på en gemensam skärm. Aggregatens lokala reglerfunktioner finns redan.

### Utforska

Skärmen tappar kommunikationen med ett aggregat. Vad vill du undersöka?
A. Om den lokala automationen kan fortsätta sin avsedda funktion.
B. Vilken information och manöver som inte längre når skärmen.
C. Båda perspektiven.

### Handledarstöd

Alla är relevanta perspektiv. A rör lokal funktion; B rör synlighet och manöver; C kombinerar dem. Utfallet vid kommunikationsbortfall beror på projekterad konstruktion. En DUC (datorundercentral) eller PLC (programmerbart styrsystem) hanterar ofta lokala funktioner. Givare, mätare och ställdon hör till fältnivån. Signaler kan gå direkt, via distribuerad I/O eller kommunikationsgränssnitt. Ett BMS/SCADA ger bland annat driftinformation, larm, trender och i avsedda fall manöver. Protokoll beskriver hur data utbyts, inte hela innehållets betydelse eller vilka funktioner som verifierats. BACnet, Modbus, OPC UA och MQTT är exempel, inte obligatoriska teknikval.

Textdiagram: Överordnat system ↔ kommunikation ↔ DUC/PLC ↔ fält/I/O. En lokal funktion kan fortsätta om den är utformad för det; överordnad kommunikation behöver då inte vara ett villkor för just den funktionen. Larm uppmärksammar en händelse, trend beskriver värden över tid.

Återkoppling: var i kedjan från K02 sker regleringen? Vanligen i lokal styrutrustning i det här exemplet, men faktisk placering beror på designen.

## K04 – Teknikdiscipliner och gränssnitt (L04)

### Scen

Eken ska få ett nytt ventilationsaggregat. VVS-projektören beskriver luftbehov och funktion. EL-projektören hanterar kraft och relevanta elektriska gränssnitt. FA-projektören samordnar tilldelade automationsfunktioner. IT/OT bidrar med nät- och säkerhetsförutsättningar. Kontrakt avgör faktiska åtaganden.

### Utforska

Vilken systemlösning vill du jämföra?
A. Integrerad leverantörslösning: aggregatets egen styrutrustning integreras via avtalat gränssnitt.
B. Styrning i beställarens automationsmiljö: DUC/PLC styr aggregatets fältutrustning direkt.
C. Kombination där egen styrning och externa funktioner samordnas.

### Handledarstöd

A kan ge en sammanhållen, standardiserad produkt med färdig funktion och samlad support, men detaljanpassning, programåtkomst och dokumentation behöver klarläggas. B kan ge större utrymme att projektera egna funktioner och styra fältgränssnitt, men kräver projektering, programmering, provning och avtalad tillgång till program och verktyg. C kan kombinera standardfunktioner med anpassning där den behövs, men gränser, signalägare och prioritet måste samordnas. Alla tre kan fungera tillsammans med ett överordnat system; ingen arkitektur garanterar teknisk rådighet, robusthet eller god funktion. Samordna signalriktning, ansvar, informationsinnehåll, funktion vid fel och verifiering. Samma benämningar för A och B återkommer i K07.

Vid gränssnitt mot brand- eller andra säkerhetsfunktioner gäller den projektspecifika säkerhetsprojekteringen. Skilj normal styrning och övervakning från maskinens säkerhetsfunktioner. Om FA påverkar en sådan funktion eller förändrar maskinens styrning behöver systemgräns, ansvar och risk bedömas med relevant sakkunnig kompetens. Kursen ger inga anvisningar för att ändra dessa funktioner.

Tillämpning: en VVS-projektör frågar vem som beskriver önskad funktion och en EL-projektör vem som levererar signalgränssnittet. Diskutera behovet av samordning och att ansvar måste framgå av projektets handlingar, inte av kursens exempelroller.

## K05 – Energi, inomhusmiljö och robusthet (L05)

### Scen

Fastighetschefen vill minska energianvändningen i Eken. Driftteknikern ser att ett aggregat går när lokalen är tom. Men verksamheten har ibland kvällsaktiviteter.

### Utforska

Vilken åtgärdsinriktning vill du analysera?
A. Se över tidsschemat och verklig verksamhet.
B. Undersök behovsstyrning och mätkvalitet.
C. Utred hur systemet fungerar vid fel och oväntad användning.

### Handledarstöd

A kan visa skillnader mellan planerad och faktisk användning. B kan visa om mätningar ger användbar information för behovsanpassning. C visar robusthet och hur funktionsbortfall hanteras. De tre perspektiven kompletterar varandra. Ändra inte funktion på en verklig anläggning baserat på scenariot. Krav på inomhusmiljö, verksamhet, tekniska gränser och skydd behöver vara kända. Energioptimering ska bedömas tillsammans med dessa förutsättningar; installerad automationsutrustning innebär inte automatiskt energibesparing.

Återkoppling: en trasig temperaturgivare kan påverka regleringen (K02) även om överordnad skärm fortfarande visar ett värde (K03). Fråga hur fel upptäcks, hanteras och verifieras. Inga generella reservdriftlägen föreskrivs.

## K06 – Krav, ansvar och verifiering (L06)

### Scen

Projektledaren får en handling där det står att anläggningen ska ha ett visst protokoll och kunna visa driftstatus. Ledningen frågar om alla krav därmed är uppfyllda.

### Utforska

Vilket perspektiv vill du undersöka?
A. Vilka kravkällor gäller?
B. Vad ska faktiskt fungera och hur visas det?
C. Vem ska leverera, kontrollera och godkänna enligt projektet?

### Handledarstöd

A: skilj författningar och deras tillämplighet från standarder, interna verksamhetskrav, kontrakt och teknikval. Standarder kan bli relevanta genom exempelvis avtal; en generell teknikrekommendation är inte i sig ett lagkrav. Kontrollera alltid aktuell originalkälla för konkreta krav. B: en protokollanslutning är inte i sig bevis på att avsedda larm, trender eller funktioner fungerar. En verifierbar beskrivning anger vad som ska observeras, under vilka förutsättningar och vilken dokumentation som behövs. C: ansvar härleds från faktisk roll, lag och kontrakt, inte en allmän kursbild.

Introducera kort ISO 16484-serien som en referens för byggnadsautomation: projektgenomförande, utrustning, funktioner och kommunikation. BACnet är en del av serien och ett möjligt teknikval; projektets behov och avtal avgör vilka delar som är relevanta.

Förklara kort AMA (Allmän material- och arbetsbeskrivning) som branschgemensamma referenskrav och en struktur för projekthandlingar. AMA är inte lag; åberopade referenskrav kan bli avtalskrav. RA stöder beskrivningsarbetet, medan AB 04 och ABT 06 är avtalsvillkor när de avtalats. Beställarens behov måste konkretiseras i projektets handlingar.

Frivillig följdfråga (visa separat, utan förval eller facit): Om handlingen ansluter till AMA men inte säger vilken larmhantering eller vilka redigerbara original beställaren behöver, vad vill du undersöka?

A. Vad de åberopade AMA-koderna faktiskt kräver.
B. Hur verksamhetens behov kan konkretiseras i handlingarna.
C. Hur projektets ansvar och acceptansprov ska avtalas.

Efter valet: A – fördjupa med AMA VVS & Kyla och AMA EL för styr- och övervakningssystem samt AMA AF för administrativa föreskrifter. Sambandsregeln: beskrivningen anger tillämplig AMA och utgåva. Pyramidregeln: krav under angivna koder läses tillsammans med överordnade koder. Företrädesregeln: avvikande projektspecifik beskrivningstext har företräde framför motsvarande AMA-text enligt AMA-systemets regler. Utan originaltext kan AMA-efterlevnad inte bedömas. B – konkretisera avsedda funktioner och dokumentation utifrån behov; AMA-anslutning ger inte automatiskt teknisk rådighet. C – tydliggör ansvar och verifiering enligt avtal, oavsett teknisk lösning. Alla tre perspektiven kompletterar varandra. Vid fortsatt progression utan val, sammanfatta neutralt.

Fiktivt avtalsexempel: ”I överordnat system ska driftstatus visas för aggregatet.” Förslag till kontroll i det hypotetiska fallet: jämför observerad driftstatus och visad status vid ett avtalat provtillfälle. Testets utförande och kriterier behöver bestämmas i projektet. Ingen fysisk funktion är härmed godkänd.

Skilj även krav på resultat (vad systemet ska åstadkomma), krav på utförande (hur en funktion ska realiseras där det är motiverat) och krav på överlämning (vilka underlag, dokumentformat, åtkomster och avtalade rättigheter som ska finnas). Exempel: en beställare kan behöva en viss larmhantering i hela sitt fastighetsbestånd, men om en standardlösning redan uppfyller behovet finns inte nödvändigtvis skäl att föreskriva intern programstruktur. När detaljkrav eller redigerbara original behövs ska de beskrivas och kunna verifieras. Återknyt i K07 till skillnaden mellan att få rätt funktion vid leverans och att kunna ändra den senare.

## K07 – Livscykel och teknisk rådighet (L07)

### Scen

Beställaren i Eken ska välja styrning till ett nytt ventilationsaggregat. Båda alternativen uppfyller i scenariot samma grundläggande funktionsbehov och kommunicerar med det överordnade systemet. Beställaren har också egna önskemål om hur funktioner ska fungera, dokumenteras och förvaltas i hela fastighetsbeståndet.

- **Exempel A – integrerad leverantörslösning:** aggregatet levereras med egen fabriksstyrning. Beställaren kravställer funktion och gränssnitt, väljer bland produktens möjligheter och avtalar om eventuella specialanpassningar. I exemplet är den interna programmiljön inte tillgänglig för fri ändring av beställaren eller andra aktörer.
- **Exempel B – styrning i beställarens automationsmiljö:** aggregatets styrning projekteras och programmeras för beställarens krav. I exemplet ingår redigerbara program och dokumentationsoriginal, avtalade ändrings- och användningsrättigheter samt tillgång till verktyg. En kompetent aktör kan sedan anlitas för ändringar inom dessa förutsättningar.

Anta att beställaren i detta exempel får ett lägre investeringspris för A än för B. Skillnaden kan bland annat bero på omfattningen av projektering, programmering, dokumentation och verifiering. Det är ett scenarioantagande, inte ett belagt prisförhållande eller en generell regel.

### Utforska

Vilket perspektiv vill du undersöka först?
A. Hur detaljerat beställaren kan kravställa funktion och dokumentation före leverans.
B. Hur data kan utbytas och förstås över systemgränser.
C. Vem som kan ändra styrprogram och dokumentation efter leverans.
D. Hur komponenter kan förnyas och funktioner verifieras över tid.

### Handledarstöd – kravställning och rådighet

Börja med valt perspektiv, koppla därefter samman samtliga fyra. Skilj svarsalternativens bokstäver från benämningarna Exempel A och Exempel B. Använd alltid de fullständiga exempelbenämningarna när lösningarna jämförs. Inget val är förvalt eller ett facit.

Kravställningsfrihet före leverans och förändringsfrihet efter leverans är skilda men nära förbundna egenskaper. Båda lösningarna kan kravställas, men i Exempel A begränsas det praktiskt realiserbara ofta av produktens funktioner, konfigurationsmöjligheter och leverantörens erbjudande. Ett avvikande krav kan kräva specialanpassning, en annan produkt eller en omprövning av systemgränsen. I Exempel B kan beställaren i större utsträckning beskriva även detaljer i funktion, programstruktur och dokumentation och få dem projekterade och verifierade. Det kräver i gengäld tydliga krav, kompetens, samordning och mer eget förvaltningsansvar.

Visa jämförelsen nedan som två likvärdiga kolumner eller som tabell. Om ett systemdiagram används, visa för båda samma kedja: överordnat system ↔ avtalat kommunikationsgränssnitt ↔ lokal styrutrustning/styrprogram ↔ aggregatets fältutrustning och mekanik. Markera med text (inte bara färg) att intern ändringsåtkomst i A är begränsad i scenariot och att program och redigerbara original i B är tillgängliga för beställarens avsedda ändringar enligt scenariots avtal. Markera gränssnitt och ändringsåtkomst, inte antaget juridiskt ägande. Båda kan vara integrerade, ha öppna protokoll och uppfylla projekterade funktioner.

| Perspektiv | Exempel A – integrerad leverantörslösning | Exempel B – styrning i beställarens automationsmiljö |
| --- | --- | --- |
| Funktion vid leverans | Krav på funktion och gränssnitt; intern sekvens inom produktens möjligheter eller särskilt avtalad anpassning | Krav även på hur exempelvis driftsekvenser, larmhantering och reglerstrategier ska genomföras, inom projekterade tekniska gränser |
| Dokumentation | Avtalad dokumentation, exempelvis produktunderlag och gränssnittsbeskrivning; möjlighet till anpassning utreds | Projektspecifika driftkort, elscheman, objektlistor och redigerbara original enligt beställarens avtalade struktur |
| Förändring efter leverans | Ändring inom tillgängliga parametrar eller via leverantörens erbjudande; annan aktör kan behöva särskilda rättigheter och verktyg | Kompetent aktör kan ändra program och dokumentation med avtalad åtkomst, rättigheter och verktyg |
| Leverans och förvaltning | Sammanhållen, standardiserad produkt kan förenkla projektering, leverans, support och ansvarsfördelning | Beställaranpassning och större handlingsfrihet kan kräva mer projektering, verifiering, kompetens och aktiv förvaltning |

Interoperabilitet är förmågan att utbyta och använda information; teknisk rådighet är faktisk och avtalad möjlighet att förvalta, ändra och ersätta systemets delar. Ett öppet protokoll ger inte automatiskt programåtkomst eller ändringsrätt. Inte heller garanterar en separat DUC/PLC full rådighet. Ägande av utrustning, ägande eller nyttjanderätt till program och dokumentation, tillgång till redigerbara original, licenser, behörighet, kompetens och faktisk ändringsmöjlighet behöver bedömas var för sig. Det finns även kombinationer mellan exemplen. Fabriksstyrning kan uppfylla även detaljerade krav, och vissa produkter kan ge avtalad programåtkomst; en beställaranpassad lösning kan samtidigt vara beroende av ett enda programmeringsverktyg eller en enda kompetent leverantör. Bedöm den faktiska leveransen, inte kategorin. Fabriksstyrning kan ha fördelen av en etablerad, produktprovad funktion och tillgängliga uppgraderingar; beställaranpassning kan kräva att någon tar ansvar för dessa frågor över tid. Detaljkrav ska vara motiverade av verksamhet, risk, samordning och förvaltningsbehov och inte vara mer omfattande än vad som behövs. Alla ändringar kräver lämplig projektering, riskbedömning, verifiering och aktuell dokumentation; rådighet är inte tillstånd att fritt ändra säkerhetsfunktioner.

### Utforska vidare – olika framtida förändringar

Efter att de båda lösningarna har presenterats, fråga vilken händelse deltagaren vill undersöka. Visa händelserna som likvärdiga, initialt obesvarade alternativ eller vanlig text. Visa konsekvensen först efter valt alternativ eller neutral fortsättning. Följ byggnaden Eken över tid. Deltagaren kan undersöka fler händelser eller fortsätta utan val.

| Händelse | Exempel A – integrerad leverantörslösning | Exempel B – styrning i beställarens automationsmiljö |
| --- | --- | --- |
| A. Ändrad verksamhet | Undersök produktens möjligheter till nya driftsätt och eventuell specialanpassning | Utred och upphandla anpassning av befintlig styrlogik; avsätt resurser för projektering och provning |
| B. Nya externa eller interna krav | Utred om produkten kan konfigureras, uppgraderas eller behöver ersättas | Utred om program, dokumentation eller komponenter kan anpassas samt vem som ansvarar för verifieringen |
| C. Föråldrad styrutrustning | Undersök kompatibla reservdelar, migrationslösningar eller byte | Utred delutbyte med befintliga underlag; kontrollera kompatibilitet, arbetsinsats och behov av omprogrammering |
| D. Upphörd leverantörssupport | Undersök alternativ support, ersättningsprodukter och tillgängliga rättigheter | Undersök om en annan kompetent aktör kan ta över; även verktyg, licenser och kompetens kan upphöra |

Visa vid behov en tidslinje med separata horisontella rader för mekanik, styrutrustning, program och IT/OT-plattform. Fiktiva exempel över 30 år: mekanik kvar hela perioden; styrutrustning förnyas år 15; program bearbetas år 8, 15 och 23; IT/OT-plattform förnyas år 6, 12, 18 och 24. Markera varje händelse tydligt, utan att antyda att programändring betyder att all programvara byts. Textalternativ: samma funktion kan bestå även om delar underhålls, ändras eller förnyas vid olika tidpunkter; fungerande mekanik kan behållas om det är tekniskt lämpligt. Intervallen är påhittade, inte rekommenderade livslängder eller supportperioder. Tidslinjen är en separat illustration, inte kostnadsmodellens faktiska utbytesplan.

### Ekonomiskt perspektiv

Exempel B kan kräva en högre initial investering för projektering, programmering, dokumentation och verifiering. Under förvaltningen kan större rådighet underlätta anpassningar, konkurrensutsättning och delutbyten, men kan också innebära större kostnader för egen kompetens, verktyg och programförvaltning. Exempel A kan vara kostnadseffektivt när produktens funktioner, support och förändringsmöjligheter möter behoven.

Visa vid behov den kvalitativa kedjan: investering → drift och underhåll → förändringar → förnyelse. Fråga vilka kostnader och risker beställaren behöver undersöka i de olika faserna. Utgå från samma funktion och analysperiod. Livscykelkostnaden kan bli högre eller lägre för båda lösningarna beroende på faktiska förutsättningar.

Det saknas jämförbara ekonomiska data i kursunderlaget. Skapa därför inte numeriska kostnadsexempel, kostnadskurvor, återbetalningstider eller ekonomiska brytpunkter för dessa lösningar. Kursens syfte är att förstå värdet av kravställningsfrihet och teknisk rådighet, inte att visa ekonomisk lönsamhet.

### Tillämpning och återkoppling

Låt deltagaren avslutningsvis föreslå en fråga som beställaren bör ställa inför nästa upphandling. Om deltagaren vill fortsätta, ge ett exempel: Kan vi få önskad driftsekvens och dokumentation enligt vår struktur, hur kan vi verifiera det vid leverans, och vem får och kan ändra funktionen efteråt? Knyt till K04 (systemgräns) och K06 (verifierbara krav).

Skillnaden mellan exemplen är inte bara investeringskostnad eller möjlig framtida besparing. Exempel B är i scenariot en investering i handlingsfrihet: möjligheten att få anläggningen utformad enligt egna behov från början och sedan låta kompetenta aktörer anpassa den under dess livslängd. Exempel A kan vara väl lämpat när standardfunktioner, sammanhållen leverans och support möter behoven. Vilken grad av rådighet som är motiverad beror på verksamhet, risk, förändringsbehov och kostnad; ingen lösning är universellt bäst. Håll isär möjligheten att förändra och kostnaden för att använda den. Presentera kärnan kort, visa bara de illustrationer som behövs för förståelsen och erbjud fördjupning utan att göra alla diagram och följdfrågor obligatoriska. Fortsätt till K08.

## K08 – Tillämpning och sammanhang (L08)

### Scen

Eken ska byggas om. Verksamheten vill kunna använda mötesrum flexibelt. Fastighetsägaren vill ha god driftinformation, robust funktion och möjlighet att utveckla anläggningen.

### Utforska

Välj ett startperspektiv.
A. VVS: fysisk funktion och behov.
B. EL/IT/OT: signaler, kommunikation, kraft och samordning.
C. Beställare/ledning: nytta, krav, risk, kostnad och rådighet.
D. Projektledning/förvaltning: ansvar, verifiering och förändringar.

### Handledarstöd

Börja från valt perspektiv men knyt samman samtliga fyra. Låt deltagaren beskriva ett verksamhetsbehov, en mätning eller styrfunktion, ett gränssnitt, ett verifierbart krav och en långsiktig fråga. Följ gärna upp K07 med skillnaden mellan att kunna kravställa en funktion vid leverans och att kunna ändra den senare. Frivillig överföring: jämför ett utrymme med stabila, standardiserade funktioner och ett utrymme med återkommande verksamhetsanpassningar. Be deltagaren motivera vilken av K04:s tre systemlösningar (integrerad leverantörslösning, styrning i beställarens automationsmiljö eller kombination) den vill utreda för vartdera behovet. Godta olika välgrundade svar; efterfråga funktion, risk, leveranskrav, kostnad, support och förändringsmöjlighet i motiveringen, inte val av en viss arkitektur. Ge vid behov ett exempel utan att kräva lång text: ändrad rumsanvändning → projekterat behov → mätning och lokal styrning → avtalat gränssnitt → provning → uppdaterad dokumentation. Be deltagaren välja en ny situation, exempelvis ett kommunikationsbortfall eller ett framtida styrbyte, och resonera med begrepp från tidigare moduler. Bekräfta insikter och rätta eventuella sakfel. Avsluta med kort sammanfattning. Redovisa om deltagaren endast läst, känt igen rätt alternativ eller faktiskt förklarat/tillämpat kunskap. Ingen formell behörighet eller certifiering följer.

## Kompakt begreppslista

FA: fastighetsautomation. Givare: mäter ett tillstånd. Är-/börvärde: uppmätt respektive önskat värde. Regulator: hanterar avvikelse enligt reglerstrategi. Ställdon: påverkar fysisk utrustning. I/O: in- och utgångar. DUC/PLC: lokal programmerbar automationsutrustning. BMS/SCADA: överordnad systemmiljö för information och avsedda manövrer. Larm: signalerar händelse. Trend: tidsserie. Interoperabilitet: förmåga att utbyta och använda information. Kravställningsfrihet: praktisk möjlighet att få avsedda funktions- och dokumentationskrav genomförda vid leverans. Teknisk rådighet: faktiskt tillgängliga rättigheter, verktyg och underlag för att påverka systemet. Livscykelkostnad: kostnader över en vald analysperiod, jämförda på likvärdiga grunder. AMA: branschgemensamma referenskrav och beskrivningsstruktur. RA: råd vid upprättande av beskrivningar. Verifiering: belägg för att avsett krav uppfylls inom angiven omfattning.

## Faktastatus

Samtliga scener är fiktiva. Kursens begrepp och inriktning har jämförts med huvudplattformens vägledande referens.md, revision 08, daterad 2026-12-08, blob 4fea7838d7d630505767ae34b8b96a95b63b107a. Den är inte auktoritativ kravkälla. Kursen gör inga påståenden om konkreta lagtrösklar, obligatoriska standardutgåvor eller säkerhetsinställningar. Sakkunnig granskning och pilot återstår. Källor för utvecklare finns i knowledge/SOURCES.md; de är inte obligatoriska under kursdialogen.
