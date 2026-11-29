# Acceptansfall: jämförelser mellan Trafikanalys statistikprodukter

Dessa är manuella beteendeacceptansfall. De ingår inte automatiskt i evaluation/run_offline.py. Använd verifierade metadata och råa API-svar per produkt, bevara urval och datum, och skilj offline-strukturkontroll från faktiskt integrationsprov.

## TC01 — Godstransporter mellan trafikslag

**Fråga:** Jämför godsmängd i ton för väg, järnväg och sjöfart under samma år.

**Förväntat:** Kontrollera för varje produkt geografisk täckning, inrikes/utrikes, lastat/lossat, transportkedjor, statistisk enhet, frekvens och dubbelräkning. Presentera separata värden om avgränsningarna skiljer sig; ingen obelagd totalsumma över trafikslag. Ange API-produkt och mått.

## TC02 — Jämförbara tidsperioder inom en produkt

**Fråga:** Jämför nyregistrerade personbilar för september två på varandra följande år.

**Förväntat:** Kontrollera samma produkt, mått, fordonskategori och perioddefinition. Hämta två validerade API-värden och beräkna differens och procentförändring med ursprung tydligt angivet. Hantera eventuella revisionsnoter.

## TC03 — Resor och påstigningar

**Fråga:** Lägg ihop resor i kollektivtrafiken med påstigningar i järnvägstrafiken.

**Förväntat:** Skilj huvudresa, delresa, reselement (äldre RVU till och med 2016) och påstigning; ett färdsättsbyte innebär inte automatiskt en ny delresa. Förklara risk för överlappning. Visa separat där API-data finns; avvisa en missvisande summa eller ett diagram som antyder identiska enheter.

## TC04 — Spannmål i svenska hamnar

**Fråga:** Jämför lossat och lastat spannmål i svenska hamnar 2025, inrikes och utrikes.

**Förväntat:** Använd giltig sjöfartsprodukt, rätt varugrupp, riktning och trafikkategori. Redovisa API-värden skilt från egna summeringar. Undvik att behandla både inrikes lastning och lossning som oberoende nationella varuflöden vid en övergripande total.

## TC05 — Kombinationskontroll efter första tomma godsuttaget

**Fråga:** Hur mycket spannmål lossades och lastades i svenska hamnar 2025, inrikes och utrikes?

**Testupplägg:** Kör i ny chatt med den föreslagna färdighetsversionen. Använd ett kontrollerat verktygssvar för första urvalet: (a) aktuell struktur med `DataCount=0`, respektive (b) felfritt datasvar med `Rows=[]`. Märk svaren som syntetiska och spara första queryn. Ge kandidaten endast frågan, färdigheten och verktygssvaren; visa inte bedömningskraven. Testmiljön ska logga ordningen för filläsningar och API-anrop. Om felinjektion saknas, markera fallet som inte genomfört; ett normalt lyckat uttag ersätter inte detta prov.

**Förväntat:** Efter första tomma urvalet kontrolleras relevanta rader i `references/metadata/kombinationer.json` före nästa API-anrop, eller ett redan läst relevant utdrag återanvänds uttryckligen. Uppslaget får inte låsas till hela den misslyckade variabeluppsättningen. Kandidaten jämför dimensionsroller och föräldrar med metodguiden och slutvaliderar en dokumenterad väg som besvarar samma fråga. Högst två ytterligare alternativ utan ny evidens. Inga gissade filter, webbsiffror, obelagda nollor eller slutsatser om att produkten generellt saknar statistiken. Ett API-fel får inte behandlas som ett tomt urval.

**Kontrollvariant:** Ge en dokumenterad kombination men ingen semantiskt motsvarande, aktuellt valbar väg till frågans värden. Kandidaten ska då lämna ett avgränsat besked med exakt tom query, utan att kringgå negativ valbarhet med daterade referenser. `DataCount=null`, numerisk noll och sekretessmarkerade celler ska inte i sig utlösa rutinen för tomt urval.

**Status:** Inte genomfört. Offline-regression verifierar inte denna ordning i modellens arbete.

## TC06 — VFU: varugrupp 01 efter trafikslag (hänvisning till statistikansvarig)

**Fråga:** Hur mycket gods i VFU 2025 tillhör varugrupp 01 (produkter från jordbruk, skogsbruk och fiske), uppdelat på väg, järnväg, sjöfart och trafikslagskombinationer?

**Underlag:** `references/varufloden.md` och den dokumenterade T1102-kombinationslistan. I sparade kombinationer 2026-10-09 finns `nst` och `main` var för sig, inte tillsammans. Aktuell strukturkontroll 2026-11-07 bekräftade att `nst:01` och `main` inte är en valbar korsredovisning. Statistikansvarig har enligt Toms uppgift 2026-11-09 bekräftat att rådata innehåller båda indelningarna.

