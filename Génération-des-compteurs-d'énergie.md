Ces étapes sont pour la configuration minimale et peuvent être adaptés à vos besoins.

# Configuration de Home Assistant

D'abord, il faut s'assurer que la ligne ```utility_meter:```

Se trouve dans votre fichier ```configuration.yaml```

# Note importante

HA n'offrira la possibilité d'ajouter que les compteurs qui ont déjà accumulés du data. Ceux qui sont à 0kWh n'apparaîtront pas dans la liste.

# Configuration Intégration Hilo

Ensuite, lors de votre configuration initiale, cocher la case "Générer compteurs de consommation électrique"
![image](https://github.com/dvd-dev/hilo/assets/108159253/de8276f6-cb20-499e-ad40-66e4daffaee0)

Les entités seront créés automatiquement.

# Unités de mesure erronées suivant la création

Il est possible qu'un problème d'unité de mesure survienne lors de la création. Si tel est le cas, aller dans le menu "Outils de développement" puis dans "Statistiques"
![image](https://github.com/dvd-dev/hilo/assets/108159253/5abf5852-47f4-4e92-a469-ce3bcd917022)

Et, au besoin, appuyer sur "Corriger" sur les capteurs fautifs.

![image](https://github.com/dvd-dev/hilo/assets/108159253/8c616ef3-9746-403c-97b6-9658ad577c3c)

# Affichage des statistiques dans le tableau de bord Énergie

Ensuite, pour configurer le tableau de bord Énergie, aller dans Paramètres, puis Tableau de bord, puis finalement, Énergie:
![image](https://github.com/dvd-dev/hilo/assets/108159253/22ac3cd3-251a-495b-bd4b-2cd1668b9b8d)
![image](https://github.com/dvd-dev/hilo/assets/108159253/49d2d392-ba8d-454a-9748-5e481d7aed8d)


Pour ajouter la consommation électrique de votre domicile, les deux capteurs suivants (icône compteur ou éclair selon la version):

![image](https://github.com/dvd-dev/hilo/assets/108159253/444e1181-abd2-43c9-bedc-b1b8b556279a)

# Utilisation des capteurs de coût

Pour chacun des deux capteurs ci-bas:

![image](https://github.com/dvd-dev/hilo/assets/108159253/444e1181-abd2-43c9-bedc-b1b8b556279a)

Appuyer sur le crayon situé à côté.

Pour le capteur hilo_energy_total_daily low, sélectionner le capteur de "rate" suivant
 
![image](https://github.com/dvd-dev/hilo/assets/108159253/013579b0-c80a-40e1-a2c5-3401107b19e4)

Pour le capteur hilo_energy_total_daily medium, sélectionner le capteur de "rate" suivant
 
![image](https://github.com/dvd-dev/hilo/assets/108159253/87aed173-4bfe-4553-8174-d59ba571618f)

Il n'est actuellement pas possible d'inclure les frais d'accès au réseau pour le moment.

