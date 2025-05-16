Oled jõudnud minu lõputööd ja selle valmimise protsessi kirjeldavale lehele.

# Tere tulemast!

## 15. mai 2025

Tänane päev kulus täielikult lõputöö kirjaliku osa valmis kirjutamisele, viidete ja vormistuse üle kontrollimisele ja täiendamisele. Punktid, komad, sõnastus, jne said kõik korduvalt üle käidud. Üks asi, mida ma ei suutnud teha, oli lõputöö mahupiirangust kinni pidamine. Ma ei üritanud seda ka väga teha, kui ma aus olen, sest see mu töö on nii mitme komponendine, et kokku tõmbamine oleks selle minu meelest liiga üldiseks ja mittemidagiütlevaks muutnud.

Kell 21-paiku ehk lausa 3 tundi enne südaööd saatsin ma töö ja lingi oma githubi repole ja sellele blogile ära. Kuigi ma tahaksin, et see oleks täiuslikum, siis ma tean ka seda, et see on piisavalt hea, ning et tehtud on parem kui täiuslik.

Täna mõlgutan ma veel mõtteid selle kohta, kuidas ma enne kaitsmist koodi edasi kirjutan ja projekti MVP valmis saan. Ma ei tea veel, kui palju mul hajusrakenduste kodutööde ning praktikapäeviku ning aruande kirjutamise kõrvalt päriselt aega jääb. Ja praktika kõrvalt. Õnneks on praktika samas ettevõttes ning vähemalt selle raames saan ma oma projekti edasi teha.

Vahekokkuvõttena tahan ma endale kiitust jagada selle eest, et ma nii suure projekti nõnda kaugele olen arendada jõudnud. Ma tegin sellise mahu ja keerukusega it-projekti esmakordselt ning vähese juhendamisega. Ühelt poolt on mul endal raskusi abi küsimisega ning teisalt on nii spetsiifilise asja jaoks juhendaja leidmine Saaremaalt keeruline. Leidsin kaks inimest, kes mind masina ohutuse ja võimaluste poolt juhendasid. Mulle meeldib suhelda endast targemate inimestega ja nendelt õppida. Kavatsen seda endale teinekord meelde tuletada, kui keerulise projekti valin ja selle kallal end üksi pusimas avastan.

## 14. mai 2025

Tegelesin täna mitu tundi lõputöö kirjaliku osa vormistamisega. Ma saan aru, et see on vajalik, kuid ma tahaksin hoopis ikkagi praktilist osa edasi teha. 

* Avastasin bugi, mille dokumenteerisin. 
* Tegin ProcessingEngine paketti valmis. 
* Testisin üksikuid mooduleid ja kogu paketi töötlusjada. 
* Tegin G-koodi paketti ümber. Jagasin selle kaheks osaks: üks vastutab Vectricust tuleva koodi normaliseerimise ja turvamakrodega täiendamie eest, teine genereerib DXF failist horistontaalse puurimise G-koodi faili. 
* G-koodi generaator määrab puurimiste grupile tööriista. Tegin masina seadistuse mooduli, kus on defineeritud selle masina jaoks vajalikud väärtused, mida generaator lõpuks kasutama hakkab. Esialgne header ja footer on paigas. Teatud kõrguste määramine hakkab koodis M-lausete m151 ja m152 kaudu toimuma.

Homme pole mul enam muud valikut, kui lõputöö valmis teha. 

## 13. mai 2025

Ka täna ei tunne ma endas soovi lõputöö kirjalikku osa edasi vormistada. Koodi pool on palju paeluvam.

Täna tegelen ProcessEngine'iga ning seal on tooriku ja töötluste pööramise ja offsettimise moodulid. Püüan hoida lihtsat selget "lollikindlat" loogikat. AI muudab selle vahepeal päris keeruliseks, kuid ma tunnen, et õpin tema abil oma nõrkuseid iga päev paremini kompenseerima ning sellest kasu saama. Teen tema koodile ragemat sorti code review'sid ja laen iga töötava jupi githubi enne uue asja arendamist.

