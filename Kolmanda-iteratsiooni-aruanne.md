## Mis sai valmis
   * Deploytud rakendus töötab tahvlis
   * [Deploytud rakendus](http://smarthive-ui.s3-website.us-east-2.amazonaws.com/)
   * Lisatud juurde pere suurusehaldus-funktsionaalsus

## Nõutud diagrammid:
   * [Arhitektuur](https://github.com/chlohk/SmartHive-UI/wiki/Arhitektuuri-diagramm)
   * [Objektid ja relatsioonid] (https://github.com/chlohk/SmartHive-UI/wiki/Spring-Entities-and-Relations-Diagram)

## Tootetest
Tehniliselt: Rakendus deployti tahvlile Lenovo Tab 4 10 Progressive Web App'ina (manifestis "display":"fullscreen").

Metoodika: Rakenduses käidi läbi eeldatavad teekonnad. Rakendust näidati kasutajale.

Tulemused:

|Leitu|Tegevus|
|-------------|---------|
|Kirja suurus mitmes kohas liiga väike|Parandatud kõigil vaadetel|
|Kirjutades tekstiväljadele saadakse http- hoiatus, mis rikub vaadet  |Tulevikus vaja SSL'ile üle minna. Hetkel jääb nii nagu on ja lepib sellega, et refresh'ides lehe saab hoiatusest lahti|
|Suurushalduses leitud bugi liikudes komponentide vahel  |Parandatud|
|Suurushalduses leitud arendusvõimalus muutes eelnevate kordade andmeid  |Vaeva ja väärtuse suhe paigast ära. Ei hakka hetkel arendama|
|Emahalduse märgistusplokis vaja funktsionaalsust lisada märkmeid, kui ka märge on ka korralik (lisaks sellele võimalusele kui märge vigane)  |Planeeritud edaspidi arendada|

## Iga tiimiliikme roll ja tehtud töö
|Nimi|Matrikkel|Roll ja tehtud töö|
|-------------|---------|-----------------------|
|Anto Mätas   |190518TAF|Funktsionaalsus|
|Jaanika Raik  |179129IAIB|Frontend kujundus|
|Christer Lohk|164599YAGB|Backend ja baas|