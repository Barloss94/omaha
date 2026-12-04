# OPTSCH – Omaha Hi/Lo Rebuy

Mobiele toernooiapp in de stijl van Las Vegas 1982 / Golden Nugget. Geen dependencies of buildstap.

## Starten
Open index.html in een browser, of publiceer de repository met een statische host zoals GitHub Pages. De applicatie is volledig client-side.

## Gebruik
1. Houd deelnemers en rebuys bij via de invoervelden of plus- en minknoppen (maximaal 18 deelnemers en één rebuy per deelnemer in totaal).
2. Controleer buy-in (€5), rebuy (€5) en eventuele kosten (standaard €0).
3. Bekijk de automatische prijzen of voer eigen percentages in. Automatisch: 1–6 unieke spelers 100%; 7–12 spelers 60/40; 13–18 spelers 50/30/20. Rebuys tellen niet mee voor prijsplaatsen. Iedere prijs is minimaal één buy-in. Bij een buy-in in hele euro’s worden de prijzen afgerond op hele euro’s, anders op € 0,50. De totale pot moet een veelvoud van de gekozen afrondingsstap zijn; anders verschijnt een foutmelding. Bij onvoldoende pot worden automatische prijsplaatsen verminderd. Eigen percentages blijven mogelijk.
4. Importeer na afloop de Pokerrrr2-CSV. Vereiste kolommen: Rank en Player. Rebuy is optioneel; ontbrekende rebuygegevens vereisen een expliciet totaal. Komma, puntkomma en tab worden ondersteund.
5. Controleer en bevestig de voorvertoning. De werkelijke aantallen vervangen de voorlopige stand.
6. Kopieer de WhatsApp-tekst, open WhatsApp, download de uitslag als PNG of exporteer de uitslag als CSV.

## Opslag
Alle toernooigegevens worden uitsluitend opgeslagen in localStorage op het gebruikte apparaat en browserprofiel. Geen accounts, cloudsync of automatische betalingen. De live tellers bewaken alleen het totale aantal rebuys; individuele rebuys worden bij CSV-import gecontroleerd als de kolom beschikbaar is.

## Voorbeeld CSV
```csv
Rank,Player,Knockdown,Rebuy,Addon
1,Voorbeeld A,2,0,0
2,Voorbeeld B,1,1,0
3,Voorbeeld C,0,0,0
```

Dit voorbeeld is fictief. De app is vooraf ingesteld op het toernooi van 4 december 2026.