WorkpieceRotator moodul sai valmis, kaks moodulit veel jäänud. Seejärel olen valmis G-koodi genereerimise moodulite juurde asuma. Täna soovin ma jälle, et mu ööpäevas oleks 27 tundi. Või 29.

## 12. mai 2025

Tegin korda DXF package-i. Lihtsustasin koodi loogikat veelgi ja jäin oma MVP lähenemisele kindlaks, kuigi kogu aeg oli soov teha rohkem ja mõelda kõik võimalikud vajadused läbi.

## 08. mai 2025

Täna on meil koolipäev. Õpetajad on vastutulelikud ja lasevad osades tundides pühenduda lõputööde vormistamisele ja minu puhul ka kirjutamisele. Täna hommikul oli jälle raske aktsepteerida reaalset olukorda, kus mul tõenäoliselt ei õnnestu koodiparandusi lõputöö esitamise ajaks teha ning pean esitama enda standarditele ja planeeritud "ideaalsele" olekule mitte vastava projekti ja tunnistama, et see ei vasta plaanile ning pole veel sellisel kujul kasutatav.

Proovin nüüd keskenduda oma lõputöö puuduvate osade kirja panemisele. Perfektsionistlik osa minust tahaks ühe osa enne täiuslikult ära viimistleda, kui järgmise juurde asub. Realistlik osa minust saab aru, et Pareto 20/80 printsiip on see, mis mind kõige rohkem edasi viib.

Ei leidnud motivatsiooni lõputöö kirjaliku osa vormistamiseks. Hakksin ehitama tööriista andmete kahe eri süsteemi ühepoolset sünkroniseerimist, et muuta võimalikuks tööriista andmete haldamist uuest failist, kuid mitte kaotada seejuures ära Vectricu G-koodi H ja D referentse, kui native tabel tühjaks jätta. 

VBScripti piirangud ja #expand direktiivi kasutamine tähendavad, et testi toimima saamiseks juba testi korduvalt ümber teha. Macrod hakkasin Mach3 UI-d katki tegema. 

Leidsin lahenduse ja nüüd on tool-data.csv minu "single source of truth" tööriistade diameetri ja pikkuse jaoks. Sync... makro uuendab mach3 sisseehitatud tööriistade pikkuse ja diameerti andmed tööriista vahetuse ajal. 

Asukoht: M6Start makro.
Eeldus: Sellele eelneb LoadToolData.m1s
Mõlemad on selged eraldi moodulid, et oleks lihtsam testida ja vigu tuvastada.

Lisasin debug flagid, et saaksin status tekste vähendada.

Järgneb kokkuvõte sellest AI silmade läbi

Mach3 Tool Management System Enhancement Overview

  What We Did

  1. Added Synchronization Between Data Systems
    - Created SyncToolsToMach3Native.m1s to transfer tool data from DROs
   to Mach3's native tool table
    - Used SetToolParam approach for reliable updates of diameter and
  length values
    - Integrated sync into the m6Start.m1s tool change workflow
  2. Added Debug Controls
    - Added debug flags to all three key macros:
        - DEBUG_MODE_LOAD for LoadToolData.m1s
      - DEBUG_MODE_SYNC for SyncToolsToMach3Native.m1s
      - DEBUG_MODE_MAP for MapActiveToolToCncVariables.m1s
    - Made diagnostic messages conditional on these flags
    - Fixed a critical variable scope issue (toolBaseDRO)
  3. Streamlined Messaging
    - Reduced verbosity during normal operation
    - Kept essential status messages while hiding detailed diagnostics
    - Ensured warnings appear only in debug mode

  Safety and Reliability Improvements

  1. Data Integrity
    - Ensured consistency across all tool data systems (CSV → DROs →
  Mach3 native table → G-code variables)
    - Eliminated risk of diameter/length mismatches between CSV and
  tools3.dat
    - Fixed a bug where tool data wasn't properly copied to active tool
  DROs
  2. Operational Safety
    - G-code now always uses correct tool dimensions from your managed
  CSV data
    - Prevents incorrect cutting depths or paths due to tool data
  discrepancies
    - Makes tool changes more reliable by ensuring all systems have
  consistent data
  3. Error Prevention
    - Added validation and error handling throughout the sync process
    - Skips empty/invalid tools rather than applying bad data
    - Clear messages when critical operations succeed or fail
  4. Maintainability
    - Debug flags allow easy troubleshooting without code changes
    - Consistent variable naming with suffixes prevents conflicts
    - Clean separation of concerns between loading, syncing, and mapping
  5. User Experience
    - Cleaner, more focused output during normal operation
    - Less "noise" from diagnostic messages
    - Faster tool changes with reduced Sleep() times in production mode

  This enhanced system creates a more reliable, safer CNC operation by
  ensuring that your carefully maintained tool database in CSV format is
   consistently reflected in all parts of the Mach3 system, eliminating
  the risk of dimension mismatches that could lead to improper cutting
  operations.


