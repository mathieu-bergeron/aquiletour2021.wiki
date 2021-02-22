# Jalon03

## Objectifs principaux

### Aiguilleur.ca:

1. connexion usager par courriel
1. importation des usagers par fichier .csv de ColNet
1. ajout des heures de rendez-vous dans la billetterie

### Ntro.ca:

1. `authToken` et permissions des usagers
1. Chargement et application des traductions
1. Chargement du CSS


## Objectifs détaillés

* Marwane (Java) et Joseph (Html): 
    * connexion usager par courriel
    * importation des usagers par fichier .csv de ColNet
    * ajout des heures de rendez-vous dans la billetterie
* Benjamin: 
    * `authToken` et permissions des usagers
    * Chargement et application des traductions
    * Chargement du CSS
* `mbergeron`: 
    * dette technique:
        * `JsonObjectIO` et format de sauvegarde Json
        * `MessageFactory` et connexions WebSocket
        * séquence d'initialisation
        * `NtroTaskTests`: le `GraphTrace` est écrit mais pas testé
    * modèle de données pour le calendrier de cours
* `mroussel`: 
    * configuration du nom `aiguilleur.ca` (+ https et smpts)
    * sauvegarde des données MariaDB et MongoDB
* `nleduc`: 
    * base de données module Git
    * extraction des données de Git

## Élus de la semaine

* Semaine 6: Benjamin
* Semaine 7: Marwane


## Notes importantes

* Pour afficher les graphes de tâches, il faut installer https://graphviz.org/ et le mettre dans le PATH
* Pour désactiver la génération des graphes de tâches:
    * `DynamicHandler.java`, s'assurer d'avoir les lignes suivantes en commentaire (autour de ligne 154)
        * `//backendTrace.addGraphWriter(new GraphTraceWriterJdk(new File("__backend_task_graphs__", path.toFileName())));`
        * `//trace.addGraphWriter(new GraphTraceWriterJdk(new File("__task_graphs__", path.toFileName())));`


## Exemples d'interaction avec module Git



