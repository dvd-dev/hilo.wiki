Le détail des prochains défis sont données dans le sensor 'defi_hilo'. 

Le state du défi hilo peut être : 
- 'off' : rien n'est prévu et aucun défi en cour
- 'scheduled' : Un défi est prévu dans le future, mais il n'est pas encore actif
- 'pre_cold' : si une valeur de pre_cold est défini dans la configuration, pre_cold peut être utilisé pour refroidir la maison avant la phase `appreciation`
- 'appreciation' : si une valeur d'appreciation est défini dans la configuration, appreciation peut être utilisé comme une phase d'augmentation de la consummation pour optimisation du crédit. Aussi appelé ancrage. 
- 'pre_heat' : une phase de pré chauffage standard de hilo. Utilisé pour augmenter la temperature de la maison pour que la maison reste confortable pendant le défi. 
- 'reduction' : un défi est actif, diminuer la consommation le plus possible. 
- 'recovery' : le défi est fini, on peut retourner à la consommation normale. 

La documentation de hydroqc peut être utilisé [comme guide pour la logique d'optimisation](https://hydroqc.ca/fr/docs/winter-credits/optimization-logics/). 

Les attributs peuvent aussi être utilisé pour avoir plus de détail sur les défis.

Voici un exemple de valeur : 

```
next_events: 
- event_id: 225
  participating: true
  configurable: true
  period: am
  total_devices: 8
  opt_out_devices: 7
  pre_heat_devices: 0
  mode: extreme
  allowed_kWh: 0
  used_kWh: 0
  used_percentage: 0
  phases:
    pre_cold_start: '2024-01-17T23:00:00-05:00'
    pre_cold_end: '2024-01-18T01:00:00-05:00'
    appreciation_start: '2024-01-18T01:00:00-05:00'
    appreciation_end: '2024-01-18T04:00:00-05:00'
    settings_deadline: '2024-01-18T00:00:00-05:00'
    preheat_start: '2024-01-18T04:00:00-05:00'
    preheat_end: '2024-01-18T06:00:00-05:00'
    reduction_start: '2024-01-18T06:00:00-05:00'
    reduction_end: '2024-01-18T10:00:00-05:00'
    recovery_start: '2024-01-18T10:00:00-05:00'
    recovery_end: '2024-01-18T11:00:00-05:00'
  state: reduction
```