
Projektiplaan
Tiimi nimi - Farshock

Meie eesmärk on valmis teha 2D multiplayer platform mäng. Alustame mängu lihtsa ülesehitusega ning seejärel muudame seda keerukamaks, lisades juurde uusi funktsioone mängule.

Kasutatavad tehnoloogiad: 
Spring boot
Gradle
Aurelia
Github
Github Projects

Iganädalane grupiga kokku saamine ning asjade läbi arutamine ja edasiste plaanide tegemine on esmaspäeviti kell 14:00.

Iteratsioonid

1.Iteratsioon 

On olemas veebileht, millel on “play” nupp. Peale “play” nupu vajutamist toimub mängu maailma genereerimine ning veebilehel mängijale kuvamine. Esialgne maailm on staatiline ehk mängija liigub kindla kuvatud ala sees. Mängija tegevusel veebilehel saadakse sisendid, mis saadetakse serverisse.

Serveris käib sama mängu jooksutamine koordinaatidega. Server saadab vajadusel uuendusi (kui midagi on valesti või on midagi uut vaja juurde panna(näiteks mängja on võitnud ja on ‘game over’ vaja kuvada)).

Kui mäng on läbi, siis leht saadab serverile score-i ja server salvestab selle. Kasutajaliides kuvab “restart” nupu mängu uuesti alustamiseks.

Tööjaotus:

Kristiine - Kasutajaliideses graafika joonistamine vastavalt serverilt saadud infole

Henry - Serveris maailma genereerimine ja mängu jooksutamine

Martin - Veebileht, serverisse info edastamine ja serverist tuleva info parsimine

2.Iteratisoon

Kuvatav mängu maailm ei ole enam staatiline. Kasutajaliideses liigub maailm koos mängjaga ja server saadab järjest infot selle kohta, mis edasi kuvada. Server hoiab kogu maailma.
Multiplayeri versiooni edasiarendus - kaks mängjat saavad koos mängida eri arvutite taga. Mängija näeb oma ekraanil ka samal ajal mängiva vastase mängu (mängu staatus uueneb läbi serveri). 
Veebilehele lisatakse kasutajaks registreerimine ning sisselogimine.

Tööjaotus:

Kristiine - Sisselogimine ja registreerimine.

Henry - Multiplayeri backend.

Martin - Multiplayeri frontend.

3. Iteratsioon 

Serverisse mängu maailma koodide salvestamine peale mängu, et neid samu maailmu saaks uuesti mängida.
Multiplayeri versioonis mängude omavaheline mõjutamine(saad teisele mängjale mingeid asju pähe kukutada, platvorme ära kaotada vms) ning mängija powerupid.

Lisaks saad valida kas saad suvalise vastase või enda valikul kellegi konkreetse. Mängija taseme salvestamine, mis mõjutab/võimaldab saada lisaboonuseid mängus.

Tööjaotus:
Kristiine - Powerupid, teise mängja mõjutamine

Henry - Kaartide salvestamine

Martin - Multiplayer matchmaking, mängja levelite salvestamine ja boonuste jägamine vastavale levelile
Näide sellest, kuidas võiks mäng välja näha.


-----------------------------------------------------------------------------------------------
memod

Esimene meeting:
12.veebruar 14:00 raamatukogu
Arutasime, mida võiks teha ning mida me selleks kasutame. Umbkaudne tööjaotus - milles keegi osavam on.
Henry - backend; Martin-Frontend; Kristiine - Frontend
Tiimmiitingu lõpuks jõudsime kokkuleppele, et teeme 2D platvormidega mängu, mida saab mängida kaks mängijat korraga.

Teine meeting:
19.veebruar 14:00 raamatukogu
Iteratsioonide paika panemine. Programmide alla laadimine ning tööle panemine. Täpsem tööjaotus.

Kolmas meeting:
6.märts 8:00 raamatukogu
viimane viimistlus ja arutelu enne iteratsiooni. Mis me siis ikkagi saime tehtud? Mis kellegi murekohad olid, mis meil tegemata jäi. 

Neljas meeting:
15 märts 14.00 raamatukogus
Teise iteratsiooni tegevusplaani koostamine, uute frameworkide arutamine ja esialgne tutvumine nendega. Järgmiseks nädalaks phaseri-ga tutvumine ja väikse mängu tegemine selles.