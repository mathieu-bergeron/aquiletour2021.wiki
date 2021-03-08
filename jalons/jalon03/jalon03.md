# Jalon03

## Aperçu du projet

* (✓) jalon01: prototype en ligne
* (✓) jjalon02: billetterie minimalement fonctionnelle
* (✓) jhors série
* jalon03: 
    * connexion usager par courriel
    * importation des usagers par fichier .csv de ColNet
    * ajout des heures de rendez-vous dans la billetterie
* jalon04: ajout du calendrier de cours
* jalon05: 
    * intégration du module Git
    * ajout de la messagerie
* jalon06: config prod finale (p.ex. mongoDB, https)
* hors série: finition (+ écrire rapports de stage)

## Objectifs principaux

### Aiguilleur.ca:

1. version JS complétement fonctionnelle
1. connexion usager par courriel
1. importation des usagers par fichier .csv de ColNet
1. ajout des heures de rendez-vous dans la billetterie
1. déplacer les rendez-vous sur téléphone aussi

### Ntro.ca:

1. observer un modèle qui est sur le backend (version simple)
1. `authToken` et permissions des usagers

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

* Semaine 7: Benjamin
* Semaine 8: Marwane

## Notes importantes

* Pour afficher les graphes de tâches, il faut installer https://graphviz.org/ et le mettre dans le PATH
* Pour désactiver la génération des graphes de tâches:
    * `DynamicHandler.java`, s'assurer d'avoir les lignes suivantes en commentaire (autour de ligne 154)
        * `//backendTrace.addGraphWriter(new GraphTraceWriterJdk(new File("__backend_task_graphs__", path.toFileName())));`
        * `//trace.addGraphWriter(new GraphTraceWriterJdk(new File("__task_graphs__", path.toFileName())));`

## Exemples d'interaction avec module Git

