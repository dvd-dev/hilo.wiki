Voici une liste de question fréquentes

## Je ne vois aucune donnée ou lecture? 
Essayez de redémarrer votre passerelle, ça fonctionne souvent. Si ça ne fonctionne pas ouvrir un "issue.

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

| Période    | Hilo        | Crédit hivernaux |
|------------|-------------|------------------|
| Ancrage AM | 01:00-04:00 | 01:00-04:00      |
| Pointe AM  | 06:00-10:00 | 06:00-09:00      |
| Ancrage PM | 12:00-15:00 | 11:00-14:00      |
| Pointe PM  | 17:00-21:00 | 16:00-20:00      |

## Quels sont les états possibles du capteur défi Hilo?

