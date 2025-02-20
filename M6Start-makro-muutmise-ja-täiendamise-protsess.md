# Sissejuhatus: Mach3 M6Start makro eesmärk ja ohutus

M6Start makro on Mach3 CNC-tarkvaras loodud tööriistavahetuse automatiseerimiseks, aidates tagada protsessi täpsuse ja sujuvuse. Selle makro peamine eesmärk on:

- Valida ja positsioneerida õige tööriist vastavalt G-koodis määratud käsule.  
- Kohandada masina liikumist tööriistavahetuse jaoks.  
- Rakendada tööriistale vastavaid nihkeid ja parameetreid.  
- Vähendada käsitsi sekkumist ja vigade riski automatiseerimise abil.  

Ohutus on M6Start makro kasutamisel ülimalt oluline. Vale seadistus või tähelepanematus võib põhjustada masina kahjustusi või ohustada operaatori turvalisust. Seetõttu tuleks:  
- Alati kontrollida tööriistavahetuse makro käitumist simuleerimisrežiimis enne tootmiskeskkonnas kasutamist.  
- Veenduda, et masin peatub turvalises asendis enne tööriistavahetuse alustamist.  
- Lisada makrosse turvameetmed, nagu staatuse kontroll ja veakäsitlus, et ennetada ootamatuid olukordi.  

Hästi planeeritud ja turvaliselt rakendatud M6Start makro mitte ainult ei tõsta tootlikkust, vaid tagab ka masina ja operaatori ohutuse. 

Masina referentspunkt:
- Masin refereeritakse ("homing") masina sisselülitamisel
- Pärast refereerimist teab masin oma absoluutset positsiooni masina koordinaatsüsteemis (G53)
- Masin säilitab oma positsiooniteadlikkuse kogu töö vältel
- Korduvat refereerimist töö käigus ei ole vaja

# M6Start makro modulariseerimise ülevaade

## Algseis
- Monoliitne makro, kus kogu loogika oli ühes failis
- Vastutusalade eraldamine puudus
- Piiratud veaotsingu võimalused
- [Algne M6Start makro](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/M6Start_initial.m1s) millega masin töötas

## Modulariseerimise muudatused
1. Konstandihaldus
   - Konstandid viidi eraldi [faili](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/tool_constants.m1s) `tool_constants.m1s`
   - Konfiguratsiooniväärtused tsentraliseeriti
   - Lisati teavitused konstantide laadimise kohta veaotsingu tarbeks

2. Signaalihaldus
   - Loodi [fail](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/signal_mapping.m1s) `signal_mapping.m1s` väljundsignaalide määratlemiseks
   - Signaalide lähtestamisloogika viidi [faili](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/signal_deactivation.m1s) `signal_deactivation.m1s`
   - Lisati [fail](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/signal_activation.m1s) `signal_activation.m1s` signaalide aktiveerimise protsessi jaoks

3. Tööriistade valiku loogika
   - Select Case plokk viidi täielikult [faili](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/tool_selection.m1s) `tool_selection.m1s`
   - Lisati teavitused tööriista valiku protsessi kohta veaotsingu tarbeks
   - Tööriista valideerimine toimub läbi Select Case struktuuri:
     * Tööriistad 1-10: M1 spindel
     * Tööriistad 11-20: M2 spindel
     * Tööriistad 21+: Automaatne vahetus
     * Tundmatu tööriista korral kuvatakse veateade ja peatatakse töö

4. Veaotsingu täiustused
   - Rakendati konstant `DEBUG_MODE`
   - Lisati järjepidev `Sleep(1000)` teavituste nähtavuse tagamiseks
   - Lisati informatiivsed teavitused abifailidesse

5. Koodistruktuur
   - Lisatud `#expand` direktiivid abifailide kaasamiseks
   - Algne loogika säilitati, kuid parandati modulaarset ülesehitust
   - Säilitati olemasolev tööriistavahetuse funktsionaalsus

6. Liikumise ohutus
   - Loodi [fail](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/movement_verification.m1s) `movement_verification.m1s` liikumise kontrollimiseks
   - Rakendati timeout'i kontroll kõigile kriitilistele liikumistele
   - Lisati veateated probleemide tuvastamiseks

## Saavutatud eelised
- Paranenud koodi loetavus
- Lihtsam hooldus
- Tsentraliseeritud konfiguratsioon
- Täiustatud veaotsingu võimalused
- Modulaarne ja taaskasutatav [kood](https://github.com/Anne-dot/finalProject/blob/main/documentation/examples/M6Start/M6Start_modularized.m1s)
 