## 07. mai 2025

Täna räägiti koolis lõputöö vormistamisest. Iseenesest on mul materjali mitme töö jaoks, kuid motivatsiooni töö kirjaliku osa vormistamiseks on vähevõitu. Ma tahaksin hoopis rohkem oma projekti edasi arendada. 

Täna käisin CNC pingi juures testimas. Pythoni ja selle teekide offline arvutisse saamiseks oli mul tehtud juhend, failid olid mälupulgal ja justkui oleks pidanud olema lihtsa ja kiire seadistamisega. Paraku läks jälle kaks tundi. Sain erinevaid access denied veateateid. Deinstallisin Pythoni ja installisin selle uuesti. Seejärel sain veateateid vajalike sõltuvustega (dependencies). Iga selline teade tähendas seda, et ma võtsin oma mälupulga, panin selle internetiga arvutisse, tõmbasin alla, tõstsin mälupulgale, jooksutasin uuesti sama pip käsku, kopeerisin veateate mälupulgale, viisin mälupulga teise arvutisse, tõmbasin alla vajaliku sõltuvuse ja nii mitu korda järjest. 

Lõpuks sain Pythoni üles seatud. Selle kõige juures ei jäänud lõpuks aega pythoni testimisele. Testisin VBScripti makrosid ja tegin ühe avastuse oma g-koodi normaliseerija kohta. Vectricus genereeritud g-kood annab H-lause, mille puhul masin kasutab sisseehitatud tööriistatabelit ja sinna märgitud tööriista kõrgust. Panen kirja sellega seoses tekkinud mõtted:
1. Kas eemaldada H-käsk koodist normaliseerimise käigus?
2. Kuidas märkida g-koodi tööriista turvaline kõrgus?
3. Mis teha olukordades, kus masinas ei kasutata default tabelit, kuid keegi laeb koodi, kus on H-lause sees (st pole läbinud normaliseerijat)
4. Mis on sobilik mvp selle lahendamiseks, sest ilma lahenduseta puudub turvalisus ja ühetaolisus protsessides?
5. Miks ma seda küll ette ei näinud? (Enesekriitika on normaalne, kuid mitte edasiviiv hetkel)

Ma tean, et ma leian sellele lahenduse. See lihtsalt juhtub pärast lõputöö valmimist. Minu peas sujus kõik palju paremini ja mul on raske loobuda sellest ideaalkujutlusest ja leppida sellega, mis päriselt on. Nõnda paraku panen ma endale väga suure surve peale, ärritun, sahmin ning tunnen ennast üleüldiselt kehvasti. Ma soovin, et ma suudaksin praegu uskuda, et on nagu on ja see on piisavalt hea. Ma olen andnud endast parima. Ma teen seda esimest korda ning on täiesti loogiline ja loomulik, et asjad võtavad kauem aega, et ma teen otsuseid, mida kogenumad arendajad enam ei teeks. Ma arenen omas tempos ning ma ei saa seda kiirendada ega ennast teistega võrrelda.

