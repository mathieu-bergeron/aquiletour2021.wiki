<!-- :nmap <tab> :w !markdown2 % > jalon03.html; sh ~/bin/rafraichir_firefox.sh<enter><enter> -->

# Jalon03

## Aperçu du projet

On est rendu à la semaine 7 de 15.

* (✓) jalon01: prototype en ligne
* (✓) jalon02: billetterie minimalement fonctionnelle
* (✓) hors série
* jalon03: 
    * connexion usager par courriel
    * importation des usagers par fichier .csv de ColNet
    * ajout des heures de rendez-vous dans la billetterie
    * version `?js` pleinnement fonctionnelle
* jalon04: ajout du calendrier de cours
* jalon05: 
    * intégration du module Git
    * ajout de la messagerie
* jalon06: config prod finale (p.ex. mongoDB, https)
* hors série: finition (+ écrire rapports de stage)

## Objectifs du jalon03

### Aiguilleur.ca:

Semaine 1:

1. version JS complétement fonctionnelle
1. importation des usagers par fichier .csv de ColNet
1. version mobile) déplacer les rendez-vous

Semaine 2:

1. connexion usager par courriel et permissions des usagers
1. ajout des heures de rendez-vous dans la billetterie

### Ntro.ca:

1. version JS complétement fonctionnelle
1. `authToken` et permissions des usagers
1. observer un modèle qui est sur le serveur

## Objectifs détaillés

* Marwane (Aiguilleur) et Benjamin (Ntro): 
    * version JS complétement fonctionnelle
        * ajouter les capteurs d'événements
        * réagir ET ajuster le `window.location`
        * déterminer l'usager avec les cookies

* Joseph (Js):
    * version mobile) déplacer les rendez-vous

* Marwane (Java), Joseph (Html/JS):
    * importation des usagers par fichier .csv de ColNet
        * (chargement du fichier)
    * ajout des heures de rendez-vous dans la billetterie

* Marwane (Java), Joseph (Html) et `mroussel` (Serveur):
    * connexion usager par courriel

* Benjamin: 
    * `authToken` et permissions des usagers

* `mbergeron`: 
    * fusion
    * modèle de données pour le calendrier de cours
    * observation d'un modèle qui réside sur le serveur
    * dette technique
        * continuer la reconception `Ntro.service()`
        * `MessageFactory` et connexions WebSocket
        * séquence d'initialisation
        * `NtroTaskTests`: le `GraphTrace` est écrit mais pas testé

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

