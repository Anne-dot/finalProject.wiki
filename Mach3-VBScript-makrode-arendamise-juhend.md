# Mach3 VBScript makrode arendamise juhend

## Ülevaade
See dokumentatsioon annab ülevaate Mach3 versiooni R3.043.22 VBScripti keskonnas makrode arendamise võimalustest ning headest tavadest. See põhineb M6 tööriistavahetuse makro arendusprotsessi käigus tehtud avastustel ja otsustel.

## VBScripti piirangud ja avastused

### Eeltöötluse direktiivid
- `#expand` on peamine meetod väliste skriptifailide lisamiseks.
- Stringide ühendamine ei tööta koos `#expand` direktiiviga.
- Nõuab faili asukoha täieliku aadressi (full path).
- Direktiiv on väikese tähega (`#expand`, mitte `#Expand`).

### Koodi struktuuri piirangud
- Piiratud võimalused alamprogrammide ja funktsioonide kasutamiseks.
- Eelistatakse koodi otsekäivitust.
- Traditsioonilisi modulaarseid funktsioone ei saa luua.
- Vajalik koodi lisamine otse läbi `#expand`.

### Ohutusseaded ja Mustrid
- **Spindli olek**: Kasuta alati `IsSpindleOn()` enne tööriistavahetust
- **Timeout-mustrid**: Rakenda ajalõpu kontroll pikematele operatsioonidele

### Stringide töötlemise piirangud
- `Split()` funktsioon ei ole VBScriptis saadaval
- Stringide tükeldamiseks tuleb kasutada `Mid()` ja `InStr()` funktsioone

### Mittetoetatud käsud ja meetodid
- Standardsed VBScript objekti meetodid võivad mitte töötada eelduspäraselt
- Mõned klassikalised VBScript käsud ei pruugi olla toetatud

### CSV-failide töötlemise eripärad
- Failide lugemiseks vajalik täielik failitee
- Andmete eraldamiseks kasutatakse käsitsi stringitöötlust

## Koodimise konventsioonid

### Kirjaviisid
- **Märksõnad**: Esimene täht suure tähega (nt `If`, `Then`).
- **Sisseehitatud funktsioonid**: Esimene täht suure tähega (nt `Message()`, `Sleep()`).
- **Muutujad**: camelCase (nt `xOff`, `yOff`).
- **Konstandid**: KÕIK_SUURTÄHED_KRIIPSUD (nt `DEBUG_MODE`).

### Konstantide organiseerimise põhimõtted
- **Konstantide järjestus**:
  1. Debug seaded - mõjutavad kogu programmi käitumist
  2. Süsteemi rajad (täielikud rajad) - failisüsteemi juurdepääsud
  3. Masina konfiguratsioon - ajastus ja üldised seaded
  4. Ohutuse piirangud - masina ohutust tagavad piirangud
  5. Tööriistade konfiguratsioon - tööriistade seaded ja piirangud
- **Grupeerimine**: 
  - Seotud konstandid grupeeritakse kokku
  - Iga grupp eraldatakse tühja reaga
  - Grupid järjestatakse üldisemast spetsiifilisemaks
- **Kommenteerimine**: 
  - Iga grupp algab selgitava kommentaariga
  - Kommentaarid kirjeldavad grupi eesmärki ja piiranguid
- **Näide**:
```vbscript
' Debug settings
'Const DEBUG_MODE = True

' System Paths (Full paths required by VBScript)
Const BASE_PATH = "C:\Mach3\Macros\AnneMill\"
Const DATA_PATH = "C:\Mach3\Macros\AnneMill\Data\"

' Machine Configuration
Const MOVEMENT_TIMEOUT = 10000  ' Movement verification timeout
Const SPINDLE_STOP_WAIT = 5000 ' Wait time after spindle stop
```

### Konfiguratsioonifaili struktuur
Konfiguratsioonifail (`config.m1s`) on keskne koht masina seadistuste haldamiseks.

