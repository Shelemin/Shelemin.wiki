# Sarrera
 Gure proiektua, theremin batean oinarrituriko musika instrumentu bat egitea zen. Guk egindako instrumentua theremin elektronikoa bat da, distantzia sentsoreak erabiliz tonoa eta bolumena kontrolatzeko antenak erabili ordez.

Zer da theremin bat? Lehenengoetako musika-tresna elektronikoetako bat da, musikariaren kontaktu fisikorik gabe kontrola daitekeena. Berezko instrumentua antenaz eta osziladorez osatuta dago, musikariaren eskuaren posizioa detektatzen dutenak eta frekuentzia eta bolumena kontrolatzen dutenak. Hau, instrumentu analogiko bat da eta guk gure erronkan digitalizatu egin dugu. 
# Eskaera
Proiektu honetan zenbait gauza eskatzen zitzaizkigun: Lehenengoa eta garrantzitsuena, bolumena eta tonoa kontrolatzea zen. Behin hau lortu ondoren, efektuak gehitu behar ziren, uhinen formak aldatuz pad batzuen bitartez eta potentziometro batzuen bitartez balioak estabilizatu.
# Proiektuaren zatiak
Ondorengo argazkian, gure proiektuko eskemako blokeak ikus ditzazkegu, txosten honetan zehar aztertuko eta esplikatuko ditugunak. ![](https://user-images.githubusercontent.com/64248787/80187030-40527a80-860f-11ea-9163-4b74fddd85d5.png)
## Teensy 4.0
Teensy 4.0-a gailuaren garuna da. Merkatuko mikrokontrolagailu azkarrenetako bat da bere ARM Cortex-M7 prozesagailuari esker. Arduino IDE-arekin erabili daiteke eta horri esker bere erabilera oso erraza da.
 
![](https://user-images.githubusercontent.com/64248787/80187390-da1a2780-860f-11ea-82e2-7b60e989e901.png)

Mikrokontrolagailu honen abiadura dela eta, audioarekin zerikusia duten proiektu eta sistemetan erabiltzen da gehien bat. Audio sistema sortzerakoan, bloke bidezko programazioa erabiltzen da. 
## Arduino Nano
Proiektuan erabilitako laser-distantzia sentsoreen irakurketa abiadura Teensy-ren irakurketa abiadura bainon askoz motelagoa zenez, audioan saltokako efektua nabaritzen zen. Hori dela eta, proiektuan arduino nanoa sartzea erabaki genuen. Honela, Arduinoak irakurtzen ditu distantzia sentsoreen datuak gero Teensy-ri bidaltzeko. 
## Sentsoreak
Adafruit MPR121 Capacitive touch sentsorea erabili dugu efektuak kontrolatzen dituzten pad-ak sortzeko. Honen ordez botoiak edo potentziometroak erabili daitezke, azken hauek etorkizun batean txertatzeko asmoa dugularik. 
Berezko thereminek dituzten antenak ordezkatzeko VL530X laser sentsoreak erabili ditugu, hauen zeregina eskuaren posizioa detektatu eta horrela frekuentzia eta bolumena kontrolatzea delarik. 
# Funtzionamendua
* VL530X Sentsoreek eskuen posizioa detektatzen dute. Hauetako bat bolumenari izendatua eta bestea audioaren frekuentziari izendatua dago.

* Posizioari buruzko informazioa Arduino Nanoak irakurtzen eta prozesatzen du, Teensy 4.0-ra pin analogiko bidez bidali aurretik. 

* Bi mikrokontrolagailuen pin analogikoen artean zirkuitu estabilizatzaile bat dugu, tentsio estabilizatzaile eta tentsio zatitzaile batez osatua: Beraz, Arduinok sentsoreen balioak irakurtzen ditu, RC iragazkien bidez azken irakurketen batez bestekoa egiten du eta gero Teensy-tik irakurtzen dira balio horiek. 

* Bestalde, MPR121 sentsorea dugu Teensy-ra konektatua audio efektu ezberdinak kontrolatu ahal izateko, capacitive-touch izeneko teknologia bidez.
# Softwarea
Proiektu hau egiterakoan, Arduino Nano eta Teensy 4.0 erabili ditugunez, bi programa egin dira. Programa hauek egiteko erabili dugun programa Arduino izan da eta muntatu aurretik simulazioak egiteko erabili dugun programa Proteus. Gure denbora eta proiektuan zehar egin beharrekoak antolatzeko, trello herraminta erabili dugu. 
Gainera, gure proiektuaren audio sistema sortzeko “Teensy Audio Library” softwarea erabili dugu. 
## Teensy Audio Library
Soinua sintetizatzea, erreproduzitzea eta analisia erraztea da software honen helburu nagusia. Liburutegiak hainbat audio “objektu” eskeintzen ditu, Arduinoko sketch-a abian dagoen bitartean prozesa daitezkeenak. Objektu hauek Arduinoko funtzio simple bidez kontrola daitezke. 

![](https://user-images.githubusercontent.com/64248787/81096546-d9826a80-8f06-11ea-8129-5ba2de91252d.png)
## Arduino IDE
Java programazio hizkuntzan idatzitako aplikazio bat da, Arduino plaketan eta bateragarrietan erabili daitekeena C++ hizkuntzan oinarritutako programak idatzi eta kargatzeko. 
### Teensy 4.0-aren programa Arduino
Programa honen hasieran, “Teensy audio library-n” sortutako audio sistema txertatzen da hasteko. 
![](https://user-images.githubusercontent.com/64248787/81096204-56611480-8f06-11ea-8f3d-2e71e6663667.png)

Ondoren, bertan agertzen diren elementuak izendatu eta inizializatzen dira. 
Gero, Arduinoko informazioa jasotzen du, izendatu, map funtzioarekin limitatu eta audio sistemako seinalearekin lotzen da eta bukatzeko, MPR 121sensoreari egokitutako pad bakoitzari efektu bat izendatzen zaio. 
### Arduino Nano-ren programa
Programa hau bi VL530X sentsoreak irakurtzeko, eskuak sentsoreetatik ze distantziatara dauden kalkulatzeko, eta Teensy 4.0-arekin komunikatzeko erabiltzen da. Deskargatutako Libreria bat modifikatuta lortutako programa da, hau da, ez da guk hutsetik egiten hasia, eta bost zati nagusitan banaturik dago.

Lehen zatian pinak definitzen eta Libreriak deitzen dira, Adafruit_VL530X.h libreriari zehazki. Sentsoreekin konektatzeko 6, 7, A4(SDA0), A5(SCL0) eta GND pin-ak erabiltzen dira, eta Teensy-ra konektatzeko berriz 9 eta 10. Hala ere, 6 eta 7 pin-ak bakarrik izendatzen dira zati honetan, sarrera digitalekoak direlako.

Bigarren eta hirugarren zatiak, funtzio bana dira. Lehenengoan, setID() funtzioan, XSHUT pin-en bidez sentsoreak aktibatu eta desaktibattzen dira, dena ondo doan zihurtatzeko eta bigarren funtzioan, hau da, read_dual_sensors() funtzioan eskuak sentsoreetatik ze distantziara dauden kalkulatzen du.

Laugarren zatian, lehendik izendatu gabe zeuden 9 eta 10 irteerako pin-ak izendatzen dira, XSHUT itzalerako pin-ak abiarazi eta setID() funtzioari deitzen zaio.

Bostgarren eta azken zatian, lehenik read_dual_sensors() funtzioari deitzen zaio, sentsoreen balioak jakiteko eta hauek kalkulatu ondoren analogikoki bidaltzen dira Teensy-ra aurreko zatian izendatutako 9 eta 10 pin-en bitartez. Programa amaitzeko delay(100) bat jartzen zaio, segundu bat itxaron dezan, satura ez dadin.
## Proteus
Programa honi esker proiektuan zehar beharrezko zirkuituak simulatu ditzazkegu, montatu aurretik antzemanez arazo posibleak. Horrez gain, gure PCB-ak sortzeko herraminta bikaina da. 
## Trello
Proiektuak administratzeko software bat da, gure proiektua eta gure denbora antolatzeko erabili duguna. Aplikazioaren bista orokorra zutabetan banatutako taula bat da, zutabeetako bakoitza kaxetan banatua dagoelarik. Kaxa hauek zutabeetan zehar mugitu daitezke eta bakoitzak eginbehar bati egiten dio erreferentzia. Eginbehar hauek abisu bilakatu daitezke eta taldekide bati edo hainbati esleitu. 

# Muntatze prozesua
1. Teensy 4.0-arekin frogak egin eta erabiltzen ikasi genuen. Audio sistema sinple bat sortu genuen proiektuaren hasteko.

![](https://user-images.githubusercontent.com/64248787/80192917-37b27200-8618-11ea-9991-f67c60e7aa78.png)

2. Ultrasoinu eta laser sentsoreekin frekuentzia eta bolumena kontrolatu genituen programa separatuen bidez eta hainbat froga egin ondoren, erabaki genuen VL530X laser sentsoreak gure proiektuarentzat egokiagoak zirela eskeintzen zuten zehaztasuna zela eta. 

3. Programa bereiztuekin frekuentzia eta bolumena kontrolatzea lortu ondoren, programa bakar batean sartu genuen dena eta bertan arazo nagusi bat sortu zen: Teensy-aren irakurketa abiadura lasar sentsoreen irakurketa abiadura bainon askoz azkarragoa zenez, audioan saltokako efektua nabaritzen zen.

4. Arazo hori konpontzeko, proiektuan Arduino Nano eta zirkuitu estabilizatzaile bat sartu genituen: Arduinok irakurtzen ditu sentsoreen balioak, RC iragazki batzuez azken irakurketen batez bestekoa egiten dugu, eta Teensy-tik irakurri iragazki horien balioak.

5. Karkasa, metakrilatoz egin genuen. Beharrezko piezak konserjeak moztu zizkigun eta gainuntzeko zuloak taladro bidez egin genituen. Hona hemen neurriak: 
![](https://user-images.githubusercontent.com/64248787/80192962-4b5dd880-8618-11ea-84a2-11ea4a48b9a4.png)
