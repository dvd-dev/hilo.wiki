Voici une liste de question fréquentes

## Je ne vois aucune donnée ou lecture? 
Essayez de redémarrer votre passerelle, ça fonctionne souvent. Si ça ne fonctionne pas ouvrir un "issue".

## Quand il y a un défi, Hilo n'arrive pas à voir ma consommation.
Redémarrer votre passerrelle, sinon contacter Hilo, c'est peut-être de leur côté. Voir issue #15.

## Il y a un conflit de nom dans mes entités.
Nous devons nous fier à des noms uniques pour nos entités. C'est comme ça que l'on génère les unique_id. Vous ne pouvez pas avoir 2 entités appelées "Light". Voir issue #21.

## Même avec l'option "Générer seulement les compteurs totaux pour chaque appareil", je vois toujours les _low et _medium.
Vous devez supprimer le vieux sensor manuellement.

## Pendant l'initialisation j'obtiens une erreur 400.
```
Unknown error while logging into Hilo: 400, message='Bad Request', url=URL('https://hilodirectoryb2c.b2clogin.com/hilodirectoryb2c.onmicrosoft.com/oauth2/v2.0/token?p=B2C_1A_B2C_1_PasswordFlow')
```
Supprimer le fichier `hilo_state.yaml` dans le dossier `/config` .

## Quelles sont les périodes d'ancrage et de pointe?

| Période    | Hilo / Crédits Hivernaux| Hilo / Flex D|
|------------|-------------|-------------|
| Ancrage AM | 01:00-04:00 | N/A|
| Pré-chauffage AM | 04:00-06:00 | 01:00-06:00
| Peak AM  | 06:00-10:00 | 06:00-10:00 | 
| Ancrage PM | 12:00-14:00 | N/A|
| Pré-chauffage PM | 14:00-16:00 | 14:00-16:00 |
| Peak PM  | 16:00-20:00 | 16:00-20:00 |


## Avez-vous une configuration recommandée?

Cette configuration vous donnera des capteurs de consommation électrique de vos thermostats, a la période de rafraichissement la plus courte possible, et fera que le capteur défi hilo passera à "appréciation" pendant la phase d'ancrage automatiquement.


<img width="622" alt="image" src="https://github.com/user-attachments/assets/54919080-74c0-4386-8508-6b73ce50fdd9">


## Quels sont les états possibles du capteur défi Hilo?

* off: Aucun défi en ce moment.
* scheduled: Un défi est prévu, les attributs sont populés (AM/PM, date et heures des phases)
* pre_cold: état optionnel, peut être utilisé pour des actions avant l'ancrage (du temps doit avoir été mis dans la configuration)
* appreciation: état optionnel, si 3h sont utilisés comme paramètre, correspond à la phase d'ancrage.
* pre_heat: Période de préchauffe Hilo en cours.
* reduction or on: Période de réduction de consommation.
* recovery: L'heure qui suit la période de réduction de consommation.