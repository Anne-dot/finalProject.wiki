# Sissejuhatus: Mach3 M6Start Makro Eesmärk ja Ohutus

M6Start makro on Mach3 CNC-tarkvaras loodud tööriistavahetuse automatiseerimiseks, aidates tagada protsessi täpsuse ja sujuvuse. Selle makro peamine eesmärk on:

- Valida ja positsioneerida õige tööriist vastavalt G-koodis määratud käsule.  
- Kohandada masina liikumist tööriistavahetuse jaoks.  
- Rakendada tööriistale vastavaid nihkeid ja parameetreid.  
- Vähendada käsitsi sekkumist ja vigade riski automatiseerimise abil.  

Ohutus on M6Start makro kasutamisel ülimalt oluline. Vale seadistus või tähelepanematus võib põhjustada masina kahjustusi või ohustada operaatori turvalisust. Seetõttu tuleks:  
- Kontrollida alati tööriistavahetuse makro käitumist simuleerimisrežiimis enne tootmiskeskkonnas kasutamist.  
- Veenduda, et masin peatub turvalises asendis enne tööriistavahetuse alustamist.  
- Lisada makrosse turvameetmed, nagu staatuse kontroll ja veakäsitlus, et ennetada ootamatuid olukordi.  

Hästi planeeritud ja turvaliselt rakendatud M6Start makro mitte ainult ei tõsta tootlikkust, vaid tagab ka masina ja operaatori ohutuse. 

# M6Start Makro Modulariseerimise Ülevaade

## Algseis
- Monoliitne makro, kus kogu loogika oli ühes failis
- Vastutusalade eraldamine puudus
- Piiratud veaotsingu võimalused
- Algne makro -LISA LINK NÄIDISELE

## Modulariseerimise Muudatused
1. Konstandihaldus
   - Konstandid viidi eraldi faili `tool_constants.m1s`
   - Konfiguratsiooniväärtused tsentraliseeriti
   - Lisati teavitused konstantide laadimise kohta veaotsingu tarbeks

2. Signaalihaldus
   - Loodi fail `signal_mapping.m1s` väljundsignaalide määratlemiseks
   - Signaalide lähtestamisloogika viidi faili `signal_deactivation.m1s`
   - Lisati fail `signal_activation.m1s` signaalide aktiveerimise protsessi jaoks

3. Tööriistade valiku loogika
   - Select Case plokk viidi täielikult faili `tool_selection.m1s`
   - Lisati teavitused tööriista valiku protsessi kohta veaotsingu tarbeks

4. Veaotsingu täiustused
   - Rakendati konstant `DEBUG_MODE`
   - Lisati järjepidev `Sleep(1000)` teavituste nähtavuse tagamiseks
   - Lisati informatiivsed teavitused abifailidesse

5. Koodistruktuur
   - Lisatud `#expand` direktiivid abifailide kaasamiseks
   - Algne loogika säilitati, kuid parandati modulaarset ülesehitust
   - Säilitati olemasolev tööriistavahetuse funktsionaalsus

## Saavutatud Eelised
- Paranenud koodi loetavus
- Lihtsam hooldus
- Tsentraliseeritud konfiguratsioon
- Täiustatud veaotsingu võimalused
- Modulaarne ja taaskasutatav kood
 
