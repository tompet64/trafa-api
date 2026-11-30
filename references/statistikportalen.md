# Kontrollänkar till Statistikportalen

Visa **API-söksträng** i kopierbar kodform för varje genomfört uttag. Hämta den ordagrant från Pythonklientens begäranslogg eller T-stat-serverns `source.query`. Bevara ordning, inledande nollor och alla filter. Vid uppdelade uttag, redovisa respektive söksträng och tillhörande länk.

1. Slå upp den första delen av söksträngen som exakt produktkod i `metadata/statistikportalen.json`. För `status: verified`, bygg länken från `product_page` med parametrarna `cw=1` och `q`. Sätt `q` till hela den exakta söksträngen följd av `~standardtable`. URL-koda parametervärdet en gång. Visa länken som **Kontrollera i Statistikportalen**.
2. Om produktkopplingen saknas, har status `statistics_studio` eller om portalen är känd för att visa fel urval, använd det verifierade API-uttagets källadress som **API-rådata**. När även den adressen saknas, visa söksträngen och ange begränsningen.
3. `t10010` och `t10020` är avsedda för Statistics Studio enligt Toms sakuppgift 2026-11-30. Motsvarande information kan sökas via fordonsprodukterna eller körkort. Byt produktkod endast efter ett eget validerat uttag som svarar på samma fråga, med rätt mått, population, period och geografi. Redovisa då den söksträng som verkligen kördes.

Produktkopplingarna kontrollerades 2026-11-30. `verified_query` visar vilket prov som gjordes för respektive kod. Återanvänd produktsidan med det aktuella uttagets söksträng. För ett nytt urval kan portalen avrunda värden som API:t ger med högre precision. Statistiksvarets värden och enheter kommer fortsatt från API:t. För T06011 bekräftade portalen och Excel 150 km trots ett avslutande komma i råvärdet.

**API-söksträng** `t06011|km|ar:2025|ish|trafik`  
[Kontrollera i Statistikportalen](https://www.trafa.se/bantrafik/bantrafik/?cw=1&q=t06011%7Ckm%7Car%3A2025%7Cish%7Ctrafik~standardtable)