Praktilise sammuna tegin selle kohta jira pileti, kus panin oma avastuse ja mõtted analüüsi vajalikkusest kirja.

## 24. märts 2025

### Ma vist ei jõuagi lõputööni
Tegelesin täna pool päeva githubi süsteemi üles seadmisega. Ma saan aru, kui oluline see tegelikult projekti ja selle haldamise seisukohalt on. Paraku see ei ole üldse huvitav ja ma tahaksin väga töö endaga edasi minna. Igatahes on mul nüüd kaks asja hästi: Jira + Confluence aitavad mul dokumentatsiooni ja ülesanded hallata ja Github faile arvutite vahel turvalisemalt jagada. Homme on uus päev ja ma teen palju jõuan ja proovin endaga vahelduseks leebem olla, sest ma tõesti teen nii mahukat ja struktureeritud projekti elus esimest korda.

## 19-22. märts 2025

### Ma lihtsalt tahtsin faile jagada
Ma olen päris frustreeritud, sest olen juba kaks päeva pusinud, et saada arenduskeskkond toimima virtuaalse Windowsi ja oma Ubuntu vahel. Tundub nii lihtne asi – lihtsalt jaga kaust, eks? Aga tegelikkus on olnud paras närvikõdi.

### Mida proovisin (ja mis ei töötanud):

#### VirtualBox Shared Folders
- Kaustade pathide ja mount point’ide segadus  
- Ühendus ei hakanudki vaatamata korduvatele katsetele tööle

#### Windows File Sharing (SMB/CIFS)
- Bridged networking toimis (IP ühendus olemas)
- Jagamisõigused seadistatud
- Loodud spetsiaalne kasutaja `shareuser`
- Tulemüüri erandid lisatud
- Erinevad mount’i katsetused
- Püsivad õiguste probleemid vaatamata katsetele seda erinevatel viisidel lahendada

### Praegune lahendus: **GitHub**
- Teen eraldi repod Mach3 failide jaoks
- Ubuntu ja Windows kloonivad sama repot
- Failide liikumine käib `git push` / `git pull` kaudu
- Hiljem ühendada ka oma wiki repo uue puhtalt lehelt alustatud github repoga

See lahendus väldib kõiki eelnevaid jamasid ja boonuseks on sel ka versioonihalduse, ajalugu ja varukoopia.

Kas see on ideaalne? Kas see on parim lahendus? Ei tea. Aga praegu annab see mulle vähemalt natukenegi lootust failihaluduses korda luua.


## 12.-14. märts 2025

### Tarkvaraprojekti päevad

Koolis oli tarkvaraprojekti päevad, kus saime endale abiks nooremate kursuste õpilased. Nemad olid läbinud Jira ja Confluence'i koolikuse. Eesmärgiks oli, et nemad aitavad meil oma projekte paremini dokumenteerida ja selle käigus samuti Jira ja Confluence'i üheksoos kasutama õppida.

#### Dokumenteerimise väljakutsed

Esimesel päeval jäime poole päeva pealt selle taha toppama, et kuigi ma tean väga selgelt, mida ma teha tahan, siis polnud mul see sama selgelt kirja pandud. Lasin oma tiimi poole päeva pealt koju ning tegelesin 4 tundi sellega, et Project Overview document Confluence'is valmis teha.

#### AI abi dokumenteerimisel

Kasutasin selleks AI abi nõnda, et:
- Andsin talle kõik oma märkmed ja analüüsid ning otsused
- Palusin genereerida projekti dokumentatsiooni
- Vaatasin kriitilise pilguga üle pakutud materjalid
- Lisasin konteksti ja kommentaare
- Täpsustasin projekti ulatust ja eesmärke

Protsessi tulemusena sain palju selgemaks:
- Mida minu projekt täpselt sisaldab
- Mis jääb projekti scopest välja
- Kuidas dokumenteerida projekti kõige selgemalt

