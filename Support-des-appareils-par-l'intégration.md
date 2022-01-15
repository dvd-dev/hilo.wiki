# Appareils supportés

Présentement, les appareils suivants sont supportés par l'intégration:
| Appareil                               | Actions                   | Métriques                                            | Note                                                                                        |
|----------------------------------------|---------------------------|------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Thermostat                             | Set temp                  | Température ambiante, Online, Utilisation électrique |                                                                                             |
| Lumière<br>(switch et dimmer)             | Turn on/off, Dimm, Online | Turn on/off, Dimm, Online \| Utilisation électrique  |                                                                                             |
| Détecteur de fumée<br>OneLink First Alert | Aucune                    | Online                                               | Il reste à intégrer les évènements                                                          |
| Passerelle Hilo                        | Aucune                    | Online                                               |                                                                                             |
| Station météo Netatmo                  | Aucune                    | Température ambiante, Bruit, CO2, Force Wifi         | l'API d'Hilo ne retourne pas autant d'informations que l'intégration officielle de NetAtmo) |

# Appareils non supportés

Les appareils suivants ne sont pas actuellement supporté:
- Station de recharge Charging point
- Prises intelligentes
- Chauffe-eau
- Lumières de couleur

## Comment est-ce que je peux contribuer pour ajouter du support pour un appareil?

C'est possible de nous transmettre l'information sur les appareils en activant de mode `debug` avec trace. Malheureusement, ces étapes requiert le transfert de fichier de logs `home-assistant.log` qui pourrait contenir des informations confidentielles sur votre domotique. Pour limiter les informations envoyées, il est recommandé de configurer un environnement de développement et n'y ajouter que l'intégration Hilo pour générer les traces requises.

1. Activer le debug log level dans votre fichier `configuration.yaml`:
```
logger:
  default: info
  logs:
     custom_components.hilo: debug
     pyhilo: debug
```
2. Mettre à jour l'intégration à la dernière version
3. Aller dans les options et activer la 3ème option:

![image](https://user-images.githubusercontent.com/31896161/149636758-d5767227-db09-4f10-bc3f-7e742f0a7424.png)

4. Redémarrer home-assistant
5. Ajouter l'appareil à votre passerelle Hilo en utilisant l'application Hilo.
6. Laisser rouler un bon 30 minutes en essayant de l'éteindre/rallumer l'appareil via l'application Hilo à quelques reprises.
7. Ouvrir une nouvelle "[Feature request](https://github.com/dvd-dev/hilo/issues/new?assignees=&labels=&template=feature_request.md)"
7. Finalement, envoyer le fichier `home-assistant.log` à hilo@dvd.dev en faisant référence à la requête.
