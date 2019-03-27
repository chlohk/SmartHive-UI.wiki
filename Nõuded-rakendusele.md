## Funktsionaalsed nõuded

- Koloonia lisamisel (POST /api/colony) tagastatakse kõik kolooniad (koos just lisatud kolooniaga).
- /api/colony GET päringul tagastatakse kõik kolooniad
- Hive lisamisel (POST /api/hive/{colonyId}) tagastatakse kõik kolooniad, kus {colonyId} väärtusega id-ga koloonia tarude list sisaldab päringul lisatud taru.
- Loo uus koloonia. /api/colony/{colonyId} DELETE päringul tagastatakse kõik kolooniad, millest puudub koloonia id-ga, mille väärtus on {colonyId}.
- Loo uus koloonia. Lisa kolooniale taru (POST /api/hive/{colonyId}). /api/colony/{colonyId} DELETE päringul tagastatakse viga. 
- Taru atribuutide uuendamisel (PUT /hive/{hiveId}/attributes) 


## Mittefunktsionaalsed