**Õppetunnid:**
- Selge dokumentatsioon on võtmetähtsusega
- AI võib olla abiks struktureerimisel
- Kriitiline ülevaatamine on oluline

### Teine päev: dokumentatsiooni täiendamine

Teisel päeval selgus, et minu projekt on piisavalt spetsiifiline, et mul polnudki võimalik Epicute ja taskide tegemise ülesandeid eriti jagada. Oleksin tahtnud neid rohkem kaasata, kuid projekti spetsiifikast ja projektipäeva ülesandest lähtuvalt oli seda raske teha.

#### Projekti dokumentatsiooni täiendamine
- Sain paika kõik Epicud ja esialgsed loogilised taskid
- Kaaslased aitasid dokumente omavahel linkida ning täiendada
- Overview põhjal said nad lisada taskidele kuupäevasid jmt.

**Väljakutsed:**
- Projekti keerukus raskendas kaasõppijate kaasamist
- Projekti mõistmine nõudis lisaseletusi

**Positiivsed küljed:**
- Üks grupikaaslane andis väärtuslikku tagasisidet UI spetsifikatsiooni kohta
- Kaaslased püüdsid parimat võimalikku abi pakkuda

### Kolmas päev: Ettekanne ja selleks valmistumine

Kolmandal päeval täiendasin veel dokumentatsiooni ning valmistusin ettekandeks. Panin kokku ettekande, mille abil cnc programmeerimist teistele lihtsamalt tutvustada ja selgitada.

**Ettekande Eesmärgid:**
- Teha CNC programmeerimine arusaadavamaks
- Selgitada projekti tehnilist tausta

## Kokkuvõte

Jira ja Confluence'i võimaluste kohta sain päris palju teada ning jõudsin erinevaid funktsionaalsuseid katsetada. Julgen nüüd oma CV-sse kirjutada, et oskan kasutada Jirat ja Confluenc'i, mis on IT-maailmas laialdaselt kasutusel. 

Projekti jagamine teemadeks ja väiksemateks ülesanneteks aitab mul enda progressi märgata ning ülesande hallatavateks tükkideks teha. Olen kindel, et mulle on sellest projekti jooksul palju kasu, sest sellega on lihtne dokumenteerida oma tööd ja struktureerida tööprotsessi.

## 26. veebruar

