## Funktsionaalsed nõuded

- Koloonia lisamisel (POST /api/colony) tagastatakse kõik kolooniad (koos just lisatud kolooniaga).
- /api/colony GET päringul tagastatakse kõik kolooniad
- Hive lisamisel (POST /api/hive/{colonyId}) tagastatakse kõik kolooniad, kus {colonyId} väärtusega id-ga koloonia tarude list sisaldab päringul lisatud taru.
- Loo uus koloonia. /api/colony/{colonyId} DELETE päringul tagastatakse kõik kolooniad, millest puudub koloonia id-ga, mille väärtus on {colonyId}.
- Loo uus koloonia. Lisa kolooniale taru (POST /api/hive/{colonyId}). /api/colony/{colonyId} DELETE päringul tagastatakse viga. 
- Taru atribuudi momMarked uuendamisel (PUT /hive/{hiveId}/attributes) MARKED väärtusele tagastatakse kõik kolooniad nende alla kuuluvate tarudega, mis sisaldab {hiveId}-le vastavat taru koos uuendatud momMarked atribuudiga. 


## Mittefunktsionaalsed

- Kui kasutaja salvestamise ja kahe viimase päringu vahe on 1 sekund, saab süsteem sellega hakkama.
- Ükski lähtekoodi sisaldav fail ei tohi olla suurem kui 1000 rida.
- Frondi, backi ja andmebaasi vahel peab olema iga päev ühendus kell 6-22.