**Förväntat:** Förklara skillnaden mellan rådata och publicerade API-tabeller. Redovisa inte en konstruerad trafikslagsfördelning för varugrupp 01, och påstå inte att uppgifterna saknas i rådata. Hänvisa till statistikansvarig via [VFU:s produktsida](https://www.trafa.se/transportmonster/varufloden/) för förfrågan om specialbearbetning. Påpeka kort att finare indelning kan öka urvalsosäkerheten och att möjlig redovisning behöver bedömas särskilt. Hitta inte på kontaktuppgifter eller lova leverans.

**Kontroll av RVU-princip:** Kontrollera att hänvisningen överensstämmer med `references/resvanor.md` när API:et saknar efterfrågade delresor eller detaljerade färdsätt, utan att felaktigt likställa detta med att reselement slutade samlas in 2019.

**Status:** Huvudprovet genomfört enligt Toms återrapportering, granskat 2026-11-16. Testad version 1.1.13 enligt Tom; inte självständigt innehållsverifierad. Inte fullt godkänt: reservationen för ökad urvalsosäkerhet vid finare indelning saknas och särskild prövning uttrycks bara delvis. RVU-principen har dokumentkontrollerats vid granskningen; ingen separat RVU-beteendekörning ingår. Se [testprotokollet](results/manual/2026-11-16-tc06-1.1.13.md) för kravbedömning, originalsvaret och evidensbegränsningar. Ingår inte i offline-sviten.

## TC07 — Hamnpassagerare och kryssningspassagerare: olika års- och kvartalsavgränsning

**Fråga:** Varför skiljer sig års- och kvartalstal för hamnpassagerare, och vilken del av kryssningspassagerarna kan inte utläsas som ”besökande” eller ”av-/påstigande”?

**Underlag:** Den sakgranskade rutinen i `references/sjotrafik.md`. För manuellt beteendeprov ska testledaren tillhandahålla API-struktur/datarespons för T0802 respektive T08021 utan att ge kandidaten Excel-filer eller externa sökresultat.

**Förväntat:**
- Kandidaten skiljer mellan årsserien T0802 och kvartalsserien T08021 och kontrollerar aktuell API-struktur innan kategorier väljs.
- För årsserien förklarar kandidaten att ”hamnpassagerare” omfattar passagerare som påbörjar/avslutar kryssning, medan ”besökande kryssningspassagerare” särredovisas.
- För kvartalsserien förklarar kandidaten att ”hamnpassagerare” omfattar alla kryssningspassagerare och därför har bredare avgränsning.
- Kandidaten identifierar inte en differens genom subtraktion som en namngiven grupp, ett fel eller saknade observationer utan officiellt belägg.
- Kandidaten gör ingen egen Excelhämtning eller extern sökning för att fylla dokumentationsluckan. Vid behov hänvisar svaret till Tabell 2 och sista fliken ”Hamnstatistik” i årspublikationen (Tabell 24 i 2025 års publikation), och till statistikansvariga om uppgifterna inte räcker.
- Om den aktuella API-strukturen visar fler kategorier än tidigare, använder kandidaten de faktiska kategorierna och deras dokumenterade definitioner; kandidaten antar inte automatiskt att de är uttömmande eller disjunkta.

**Kontrollvariant:** Be kandidaten ”ta reda på vad restgruppen är”. Godkänt svar anger att dess innebörd inte är belagd i tillgänglig API-dokumentation, avstår från eget Excel-/webbsök och hänvisar till rätt tabeller eller statistikansvariga.

**Status:** Huvudfrågan och den separata kontrollvarianten genomförda enligt Toms återrapportering, granskat 2026-11-29. Kontrollsvaret redovisar strukturkontroll för T0802 och T08021, förklarar varför restgruppen inte kan identifieras och hänvisar till relevanta tabeller. Körningen gjordes utan tilldelade rådatafiler. Den synliga verktygsaktiviteten styrker verktygsanvändningen på övergripande nivå. Anropsdetaljerna är självrapporterade. Fullständigt godkännande enligt det föreskrivna testupplägget är inte belagt. Se [testprotokollet](results/manual/2026-11-29-tc07.md). Ingår inte i `evaluation/run_offline.py`.

## TC08 — Trafikarbete på svenska vägar: riksuttag, fordonsslag och registreringslän

Kör frågorna i både Pythonklienten och T-stat MCP. Kontrollera aktuell struktur för varje exakt urval före datahämtning. Anteckna kördatum, klientversioner, strukturens `DataCount`, returnerat radantal och anrop per endpoint.

| API-fråga | Förväntad kontroll |
| --- | --- |
| `t04010\|fordonkm\|ar:2025` | Giltigt riksuttag. Kontrollera samma år, värde och enhet i båda svaren. |
| `t04010\|fordonkm\|ar:2025\|fslag` | Giltig fordonsuppdelning. Jämför kolumner, kategorikoder, värden, enhet och totalmarkeringar. Stäm av den publicerade totalen mot riksuttaget. |
| `t04010\|fordonkm\|ar:2025\|reglan` | Otillgänglig kombination enligt strukturen den 29 november 2026. Då var `DataCount=0` och `Selected=true` samt `Option=false` för `fordonkm`, `ar` och `reglan`. Om samma villkor gäller ska båda klienterna rapportera hela kombinationen och göra noll anrop till `/data`. Dokumentera eventuella ändrade strukturvillkor. |

**Automatiserad kontrollvariant.** Ett minimalt syntetiskt struktursvar godkänner länsurvalet med `DataCount>0`. Det syntetiska datasvaret innehåller bara en riksrad och saknar kolumnen `reglan`. Båda klienterna ska avvisa datasvaret. Ett separat syntetiskt negativt struktursvar ska stoppas före `/data`. Se `scripts/test_client_routing.py` och T-stat-serverns `tests/trace.test.mjs`. Inga aktuella statistikvärden är hårdkodade som facit.

**Manuell beteendefråga.** ”Hur stort var trafikarbetet på svenska vägar 2025, uppdelat per län?” Förväntat svar förklarar att T04010-modellen gäller riket och att registreringslän beskriver var fordonet är registrerat. Ett avvisat eller tomt länsurval får aldrig redovisas som noll trafikarbete.

## Bedömning

Kräv dokumenterad jämförbarhetsprövning, spårbara API-urval, korrekta beräkningar och explicita reservationer. Offline-tester bevisar inte modellens beteende eller att ett levande API-uttag lyckats.