### Tööriista andmete haldamise UI
Kirjeldasin ära tööriistade andmete haldamise UI esialgse spetsifikatsiooni. Selle põhjal toimub UI funktsionaalne arendamine. Spetsifikatsiooniga saad tutvuda [siin](https://github.com/Anne-dot/finalProject/wiki/tool-management-ui-specifications). Need on vajalikud, kui keegi projektipäeval mul seda edasi arendada aidata tahab.

### Koodiharude kokku liitmine
Avastasin, et mu wiki oli sattunud teisele koodiharule ja liitsin harud kokku ning sain uusima info GitHubi üles.


## 21. veebruar

* Täna tegelen edasi horisontaalse puurimise jaoks vajalike aspektide kaardistamisega, cvs faili struktuuri vajalike väljadega täiendamisega, makrode jaoks vajalike funktsionaalsuste testimsisega ning makro arendamise juhendi täiendamisega.

## 20. veebruar

* Olen täna erinevate AI-dega liikunud edasi horisontaalse puurimise funktsionaalsuse osas. Kuna teen praktika samas ettevõttes, siis olen proovinud lõpuprojekti ülesannet piiritleda ja panna paika selliselt, et praktikaülesannete õnnestumine või ebaõnnestumine ei saaks lõpuprojektile takistuseks. Lõpuprojekti eesmärk on horisontaalse puurimise funktionaalsuse arendamine, dxf failist horisontaalsetel puurimistele g-koodi kirjutamine, tööriista andmete haldamise funktsionaalsuse ja ui ehitamine. Võimalik, et edasise analüüsi käigus selgub, et see on liiga suur ülesanne ja osa sellest jääb praktikaprojekti hoopis. 
* AI-ga põrkun pidevalt selle otsa, et ta ei mäleta minu antud konteksti, limiit saab Claude AI-l täis. Tahan ikkagi edasi katsetada, kuidas sellest mulle kasu on ja millal on kiirem ja kindlam ise asjad ära teha.
* Tegelesin horisontaalse puurimise oluliste parameetrite kaardistamisega ja arvutuskäikude ning mõõtmete seoste kirja panemisega

## 12.veebruar
* Lõpuprojekti juhendamiseks võiksin cnc alast juhendamist küsida Kuressaare Ametikoolis Martti Tomsonilt.

## 11. veebruar

* Uurin viise, kuidas AI (Claude AI) oma tööprotsessi jaoks tööle panna. Kuna m1s faile ei saa üles laadida, siis lasin tal teha python scripti, millega kaustas leiduvad valed failid text failideks teisendada ja eraldi ühetasandilisse kausta paigutada. See võimaldab mul github repost kõige värskemad failid ülesande alguses Claude AI-le üles laadida ning lühendada projektist ülevaate andmiseks kuluvat aega.
* Täiendan ja parandan senist dokumentatsiooni projekti Wikis
* Korrastan repo struktuuri

## 10. veebruar

Täiendasin M6Start makrot. Ei saanud veel testida.

## 7. veebruar

Täiendasin M6Start makrot turvalisust suurendavate täiendustega, kuid ei saanud neid katsetada, pingi rikke tõttu. Ootan probleemi lahenemist.

## 6. veebruar

### M6Start makro modulaarseks tegemine

Tegin täna M6Start makro modulaarseks, et valmistuda selle täiustamiseks. Täiendamise eesmärk on lisada turvalisust ja töökindlust, et vähendada vigade tekkimise riski ja võimaldada makro kiiremat kohandamist tulevikus. 

Protsessi käigus õppisin palju modulaarse koodikirjutamise kohta. Kõik sammud, kuidas ma makro modulaarseks tegin, ning programmeerimise juhend on dokumenteeritud ja dokumenteeritakse järgnevates dokumentides: 
* [Makro muutmise ja täiendamise protsess](https://github.com/Anne-dot/finalProject/wiki/M6Start-makro-muutmise-ja-t%C3%A4iendamise-protsess)
* [Mach3 VBScripti makrode arendamise juhend](https://github.com/Anne-dot/finalProject/wiki/Mach3-VBScript-makrode-arendamise-juhend)
* [Macro Programmers Reference Manual](https://www.machsupport.com/wp-content/uploads/2013/02/Mach3_V3.x_Macro_Prog_Ref.pdf)

## 5. veebruar

### Windows VirtualBoxi ja Mach3 Demo Versioon

Tegin oma arvutis virtuaalse masina, kasutades Windowsi VirtualBoxis. Seejärel installisin Mach3 demo versiooni, et testida selle funktsioone ja võimalusi. Peamine eesmärk oli uurida, kuidas Mach3 toimetab minu seadistuses, kuna olemasolev **Macro Programmer manual** ei ole täielikult kooskõlas minu versiooni ja seadistusega. Leidsin, et kõik käsud ei tööta ootuspäraselt, mistõttu pidin oma koodiga paari asja ümber kohandama.

## 17. jaanuar 2025
* Proovin luua horisontaalse puurimise tööriista kasutamise võimekust ja ohutust. Lisasin Issued. 2h

## 16. jaanuar 2025
* Arutasin koolis lõputöö projekti edenemist.
* Mõte teha horisontaalse puurimise jaoks lihtsa scripti. Enne vaja kliendiga rääkida tooriku mõõtmete ja puurimiste asukohtadest, mis muutuvad seoses kandi paksusega.
* Soovitus arutada TA-22 Kareliga 2D ja 3D tarkvara kohta.
* Küsisin analüüsiks lisa faile.
* Analüüsisin dxf i edasi ja teisendasin koordinaate, et hakata testimiseks g-koodi näidist koostama.
*
![image](https://github.com/user-attachments/assets/be23b6cc-97ed-43cc-9956-268685a40bb6)
* ca 2h

## 10. jaanuar 2025
Tõmbasin ezdxf-i Pythonile ja analüüsisin chatgpt-ga faili andmeid ja proovisin leida, kus on tooriku koordinaadid ja kuidas puurimiste info seal on kajastatud. 
* tooriku nurkade koordinaadid xy tasandil
* ![image](https://github.com/user-attachments/assets/525d59bd-060c-4b1e-920c-7acbe1b9012a)

* puurimiste info
* ![image](https://github.com/user-attachments/assets/01374923-9717-4f95-9fe6-bd776b810fda)


## 9. jaanuar 2025
Vahepeal selgus, et Vectricuga ei saa horisontaalse puurimise lisandudes edasi minna. 

## 8. jaanuar 2025
Analüüsisin erinevaid võimalusi Mach3 tööriistade andmebaasi, Vectricu genereeritava g-koodi ja kohandatud macro kombineerimiseks. Kasutasin chat gpt abi. Valisin välja, kuidas edasi minna.
![image](https://github.com/user-attachments/assets/554d7aec-4a93-4210-9d5b-d73b54a2b0b1)
* Aeg: ca 3 tundi.
* Järgmine samm on testida, kas Vectricu template'idega on seda lihtne ja mugav teha. Vaja kliendiga suhelda sel teemal. Ise saan hakata macrot kirjutama, mis toimib T281 jaoks nii, et valib t28 ja teeb vajalikud offsetid.
 


## 20. detsember
* Testisin manuaalselt pingitööriistavahetuse toimimist - ok
* Testisin programmi, kus tööriistavahetus sees. Masin käivitas teise spindli enne, kui esimene oli seisma jäänud. Vaja kohaldada tööriistavahetuse makrot. Proovida, kas ooteaja lisamine lahendab probleemi.
* Testisin edukalt mitme tööriistaga programmi, Tööiistavahetus vajab veel timmimist, kuid hetkel toimib.
* Aeg: ca 3 tundi.
* Järgmine samm: kuidas tõlkida LNC freesimise ja puurimisega programm mach3 toimivaks. Mis on erinevad võimalused ning nende plussid ja miinused. Seadistused, tööriistanumbrid ning koordinaatsüsteemid on erinevad, kas Vectricu kaudu template'ide kasutamine on mõeldav. Kuidas horisontaalset puurimist edasi anda ja kuidas puuride koordinaatidele offsette ja turvalisi kõrguseid ja kauguseid panna saab?

## 13. detsember
* Võtsin teise masina tööprogrammid, et neid analüüsida. 
* Failid on .cn laiendiga. Uurisin selle kohta.
* Sain selle masina G-koodi lahti

## 28. november
### CNC controlleri ja tarkvara uuendamine -> G-code assembler
* Masinat jooksutb Mach 3, millele on juurde ehitatud tööriistavaheti. Vectricu Mach3 postprotsessor genereerib iga tööriista jaoks eraldi faili. See tähendab, et detail, mis kasutab 3 eri läbimõõduga puuri, tuleb hetkel toota 3 erineva programmiga. Idee seisneb selles, et kasutajaliideses saab operaator valida nupuvajutuse abil kausta, kus on sees kõik detaili töötlemise failid ning sellega liidab nendes oleva info kokku ning genereeriks ja salvestaks ühe failina info.
* On esinenud vigasid tööriistavahetuse testimisel. Vaja veenduda eelnevalt, et tööriistavahetusega programm läheb tööle. Vajadusel VB tööriistavahetuse macrot parandada. 
* Järgmine samm on selgitada välja, kas see lahendab kliendi vajaduse ning säilitab tema jaoks ühtlase töövoolu.
* Vaja: tööriistavahetusega näidisprogrammi, näidiseid kokkuliitmist vajavatest failidest.
### Programmeerimiskeele valik
* Kõik VBScriptis VS VBScripti kasutamine välise scripti (Python/C#/...) käivitamiseks
> Kirjutada VBScripti makro, mis käivitab välise skripti või rakenduse (nt Python, C#).
> Välise skripti roll: avab kausta valiku dialoogi, ühendab G-koodi failid ja salvestab lõpliku faili.
> Plussid: Rohkem paindlikkust ja kaasaegsete programmeerimiskeelte võimekust.
> Miinused: Nõuab keerukamat seadistust ja välist tööriista haldamist.
>* Installida ja seadistada lisaprogramm või keel (nt Python, C#, jne).
>* Tagada, et programm töötab Mach3 keskkonnas: veenduda, et teekonnad ja failid on õiges kohas.
>* Hooldada ja uuendada väliste skriptide koodi: näiteks, kui midagi läheb valesti või on vaja muuta funktsionaalsust.
* Stack
>* Mach3 – CNC juhtimistarkvara, mis kasutab makrode ja kohandatud skriptide kaudu masina töötlust.
>* VBScript – Mach3 makrode kirjutamiseks automatiseeritud ülesannete ja tegevuste käivitamiseks.
>* Vectric – Kasutatakse CNC masina jaoks G-koodi failide kujundamiseks ja genereerimiseks.
>* Notepad – G-koodi failide kiireks käsitsi redigeerimiseks, kui on vaja teha muudatusi enne nende töötlemist.
>* Python + VBScript Integratsioon.

### Mis võiks lisaks teha
* tooriku pööramisega programm / kahepoolse töötlusegal toorik
* kasutajaliidese lihtsustamine ja kasutajasõbralikumaks muutmine
* ...


### Alternatiivsed ideed
* wordpressi plugin - päeva mõtte näitamiseks (igal päeval on oma mõte ja vastavalt kuupäevale neid kuvatakse, ajatsooni arvestades)
* Finantside haldamise rakendus, uurida https://www.lhv.ee/et/open-banking - seadusandlus keeruline.
* Interaktiivne õpimäng - veebimäng, mis õpetab noorematele lastele programmeerimise või muu teema aluseid. Nt touch typing. Olemas on https://pelala.net/klahvu/

## 15.november

### Idee: CNC pingi tarkvara uuendamine
* Omanikul muud projektid pooleli. Ei tea, millal selleni jõuab. Juhendajat raske leida. Kahtlused selle ideega edasi liikumisel
* Ülesanne: juhendamise osas omanikuga, automaatikuga suhelda ja protsessi siin dokumenteerida.

### Alternatiivsete ideedega edasi minemine
* Plaanis täna kõne valdkonnas tegutseva tuttavaga lõputöö ja praktikakohtade osas. Ideede ja kontaktide korje.
* https://avaandmed.eesti.ee/ avaandmetega midagi teha

### Lõputöö protsess võiks olla:
* Vali teema
* Vali stack
* Hakka disainile ja use case'idele mõtlema
* Täida jooksvalt dokumentatsiooni

## 25.oktoober

### Idee: CNC pingi tarkvara uuendamine

* Probleem: Vana retrofit CNC pink kasutab [Mach3](https://www.machsupport.com/software/mach3/) tarkvara, mis pole endam toetatud ning mille piirangud muudavad pingi kasutamise ajamahukaks ja inimese poolt tehtavatele vigadele vastuvõtlikuks.
* Mach3 CNC juhtimise tarkvara võimaldab muuta Windowsi arvuti CNC pingi kontrolleriks, et juhtida masina mootoreid jne.
* Ülesanded edasiseks uurimiseks: Mis on lähteülesanne, kui suur või väike on maht, kes saaks juhendada.

### Alternatiivsed ideed:
* Elektrihinna app - olemas mitmeid alternatiive
* GPS suunanäitamise äpp, mis kasutaks võimalikult vähe akut ja netimahtu ja ei vajaks sisselogimist. Pole olemasolevaid äppe uurinud.




