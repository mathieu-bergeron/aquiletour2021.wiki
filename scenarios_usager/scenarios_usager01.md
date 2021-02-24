# Scénarios usager

## Rôles (sous-classes de la classe `User`)

* `AnonUser`: usager anonyme 
* `StudentVisitor`: voir ses cours, mais pas poster
* `StudentLoggedIn`: voir ses cours et publier
* `TeacherLoggedIn`: le prof doit confirmer

## Étudiant curieux

1. Carousel
1. Explorer la page «billetterie» avec des stats sur les billetteries
1. Explorer les rendez-vous d'une billetterie
1. Explorer les messages
1. Deux types de demande de connexion
    * Connexion DA: pour voir mes cours
    * Connexion courriel ou mot de passe: pour publier
        * billet
        * message
1. Par défaut: mémorisation de l'usager dans un cookie
    * connexion par courriel

## Exploration de base

1. Clique *mes cours*
    * mon usager est enregistré, je vois mes cours
1. Je peux:
    * changer l'ordre de mes cours (comme les équipes sur Teams)
    * cacher un cours ou au contraire pop-up un cours caché
    * à la fin de la session, l'étudiant peut effacer le cours complétement
    * chercher textuellement partout dans mes cours
        * recherche à la discord si possible
1. Un cours caché devient:
    * un icône en bas d'écran, comme la barre de tâche Windows
    * un trait de couleur sous l'icône indique que le cours a du nouveau contenu

## Exploration en détail d'un cours

1. Ouvrir un cours pour voir le calendrier

1. Rapport de progression
    * de mes ateliers
    * de mes commits


## Détection plagiat 

1. Regarder la progression pour évaluer ce qui est possible





## Idée

1. L'étudiant.e peut se faire son calendrier de cours s'il n'existe pas pour le cours
1. L'étudiant.e se trouve à faire des «propositions»
    * courriel: «est-ce que vous acceptez d'ajouter X» au cours
    * (on a une vote des étudiant.es inscrits pour ajouter l'item au cours)
1. Option de prendre des notes et partage avec un autre étudiant
1. Sur `aiguilleur.ca`, tout est PUBLIC. Ce n'est pas la place pour 
   les travaux, les examens, etc.
