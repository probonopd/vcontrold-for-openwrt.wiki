# Welcome to the vcontrold-for-openwrt wiki!

## Mechanical construction

The entire electronics is hidden away in the red lid that covers the Optolink interface when the lid is closed, as you can see here. Note that at the bottom-left of the picture, there are two holes: one houses the infrared LED sender and the other houses the infrared phototransistor receiver. So when the lid is closed, sender and receiver are perfectly aligned with the heating system's Optolink interface of the heating system. Thus, we do not need a separate housing for the Optolink adapter, as the whole Optolink adapter is neatly hidden away in the original red cover of the heating system.

![1](https://cloud.githubusercontent.com/assets/2480569/5628327/c78dcd5c-95a5-11e4-8e85-4c21cc175d70.jpg)

The red lid itself actually is hollow, which allows us to mount the electronics for the Optolink adapter inside the red lid.

![2](https://cloud.githubusercontent.com/assets/2480569/5628243/d56d4a34-95a4-11e4-800e-b381a3b31c90.JPG)

LED and phototransistor are "mounted" in the holes with the help of some PVC isolation from a telephone cable, which I wrapped around the LED and phototransistor housing to make it fit snugly into the holes. Also the legs of the LED and phototransistor were bent in a way that prevents them from coming loose easily.

![3](https://cloud.githubusercontent.com/assets/2480569/5628244/d56e61c6-95a4-11e4-920e-d2d1d3ea9ee5.jpg)

The circuit is pretty simple, no PCB is required, I used a small solderless breadboard which I glued to the inside of the red lid.

![4](https://cloud.githubusercontent.com/assets/2480569/5628245/d5981066-95a4-11e4-8cb1-a50b65875b5d.JPG)

## Commands

Commands are defined in ```/etc/vcontrold/vito.xml```. For the Vitotronic 200 KW 2, they are:

* getTempA: Ermittle die Aussentemeratur in Grad C
* getTempWWist: Ermittle die Warmwassertemperatur in Grad C
* getTempWWsoll: Ermittle die Warmwassersolltemperatur in Grad C
* getTempKist: Ermittle die Kesseltemperatur in Grad C
* getTempKsoll: Ermittle die Kesselsolltemperatur in Grad C
* getTempVListM2: Ermittle die Vorlauftemperatur M2 in Grad C
* getTempVLsollM1: Ermittle die Vorlaufsolltemperatur M1 in Grad C
* getTempVLsollM2: Ermittle die Vorlaufsolltemperatur M2 in Grad C
* getTempVLsollM3: Ermittle die Vorlaufsolltemperatur M3 in Grad C
* getTempKol: Ermittle die Kollektortemperatur in Grad C
* getTempSpu: Ermittle die Speichertemperatur unten in Grad C
* getTempRaumNorSollM1: Ermittle die Raumsolltemperatur normal M1 in Grad C
* setTempRaumNorSollM1: Setze die Raumsolltemperatur normal M1 in Grad C
* getTempRaumNorSollM2: Ermittle die Raumsolltemperatur normal M2 in Grad C
* getTempRaumRedSollM1: Ermittle die Raumsolltemperatur reduziert M1 in Grad C
* setTempRaumRedSollM1: Setze die Raumsolltemperatur reduziert M1 in Grad C
* getTempRaumRedSollM2: Ermittle die Raumsolltemperatur reduziert M2 in Grad C
* getBrennerStatus: Ermittle den Brennerstatus
* getBrennerStarts: Ermittle die Brennerstarts
* getBrennerStunden1: Ermittle die Brennerstunden Stufe 1
* getBrennerStunden2: Ermittle die Brennerstunden Stufe 2
* getPumpeStatusM1: Ermittle den Status der Pumpe M1
* getPumpeStatusSp: Ermittle den Status der Speicherladepumpe
* getPumpeStatusZirku: Ermittle den Status der Zirkulationspumpe
* getPumpeStatusSolar: Ermittle den Status der Zirkulationspumpe Solar
* getPumpeStatusM2: Ermittle den Status der Pumpe M2
* getMischerM1: Ermittle Mischerposition M1
* getMischerM2: Ermittle Mischerposition M2
* getMischerM3: Ermittle Mischerposition M3
* getSolarStatusWW: Ermittle den Status der Nachladeunterdrueckung
* getTimerM1Mo: Schaltzeit Montag M1
* getTimerM1Di: Schaltzeit Dienstag M1
* getTimerM1Mi: Schaltzeit MIttwoch M1
* getTimerM1Do: Schaltzeit Donnerstag M1
* getTimerM1Fr: Schaltzeit Freitag M1
* getTimerM1Sa: Schaltzeit Samstag M1
* getTimerM1So: Schaltzeit Sonntag M1
* getTimerM2Mo: Schaltzeit Montag M2
* getTimerM2Di: Schaltzeit Dienstag M2
* getTimerM2Mi: Schaltzeit Mittwoch M2
* getTimerM2Do: Schaltzeit Donnerstag M2
* getTimerM2Fr: Schaltzeit Freitag M2
* getTimerM2Sa: Schaltzeit Samstag M2
* getTimerM2So: Schaltzeit Sonntag M2
* getTimerWWMo: Schaltzeit Montag Warmwasser
* getTimerWWDi: Schaltzeit Dienstag Warmwasser
* getTimerWWMi: Schaltzeit Mittwoch Warmwasser
* getTimerWWDo: Schaltzeit Donnerstag Warmwasser
* getTimerWWFr: Schaltzeit Freitag Warmwasser
* getTimerWWSa: Schaltzeit Samstag Warmwasser
* getTimerWWSo: Schaltzeit Sonntag Warmwasser
* getTimerZirkuMo: Schaltzeit Montag Zirku
* getTimerZirkuDi: Schaltzeit Dienstag Zirku
* getTimerZirkuMi: Schaltzeit Mittwoch Zirku
* getTimerZirkuDo: Schaltzeit Donnerstag Zirku
* getTimerZirkuFr: Schaltzeit Freitag Zirku
* getTimerZirkuSa: Schaltzeit Samstag Zirku
* getTimerZirkuSo: Schaltzeit Sonntag Zirku
* getBetriebArtM1: Betriebsart M1
* getBetriebArtM2: Betriebsart M2
* getBetriebSparM1: Betriebsart Spar M1
* getBetriebSparM2: Betriebsart Spar M2
* getBetriebPartyM1: Betriebsart Party M1
* getBetriebPartyM2: Betriebsart Party M2
* getSolarStunden: Solar Betriebsstunden
* getSolarLeistung: Solar Leistung Gesamt
* getStatusFrostM1: Status Frostwarnung M1
* getStatusFrostM2: Status Frostwarnung M2
* getStatusStoerung: Status Sammelstoerung
* getTempPartyM1: Solltemperatur Partybetrieb M1
* getTempPartyM2: Solltemperatur Partybetrieb M2
* getSystemTime: Ermittle Systemzeit
* setSystemTime: Setze Systemzeit
* setTempWWsoll: Setze die Warmwassersolltemperatur in Grad C
* setTempPartyM1: Setze die Warmwassersolltemperatur Party M1 in Grad C
* setTempPartyM2: Setze die Warmwassersolltemperatur Party M2 in Grad C
* setBetriebArtM1: Setze Betriebsart M1
* setBetriebSparM1: Setze Betriebsart Spar M1
* setBetriebPartyM1: Setze Betriebsart Party M1
* setBetriebPartyM2: Setze Betriebsart Party M2
* setPumpeStatusZirku: Setze den Status der Zirkulationspumpe
* setTimerM1Mo: Schaltzeit Montag M1
* setTimerM1Di: Schaltzeit Dienstag M1
* setTimerM1Mi: Schaltzeit Mittwoch M1
* setTimerM1Do: Schaltzeit Donnerstag M1
* setTimerM1Fr: Schaltzeit Freitag M1
* setTimerM1Sa: Schaltzeit Samstag M1
* setTimerM1So: Schaltzeit Sonntag M1
* setTimerM2Mo: Schaltzeit Montag M2
* setTimerM2Di: Schaltzeit Dienstag M2
* setTimerM2Mi: Schaltzeit Mittwoch M2
* setTimerM2Do: Schaltzeit Donnerstag M2
* setTimerM2Fr: Schaltzeit Freitag M2
* setTimerM2Sa: Schaltzeit Samstag M2
* setTimerM2So: Schaltzeit Sonntag M2
* setTimerWWMo: Schaltzeit Montag Warmwasser
* setTimerWWDi: Schaltzeit Dienstag Warmwasser
* setTimerWWMi: Schaltzeit Mittwoch Warmwasser
* setTimerWWDo: Schaltzeit Donnerstag Warmwasser
* setTimerWWFr: Schaltzeit Freitag Warmwasser
* setTimerWWSa: Schaltzeit Samstag Warmwasser
* setTimerWWSo: Schaltzeit Sonntag Warmwasser
* setTimerZirkuMo: Schaltzeit Montag Zirku
* setTimerZirkuDi: Schaltzeit Dienstag Zirku
* setTimerZirkuMi: Schaltzeit Mittwoch Zirku
* setTimerZirkuDo: Schaltzeit Donnerstag Zirku
* setTimerZirkuFr: Schaltzeit Freitag Zirku
* setTimerZirkuSa: Schaltzeit Samstag Zirku
* setTimerZirkuSo: Schaltzeit Sonntag Zirku
* getError0: Ermittle Fehlerhistory Eintrag 1
* getError1: Ermittle Fehlerhistory Eintrag 2
* getError2: Ermittle Fehlerhistory Eintrag 3
* getError3: Ermittle Fehlerhistory Eintrag 4
* getError4: Ermittle Fehlerhistory Eintrag 5
* getError5: Ermittle Fehlerhistory Eintrag 6
* getError6: Ermittle Fehlerhistory Eintrag 7
* getError7: Ermittle Fehlerhistory Eintrag 8
* getError8: Ermittle Fehlerhistory Eintrag 9
* getError9: Ermittle Fehlerhistory Eintrag 10
* getNeigungM1: Ermittle Neigung Heizkennlinie M1
* getNeigungM2: Ermittle Neigung Heizkennlinie M2
* getNiveauM1: Ermittle Niveau Heizkennlinie M1
* getNiveauM2: Ermittle Niveau Heizkennlinie M2
* setNeigungM1: Setze Neigung Heizkennlinie M1
* setNeigungM2: Setze Neigung Heizkennlinie M2
* setNiveauM1: Setze Niveau Heizkennlinie M1
* setNiveauM2: Setze Niveau Heizkennlinie M2
* getDevType: Ermittle Device Typ der Anlage