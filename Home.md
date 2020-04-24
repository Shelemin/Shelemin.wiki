# Sarrera
 Gure proiektua, theremin batean oinarrituriko musika instrumentu bat egitea zen. Egitea lortu dugun instrumentua theremin elektronikoa da, distantzia sentsoreak erabiliz tonoa eta bolumena kontrolatzeko antenak erabili ordez.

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
# Muntatze prozesua
1. Teensy 4.0-arekin frogak egin eta erabiltzen ikasi genuen. Audio sistema sinple bat sortu genuen proiektuaren hasteko.
