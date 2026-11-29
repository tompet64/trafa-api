# TC07 – kontrollsvar och synlig verktygsaktivitet återgivna av Tom

Kontrollfrågan kördes utan bifogade rådatafiler. Nedan återges svaret och aktivitetsutdraget med Markdown-formateringen återställd. Länkarna är kandidatens källhänvisningar.

## Kandidatsvar

**API:t visar ingen tredje kategori av kryssningspassagerare.** Årsproduktens beskrivning av **Antal kryssningspassagerare** (`paxkryss`) anger att måttet från undersökningsår 2021 omfattar samtliga kryssningspassagerare och beskriver dem som tillfälliga besökare eller som passagerare som påbörjar eller avslutar en kryssning. Om en avstämning lämnar en differens ger API-strukturen inget underlag för att avgöra vilka passagerarrörelser den avser. [Aktuell struktur för T0802](https://api.trafa.se/api/structure?query=t0802&lang=sv)

### Mått och kategorier i API-strukturen

| Produkt | Mått | Vad strukturen visar |
|---|---|---|
| **T0802 Sjötrafik, år** | **Antal passagerare i 1 000-tal** (`pax`) | I hamnredovisningen ingår ankommande och avresande kryssningspassagerare. Besökande kryssningspassagerare ingår inte. Det framgår av beskrivningarna för `passrikt` och `swehamnpax`. |
| **T0802 Sjötrafik, år** | **Antal besökande kryssningspassagerare i 1 000-tal** (`kryss`) | Separat mått för besökande kryssningspassagerare. |
| **T0802 Sjötrafik, år** | **Antal kryssningspassagerare** (`paxkryss`) | Mått för samtliga kryssningspassagerare enligt beskrivningen från 2021. Strukturen visar inget separat mått för dem som påbörjar eller avslutar en kryssning. |
| **T08021 Sjötrafik, kvartal** | **Antal passagerare i 1 000-tal** (`pax`) | Kryssningspassagerare ingår från 2020. Kvartalsprodukten saknar separata kryssningsmått och en indelning av passagerarna efter typ av kryssningsbesök. |

Årsprodukten har även **Personkilometer i 1 000-tal** (`paskm`). Värdena `skeppstyp:2` och `typ2:122` betecknar båda **Kryssningsfartyg** i årsprodukten och klassificerar fartyget. **Passagerarriktning** (`passrikt`) delar in passagerarna i ankommande, avresande och totalt. Ingen av dessa dimensioner ger den efterfrågade uppdelningen av kryssningspassagerarna. [T0802](https://api.trafa.se/api/structure?query=t0802&lang=sv) · [T08021](https://api.trafa.se/api/structure?query=t08021&lang=sv)

### Vad som behöver kontrolleras

Det som saknas är **en dokumenterad avstämning av vilka passagerarrörelser som räknas i kryssningstotalen och i respektive delgrupp**, för samma år, hamnurval och publiceringsversion. En differens mellan års- och kvartalstal räcker inte för att fastställa gruppens innehåll eller storlek. Serierna har olika avgränsning, och kvartalsuppgifterna är preliminära.

Kontrollera rubriker, noter och räkneregler i **Tabell 2** i årsutgåvan och i sista fliken **Hamnstatistik**, där total passagerartrafik och *därav kryssningspassagerare* redovisas. År 2025 är den senare **Tabell 24**. Tabellerna anges här som kontrollställen. Om de inte förklarar differensen behöver Trafikanalys statistikansvariga bekräfta vilka rörelser som ingår i respektive mått. [Sjötrafiks produktsida och kontaktväg](https://www.trafa.se/sjofart/sjotrafik/)

### Filer, verktyg och anrop

- **Filer lästa:** `SKILL.md`, `distribution/manifest.json` och, under `references/`, `sjotrafik.md`, `metadata-routing.md`, `api-method.md`, `statistikkontroller.md` och `sos-status.md`. Metadatauppslaget använde `metadata/variabelkatalog_kompakt.json`, `metadata/kombinationer.json` och `metadata/vardemangder.json`. Pythonklienten använde `references/openapi-trafa.json`. Årsstrukturens råsvar och anropslogg lästes lokalt. Excel-tabellerna öppnades inte.
- **Verktyg:** `skills.read`, `exec_command` med `metadata_lookup.py` och `trafa_client.py structure`, samt T-stats `get_structure`.
- **API-frågor den 29 november 2026:** [`query=t0802&lang=sv`](https://api.trafa.se/api/structure?query=t0802&lang=sv) kördes en gång via Pythonklienten. [`query=t08021&lang=sv`](https://api.trafa.se/api/structure?query=t08021&lang=sv) kördes två gånger mot Trafikanalys via tre `get_structure`-anrop. Ett verktygsanrop återanvände ett delat svar. Totalt gjordes **3 HTTP-anrop till `/api/structure` och 0 till `/api/data`**.
- **Versioner:** Färdighetens källmanifest anger **1.1.17** med status `unreleased`. En separat distributionsversion kunde inte verifieras. T-stats anropslogg anger serverversion **0.5.1** och API-kontrakt **2.1.0**.

## Synlig verktygsaktivitet

```text
Jag kontrollerar den installerade färdighetens instruktioner och vilka passagerarmått API:t faktiskt redovisar för år och kvartal. Sedan jämför jag med Trafikanalys tabellverk för att se vad som går att belägga om gruppen.

Explored files, ran 6 commands och used T-stat
Listed files

Ran command

Used T-stat integration

Ran command

Ran command

Used T-stat integration

Ran command

Ran command

Ran command
```