- **Faili asukoht**: 
  - Peab asuma helper_functions kaustas
  - Kasutatakse täielikku failiteed (#expand nõue)

- **Struktuur ja sisu**:
  1. Standardne faili päis
  2. Debug seaded töövoo kontrollimiseks
  3. Süsteemi rajad ja failide asukohad
  4. Masina põhiseaded (ajastus, liikumised)
  5. Ohutusega seotud konstandid
  6. Tööriistade konfiguratsioon

- **Kasutamine teistes failides**:
  ```vbscript
  #expand "C:\Mach3\Macros\AnneMill\helper_functions\config.m1s"
  ```

### Sõnumite ja koodi vormistus
- **Sõnumite kuvamine**: 
  - Kasutage `Message()` funktsiooni 
  - Debug sõnumid: Kasutage eesliidet "Debug:" (nt `Message("Debug: Waiting for spindle")`)
- **If/Then struktuur**: 
  - Kasutage reavahetust ja taanet peale If/Then
  - Lõpetage alati `End If`-ga
  - Ühtne tühikute kasutus võrdlustes: `If (x = 1) Then`
- **While struktuur**:
  - Kasutage reavahetust ja taanet tsükli sees
  - Lõpetage alati `Wend`-ga
- **Sleep kasutus**: 
  - Debug režiimis kasutage `Sleep(1000)` sõnumite järel
  - Ühtne sulgude kasutus: `Sleep(1000)` mitte `Sleep 1000`
- **Tingimuste vormistus**:
  - Kasutage sulge keerukate tingimuste ümber
  - Ühtne tühikute kasutus operaatorite ümber: `(Timer()*1000 - startTime)`

### Faili päise formaat
- **Kohustuslikud väljad**:
  - Failinimi: `' Filename: example.m1s`
  - Eesmärk: `' Purpose: Brief description`
  - Kasutus: `' Used in: List of parent files`
  - Staatus: `' Status: [Development/Testing/Production]`
- **Näide**:
```vbscript
' Filename: signal_mapping.m1s
' Purpose: Defines output signal mapping constants
' Used in: M6Start.m1s
' Status: Development
```

## Modulariseerimisstrateegia

### Failide organiseerimine
Loodi eraldi abifailid:
1. `tool_constants.m1s`: Salvestab konstantide definitsioonid.
2. `signal_mapping.m1s`: Väljundsignaalide konfiguratsioonid.
3. `signal_deactivation.m1s`: Signaalide deaktiveerimise loogika.
4. `signal_activation.m1s`: Signaalide aktiveerimise loogika.
5. `tool_selection.m1s`: Tööriista positsioneerimise ja valiku loogika.

### CSV Failide Struktuur ja Kasutus

#### tool_properties.csv
Tööriistade omaduste ja staatuse jälgimiseks.

- **Struktuur**:
  - ToolNumber: Tööriista number (Integer)
  - ToolType: Tööriista tüüp (String)
  - ToolDirection: Tööriista suund (Float)
  - Diameter: Tööriista diameeter (String)
  - Notes: Täiendavad märkused (String)
  - in_spindle: Mis spindlis tööriist asub (Integer)
  - last_change_time: Viimase vahetuse aeg (String)

- **Kasutus tööriistavahetuses**:
  1. Tööriista asukoha kontroll
     - Kontrollitakse 'in_spindle' väärtust
     - 0: tööriist ei ole spindlis
     - 1: tööriist on spindlis M1
     - 2: tööriist on spindlis M2
  
  2. Automaatse/manuaalse vahetuse määramine
     - Kui siht-tööriist on õiges spindlis → automaatne
     - Kui siht-tööriist pole spindlis → manuaalne (liigub TC_X, TC_Y)
  
  3. Ajaloo jälgimine
     - Salvestatakse viimase vahetuse aeg
     - Võimaldab jälgida tööriista kasutust

#### direction_codes.csv
Tööriista suuna ja liikumise info.

- **Struktuur**:
  - direction_code: Suuna kood (Integer)
  - description: Suuna kirjeldus (String)
  - axis: Telg (String)
  - movement: Liikumise info (String)

- **Kasutus tööriistavahetuses**:
  1. Tööriista orientatsiooni määramine
  2. Liikumissuuna valimine vahetuse ajal
  3. Ohutuse tagamine spindli liikumisel

**Märkus**: Need struktuurid on prototüübid ja võivad arenduse käigus muutuda.

### Vigade otsimine
- Rakendati `DEBUG_MODE` konstant.
- Lisati testimise jaoks sõnumeid koos `Sleep(1000)` funktsiooniga, et parandada loetavust.
- Lisati informatiivsed kommentaarid abifailidesse.

### Moodulite testimine ja DEBUG_MODE kasutamine
- Iga moodul sisaldab oma DEBUG_MODE konstanti, võimaldades iseseisvat testimist
- Mooduli lokaalne DEBUG_MODE kommenteeritakse välja, kui moodulit ei testita
- Peamooduli (M6Start.m1s) DEBUG_MODE kontrollib kogu tööriistavahetuse protsessi töövoolu

#### Testimise põhimõtted:
1. Korraga tohib olla aktiivne ainult üks DEBUG_MODE
2. Mooduli lokaalse DEBUG_MODE peab enne muudatuste salvestamist välja kommenteerima
3. Moodulite testimiseks kasutatakse eraldi testfaile (näiteks test_spindle_safety.m1s)
4. Integreeritud testimist juhib M6Start.m1s faili DEBUG_MODE

#### Lähenemise eelised:
- Moodulite iseseisev testimine
- Konkreetsete komponentide lihtsam silumine
- Puhas tootmiskood, säilitades samal ajal silumise võimalused

Siin on markdowni tekst näite jaoks ja sealt edasi:

```markdown
#### Näide test-faili struktuurist:
```vbscript
' test_spindle_safety.m1s
' Tests if spindle safety logic works

' Uncomment for module testing
'Const DEBUG_MODE = True  

#expand "C:\Mach3\macros\AnneMill\helper_functions\config.m1s"
...
```

## Soovitatavad praktikad
- Kasutage absoluutseid failiteid.
- Lisage kommentaare failide kasutamise kohta.
- Rakendage järjepidev vigade otsimise mehhanism.
- Säilitage failide selge ja loogiline eraldatus.
- Kasutage koodi lisamiseks `#expand`.
- Kasutage bititehteid väljundsignaalide juhtimiseks keerukate loogikaskeemide puhul
- Kontrollige alati liikumise lõppu `While IsMoving()` / `Wend` konstruktsiooniga
- Kasutage G52 tööriistade positsioneerimiseks pigem kui absoluutseid koordinaate

## Täiendavad soovitused
- Kaaluge logimismehhanismi loomist tootmiskeskkonnale.
- Rakendage veakäsitlusstrateegiaid.
- Dokumenteerige masina spetsiifilised konfiguratsioonid.
- Looge tsentraliseeritud konfiguratsioonihaldus.

## Tulevased täiustused
- Uurige põhjalikumaid modulariseerimistehnikaid.
- Töötage välja standardiseeritud silumisraamistik.
- Looge terviklik veakäsitluse süsteem.

## Märkused
- Testige alati põhjalikult simuleerimisrežiimis.
- Kontrollige makro käitumist enne tootmises kasutamist.
- Hoidke varukoopiaid originaalmakrodest.