# Turvatesti kokkuvõte

Testisime SQL injectionit järgmiste endpointide vastu: 
* PUT /hive/{hiveId}/colony/{colonyId}, 
* PUT /hive/{hiveId}/attributes
* PUT /colony/{colonyId}
* POST /hive/{colonyid}

Tulemuseks saime "400: Bad Request" errori.

Otsesed turvariskid meie rakendusel puuduvad kuna arendame lahendust vaid ühele kasutajale. Vajadusel tegeleme Spring Securityga järgmiste nädalate jooksul.